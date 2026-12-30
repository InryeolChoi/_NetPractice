# 공략법

문제의 숫자는 로그인 ID마다 다릅니다. 답을 외우는 대신 순서를 익히세요.

## 공통 풀이 순서

1. **서브넷에 동그라미를 친다.** 라우터를 경계로 나눕니다. 스위치에 붙은 것들은 한 덩어리입니다.
2. **회색(수정 불가) 값을 찾는다.** 고정된 IP와 마스크가 그 서브넷의 범위를 결정합니다.
3. **각 서브넷의 범위를 계산한다.** 간격 = 256 - 마스크 숫자. 서브넷끼리 겹치지 않는지 확인합니다.
4. **빈 IP를 채운다.** 범위의 첫 주소와 마지막 주소는 빼고, 중복 없이 넣습니다.
5. **라우팅 테이블을 채운다.** 넥스트 홉은 나와 같은 서브넷에 있는 라우터 인터페이스입니다.
6. **반대로 따라가 본다.** 답장이 돌아올 경로까지 확인합니다.

## 에러 로그 읽기

화면 아래쪽 로그가 가장 좋은 힌트입니다.

| 로그 | 뜻 | 확인할 것 |
|---|---|---|
| `invalid IP address` | 네트워크, 브로드캐스트 주소이거나 형식 오류 | 범위의 첫 주소나 마지막 주소가 아닌지 |
| `invalid netmask` | 마스크의 1이 연속이 아님 | `255.255.255.32` 같은 값 |
| `loopback address detected` | 127.x.x.x를 사용 | 다른 주소로 교체 |
| `duplicate IP` | 같은 IP가 두 곳에 있음 | 복사해 넣은 값 |
| `destination does not match any interface` | 직접 연결된 네트워크가 아님 | 라우팅 테이블로 넘어가는 정상 과정일 수 있음 |
| `destination does not match any route` | 맞는 경로가 없음 | default 경로나 목적지 대역 |
| `route match but no interface for gateway` | 넥스트 홉이 나와 다른 서브넷에 있음 | 라우터의 **내 쪽** 인터페이스 IP인지 |
| `packet not for me` | 받은 장비의 IP가 넥스트 홉과 다름 | 넥스트 홉 오타 |
| `multiple interface match` | 한 장비의 두 서브넷이 겹침 | 마스크를 더 좁게 |
| `loop detected` | 라우터끼리 서로 떠넘김 | 양쪽 다 default로 서로를 가리키는지 |
| `private subnets not routed over internet` | 사설 IP로 인터넷 통신 시도 | 공인 IP로 교체 |
| `invalid default route on internet` | Internet의 목적지에 default 사용 | 구체적인 대역으로 |

`No forward way`는 가는 길, `No reverse way`는 오는 길의 문제입니다. 어느 쪽인지부터 보면 범위가 절반으로 줄어듭니다.

## 레벨별 핵심

이미지와 상세 풀이는 각 레벨의 해설 링크에 있습니다.

### Level 1: 같은 네트워크 만들기 ([해설](https://github.com/InryeolChoi/_NetPractice/blob/master/explain/level1.md))
`/24`는 앞 세 숫자, `/16`은 앞 두 숫자를 상대와 똑같이 맞춥니다. 기본값에 들어 있는 260 이상의 숫자는 IP에 쓸 수 없는 값이니 바꿔야 합니다.

### Level 2: CIDR과 /30 ([해설](https://github.com/InryeolChoi/_NetPractice/blob/master/explain/level2.md))
B의 잘못된 마스크를 A와 같은 `255.255.255.224`로 고칩니다. B가 `.222`라 범위는 192~223이고, A는 193~221 중 하나입니다. C와 D의 `/30`은 쓸 수 있는 주소가 2개뿐입니다. `x.x.x.1`과 `x.x.x.2`가 가장 쉽습니다.

### Level 3: 스위치 ([해설](https://github.com/InryeolChoi/_NetPractice/blob/master/explain/level3.md))
셋 다 같은 서브넷입니다. 마스크는 고정된 C1을 따라 `255.255.255.128`, IP는 고정된 A1(`.125`)을 따라 1~126 안에서 고릅니다.

### Level 4: 겹치지 않게 ([해설](https://github.com/InryeolChoi/_NetPractice/blob/master/explain/level4.md))
라우터의 R2가 0~127, R3이 192~255를 이미 차지했습니다. A1이 `.132`이므로 128~191 안에서 서브넷을 잡습니다. 마스크를 `/24`처럼 넓게 잡으면 `multiple interface match`가 납니다.

