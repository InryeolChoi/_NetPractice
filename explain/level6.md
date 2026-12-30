# Level 6

태그: 중

## 문제

![Screen Shot 2023-11-17 at 3.41.55 PM.png](image_level6.png)

## 개념

- 서브넷 마스크
- 라우팅 테이블

## 접근법

### 단말기 A, 인터페이스 R1/R2

```python
[단말기 A / 인터페이스 R1]
mask : 255.255.255.128
호스트ID : A가 .227이므로 128 ~ 255 범위. 사용 가능한 것은 129 ~ 254

[단말기 A]
client A : webserv.non-real.com
Routes : (도착지) => (넥스트홉)

(도착지) : default (또는 8.8.8.8/16)
(넥스트홉) : (인터페이스 R1) <- A와 같은 서브넷에 있는 쪽
```

### 라우팅 테이블

```python
router R : gate.non-real.com
Routes : (도착지) => (넥스트홉)

(도착지) : default
(넥스트홉) : 고정됨
```

### 인터넷 앞 라우터

```python
internet 1 : Internet
Routes : (도착지) -> (넥스트 홉)

(도착지) : 단말기 A가 속한 서브넷 (예: xxx.xxx.xxx.128/25)
(넥스트홉) : 고정됨
```
