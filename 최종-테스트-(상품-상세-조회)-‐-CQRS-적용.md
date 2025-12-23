# ⚡ 최종 테스트 (상품 상세 조회) - CQRS 적용

CQRS를 적용하여 **MySQL(RDB) → MongoDB(NoSQL)** 로 상품 상세 조회 책임을 분리하고, 성능을 개선한 과정을 정리합니다.

---

## ⚠️ 문제 상황

- **복잡한 JOIN 구조**
  - 상품 상세 조회 시 약 **6개 테이블**(상품, 상품이미지, 옵션, 카테고리 등)을 JOIN
  - 조회 1회마다 복잡한 조인이 반복되어 CPU·디스크 I/O 부담 증가
- **읽기/쓰기 경합 가능성**
  - 상품 테이블에 **재고/좋아요/조회수/판매량** 등 쓰기 작업이 자주 발생
  - 동일 테이블에서 읽기·쓰기가 섞이면서 **읽기 성능 하락** 가능
- **다른 도메인과의 락 경합**
  - 결제, 로그, 채팅 등 여러 도메인에서 상품 정보를 공통으로 조회
  - 특정 도메인의 트래픽이 몰리면 상품 테이블을 중심으로 **락 경합 발생 가능**

---

## 🔧 문제 해결 과정

### 1️⃣ CQRS 적용 (읽기/쓰기 분리)

- **쓰기(Write)**: MySQL(RDB)
  - 상품 등록/수정, 재고 변경 등 정합성이 중요한 트랜잭션 유지
- **읽기(Read)**: MongoDB
  - `ProductMongoDocument` 컬렉션을 두고 **상세 조회 전용 읽기 모델**로 사용
  - RDB → MongoDB 동기화(이벤트/배치 등)를 통해 데이터 일관성 유지

### 2️⃣ MongoDB 상세 조회로 전환 시 예상 문제

- 기존 RDB는 `SELECT 필요한 컬럼만` 조회 가능
- MongoDB는 기본적으로 **Document 전체를 가져오는 구조**
  - 상세 화면에서 사용하지 않는 필드까지 모두 전송될 수 있음  
    - 예: 재고, 좋아요 수, 판매량, 조회수  
      → 해당 통계 데이터는 **Redis** 에서 조회하도록 요구사항 변경
  - 불필요 데이터까지 포함되면
    - **네트워크 전송량 증가**
    - **역직렬화·GC 비용 증가**
    - 결과적으로 **응답 시간 증가 + 네트워크 비용 증가** 예상

### 3️⃣ `.projection()`으로 필요한 필드만 조회

MongoDB 조회 시 **상세 페이지에서 실제 사용하는 필드만 선택해서 조회**하도록 수정.

개념상 쿼리 예시는 다음과 같음:

```javascript
db.product.find(
  { _id: <productId> },
  {
    _id: 0,
    productId: 1,
    name: 1,
    info: 1,
    price: 1,
    brandName: 1,
    categoryName: 1,
    mainImage: 1,
    sideImages: 1,
    productDetails: 1,
    optionNames: 1
    // 재고, 좋아요, 판매량, 조회수 등은 Redis에서 별도 조회
  }
)
```

- **효과**
  - 네트워크 왕복 데이터 최소화
  - 애플리케이션 단 역직렬화/GC 부담 감소
  - 상세 조회 응답 시간 단축

---

## 🧪 최종 테스트 결과

### 테스트 시나리오 (Stress Test)

```text
조회 상품 아이디 : 1

{ duration: '30s', target:   100 }
{ duration: '30s', target:  1000 }
{ duration: '1m',  target:  5000 }
{ duration: '1m',  target: 12000 }
{ duration: '30s', target:  3000 }
{ duration: '10s', target:     0 }
```

동일한 시나리오로 **MySQL 상세 조회 vs MongoDB 상세 조회**를 비교.

---

### 1️⃣ MySQL 상세 조회 (CQRS 도입 전)

<div align="center">
  <img width="761" height="247" src="https://github.com/user-attachments/assets/36cd94e2-fe44-4e9e-b6b3-2aacebb398dd" alt="MySQL 상세 조회 결과">
</div>

- **p(95)**: `4s`  
- **RPS**: `983`

---

### 2️⃣ MongoDB 상세 조회 (CQRS 도입 후)

<div align="center">
  <img width="832" height="235" src="https://github.com/user-attachments/assets/a17d1751-d718-410f-81dc-89cfe74f74a3" alt="MongoDB 상세 조회 결과">
</div>

- **p(95)**: `1s`  
- **RPS**: `1341`

---

## 📊 결과 요약

### 성능 비교

| 항목           | MySQL (도입 전) | MongoDB (도입 후) | 개선 효과              |
|----------------|-----------------|-------------------|------------------------|
| **p(95)**      | 4s              | 1s                | **약 75% 감소**        |
| **RPS**        | 983             | 1341              | **약 36.4% 증가**      |
| **조회 방식**  | 다중 JOIN       | 단일 Document     | JOIN 제거              |
| **락 경합**    | RDB에 집중      | 읽기 분리 (Mongo) | 읽기/쓰기 경합 완화    |

---

## 📝 정리 (CQRS + MongoDB + Projection의 효과)

- **복잡한 JOIN 제거**  
  RDB에서 6개 테이블 JOIN → MongoDB에서 **한 번의 Document 조회**로 단순화

- **읽기/쓰기 분리로 락 경합 감소**  
  쓰기 트랜잭션은 MySQL, 읽기는 MongoDB로 분리해 타 도메인(결제/로그/채팅 등)과의 락 경합을 최소화

- **Projection으로 실제 사용하는 필드만 조회**  
  상세 화면에 필요한 필드만 가져와 **네트워크·메모리 사용량 최적화**, 응답 시간도 함께 개선

- **실제 수치로 검증된 성능 향상**  
  - p(95) 4초 → 1초 (**75% 단축**)  
  - RPS 983 → 1341 (**36% 이상 처리량 증가**)  

→ **상품 상세 조회에 대해 MongoDB를 읽기 전용 모델로 사용하는 CQRS 전략이 유효함을 수치로 검증함.**

