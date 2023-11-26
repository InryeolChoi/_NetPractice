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
[인터페이스 R1 / R2]
mask : 255.255.255.128
호스트ID : 0 ~ 127 사이

[단말기 A]
client A : webserv.non-real.com
Routes : (도착지) => (넥스트홉)

(도착지) : 8.8.8.8/16 (인터넷)
(넥스트홉) : (인터페이스 R2)
```

### 라우팅 테이블

```python
router R : gate.non-real.com
Routes : (도착지) => (넥스트홉)

(도착지) : 인터넷
(넥스트홉) : 고정됨
```

### 인터넷 앞 라우터

```python
internet 1 : Internet
Routes : (도착지) -> (넥스트 홉)

(도착지) : 단말기 A
(넥스트홉) : 고정됨
```