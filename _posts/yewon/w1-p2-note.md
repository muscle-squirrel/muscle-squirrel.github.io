---
title: "리눅스 파일 다루기 (mkdir, touch, cp, mv, rm, cat)"
description: "파일과 폴더를 만들고, 복사, 이동, 삭제하고, 내용을 확인하는 기본 명령어를 정리합니다."
date: 2026-11-30 00:00:00 +0900
categories: [1주차 리눅스 기본 조작, 파일 다루기]
tags: [내용정리]
---

# 파일 다루기 명령어 한눈에 보기

| 명령 | 하는 일 | 예시 |
|---|---|---|
| `mkdir` | 폴더를 만듭니다. | `mkdir study` |
| `touch` | 빈 파일을 만듭니다. | `touch a.txt` |
| `cp` | 복사합니다. 폴더는 `-r`이 필요합니다. | `cp a.txt b.txt`, `cp -r study study2` |
| `mv` | 이동하거나 이름을 바꿉니다. | `mv a.txt docs/`, `mv a.txt c.txt` |
| `rm` | 삭제합니다. 폴더는 `-r`이 필요합니다. | `rm a.txt`, `rm -r study` |
| `cat` | 파일 내용을 화면에 출력합니다. | `cat a.txt` |

# 실습 흐름 예시

```bash
mkdir study            # 폴더 생성
cd study
touch a.txt            # 빈 파일 생성
cp a.txt b.txt         # 복사
mv b.txt c.txt         # 이름 변경
cat a.txt              # 내용 확인
rm c.txt               # 삭제
```

# 주의할 점

`rm`은 휴지통을 거치지 않고 바로 삭제하므로 복구할 수 없습니다. 특히 `rm -r`은 폴더 전체를 지우므로 경로를 꼭 확인한 뒤 실행해야 합니다.

`mv`는 같은 폴더 안에서 쓰면 이름 변경, 다른 폴더를 지정하면 이동이 됩니다.

# 참고 자료

- `man cp`, `man mv`, `man rm` — 터미널에서 바로 보는 공식 설명서
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/bash.html)