### Level 5: 첫 라우팅 ([해설](https://github.com/InryeolChoi/_NetPractice/blob/master/explain/level5.md))
A의 넥스트 홉은 R1, B의 넥스트 홉은 R2입니다. A의 목적지 `10..0.0.0/8`은 오타가 있는 값이니 `default`로 바꾸면 됩니다.

### Level 6: 인터넷 ([해설](https://github.com/InryeolChoi/_NetPractice/blob/master/explain/level6.md))
A가 `.227`이고 마스크가 `/25`이므로 R1은 129~254 중에서 고릅니다. 놓치기 쉬운 것은 **Internet의 라우팅 테이블**입니다. 여기에 A의 서브넷(`x.x.x.128/25`)을 적어야 답장이 돌아옵니다.

### Level 7: 라우터 두 대 ([해설](https://github.com/InryeolChoi/_NetPractice/blob/master/explain/level7.md))
서브넷이 3개 필요합니다. R11(`.1`)과 R12(`.254`)가 고정이니 `/24`를 `/26`으로 나눕니다.

| 서브넷 | 범위 | 예시 |
|---|---|---|
| A1 - R11 | 0~63 | A1 `.2` |
| R22 - C1 | 64~127 | R22 `.65`, C1 `.66` |
| R12 - R21 | 192~255 | R21 `.253` |

A는 R11, C는 R22, R1은 R21, R2는 R12를 넥스트 홉으로 둡니다.

### Level 8: 정해진 대역 나누기 ([해설](https://github.com/InryeolChoi/_NetPractice/blob/master/explain/level8.md))
Internet은 `x.x.x.0/26`(0~63)만 돌려보내 줍니다. 이 안에서 `/28` 3개를 만듭니다. R2의 넥스트 홉이 `.62`로 고정이라 **R13은 `.62`** 이고, R13 - R21은 48~63 범위로 정해집니다. 나머지 두 서브넷은 0~15와 16~31을 쓰면 됩니다. Internet의 넥스트 홉은 R12입니다.

### Level 9: 종합 ([해설](https://github.com/InryeolChoi/_NetPractice/blob/master/explain/level9.md))
목표가 6개지만 순서대로 하면 됩니다.

1. A1, B1, R11은 마스크 `/25`인 같은 서브넷
2. R13, R21은 마스크 `/30`인 같은 서브넷
3. C(cation)는 인터넷과 통신해야 하므로 기본값 `10.0.0.x`를 **공인 IP로 교체**
4. D(gluon)의 넥스트 홉이 고정이므로 **R23이 그 IP**. 마스크는 `/18`
5. R1의 경로에 cation과 gluon의 서브넷을 적고 넥스트 홉은 둘 다 R21
6. Internet의 경로에 meson과 cation의 서브넷

### Level 10: 남은 공간 찾기 ([해설](https://github.com/InryeolChoi/_NetPractice/blob/master/explain/level10.md))
한 개의 `/24`를 네 서브넷이 나눠 씁니다. 고정값부터 표로 그립니다.

| 서브넷 | 범위 |
|---|---|
| H1, H2, R11 | 0~127 (`/25`) |
| H4, R23 | 128~191 (`/26`) |
| **H3, R22** | **192~251 사이에서 선택.** `/27`이면 192~223 |
| R13, R21 | 252~255 (`/30`) |

H4의 넥스트 홉이 `.129`로 고정이므로 R23은 `.129`입니다. Internet의 경로는 네 서브넷을 한 번에 덮는 `x.x.x.0/24` 하나면 됩니다. 이것이 **경로 요약**입니다.

## 통과는 하지만 정석은 아닌 답

레벨 8~10에서 R1의 수정 가능한 경로에 `default => R21`을 넣어도 통과합니다. Internet의 IP가 R12와 같은 서브넷에 있어서 라우팅 테이블을 보지 않고 바로 전달되기 때문입니다.

하지만 실제라면 바깥으로 가야 할 패킷까지 안쪽의 R2로 보내고, R2는 다시 R1으로 돌려보내 **라우팅 루프**가 생깁니다. 내부 대역은 구체적으로 적고, default는 인터넷 쪽 하나만 두세요.

## 평가 준비

평가 모드는 레벨 6~10 중 3개를 15분 안에 푸는 방식입니다.

- 위의 CIDR 표를 보지 않고 쓸 수 있게 연습하기
- 첫 화면에서 ID를 비우고 시작해 무작위 값으로 반복하기
- "왜 이 마스크인가", "이 경로를 지우면 어디서 실패하는가"를 말로 설명해보기

다음: [실무에서는](Real-World)
