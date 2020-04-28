## 로드밸런서란?

서버 부하 분산을 위해 로드밸런서를 이용한다.

로드밸런서에서 대표적으로 사용하는 것은 L4와 L7이다.

### 부하분산 / 로드 밸런싱

 컴퓨터 네트워크 기술의 일종으로 둘 혹은 셋이상의 중앙처리장치 혹은 저장
장치와 같은 컴퓨터 자원들에게 작업을 나누는 것을 의미 한다.

### 로드밸런서 종류

#### 운영체제 로드밸런서
- 물리적 프로세서 간에 작업을 스케중링
#### 네트워크 로드밸런서
- 사용 가능한 백엔드에서 네트워크 작업을 스케줄링
- L2(Data Link Layer), L3(Network Layer), L4(Trasport Layer), L7(Application Layer)가 있다.

Link : https://medium.com/@pakss328/%EB%A1%9C%EB%93%9C%EB%B0%B8%EB%9F%B0%EC%84%9C%EB%9E%80-l4-l7-501fd904cf05

로드밸런서 동작(L4)

Layer 4에서 패킷을 확인하고 세션을 관리하며, 로드밸런싱을 제공하는 스위치

<img src="https://miro.medium.com/max/1400/1*eCJk5cWVw2mfefvx7LkGTA.png">

로드밸런서 동작(L7)
<img src="https://miro.medium.com/max/1400/1*Qrmy_pHopgp0iD-WjiKWfQ.png">

L7 Layer만 다루지 않고 L2, L3기능을 포함하고 부분적인 L4 스위치 기능을 지원

L4 스위치의 서비스 단위 로드밸런싱을 극복하기 위해 포트 + 데이터 페이로드 패턴을 이용한 패킷 스위치

connection pooling(시스템 부하 감소), Traffic Compression (컨텐츠 압축 전송), 보안 기능