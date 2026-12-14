# 오픈소스 소프트웨어 실습 · Git 협업과 표준 폴더 구조

오픈소스 소프트웨어 수업에서 Git의 병합·되돌리기·리베이스와 이슈 기반 협업, 소스·문서·테스트로 나누는 표준 폴더 구조를 연습한 저장소입니다. 실행하는 프로그램은 없고, 연습의 결과가 커밋과 Pull Request 기록으로 남아 있습니다.

아래는 이 저장소에서 `git log --oneline --graph`로 읽은 기록의 일부입니다. 이슈 #1과 #3이 각각 Pull Request로 병합된 자리와 `revert` 실습 커밋이 보입니다.

```text
*   b8ff41f Merge pull request #4 from Dicaf25/feature/issue-3
|\
| * 3aec9da Fixes #3: add dinner recommendation near Changwon Univ
|/
* d508395 rebase node C4_2
* c091a9f rebase node C3
* 4074742 rebase node C2
* c1f05c9 Revert "hard revert ex 3"
* e533967 hard revert ex 3
...
*   41d6ee0 Merge pull request #2 from unknownamed/bug/issue_1
|\
| * e58a223 bug fix fixes #1
|/
* 8deab86 표준파일규정_2
```

`Git` · `GitHub Issues / Pull Request` · `Markdown`

| 항목 | 내용 |
| --- | --- |
| 기간 | 2025년 9월 18일 ~ 11월 6일 |
| 형태 | 수업 실습, 개인 저장소 |

## 실습 내용

| 날짜 | 연습한 것 | 저장소에 남은 것 |
| --- | --- | --- |
| 10월 2일 | 3-way merge | 기능 브랜치와 병합 커밋 (`fature_merge_3_way` 브랜치) |
| 10월 16일 | 표준 폴더 구조, Markdown, 정규표현, `reset` | `src/` `doc/` `tests/` 폴더, [실습 노트](LEARNING-NOTES.md) |
| 10월 23일 | 이슈 [#1](https://github.com/unknownamed/2025opensrcsw/issues/1) → 브랜치 → [Pull Request #2](https://github.com/unknownamed/2025opensrcsw/pull/2) 병합, `revert` | [src/bug1.py](src/bug1.py), [tests](tests)의 `rever_*.out` |
| 11월 6일 | 이슈 [#3](https://github.com/unknownamed/2025opensrcsw/issues/3)에 팀원이 올린 [Pull Request #4](https://github.com/unknownamed/2025opensrcsw/pull/4)를 병합, 리베이스 | [src/dinner.txt](src/dinner.txt), [rebase_test.out](rebase_test.out) |

[src/main.py](src/main.py), [src/bug1.py](src/bug1.py), [doc/usage.html](doc/usage.html)은 폴더 구조를 연습하려고 둔 짧은 텍스트 파일입니다. 예를 들어 `src/bug1.py`에는 `complete bug issue` 한 줄만 있고 실행할 수 있는 코드가 아닙니다. 같은 수업에서 만든 실행 가능한 예제는 [2025OSSW](https://github.com/unknownamed/2025OSSW)에 있습니다.

## 확인 방법

```bash
git clone https://github.com/unknownamed/2025opensrcsw.git
cd 2025opensrcsw
git log --oneline --graph --all
git log --oneline -- src/bug1.py
```

## 구조

```text
.
├── src/            # main.py, bug1.py, dinner.txt
├── doc/            # usage.html
├── tests/          # test_main.py, revert 실습 결과(rever_*.out)
├── docs/           # 기존 README 보관본
├── LEARNING-NOTES.md
└── rebase_test.out
```

## 참고

- [실습 노트](LEARNING-NOTES.md) · [기존 README](docs/original-readme.md)
- 협업 실습 짝 저장소: [2025OSSW](https://github.com/unknownamed/2025OSSW)
