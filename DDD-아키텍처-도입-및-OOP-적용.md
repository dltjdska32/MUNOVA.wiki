## DDD 도입기

프로젝트를 시작하며 기존 three-tier architecture에서 벗어나 DDD 아키텍처로 프로젝트를 진행하기로 결정했습니다.

**도입 이유:**
- 비즈니스 본질에 집중하여 프로젝트를 진행할 수 있다
- 보다 나은 협업을 진행할 수 있다
- OOP(객체지향 프로그래밍)에 좀 더 다가갈 수 있다

## 문제 및 해결 과정

### 1. 프로젝트 구조 설계의 어려움

**문제:**
- 프로젝트의 구조를 잡아가기가 어려웠다

**해결:**
- AI, 멘토의 조언, 추가적인 스터디 학습을 통해 프로젝트의 구조를 찾아갈 수 있었다

### 2. 비즈니스 로직의 잘못된 배치

**문제:**
- DDD의 본질인 도메인에 비즈니스 로직을 담아야 하는 것을 망각
- MVP 과정에서 빠르게 비즈니스 로직을 작성하는 것에 몰두하다 보니 기능 및 단위 테스트를 진행할 때 application layer(service)에 비즈니스 로직을 몰아두고 무분별하게 private을 활용한 것을 확인

**해결:**
- 리팩토링을 통해 Domain, DTO 등에 각각의 역할에 맞는 비즈니스 로직을 담음
- 추가적으로 1급 컬렉션 등을 활용하여 비즈니스 로직을 캡슐화하며 OOP 적용

## 결과

- Domain, DTO 등에 각각의 역할에 맞는 로직을 작성하여 캡슐화
- Application layer (service)에는 각각의 Domain, DTO 등을 호출하여 비즈니스 로직을 처리  
  <BR> (트랜잭션 스크립트 패턴 -> 도메인 모델 패턴)
- 유지보수가 쉽고 협업을 위한 보다 좋은 코드를 작성할 수 있었음

## 리팩토링 전, 후 코드 예시

### ProductDetailService (전)

![리팩토링 전 1](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/wiki/DDD/productDetails%20%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81%EC%A0%84%201.png?raw=true)

![리팩토링 전 2](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/wiki/DDD/ProductDetails%20%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81%EC%A0%84%202.png?raw=true)

### ProductDetailService (후)

![리팩토링 후 1](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/wiki/DDD/detailservice%20%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81%20%ED%9B%84.png?raw=true)

![리팩토링 후 2](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/wiki/DDD/detail%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81%ED%9B%84%202.png?raw=true)

<br>

---
## DDD 학습자료
- [학습자료](https://www.notion.so/DDD-2a9ea964fce780639b5ad8bc15b78631)