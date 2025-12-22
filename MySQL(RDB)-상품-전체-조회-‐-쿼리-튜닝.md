# MySQL 상품 전체 조회 성능 문제 및 해결 과정

초기 MVP 과정에서 MySQL을 통해 상품 전체 조회를 시도했습니다. 해당 과정에서 발생한 문제와 해결과정을 정리합니다.


---
<br>

## 테스트 환경

### 테스트 데이터 셋

![테스트 데이터 셋](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/2%EC%B0%A8%20%ED%85%8C%EC%8A%A4%ED%8A%B8%20%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%85%8B.png)

### 테스트 설정

![테스트 설정](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%ED%85%8C%EC%8A%A4%ED%8A%B8%20%ED%99%98%EA%B2%BD.png)

---
<br>

## 문제 발생

### 1차 테스트 실행 결과

#### 테스트 조건

- **가상유저(VU)**: 1명
- **요청**: 1회
- **데이터 규모**: 약 2,900만 건

#### 테스트 결과

![테스트 결과](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/2%EC%B0%A8%20%ED%85%8C%EC%8A%A4%ED%8A%B8%20VU%20-%201,%20%EC%9A%94%EC%B2%AD%201%20.png?raw=true)

#### 문제 발생

⚠️ **약 2,900만 건의 데이터 중 20개 상품 조회 시 WAS와 DB 서버 간 커넥션 끊김 발생**

![DB 커넥션 끊김](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/2%EC%B0%A8%20%ED%85%8C%EC%8A%A4%ED%8A%B8%20%EB%B3%91%EB%AA%A9%ED%99%95%EC%9D%B8%20%EC%BB%A4%EB%84%A5%EC%85%98%EB%81%8A%EA%B9%80.png?raw=true)

---
<br>

## 문제 원인 분석

### 추정 원인

다음과 같은 원인들을 추정했습니다

1. **커넥션 풀 고갈**
2. **데드락**
3. **느린 쿼리** ⚠️ **(가장 높은 문제 원인으로 추정)**

### 원인 파악

![문제 원인](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%ED%8E%98%EC%9D%B4%EC%A7%95,%20%EC%A1%B0%ED%9A%8C%20%EC%BF%BC%EB%A6%AC%20%EC%8B%9C%EA%B0%84.png?raw=true)

#### 성능 측정 결과

- **측정 도구**: P6Spy
- **측정 항목**: 상품 전체 조회 1회 요청 (쿼리 실행 + 네트워크 왕복 시간 포함)
- **결과**: **약 106초** ⏱️

### 실행 계획 확인

![실행계획](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%EC%BF%BC%EB%A6%AC%20%EC%8B%A4%ED%96%89%20%EA%B3%84%ED%9A%8D%20distinct%20%EC%A0%9C%EC%99%B8%20x%20.png?raw=true)

실행 계획을 분석한 결과, 여러 성능 저하 요인을 발견했습니다.

---
<br>

## 문제 원인 상세 분석

실행 계획 확인 결과, 다음과 같은 성능 저하 요인들을 발견했습니다:

### 1. DISTINCT 함수 사용으로 인한 추가 정렬/그룹핑 비용

#### 문제점

- 옵션 필터링 여부를 확인하기 위한 `DISTINCT` 함수 사용
- 중복 제거를 위해 **임시 테이블 생성** 및 각 레코드 삽입
- 중복 제거를 위한 **소팅 작업 반복**

#### 영향

- 매우 큰 연산 비용으로 인한 쿼리 성능 저하의 주요 원인

---
<br>


### 2. LIKE "%keyword%" 검색으로 인한 풀 테이블 스캔

#### 문제점

- 와일드카드가 앞에 붙은 `LIKE "%keyword%"` 패턴 사용
- 인덱스를 활용할 수 없어 **전체 테이블 스캔 발생**

#### 영향

- 대용량 데이터에서 매우 느린 조회 성능

---
<br>

### 3. 인덱스 미적용으로 인한 비효율적인 조회

#### 문제점

- 적절한 인덱스가 적용되지 않음
- 데이터 필터링 시 **테이블에 직접 접근**하여 데이터 검색

#### 영향

- 높은 연산 비용으로 인한 성능 저하의 주요 원인

---
<br>

### 4. 페이징 처리 시 카운트 쿼리로 인한 추가 지연

#### 문제점

- 페이징 처리 시 전체 레코드 수를 확인하기 위한 `COUNT` 쿼리 실행
- `LIMIT-OFFSET` 방식으로 인해 **후반부 페이지로 갈수록 성능 저하**
- 대용량 데이터에서 매우 느린 성능

#### 영향

- 페이징 조회 시 추가적인 성능 저하 발생

---
<br>

## 문제 해결 과정

### 기존 문제 쿼리

![기존 Distinct 메서드 코드](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/distinct%20%EB%A9%94%EC%84%9C%EB%93%9C%20%EC%82%AC%EC%9A%A9%20%EC%BF%BC%EB%A6%AC%20.png?raw=true)

#### 주요 문제점

- ❌ `DISTINCT` 메서드 사용으로 인한 추가 연산 비용
- ❌ `COUNT` 쿼리로 인한 성능 저하
- ❌ `LIKE "%keyword%"` 검색을 통한 비효율적인 쿼리

---
<br>

### 해결 방법

#### 1. DISTINCT 제거 및 서브쿼리 최적화

![Distinct 제거 코드](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%EC%BF%BC%EB%A6%AC%20%EC%B5%9C%EC%A0%81%ED%99%94%20DISTINCT%20%EC%A0%9C%EA%B1%B0.png?raw=true)

**개선 내용**

- `DISTINCT` 메서드를 제거하고 적절한 서브쿼리 작성
- `EXISTS()` 함수를 통해 옵션 존재 여부만 확인
- 추가적인 연산 없이 빠르게 상품 조회하도록 쿼리 수정

