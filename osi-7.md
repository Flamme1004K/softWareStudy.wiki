# OSI 7계층이란?

네트워크에서 통신이 일어나는 과정을 7단계로 나눈것을 말한다.

OSI 7계층의 풀네임은 **Open Systems Interconnection Reference Model 7 Layer** 이다.

즉 **개방형 시스템 상호연결 참조 모델 7계층**을 뜻하며

국제 표준화 기구(ISO)에서 개발한 통신에 관한 계층화 표준 모델이라고 한다.

총 7개의 계층으로 되어있으며 아래와 같은 순서로 되어있다.

* Layer 1 : 물리 계층(Physical layer)
* Layer 2: 데이터링크 계층(Data link layer)
* Layer 3: 네트워크 계층(Network layer)
* Layer 4: 전송 계층(Transport layer)
* Layer 5: 세션 계층(Session layer)
* Layer 6: 표현 계층(Presentation layer)
* Layer 7: 응용 계층(Application layer)

이렇게 OSI 7계층으로 나눈 이유는 통신이 일어나는 과정에 단계별로 파악할 수 있으며, 7단계 중 특정한 곳이 이상이 생길때 

다른 단계의 장비 및 소프트웨어를 건들이지 않고도 이상이 생긴 단계만 고칠 수 있기 때문이다.

그럼? 어제 가온누리가 이상이 생겼을 때 과연 어떤 계층에서 문제가 생긴 것일까?

이제 천천히 계층들을 알아보며 어떤 문제가 발생했는지 알아보자.

## Layer 1 물리 계층(Physical layer)

실제 장치들을 연결하기 위해 필요한 전기적, 물리적 세부 사항들을 말하며 주소 개념이 없으며 물리적으로 연결된 노드간에 신호를 주고 받는다

즉 **데이터가 무엇인지, 어떤 에러가 있는지 등에는 전혀 신경 쓰지 않는다.**

또한 **네트워크 상에서 비트를 전송하는 계층으로 단위를 Bit로 사용**

하며 우리가 인터넷 연결에 쓰는 **케이블, 리피터, 허브**가 이 계층에 속한다.

## Layer 2 전송 계층(Data Link layer)

물리계층을 통해 **송수신되는 정보의 오류와 흐름을 관리하여 안전한 정보의 전달**을 수행할 수 있도록 도와주는 역할을 한다. 

**통신에서의 오류도 찾아주고 재전송도 하는 기능을 가지고 있으며 맥주소를 가지고 통신** 한다.

대표적인 장비로 브릿지, L2스위치이다.

단위는 프레임으로 한다.

데이터 링크 계층의 가장 잘 알려진 예는 이더넷이다. 

이 외에도 HDLC나 ADCCP 같은 포인트 투 포인트(point-to-point) 프로토콜이나 

패킷 스위칭 네트워크나 LLC, ALOHA 같은 근거리 네트워크용 프로토콜이 있다. 

에러검출/ 재전송/ 흐름제어를 한다.

## Layer 3 네트워크 계층(Network Layer)

종단간 전송을 위한 경로 설정을 담당한다. (End-To-End 혹은 Host-To-Host Delivery)

호스트로 도달하기 위한 최적의 경로를 라우팅 알고리즘을 통해 선택하고 제어한다.

종단간 전송을 위한 주소로 IP주소를 사용한다.

- 단위(PDU) : 패킷(Packet)
- 주요 프로토콜 - IP, ARP, ICMP, IGMP, RIP, RIP v2, OSPF, IGRP, EIGRP, BGP 등
- 주요 장비 : 라우터(Router), L3 Switch

IP 계층과 TCP/IP 기반의 IP 프로토콜을 사용한다. 

## Layer 4 통신 계층(Transfer Layer)

- 단위(PDU) : 세그먼트(Segment)
- 주요 프로토콜 : TCP, UDP
- 주요 장비 : L4 Switch

통신을 활성화 하기 위한 계층이다. TCP 포트를 열어서 응용프로그램을 전송 할 수 있게 한다.

4계층에 데이터가 오면 모아서 5계층으로 던져준다.

TCP/UDP를 사용한다.

**여기서 TCP와 UDP란 데이터를 보내기 위한 프로토콜이다.**

<img src="https://t1.daumcdn.net/cfile/tistory/990C0F3359FDD3F80C">

출처 : https://mangkyu.tistory.com/15


전송 계층(Transport layer)은 양 끝단(End to end)의 사용자들이 신뢰성있는 데이터를 주고 받을 수 있도록 해주며

상위 계층들이 데이터 전달의 유효성이나 효율성을 생각하지 않도록 해준다. 

시퀀스 넘버 기반의 오류 제어 방식을 사용한다.

전송 계층은 특정 연결의 유효성을 제어하고, 일부 프로토콜은 상태 개념이 있고(stateful), 

연결 기반(connection oriented)이다. 

이는 전송 계층이 패킷들의 전송이 유효한지 확인하고 전송 실패한 패킷들을 다시 전송한다는 것을 뜻한다. 

가장 잘 알려진 전송 계층의 예는 TCP이다.

종단간(end-to-end) 통신을 다루는 최하위 계층으로 종단간 신뢰성 있고 효율적인 데이터를 전송하며, 

기능은 오류검출 및 복구와 흐름제어, 중복검사 등을 수행한다.

-> 패킷 생성(Assembly/Sequencing/Deassembly/Error detection/Request repeat/Flow control) 및 전송

https://shlee0882.tistory.com/110
http://itwiki.kr/w/OSI_7%EA%B3%84%EC%B8%B5

## Layer 5 세션 계층(Session Layer)

- 단위(PDU) : 데이터(Data) 또는 메세지(Message)

데이터가 통신하기 위한 논리적인 연결을 말한다.

통신을 하기위한 대문이라고 보면 된다. 세션 계층은 4 계층과 무관하게 응용 프로그램 관점에서 봐야 한다.

세션 설정, 유지, 종료, 전송 중단시 복구 들의 기능이 있다.

동시 송수신 방식(duplex), 반이중 방식(half-duplex), 전이중 방식(Full Duplex)의 통신과 함께, 체크 포인팅과 유휴, 종료, 다시 시작 과정 등을 수행한다. TCP/IP 세션을 만들고 없애는 책임을 진다.

통신하는 사용자들을 동기화하고 오류복구 명령등을 일괄적으로 다룬다. 통신을 하기 위한 세션을 확립/유지/중단

## Layer 6 표현 계층(Presentation Layer)

- 단위(PDU) : 데이터(Data)

데이터 표현이 상이한 응용 프로세스의 독립성을 제공하고 암호화 한다.

인코딩/디코딩 , 압축/해제, 암호화/복호화 등의 역활을 수행한다.

## Layer 7 응용 계층(Application layer)

- 단위(PDU) : 데이터(Data)
- 주요 프로토콜 : TELNET, FTP, SMTP, HTTP등

우리가 사용하는 브라우저나, 메일 프로그램은 프로토콜을 보다 쉽게 사용해주는 응용프로그램, 한마디로 모든 통신의 양 끝단은 HTTP와 같은 프로토콜이지 응용프로그램이 아니다.

응용계층은 응용 서비스를 수행한다.




