# 🔧 MongoDB 도입 과정 중 성능 문제로 인한 쿼리 튜닝

MongoDB 도입 과정에서 **상품 전체 조회 성능이 RDB보다 느린 문제**가 발생했고, 이를 해결한 과정을 정리합니다.

---

## ⚠️ 문제 상황

![인덱스 미적용 전 결과](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%EB%AA%BD%EA%B3%A0%20%EC%9D%B8%EB%8D%B1%EC%8A%A4%20%EC%A0%81%EC%9A%A9%20%EC%A0%84%20%EA%B2%B0%EA%B3%BC.png?raw=true)

- **p(95)**: `30초대`
- **실패율**: `81%`
- RDB 쿼리 튜닝 후 동일 조건으로 테스트했을 때, **MongoDB가 RDB보다 조회 성능이 떨어지는 상황 발생**

![문제 쿼리 실행 계획](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%EB%AA%BD%EA%B3%A0%20%EB%AC%B8%EC%A0%9C%EC%BF%BC%EB%A6%AC%20%EC%9D%B8%EB%8D%B1%EC%8A%A4%20%EB%AF%B8%EC%A0%81%EC%9A%A9%EB%90%A8..png?raw=true)

- **실행 계획 확인 결과**:
  - 커서 기반 페이징을 위한 `$or` 절 작성 시
  - **첫 번째 조건에만 인덱스가 적용**되고
  - **두 번째 조건에는 인덱스가 적용되지 않음**을 확인

---

## 🔍 문제 해결 과정

### 1️⃣ CPU 사용량 확인

![인덱스 미적용 CPU 사용량](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%EC%9D%B8%EB%8D%B1%EC%8A%A4%20%EB%AF%B8%EC%A0%81%EC%9A%A9%20Cpu%20%EC%82%AC%EC%9A%A9%EB%9F%89%20%EB%AA%BD%EA%B3%A0.png?raw=true)

- **CPU 사용량이 비정상적으로 높음** (거의 100% 수준)
- 인덱스 미적용으로 인한 **풀 스캔 발생** 추정

### 2️⃣ 인덱스 미적용 원인 확인

![상품 인덱스 미적용 확인](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%EB%AA%BD%EA%B3%A0%EB%94%94%EB%B9%84%20%EC%9D%B8%EB%8D%B1%EC%8A%A4%20%EC%A0%81%EC%9A%A9%20x%20.png?raw=true)

- **상품 컬렉션에 인덱스가 적용되지 않음**을 확인
- **원인:**
  - Spring Data MongoDB의 `@Indexed` 어노테이션을 Entity에 적용했지만
  - **`application.yml`에서 인덱스 자동 생성 옵션이 비활성화**되어 있었음
  - → 실제 컬렉션에 인덱스가 생성되지 않았던 상황

### 3️⃣ 인덱스 적용

![인덱스 적용 1](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%EB%AA%BD%EA%B3%A0%20%EC%9D%B8%EB%8D%B1%EC%8A%A4%20%EC%A0%81%EC%9A%A9%201..png?raw=true)

![인덱스 적용 2](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%EB%AA%BD%EA%B3%A0%20%EC%9D%B8%EB%8D%B1%EC%8A%A4%20%EC%A0%81%EC%9A%A9%202.png?raw=true)

- 상품 컬렉션에 **각 정렬 조건별 복합 인덱스** 적용
  - `categoryId + createdAt + _id` (내림차순)
  - `categoryId + likeCount + _id` (내림차순)
  - `categoryId + viewCount + _id` (내림차순)
  - `categoryId + salesCount + _id` (내림차순)

### 4️⃣ `$or` 조건에서의 인덱스 적용 문제 발견

**실행 계획 분석 결과:**

```javascript
{
  stage: 'IXSCAN',
  indexName: 'idx_category_created_desc_id_desc',
  indexBounds: {
    categoryId: ['[11, 11]'],           // ✅ 정확한 범위
    createdAt: ['[MaxKey, MinKey]'],    // ❌ 전체 범위!
    _id: ['[MaxKey, MinKey]']           // ❌ 전체 범위!
  }
}
```

