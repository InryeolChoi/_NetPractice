# 실습실

## 실습 1. 레벨 7을 진짜 리눅스로 만들기

리눅스의 네트워크 네임스페이스를 쓰면 컴퓨터 한 대 안에 독립된 장비 4대를 만들 수 있습니다.

```
A ──── R1 ──── R2 ──── C
 0~15    240~255   64~79      (모두 10.0.14.0/24 안의 /28)
```

아래 내용을 `lab.sh`로 저장합니다.

```bash
set -e
# 1. 장비 4대 (A - R1 - R2 - C)
for n in A R1 R2 C; do ip netns add $n; ip -n $n link set lo up; done

# 2. 케이블 3개
ip link add a1  netns A  type veth peer name r11 netns R1
ip link add r12 netns R1 type veth peer name r21 netns R2
ip link add r22 netns R2 type veth peer name c1  netns C

# 3. 인터페이스 IP / 마스크
setip() { ip -n $1 addr add $3 dev $2; ip -n $1 link set $2 up; }
setip A  a1  10.0.14.2/28
setip R1 r11 10.0.14.1/28
setip R1 r12 10.0.14.254/28
setip R2 r21 10.0.14.253/28
setip R2 r22 10.0.14.65/28
setip C  c1  10.0.14.66/28

# 4. 라우터만 패킷 전달(포워딩) 허용
ip netns exec R1 sysctl -qw net.ipv4.ip_forward=1
ip netns exec R2 sysctl -qw net.ipv4.ip_forward=1

# 5. 라우팅 테이블
ip -n A  route add default via 10.0.14.1
ip -n C  route add default via 10.0.14.65
ip -n R1 route add 10.0.14.64/28 via 10.0.14.253
ip -n R2 route add 10.0.14.0/28  via 10.0.14.254

# 6. 확인
ip netns exec A ping -c 2 10.0.14.66
ip netns exec A traceroute -n 10.0.14.66
```

Docker만 있으면 macOS와 Windows에서도 할 수 있습니다. 컨테이너를 나가면 전부 사라집니다. `--privileged`는 컨테이너에 강한 권한을 주므로 이런 실습에서만 쓰세요.

```bash
docker run --rm -it --privileged -v "$PWD/lab.sh:/lab.sh:ro" alpine sh

# 컨테이너 안에서
apk add iproute2 iputils traceroute tcpdump
sh /lab.sh
```

성공하면 라우터 두 대를 거치는 것이 보입니다.

```
 1  10.0.14.1
 2  10.0.14.253
 3  10.0.14.66
```

`ping` 결과의 `ttl=62`도 확인해보세요. 64에서 시작해 라우터를 지날 때마다 1씩 줄어든 값입니다.

## 실습 2. 일부러 고장 내기

실습 1의 컨테이너 안에서 이어서 합니다. R2에서 **돌아오는 경로**를 지웁니다.

```bash
ip -n R2 route del 10.0.14.0/28

ip netns exec C timeout 4 tcpdump -ni c1 icmp &
sleep 1
ip netns exec A ping -c 2 -W 1 10.0.14.66
```

A의 ping은 100% 실패합니다. 그런데 C의 화면은 다릅니다.

```
10.0.14.2 > 10.0.14.66: ICMP echo request          요청은 도착했다
10.0.14.66 > 10.0.14.2: ICMP echo reply            답장도 보냈다
10.0.14.65 > 10.0.14.66: ICMP net 10.0.14.2 unreachable   R2가 길을 모른다
```

시뮬레이터의 `No reverse way`가 현실에서는 이렇게 보입니다. "안 된다"는 증상은 같아도, 양쪽에서 패킷을 봐야 어느 방향이 문제인지 알 수 있습니다.

더 해볼 것:

- R1의 `ip_forward`를 0으로 바꾸면 어디까지 갈까?
- A의 마스크를 `/24`로 바꾸면 왜 게이트웨이로 보내지 않을까?
- R1과 R2가 서로를 default로 가리키게 하고 없는 주소로 `traceroute`를 하면?

## 실습 3. 내 컴퓨터 관찰하기

- 라우팅 테이블을 출력하고 default 게이트웨이 찾기
- `traceroute`로 자주 가는 사이트까지의 홉 세어보기
- `docker network inspect bridge`로 컨테이너 대역 확인하기
- Wireshark로 웹 페이지 접속 한 번을 캡처해 DNS, TCP, TLS 순서 찾기

## 실습 4. 종이로 VPC 설계하기

`10.20.0.0/16` 하나로 아래 조건을 만족해보세요.

- 가용 영역 2개, 영역마다 퍼블릭/앱/DB 서브넷
- 앱 서브넷은 영역당 IP 1,000개 이상
- 나중에 세 번째 영역을 추가할 공간 남기기
- `10.0.0.0/16`을 쓰는 사내망과 VPN으로 연결 가능

힌트: `/22`는 1,024개지만 AWS에서는 5개를 빼고 1,019개를 쓸 수 있습니다.

## 더 큰 실습

- [Containerlab](https://containerlab.dev/): 컨테이너로 라우터 토폴로지를 만들고 OSPF, BGP까지 실습
- [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way): Pod 네트워크 경로를 손으로 추가해보는 과정 포함
- [PortSwigger Web Security Academy](https://portswigger.net/web-security): 무료 웹 보안 실습

다음: [직무별 로드맵](Careers)
