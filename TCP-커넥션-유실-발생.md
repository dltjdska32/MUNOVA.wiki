# 클라이언트와 WAS 간 TCP 연결 문제 발생 및 해결 과정

상품 전체 조회 1차 성능 테스트 중 클라이언트와 WAS의 TCP 커넥션이 유실되는 문제를 발견하고 해결한 과정을 정리합니다.

---
<br>

## 문제 상황

### 테스트 환경

- **가상유저(VU)**: 9,000명
- **요청 패턴**: 각 VU가 1초에 1회 요청
- **이론적 처리량**: 9,000건/초
- **애플리케이션 서버**: 1대

### 문제 발생

![TCP 유실](https://github.com/dltjdska32/my-resume-img/blob/main/munova_imgs/test_img/VU%209000-%201%EC%B4%88%20.png?raw=true)

#### 문제 현상

- **9,000명의 VU가 1초에 1회 요청 시 이론적으로 9,000건의 요청이 처리되어야 하나, 실제로는 3,837건만 처리됨**
- **약 57.3%의 요청이 TCP 커넥션 단계에서 유실** (9,000 - 3,837 = 5,163건 유실)
- `http_req_failed: 0.00%`로 HTTP 레벨 에러는 없으나, 대부분의 요청이 TCP 커넥션 수립 단계에서 실패
- 처리된 요청의 응답 시간도 매우 느림
  - 평균: 14.89초
  - P(95): 26.63초

#### 추가 확인 사항

- 서버 로그에는 어떠한 에러 로그도 찍히지 않음
- 서버에 요청이 오지 않아 실제로 9,000개의 요청을 서버에서 수용해야 하지만 3,837개만 수용한 것을 확인
- 아마도 서버와 클라이언트 사이에 TCP 연결이 끊겨서 요청을 수용하지 못할 것으로 예상

---
<br>

## 원인 분석

### 추정 원인

TCP 커넥션 수립 과정에서 큐 포화로 인한 커넥션 유실이 발생한 것으로 추정됩니다. <br>
-> 응답 시간을 봤을 때 아마도 accept큐가 포화 상태여서 커넥션이 유실된것으로 추정.

### 커널 영역의 큐 구조

TCP 커넥션 수립 과정은 다음과 같은 두 단계로 이루어집니다:

#### 1. SYN Queue (SYN 대기 큐)

- **역할**: 클라이언트의 SYN 패킷을 대기하는 큐
- **단계**: TCP 3-way handshake 1단계
- **제어 파라미터**: `tcp_max_syn_backlog`

#### 2. Accept Queue (Accept 대기 큐)

- **역할**: 3-way handshake 완료 후 애플리케이션에서 `accept()` 호출을 대기하는 큐
- **단계**: TCP 3-way handshake 완료 후
- **제어 파라미터**: `somaxconn` (커널 레벨), `acceptCount` (애플리케이션 레벨)

### 원인 상세 분석

#### 1. Accept Queue 포화

**문제점**

- 애플리케이션 서버의 `acceptCount` 설정값이 부족하여 커넥션 요청을 대기할 수 있는 큐 크기 부족
- 커널의 `somaxconn` (Socket Maximum Connection) 값이 낮아 커널 레벨에서의 대기 큐 크기 제한

**영향**

- 3-way handshake는 완료되었으나 애플리케이션에서 `accept()` 호출을 대기하는 큐가 포화
- 새로운 커넥션 수립 실패

---
<br>


#### 2. SYN Queue 포화

**문제점**

- TCP 3-way handshake 과정에서 SYN 패킷을 대기하는 커널의 SYN Queue가 포화 상태
- `tcp_max_syn_backlog` 파라미터로 제어되는 SYN Queue 크기 부족

**영향**

- 클라이언트의 SYN 패킷을 처리하지 못하여 3-way handshake 자체가 실패
- 새로운 커넥션 수립 실패

---
<br>

#### 3. 큐 포화로 인한 커넥션 유실

**문제점**

- 두 큐 중 하나라도 포화되면 새로운 커넥션 수립 실패
- 대량의 동시 요청 시 큐 크기 부족으로 인한 커넥션 유실

**영향**

- 요청이 서버에 도달하기 전에 TCP 커넥션 단계에서 차단
- HTTP 레벨 에러는 없으나 실제로는 요청이 처리되지 않음

---
<br>

## 해결 방법

### 1. 애플리케이션 레벨 튜닝

#### Tomcat acceptCount 증가

**설정 변경**

- **기본값**: 100
- **변경값**: 9,000 

**효과**

- 애플리케이션 서버가 더 많은 커넥션 요청을 대기할 수 있도록 설정
- Accept Queue 크기 증가

**설정 방법**

# application.properties 
```
server.tomcat.accept-count=9000
```

# appication.yml
```
server
 tomcat
  accept-count: 9000

```

---
<br>

### 2. 커널 레벨 튜닝
#### somaxconn(backlog) 값 증가


**설정 변경**
- **기본값**: 100
- **변경값**: 9,000



- somaxconn 확인
```
// 터미널
sysctl kern.ipc.somaxconn

> kern.ipc.somaxconn: 128

```



- somaxconn 변경
```
// 터미널
sudo sysctl -w kern.ipc.somaxconn=9000
```

---
<br>

### 3. 커널 레벨 튜닝
#### FD(file descriptor) 값 증가


**설정 변경**
- **기본값**: 약 256 ~ 1,024
- **변경값**: 15,000



- FD 제한 확인
```
// 전체 시스템 최대 FD 확인
sysctl kern.maxfiles

// 프로세스당 최대 FD 확인
sysctl kern.maxfilesperproc

// 현재 쉘의 FD 리밋 확인
ulimit -n

```



- FD 제한 변경
```
// 시스템 전체 및 프로세스당 리밋 변경 (9,000 수용을 위해 넉넉히 설정)
sudo sysctl -w kern.maxfiles=30000
sudo sysctl -w kern.maxfilesperproc=15000

// 현재 세션의 리밋 변경
ulimit -n 15000
```

## ⚠️중요 사항
 -  Accept Queue 크기는 min(somaxconn, acceptCount)로 결정됩니다. <br>
커널 영역의 백로그는 somaxconn의 크기와 WAS 설정 acceptCount의 크기 중 작은 값으로 결정됩니다. <br>
따라서 somaxconn이 128이고 acceptCount가 9,000이면, 실제 Accept Queue 크기는 128이 됩니다.


### 개선 효과

- ✅ **커넥션 유실 해결**: 57.3% 유실률 → 0%
- ✅ **안정성 향상**: Accept Queue크기 증가로 대량의 동시 커넥션 요청을 안정적으로 처리 가능
- ✅ **병목 해소**: `acceptCount`, `somaxconn` 튜닝을 통해 TCP 커넥션 수립 단계의 병목 해소

---
<br>

## 요약

### 문제 원인

| 원인 | 설명 |
|------|------|
| **Accept Queue 포화** | `acceptCount`, `somaxconn` 값 부족 |
| **큐 포화로 인한 커넥션 유실** | 대량의 동시 요청 시 큐 크기 부족 |

### 해결 방법

| 구분 | 설정 항목 | 기본값 | 권장값 |
|------|----------|--------|--------|
| **애플리케이션** | `acceptCount` | 100 | 9,000 |
| **커널** | `somaxconn` | 128 | 9,000 이상 |

### 주요 개선 사항
 ✅ **Accept Queue 크기 증가**: `acceptCount`, `somaxconn` 튜닝


### 결론

커널 파라미터 및 애플리케이션 설정 최적화를 통해 **9,000 VU 동시 요청 시에도 커넥션 유실 없이 정상 처리**할 수 있게 되었습니다.

- **커넥션 유실률**: 57.3% → 0%
- **안정성**: 대량의 동시 커넥션 요청을 안정적으로 처리 가능
- **병목 해소**: TCP 커넥션 수립 단계의 병목 완전 해소



---
<br>

## 추가

### SYN Queue 설정을 하지 않은 이유

#### 판단 근거

1. **응답 시간 분석**
   - 해당 상황에서 응답 시간이 상당히 늦어 SYN Queue 문제는 아닐 것으로 판단했습니다.


2. **보안 고려사항**
   - SYN Queue를 무리하게 늘릴 경우 SYN Flooding 공격에 약점이 될 수 있습니다.
   - `tcp_syncookies`를 활성화하여 SYN Queue 포화 시에도 안정적으로 처리할 수 있도록 했습니다.

#### 결론

- Accept Queue 포화가 주요 원인이었으므로 `somaxconn`과 `acceptCount` 튜닝에 집중했습니다.
- SYN Queue는 기본값을 유지하고 `tcp_syncookies`를 활성화하여 보안과 성능의 균형을 맞췄습니다.

---

### SYN Queue 설정 방법 (참고)

만약 SYN Queue 튜닝이 필요한 경우 다음과 같이 설정

#### tcp_max_syn_backlog 값 증가

**설정 변경**

- **기본값**: 512
- **권장값**: 2,048 ~ 4,096 

**효과**

- SYN Queue의 최대 크기를 결정하는 커널 파라미터
- SYN 패킷 대기 큐 크기 증가

**주의사항**

⚠️ **SYN Queue를 무리하게 늘릴 경우 SYN Flooding 공격에 취약해질 수 있습니다.**

- `tcp_syncookies`를 함께 활성화하여 보안을 강화하는 것을 권장합니다.
- 실제 SYN Queue 포화 문제가 발생하는 경우에만 튜닝하는 것을 권장합니다.

**설정 방법**
```
sudo sysctl -w net.ipv4.tcp_max_syn_backlog=2048
```
