---
title: "리눅스 로그 보기와 검색 (head, tail, grep, find)"
description: "head와 tail로 로그를 보고, 파이프와 grep, find로 원하는 내용과 파일을 찾는 방법을 정리합니다."
date: 2026-11-30 00:00:00 +0900
categories: [2주차 리눅스 실전 도구, 로그 보기와 검색]
tags: [내용정리]
---

# 파일의 앞과 뒤 보기

로그 파일은 매우 길 수 있어서 `cat`으로 전체를 출력하기보다 필요한 부분만 봅니다.

| 명령 | 설명 |
|---|---|
| `head 파일` | 앞에서 10줄을 보여줍니다. |
| `tail 파일` | 뒤에서 10줄을 보여줍니다. |
| `head -n 5 파일` | 앞에서 5줄만 보여줍니다. (`-n 숫자`로 줄 수 지정) |
| `tail -n 20 파일` | 뒤에서 20줄을 보여줍니다. |
| `tail -f 파일` | 파일 끝을 계속 지켜보며 새로 추가되는 줄을 실시간으로 출력합니다. |

로그는 새 내용이 파일 **끝에** 쌓이므로 `tail`을 자주 씁니다.

```bash
tail -n 20 app.log     # 최근 로그 20줄
tail -f app.log        # 실시간 로그 감시 (종료: Ctrl+C)
```

# 파이프 `|`

파이프는 **앞 명령의 출력을 뒤 명령의 입력으로 넘겨주는** 기호입니다. 작은 명령을 이어 붙여 원하는 결과를 만들 수 있습니다.

```bash
ls -l | head -n 3          # 목록 중 앞 3줄만 보기
history | tail -n 5        # 최근 입력한 명령 5개
cat app.log | grep error   # 로그에서 error가 있는 줄만 보기
```

# `grep` (내용 검색)

파일 안에서 **특정 글자가 들어 있는 줄**을 찾습니다.

| 옵션 | 설명 |
|---|---|
| `-i` | 대소문자를 구분하지 않습니다. |
| `-n` | 찾은 줄의 줄 번호를 함께 보여줍니다. |
| `-r` | 폴더 안의 모든 파일을 하위 폴더까지 뒤집니다. |

```bash
grep error app.log          # error가 포함된 줄
grep -in error app.log      # 대소문자 무시 + 줄 번호
grep -rn "timeout" .        # 현재 폴더 아래 모든 파일에서 검색
tail -f app.log | grep ERROR   # 실시간 로그에서 ERROR만 보기
```

# `find` (파일 찾기)

`grep`이 **파일 내용**을 찾는다면, `find`는 **파일 이름**을 찾습니다.

```bash
find . -name "*.log"       # 현재 폴더 아래의 .log 파일 모두 찾기
```

- `.`: 검색을 시작할 위치(현재 폴더)
- `-name "*.log"`: 이름 조건. `*`는 아무 글자나 의미하는 와일드카드이며, 따옴표로 감싸야 셸이 먼저 해석하지 않습니다.

# 참고 자료

- `man head`, `man tail`, `man grep`, `man find` — 터미널에서 바로 보는 공식 설명서
- [GNU Grep Manual](https://www.gnu.org/software/grep/manual/grep.html)
- [GNU Findutils Manual](https://www.gnu.org/software/findutils/manual/html_mono/find.html)
