# Level 9

태그: 상

## 문제

![level9.png](image_level9.png)

## 문제풀이

### 요구사항

```python
meson -> ion
cation -> gluon
meson -> internet
meson -> gluon
ion -> cation
cation -> internet
```

### 마스크, 인터페이스

```python
필요한 마스크는 전부 통일해준다.
네트워크 ID : 서브넷끼리 겹치지 않게 설정. 인터넷과 통신해야 하는 서브넷은 사설 IP(10.x, 172.16~31.x, 192.168.x) 금지
호스트 ID : 마스크에 맞춰서 설정
```

### 라우터 / 단말기

```python
(1) A1, B1, R11
- 마스크 : ~.~.~.128이므로 해당 호스트에 맞추어 IP 설정

(2) R13, R21
- 마스크 : ~.~.~.252이므로 1, 2를 사용

(3) R22, C1
- 마스크 : 아무거나 사용하고 거기에 맞춰서 인터페이스 맞춤
- 라우터 R2 : R13으로 넥스트 홉 설정

(4) 인터넷 기준
- internet과 연결되어야 하는 것 : meson, cation

(5) 라우터 연결
(목적지) / (넥스트 홉)
* 첫번째 칸은 gluon의 서브넷 / R21
* 두번째 칸은 cation의 서브넷 / R21

(6) R23, D1
- gluon의 넥스트 홉이 고정되어 있으므로, R23 = 그 IP

(7) ion - cation 연결

- 실수하지 않도록 주의
```