**효과**

- 임시 테이블 생성 비용 제거
- 정렬/그룹핑 비용 제거

---
<br>


#### 2. FULL-TEXT 검색 적용

**개선 내용**

- `MATCH ... AGAINST` 메서드를 활용하여 적절한 풀텍스트 검색 적용
- `LIKE "%keyword%"` 패턴을 FULL-TEXT 검색으로 대체
- 인덱스를 활용한 빠른 검색 성능 확보

**효과**

- 풀 테이블 스캔 방지
- 인덱스 기반 빠른 검색 성능

---
<br>


#### 3. 커서 기반 페이징 처리

**개선 내용**

- 기존의 `LIMIT-OFFSET` 방식 제거
- 커서 기반 페이징 처리로 전환
- 페이징 카운트 쿼리 제거
- 후반부 페이지에서도 일관된 쿼리 성능 유지

**효과**

- COUNT 쿼리 비용 제거
- 페이지 위치와 무관한 일관된 성능

---
<br>


#### 4. 적절한 인덱스 적용

![인덱스 적용](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%EB%B3%B5%ED%95%A9%EC%9D%B8%EB%8D%B1%EC%8A%A4.png)

**개선 내용**

- 복합 인덱스 설정을 통해 커버링 인덱스 적용 가능하도록 수정
- FULL-TEXT 인덱스 적용
- 빠른 데이터 접근을 위한 인덱스 최적화

**효과**

- 테이블 접근 최소화
- 커버링 인덱스로 인한 성능 향상

---
<br>

### 최적화된 쿼리 실행 계획

![수정 쿼리 실행계획](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%EC%8B%A4%ED%96%89%EA%B3%84%ED%9A%8D%20%ED%8A%9C%EB%8B%9D%20%ED%9B%84.png?raw=true)

#### 개선 확인 사항

**Extra 필드 확인**

- ✅ `DISTINCT()` 메서드 제거를 통해 기존 실행계획의 `Using temporary; Using filesort` 제거 확인
- ✅ 기존 `Using where`이었던 것들이 `Using index`로 변경되어 인덱스 적용 확인

**Type 필드 확인**

- ✅ `FullText`가 적용되어 있음을 확인

---
<br>

## 성능 개선 결과

### 쿼리 실행 시간 개선

![순수 쿼리 실행 시간](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%EC%88%9C%EC%88%98%20%EC%BF%BC%EB%A6%AC%20%EC%8B%A4%ED%96%89%EC%8B%9C%EA%B0%84%20.png?raw=true)

#### 성능 개선 결과

| 구분 | 시간 | 비고 |
|------|------|------|
| **개선 전** | 약 **106초** | 네트워크 비용 포함 |
| **개선 후** | **0.03초** | 순수 쿼리 실행 시간 |
| **성능 향상** | **99.97% 개선** | 약 **3,533배** 향상 |

---
<br>

### 2차 테스트 결과 (쿼리 수정 후)

#### 테스트 조건

- **가상유저(VU)**: 9,000명
- **실행 시간**: 1초
- **총 요청 건수**: 3,837건

#### 성능 지표

| 지표 | 값 |
|------|-----|
| **평균** | 14.89초 |
| **중간값** | 13.78초 |
| **최대** | 28.11초 |
| **P(90)** | 25.65초 |
| **P(95)** | 26.63초 |

![2차 테스트 결과](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/VU%209000-%201%EC%B4%88%20.png?raw=true)

---
<br>

## 요약

### 성능 개선 비교표

| 구분 | 개선 전 | 개선 후 | 개선율 |
|------|--------|--------|--------|
| **쿼리 실행 시간** | 106초 | 0.03초 | **99.97%** |
| **DISTINCT 처리** | 사용 (임시 테이블 생성) | 제거 (서브쿼리 최적화) | - |
| **검색 방식** | `LIKE "%keyword%"` | `MATCH ... AGAINST` | - |
| **페이징 방식** | `LIMIT-OFFSET` + `COUNT` | 커서 기반 페이징 | - |
| **인덱스 활용** | 미적용 | 복합 인덱스 + FULL-TEXT 인덱스 | - |

---
<br>

### 주요 개선 사항

#### 1. DISTINCT 제거

- ✅ 서브쿼리 최적화로 추가 연산 비용 제거
- ✅ 임시 테이블 생성 비용 제거

#### 2. FULL-TEXT 검색

- ✅ 인덱스 기반 빠른 검색 성능 확보
- ✅ 풀 테이블 스캔 방지

#### 3. 커서 기반 페이징

- ✅ COUNT 쿼리 제거 및 일관된 성능 유지
- ✅ 페이지 위치와 무관한 일관된 응답 시간

#### 4. 인덱스 최적화

- ✅ 커버링 인덱스 및 FULL-TEXT 인덱스 적용
- ✅ 테이블 접근 최소화

---
<br>


### 결론

이러한 최적화를 통해 **대용량 데이터 환경에서도 안정적이고 빠른 조회 성능**을 확보할 수 있었습니다.

- **쿼리 실행 시간**: 106초 → 0.03초 (99.97% 개선)
- **성능 향상**: 약 3,533배 향상
- **안정성**: 커넥션 끊김 문제 해결


--- 
<br>

### 이후 연결 내용
 - [TCP커넥션 유실](https://github.com/dltjdska32/MUNOVA/wiki/TCP-%EC%BB%A4%EB%84%A5%EC%85%98-%EC%9C%A0%EC%8B%A4-%EB%B0%9C%EC%83%9D)
 - [ES 도입](https://github.com/dltjdska32/MUNOVA/wiki/ES-%EB%8F%84%EC%9E%85)