---

## 🔍 문제 원인

### RDB (MySQL)의 경우

```sql
WHERE categoryId = 11 
  AND ((createdAt < X) OR (createdAt = X AND id < Y))
```

- 옵티마이저가 OR 조건을 최적화하여 하나의 인덱스로 효율적으로 처리
- **인덱스 범위:**
  - `categoryId = [11, 11]`
  - `createdAt = [X, -inf]`
  - `id = [Y, -inf]`
  - → **좁은 범위로 스캔 가능**

### MongoDB의 경우

```javascript
{
  categoryId: 11,
  $or: [
    { createdAt: { $lt: X } },
    { createdAt: X, _id: { $lt: Y } }
  ]
}
```

- `$or` 조건 때문에 하나의 인덱스만 적용 가능
- `(createdAt < "날짜")` 부분에 걸린 인덱스가 `(createdAt = "날짜" AND product_id < cursorProductId)` 부분에는 적용되지 않음
- → **두 번째 조건에서 전체 스캔 발생하여 성능 저하**

### MongoDB의 `$or` 처리 방식

- MongoDB는 `$or`의 각 브랜치에 대해 여러 인덱스를 독립적으로 평가
- 쿼리 플래너가 많은 후보를 검토하지만 **최적이 아닌 인덱스를 선택할 수 있음**
- 실행 계획이 복잡해짐

### RDB와 MongoDB의 차이점

1. **옵티마이저 차이**: 
   - RDB는 수십 년간 최적화된 옵티마이저
   - MongoDB는 상대적으로 단순

2. **인덱스 구조**: 
   - RDB는 B-Tree 기반
   - MongoDB는 B-Tree 변형

3. **쿼리 처리 방식**: 
   - RDB는 단일 실행 계획
   - MongoDB는 `$or`를 독립 평가

---

## 🔧 쿼리 구조 변경

### 해결 방법

#### hint() 메서드 사용 시도
- `MongoTemplate`에서 `hint()` 메서드를 지원하지 않아 적용 불가

#### 쿼리 구조 변경으로 인덱스 적용 강제

**변경 전 (인덱스 일부만 적용)**

```javascript
db.product.find({
  categoryId: 11,
  optionIds: { $in: [1, 2, 3] },
  $or: [
    { createdAt: { $lt: ISODate("2025-11-25T00:00:00Z") } },
    { createdAt: ISODate("2025-11-25T00:00:00Z"), _id: { $lt: 100 } }
  ]
})
```

**변경 후 (인덱스 전체 적용)**

```javascript
db.product.find({
  $or: [
    {
      $and: [
        { categoryId: 11 },
        { optionIds: { $in: [1, 2, 3] } },
        { createdAt: { $lt: ISODate("2025-11-25T00:00:00Z") } }
      ]
    },
    {
      $and: [
        { categoryId: 11 },
        { optionIds: { $in: [1, 2, 3] } },
        { createdAt: ISODate("2025-11-25T00:00:00Z") },
        { _id: { $lt: 100 } }
      ]
    }
  ]
})
.sort({ createdAt: -1, _id: -1 })
.limit(21)
.projection({
  productId: 1,
  name: 1,
  brandName: 1,
  price: 1,
  likeCount: 1,
  salesCount: 1,
  viewCount: 1,
  createdAt: 1,
  mainImage: 1,
  _id: 0
})
```

### 핵심 변경 사항

- `$or` 연산을 최상위에 배치
- 각 브랜치에 필터 조건을 모두 포함하여 인덱스 적용을 강제
- → 각 브랜치가 독립적으로 인덱스를 사용할 수 있도록 구조 변경

---

## ✅ 결과

![인덱스 적용 후 결과](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%EB%AA%BD%EA%B3%A0%20%EC%9D%B8%EB%8D%B1%EC%8A%A4%20%EC%A0%81%EC%9A%A9%20%ED%9B%84%20%EA%B2%B0%EA%B3%BC.png?raw=true)

- **p(95)**: `30초대` → **`2.8초`** (약 **90% 이상 개선**)
- **실패율**: `81%` → **`0%`** (완전 해결)

