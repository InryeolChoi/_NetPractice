# 직무별 로드맵

NetPractice에서 배운 것이 12개 직무로 어떻게 이어지는지 정리했습니다. 회사마다 직무의 이름과 범위는 다르니 방향을 잡는 용도로 봐주세요.

## 한눈에 보기

"네트워크 깊이"는 L2~L4 지식을 얼마나 직접 쓰는지에 대한 주관적인 기준입니다.

| 직무 | 네트워크 깊이 | NetPractice와의 접점 | 다음에 배울 것 하나 |
|---|:---:|---|---|
| [1. 네트워크 엔지니어](#1-네트워크-엔지니어) | ★★★★★ | 전부 | OSPF, BGP |
| [2. 클라우드 엔지니어](#2-클라우드-엔지니어) | ★★★★☆ | 서브넷 설계, 경로 | VPC와 IaC |
| [3. DevOps 엔지니어](#3-devops-엔지니어) | ★★★☆☆ | 겹치지 않는 대역 | 컨테이너 네트워크 |
| [4. SRE](#4-sre) | ★★★★☆ | 끊긴 지점 찾기 | 관측 가능성 |
| [5. 보안 엔지니어](#5-보안-엔지니어) | ★★★★☆ | 네트워크 분리 | 패킷 분석 |
| [6. AIOps 엔지니어](#6-aiops-엔지니어) | ★★★☆☆ | 토폴로지와 원인 추적 | 시계열 이상 탐지 |
| [7. MLOps / AI 인프라 엔지니어](#7-mlops--ai-인프라-엔지니어) | ★★★☆☆ | 노드 간 통신 | GPU 클러스터 네트워크 |
| [8. 백엔드 개발자](#8-백엔드-개발자) | ★★☆☆☆ | 연결 실패 이해 | TCP와 HTTP |
| [9. 프론트엔드 개발자](#9-프론트엔드-개발자) | ★☆☆☆☆ | 요청이 가는 길 | HTTP 캐시, CDN |
| [10. 데이터 엔지니어](#10-데이터-엔지니어) | ★★☆☆☆ | 사설망 데이터 접근 | 분산 시스템 |
| [11. 게임 서버 개발자](#11-게임-서버-개발자) | ★★★☆☆ | 홉과 지연 | UDP, 동기화 |
| [12. 임베디드 / IoT 개발자](#12-임베디드--iot-개발자) | ★★★☆☆ | 게이트웨이 구조 | 저전력 통신 |

## 모든 직무의 공통 기초

1. NetPractice를 설명하면서 풀 수 있다.
2. TCP 연결 과정, DNS, HTTP, TLS의 역할을 안다.
3. 리눅스에서 `ip`, `ss`, `dig`, `curl -v`, `tcpdump`를 쓸 수 있다.

공통 추천 책:

- **『IT 엔지니어를 위한 네트워크 입문』** (고재성, 이상훈): 한국어 입문서. 하위 계층부터 실무 설계까지 다룹니다.
- **Computer Networking: A Top-Down Approach** (Kurose, Ross): 대학 교재. HTTP에서 시작해 아래로 내려가므로 개발자에게 잘 맞습니다.

> 영어 제목으로 적은 책은 한국어판 유무와 판본이 바뀔 수 있으니 서점에서 확인하세요. 최신판이 있으면 최신판을 권합니다.

---

## 1. 네트워크 엔지니어

기업, 통신사, 데이터센터의 네트워크를 설계하고 운영합니다. NetPractice를 가장 직접적으로 잇는 직무입니다.

- **이어지는 능력**: 서브넷 설계, 정적 라우팅, 경로 요약, 장애 구간 찾기
- **더 공부할 것**: VLAN과 STP → OSPF → BGP → VXLAN/EVPN 순서. ACL, NAT, 이중화(VRRP), Python과 Ansible을 이용한 자동화
- **책**
  - TCP/IP Illustrated, Volume 1 (Fall, Stevens): 프로토콜을 패킷 수준에서 이해
  - Network Programmability and Automation (Edelman 외): 네트워크 자동화
- **실습**: Containerlab으로 라우터 3대에 OSPF를 설정하고 링크 하나를 끊어 경로가 바뀌는 것 관찰하기
- **참고 자격증**: CCNA. 범위가 넓어 학습 목차로 쓰기 좋습니다.

## 2. 클라우드 엔지니어

AWS, Azure, GCP 위에 인프라를 설계합니다. 장비 대신 코드와 콘솔로 같은 문제를 풉니다.

- **이어지는 능력**: VPC 대역 설계, 퍼블릭/프라이빗 서브넷 분리, 라우팅 테이블
- **더 공부할 것**: 보안 그룹과 네트워크 ACL, 로드밸런서, NAT 비용, VPC 피어링과 Transit Gateway, 전용선과 VPN, IAM, Terraform
- **책**
  - Terraform: Up & Running (Brikman): 인프라를 코드로 관리
  - Solutions Architect's Handbook (Shrivastava, Srivastav): 아키텍처 설계 전반
- **실습**: Terraform으로 2개 영역에 퍼블릭/프라이빗 서브넷 만들기. NAT 게이트웨이와 로드밸런서는 켜두기만 해도 요금이 나오니 실습 후 `terraform destroy`

## 3. DevOps 엔지니어

개발부터 배포, 운영까지의 흐름을 자동화합니다.

- **이어지는 능력**: 컨테이너와 사내망의 대역 충돌 해결, 배포 환경의 연결 문제 분석
- **더 공부할 것**: 리눅스, Docker 브리지와 iptables, 쿠버네티스 Service/Ingress/NetworkPolicy, CI/CD, GitOps, IaC
- **책**
  - The DevOps Handbook (Kim, Humble, Debois, Willis): 문화와 실천 방법
  - Kubernetes in Action (Lukša): 쿠버네티스 동작 원리
- **실습**: 로컬 클러스터(kind)에 앱 2개를 띄우고 NetworkPolicy로 한쪽만 접근 허용하기. 정책을 지원하는 CNI인지 먼저 확인

## 4. SRE

서비스의 안정성을 소프트웨어 공학으로 다룹니다. 장애 때 "어디서 끊겼나"를 가장 빨리 찾아야 합니다.

- **이어지는 능력**: 가는 길과 오는 길을 나눠 생각하기, 로그로 원인 좁히기
- **더 공부할 것**: SLI/SLO와 에러 예산, 메트릭/로그/트레이스, TCP 재전송과 타임아웃, 로드밸런싱, DNS 장애, 용량 계획, 회고 문서 작성
- **책**
  - Site Reliability Engineering, The Site Reliability Workbook (Google): [온라인 무료 공개](https://sre.google/books/)
  - Systems Performance (Gregg): 리눅스 성능 분석
- **실습**: `tc netem`으로 지연과 패킷 손실을 넣고, 대시보드에서 어떤 지표가 먼저 움직이는지 보기

## 5. 보안 엔지니어

시스템을 공격으로부터 지킵니다. 네트워크를 나누는 것은 침해가 퍼지는 것을 막는 기본 수단입니다.

- **이어지는 능력**: 서브넷 단위 분리, 어떤 경로로 접근 가능한지 파악
- **더 공부할 것**: 방화벽과 IDS/IPS, TLS와 인증서, 제로 트러스트, ARP 스푸핑 같은 L2 공격과 방어, 웹 취약점(OWASP Top 10), 로그 분석
- **책**
  - Practical Packet Analysis (Sanders): Wireshark로 패킷 읽기
  - Zero Trust Networks (Gilman, Barth): 네트워크 위치를 믿지 않는 설계
- **실습**: PortSwigger Academy 풀기, 네임스페이스 실습에 `nftables` 규칙을 추가해 특정 서브넷만 허용하기. 스캔과 공격 실습은 **내 장비나 허가된 환경에서만** 하기

## 6. AIOps 엔지니어

머신러닝과 LLM을 **IT 운영에** 활용합니다. 알림 묶기, 이상 탐지, 원인 분석, 자동 복구가 주제입니다. 모델을 운영하는 MLOps와는 방향이 반대입니다.

- **이어지는 능력**: 토폴로지 이해. 라우터 한 대의 고장이 알림 수백 개로 번질 때 이를 하나의 원인으로 묶으려면 누가 누구에게 의존하는지 알아야 합니다.
- **더 공부할 것**: OpenTelemetry, Prometheus, 시계열 이상 탐지, 이벤트 상관 분석, LLM 에이전트와 그 권한 통제, SRE 기본기
- **책**
  - Observability Engineering (Majors, Fong-Jones, Miranda): 좋은 운영 데이터를 만드는 법
  - Practical Time Series Analysis (Nielsen): 시계열 분석 기초
- **실습**: Prometheus로 지연 시간을 모으고, 고정 임계값과 간단한 이상 탐지의 오탐 수를 비교하기. 그다음 LLM에게 알림과 토폴로지를 주고 원인 후보를 뽑게 한 뒤 실제 원인과 대조하기

## 7. MLOps / AI 인프라 엔지니어

모델의 학습, 배포, 모니터링 환경을 만듭니다. 여러 노드로 학습할 때는 노드 사이의 네트워크가 병목이 되기도 합니다.

- **이어지는 능력**: 노드 간 통신 경로 파악, 학습 서버와 저장소를 사설망으로 연결
- **더 공부할 것**: 모델 서빙과 배칭, 특성/모델 저장소, 데이터 드리프트, GPU 스케줄링, 분산 학습의 통신 패턴, RDMA(InfiniBand, RoCE)
- **책**
  - Designing Machine Learning Systems (Chip Huyen): ML 시스템 전체 흐름
  - AI Engineering (Chip Huyen): 파운데이션 모델 기반 서비스. 한국어판 『AI 엔지니어링』
- **실습**: 작은 모델을 API로 배포하고 부하를 주며 지연 시간과 처리량을 측정하기. 그다음 배치 크기를 바꿔 비교하기

## 8. 백엔드 개발자

API와 데이터베이스를 다룹니다. "로컬에서는 되는데 서버에서는 DB에 연결이 안 돼요"가 네트워크 지식이 필요한 대표적인 순간입니다.

- **이어지는 능력**: 연결 거부와 타임아웃 구분, `127.0.0.1`과 `0.0.0.0` 바인딩의 차이 이해, 프라이빗 서브넷의 DB 접근
- **더 공부할 것**: TCP 상태와 소켓, 커넥션 풀, 타임아웃과 재시도, HTTP/1.1과 HTTP/2, 리버스 프록시, 트랜잭션, 캐시, 메시지 큐
- **책**
  - 『데이터 중심 애플리케이션 설계』 (Kleppmann): 분산 데이터 시스템의 필독서. 원서는 2판이 나와 있음
  - UNIX Network Programming, Volume 1 (Stevens 외): 소켓 프로그래밍
- **실습**: [Beej's Guide](https://beej.us/guide/bgnet/)를 보며 작은 HTTP 서버를 소켓부터 구현하기. 42의 webserv 과제와 바로 이어집니다.

## 9. 프론트엔드 개발자

사용자가 보는 화면을 만듭니다. IP를 직접 다룰 일은 적지만, 화면이 느린 이유의 상당수는 네트워크에 있습니다.

- **이어지는 능력**: 요청이 여러 홉을 거쳐 왕복한다는 감각. 왕복 횟수를 줄이는 것이 최적화의 핵심이 됩니다.
- **더 공부할 것**: DNS → TCP → TLS → HTTP 순서, HTTP 캐시, CDN, CORS, HTTP/3, WebSocket, Core Web Vitals
- **책**
  - High Performance Browser Networking (Grigorik): [온라인 무료 공개](https://hpbn.co/). 2013년 책이라 HTTP/3는 다른 자료로 보충
  - [MDN HTTP 문서](https://developer.mozilla.org/ko/docs/Web/HTTP): 책은 아니지만 가장 먼저 찾아볼 자료
- **실습**: 개발자 도구에서 느린 네트워크로 바꾸고 워터폴을 분석하기. 캐시 헤더와 이미지 최적화 전후를 Lighthouse로 비교하기

## 10. 데이터 엔지니어

데이터를 모으고 가공해 분석할 수 있게 만듭니다. 데이터 원본은 대개 다른 네트워크의 사설망 안에 있습니다.

- **이어지는 능력**: 다른 VPC나 사내망의 DB까지 닿는 경로 이해, 영역 간 전송 비용과 지연 감각
- **더 공부할 것**: SQL, 배치와 스트리밍, Airflow, Spark, Kafka, 파티셔닝과 복제, 데이터 모델링, 프라이빗 엔드포인트
- **책**
  - Fundamentals of Data Engineering (Reis, Housley): 전체 그림
  - Kafka: The Definitive Guide (Shapira 외): 스트리밍의 기본
- **실습**: Docker로 Kafka를 띄우고 컨테이너 안팎에서 모두 접속해보기. `advertised.listeners` 때문에 막힌다면 "클라이언트에게 닿을 수 있는 주소를 알려줘야 한다"는 NetPractice의 넥스트 홉 문제와 비슷합니다.

## 11. 게임 서버 개발자

많은 사용자의 상태를 실시간으로 맞춥니다. 지연과 패킷 손실이 곧 게임의 품질입니다.

- **이어지는 능력**: 경로와 홉이 지연에 주는 영향, NAT 뒤의 사용자를 연결하는 문제
- **더 공부할 것**: TCP와 UDP 선택, 신뢰성 있는 UDP, 클라이언트 예측과 서버 보정, 비동기 I/O(epoll, IOCP), NAT 통과, 동시성
- **책**
  - Multiplayer Game Programming (Glazer, Madhav): 멀티플레이 구조 전반
  - Game Programming Patterns (Nystrom): [온라인 무료 공개](https://gameprogrammingpatterns.com/)
- **실습**: [Gaffer On Games](https://gafferongames.com/)를 읽고 UDP로 두 플레이어의 위치를 동기화하기. `tc netem`으로 100ms 지연과 5% 손실을 넣고 보정 전후 비교하기

## 12. 임베디드 / IoT 개발자

제한된 자원의 기기를 만듭니다. 센서 → 게이트웨이 → 클라우드 구조는 호스트 → 라우터 → 인터넷과 닮았습니다.

- **이어지는 능력**: 게이트웨이의 역할, 기기 대수에 맞는 주소 대역 계획
- **더 공부할 것**: C, RTOS, UART/SPI/I2C, 임베디드 리눅스, BLE와 Wi-Fi, [MQTT](https://mqtt.org/), IPv6, OTA 업데이트와 기기 인증
- **책**
  - Making Embedded Systems (White): 임베디드 소프트웨어 설계
  - The Linux Programming Interface (Kerrisk): 리눅스 시스템 프로그래밍
- **실습**: ESP32로 온도를 MQTT 브로커에 보내기. Wi-Fi를 끊었다가 다시 연결했을 때 데이터가 사라지지 않게 만들기

---

## 아직 직무를 못 정했다면

| 이런 게 재미있었다면 | 먼저 볼 직무 |
|---|---|
| 서브넷을 딱 맞게 나누는 설계 | 네트워크, 클라우드 |
| 로그를 보고 원인을 찾는 과정 | SRE, 보안 |
| 반복 작업을 스크립트로 줄이기 | DevOps |
| 데이터에서 패턴 찾기 | AIOps, 데이터 |
| 시뮬레이터 자체가 어떻게 만들어졌는지 | 백엔드, 프론트엔드 |
| 숫자가 실제 기기에서 움직이는 것 | 임베디드, 게임 서버 |

한 직무의 실습 하나를 골라 끝까지 해보고 기록으로 남기는 것이 책 목록을 모두 읽는 것보다 먼저입니다.
