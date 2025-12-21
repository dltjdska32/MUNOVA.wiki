# MySQL 상품 전체 조회 성능 문제 및 해결 과정

초기 MVP 과정에서 MySQL을 통해 상품 전체 조회를 시도했습니다. 해당 과정에서 발생한 문제와 해결과정을 정리합니다.

---

## 테스트 환경

### 테스트 데이터 셋
![테스트 데이터 셋](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/2%EC%B0%A8%20%ED%85%8C%EC%8A%A4%ED%8A%B8%20%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%85%8B.png)

### 테스트 설정
![테스트 설정](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%ED%85%8C%EC%8A%A4%ED%8A%B8%20%ED%99%98%EA%B2%BD.png)

---

## 문제 발생

### 1차 테스트 실행 결과

**테스트 조건**
- 가상유저(VU): 1명
- 요청: 1회
- 데이터 규모: 약 2,900만 건

![테스트 결과](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/2%EC%B0%A8%20%ED%85%8C%EC%8A%A4%ED%8A%B8%20VU%20-%201,%20%EC%9A%94%EC%B2%AD%201%20.png?raw=true)

**문제 발생**
- 약 2,900만 건의 데이터 중 20개 상품 조회 시 **WAS와 DB 서버 간 커넥션 끊김 발생**

![DB 커넥션 끊김](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/2%EC%B0%A8%20%ED%85%8C%EC%8A%A4%ED%8A%B8%20%EB%B3%91%EB%AA%A9%ED%99%95%EC%9D%B8%20%EC%BB%A4%EB%84%A5%EC%85%98%EB%81%8A%EA%B9%80.png?raw=true)

---

## 문제 원인 분석

### 추정 원인

1. **커넥션 풀 고갈**
2. **데드락**
3. **느린 쿼리** ⚠️ (가장 높은 문제 원인으로 추정)


### 원인 파악 
![문제 원인](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%ED%8E%98%EC%9D%B4%EC%A7%95,%20%EC%A1%B0%ED%9A%8C%20%EC%BF%BC%EB%A6%AC%20%EC%8B%9C%EA%B0%84.png?raw=true)
-  P6Spy 기준, 상품 전체 조회 1회 요청 (쿼리 실행 + 네트워크 왕복 시간 포함) -> 약 106초


### 실행 계획 확인

![실행계획](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%EC%BF%BC%EB%A6%AC%20%EC%8B%A4%ED%96%89%20%EA%B3%84%ED%9A%8D%20distinct%20%EC%A0%9C%EC%99%B8%20x%20.png?raw=true)

---

## 문제 원인 상세 분석

실행 계획 확인 결과, 다음과 같은 성능 저하 요인들을 발견했습니다:

### 1. 옵션 필터링 여부를 확인하기 위한 DISTINCT 함수 사용으로 인해 추가 정렬/그룹핑 비용 발생

**문제점**
- 검색 옵션 확인용 `DISTINCT` 함수 사용
- 중복 제거를 위해 임시 테이블 생성 및 각 레코드 삽입
- 중복 제거를 위한 소팅 작업 반복

**영향**
- 매우 큰 연산 비용으로 인한 쿼리 성능 저하의 주요 원인

### 2. LIKE "%keyword%" 검색으로 인한 풀 테이블 스캔 발생

**문제점**
- 와일드카드가 앞에 붙은 `LIKE "%keyword%"` 패턴 사용
- 인덱스를 활용할 수 없어 전체 테이블 스캔 발생

**영향**
- 대용량 데이터에서 매우 느린 조회 성능

### 3. 인덱스 미적용으로 인한 비효율적인 조회 발생

**문제점**
- 적절한 인덱스가 적용되지 않음
- 데이터 필터링 시 테이블에 직접 접근하여 데이터 검색

**영향**
- 높은 연산 비용으로 인한 성능 저하의 주요 원인

### 4. 페이징 처리 시 카운트 쿼리로 인한 추가 지연 발생

**문제점**
- 페이징 처리 시 전체 레코드 수를 확인하기 위한 `COUNT` 쿼리 실행
- 대용량 데이터에서 매우 느린 성능

**영향**
- 페이징 조회 시 추가적인 성능 저하 발생

---

## 문제 해결 과정

### 1. DISTINCT 메서드 제거후, 적적한 SubQuery를 작성
- 기존 Distinct 메서드 코드  
![기존 Distinct 메서드 코드](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/distinct%20%EB%A9%94%EC%84%9C%EB%93%9C%20%EC%82%AC%EC%9A%A9%20%EC%BF%BC%EB%A6%AC%20.png?raw=true)


### 2. LIKE "%keyword%" 검색으로 인한 풀 테이블 스캔 발생
- FULL-TEXT INDEX 를 적용 하여 풀테이블 스캔 방지


- Distinct 메서드 제거 코드
![Distinct 제거 코드](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/%EC%BF%BC%EB%A6%AC%20%EC%B5%9C%EC%A0%81%ED%99%94%20DISTINCT%20%EC%A0%9C%EA%B1%B0.png?raw=true)  
 - Distinct 메서드를 제거하고 적절한 서브쿼리를 작성하여 exist() 함수를 통해 옵션 존재여부만 확인하여 추가적인 연산 없이 빠르게 상품 조회하도록 쿼리 수정

- 