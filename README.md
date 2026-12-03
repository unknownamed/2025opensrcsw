# 오픈소스 소프트웨어 실습

**오픈소스 소프트웨어 수업에서 표준 폴더 구조와 Git 작업을 연습한 저장소입니다.**

2025년 10월 16일 실습 기록을 바탕으로 Markdown, 정규표현식, 소스·문서·테스트 폴더 구성을 다뤘습니다.

[상세 실습 기록](LEARNING-NOTES.md)

## 폴더 구성

```text
.
├── src/      # 소스 파일 배치 실습
├── doc/      # 사용법 문서 배치 실습
├── tests/    # 테스트 자료 배치 실습
└── README.md
```

## 확인할 자료

| 경로 | 내용 |
| --- | --- |
| [src/main.py](src/main.py) | 표준 구조를 위한 예시 파일 |
| [src/bug1.py](src/bug1.py) | 버그 수정 작업의 텍스트 기록 |
| [doc/usage.html](doc/usage.html) | 사용법 문서 위치 실습 |
| [tests](tests) | 테스트 파일과 결과 자료의 배치 |

현재 `.py`와 `.html` 파일은 실제 프로그램·테스트·웹 페이지 구현이 아닌 텍스트 자리표시자입니다. 실행할 애플리케이션이나 자동 테스트는 포함되어 있지 않습니다.

## 파일 이름과 실제 내용을 함께 확인하는 실습

이 저장소에서 `src/main.py`를 열면 내용은 `main.py` 한 줄이고, `src/bug1.py`에는 `complete bug issue`가 들어 있습니다. 두 파일의 역할은 소스 파일과 수정 기록을 어느 위치에 두는지 연습하는 것입니다. 실행 결과를 찾는 방문자는 확장자만 보고 프로그램의 기능을 추정하기보다 파일 내용과 커밋을 함께 보는 편이 정확합니다.

`git ls-files src doc tests`로 실제로 추적하는 자료를 확인하고, `git log --oneline -- src/bug1.py`로 한 파일의 변경 이력을 좁힐 수 있습니다. 같은 수업 맥락에서 실행 가능한 변경과 팀 병합 과정을 보고 싶다면 별도의 협업 과제에 제목 출력 예제와 병합 PR이 남아 있습니다. [소스 배치 예](src/main.py) · [수정 기록](src/bug1.py) · [오픈소스 협업 과제](https://github.com/unknownamed/2025OSSW)

## Git 기록 확인

```bash
git clone https://github.com/unknownamed/2025opensrcsw.git
cd 2025opensrcsw
git log --oneline --graph --all
```