![인덱스 적용 후 CPU 사용량](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%EC%9D%B8%EB%8D%B1%EC%8A%A4%20%EC%A0%81%EC%9A%A9%20%ED%9B%84%20Cpu%20%EC%82%AC%EC%9A%A9%EB%9F%89%20%EB%AA%BD%EA%B3%A0.png?raw=true)

- **CPU 사용량**: 거의 `100%` → 약 **`6%`** (약 **94% 감소**)

---

## 📝 핵심 교훈

1. **인덱스 자동 생성 설정 확인**: 
   - Spring Data MongoDB의 `@Indexed`만으로는 부족하며, `application.yml` 설정도 확인 필요

2. **MongoDB의 `$or` 처리 방식 이해**: 
   - RDB와 달리 `$or` 조건에서 인덱스 적용이 제한적일 수 있음

3. **쿼리 구조 최적화**: 
   - 인덱스 적용을 강제하기 위해 쿼리 구조 자체를 변경하는 것이 효과적

4. **실행 계획 분석**: 
   - MongoDB의 실행 계획을 분석하여 인덱스 범위를 확인하고 최적화 방향 결정

---

## 📌 참고 코드

### ProductMongoDocument.java

```java
@Document(collection = "product")
@CompoundIndex(name = "idx_category_created_desc_id_desc"
        , def = "{'categoryId': 1, 'createdAt': -1, '_id': -1}")
@CompoundIndex(name = "idx_category_likeCount_desc_id_desc"
        , def = "{'categoryId': 1, 'likeCount': -1, '_id': -1}")
@CompoundIndex(name = "idx_category_viewCount_desc_id_desc"
        , def = "{'categoryId': 1, 'viewCount': -1, '_id': -1}")
@CompoundIndex(name = "idx_category_salesCount_desc_id_desc"
        , def = "{'categoryId': 1, 'salesCount': -1, '_id': -1}")
public class ProductMongoDocument {
    // ...
}
```

### ProductMongoQueryRepoCustomImpl.java

```java
private Criteria getResultCriteria(SortFlag sortFlag, ProductCursorDto cursor, 
                                    List<Criteria> ands, String sortFlagName) {
    Criteria resultCriteria;
    
    if (cursor != null) {
        List<Criteria> conditionOne = new ArrayList<>();
        List<Criteria> conditionTwo = new ArrayList<>();
        
        Comparable<?> sortValue = cursor.getSortValue(sortFlag);
        
        // 첫 번째 조건: 정렬 필드 < cursor 값
        conditionOne.addAll(ands);
        conditionOne.add(Criteria.where(sortFlagName).lt(sortValue));
        
        // 두 번째 조건: 정렬 필드 = cursor 값 AND _id < cursor ID
        conditionTwo.addAll(ands);
        conditionTwo.add(Criteria.where(sortFlagName).is(sortValue));
        conditionTwo.add(Criteria.where("_id").lt(cursor.getProductId()));
        
        Criteria criteriaOne = new Criteria()
                .andOperator(conditionOne.toArray(new Criteria[conditionOne.size()]));
        Criteria criteriaTwo = new Criteria()
                .andOperator(conditionTwo.toArray(new Criteria[conditionTwo.size()]));
        
        // $or를 최상위에 배치하여 각 브랜치가 독립적으로 인덱스 사용
        resultCriteria = new Criteria().orOperator(criteriaOne, criteriaTwo);
    } else {
        // 첫 페이지인 경우
        List<Criteria> defaultCondition = new ArrayList<>();
        defaultCondition.addAll(ands);
        
        resultCriteria = ands.isEmpty() 
            ? new Criteria()
            : new Criteria().andOperator(defaultCondition.toArray(new Criteria[defaultCondition.size()]));
    }
    
    return resultCriteria;
}
```

---

## 🔗 관련 문서

- [Spring Data MongoDB 인덱스 자동 생성 설정](https://docs.spring.io/spring-data/mongodb/docs/current/reference/html/#mongo-template.index-ops)
- [MongoDB 쿼리 최적화 가이드](https://www.mongodb.com/docs/manual/core/query-optimization/)
