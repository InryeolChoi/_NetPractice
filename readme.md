# NetPractice

42 서울(École 42)의 네트워크 과제 **NetPractice**의 풀이와 해설입니다.
고장 난 네트워크 구성도 10개를 보고 IP, 서브넷 마스크, 라우팅 테이블을 고쳐 통신을 살리는 과제입니다.

> 📖 개념, 공략법, 실무 확장, 직무별 학습 로드맵은 **[Wiki](https://github.com/InryeolChoi/_NetPractice/wiki)** 에 정리했습니다.

## 실행 방법

설치 없이 브라우저로 `index.html`을 열면 됩니다.

- **로그인 ID 입력**: ID에 따라 정해진 문제가 나옵니다. 같은 ID면 항상 같은 값입니다.
- **빈칸으로 시작**: 평가 모드. 레벨 6~10 중 3개가 무작위 값으로 나옵니다.

## 레벨별 핵심 개념

| 레벨 | 핵심 개념 | 해설 |
|:---:|---|:---:|
| 1 | 서브넷 마스크, 네트워크 ID와 호스트 ID | [보기](explain/level1.md) |
| 2 | 프리픽스(CIDR) 표기법, `/30` | [보기](explain/level2.md) |
| 3 | 스위치와 LAN | [보기](explain/level3.md) |
| 4 | 라우터, 서로 겹치지 않는 서브넷 | [보기](explain/level4.md) |
| 5 | 기본 게이트웨이, 넥스트 홉 | [보기](explain/level5.md) |
| 6 | 인터넷 연결, 돌아오는 경로 | [보기](explain/level6.md) |
| 7 | 라우터 2대, 서브넷 나누기 | [보기](explain/level7.md) |
| 8 | 주어진 대역 안에서 서브넷 설계 | [보기](explain/level8.md) |
| 9 | 사설 IP와 공인 IP, 여러 개의 경로 | [보기](explain/level9.md) |
| 10 | 남은 주소 공간 찾기, 경로 요약 | [보기](explain/level10.md) |

## 폴더 구조

```
index.html, level*.html, js/, css/, img/   42가 제공한 시뮬레이터
json/                                      레벨별 제출 답안
explain/                                   레벨별 해설
wiki/                                      GitHub Wiki 원본
```

## 저작권

- **NetPractice 과제와 시뮬레이터**(`*.html`, `js/`, `css/`, `img/`)의 **저작권은 42에 있습니다.** 이 저장소의 소유자는 해당 파일에 대한 권리를 주장하지 않으며, 사용 조건은 [License](License) 원문을 따릅니다. 원문은 42 교육과정 밖에서의 복제, 수정, 사용을 허가하지 않습니다.
- `explain/`의 스크린샷에 보이는 시뮬레이터 화면의 저작권도 42에 있습니다.

42 과정을 진행 중이라면 답을 옮겨 적기보다 해설을 참고해 직접 풀어보세요. 문제 값은 ID마다 다릅니다.
