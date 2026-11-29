---
title: "파일과 디렉터리 만들고 옮기고 지우기"
description: "mkdir, touch, cp, mv, rm, cat으로 파일과 디렉터리를 다루는 방법과 >, >>로 파일에 내용을 쓰는 방법을 정리합니다."
date: 2026-11-26 20:10:00 +0900
categories: [리눅스 기본 조작, 파일 다루기]
tags: [내용정리]
---

파트 1에서 원하는 위치로 이동하는 법을 익혔다면, 이번에는 그 위치에서 파일과 디렉터리를 직접 만들고, 옮기고, 지워 봅니다.

## 파일을 만들고, 옮기고, 확인하기

파일 작업도 명령으로 할 수 있습니다. `mkdir -p`의 `-p`는 필요한 상위 디렉터리까지 함께 만든다는 뜻입니다.

| 명령 | 하는 일 | 예 |
| :--- | :--- | :--- |
| `mkdir` | 디렉터리 만들기 | `mkdir notes` |
| `touch` | 빈 파일 만들기 | `touch memo.txt` |
| `cp` | 파일 복사 | `cp memo.txt backup.txt` |
| `cp -r` | 디렉터리 복사 | `cp -r src/ dst/` |
| `mv` | 파일 이동 또는 이름 변경 | `mv old.txt new.txt` |
| `cat` | 파일 내용 출력 | `cat memo.txt` |
| `rm` | 파일 삭제 | `rm memo.txt` |

`touch`는 파일이 이미 있으면 내용을 지우는 대신 수정 시각을 갱신합니다. `>`는 파일 내용을 덮어쓰고, `>>`는 기존 내용 뒤에 이어 씁니다.

```bash
mkdir -p ~/study/week1
cd ~/study/week1
touch hello.txt
echo "첫 줄" > hello.txt
echo "둘째 줄" >> hello.txt
cat hello.txt
cp hello.txt backup.txt
mv backup.txt hello.bak
rm hello.bak
```

> `rm`으로 삭제한 파일은 보통 휴지통으로 가지 않습니다. `rm -r`이나 `rm -rf`를 실행하기 전에는 `pwd`와 삭제할 경로를 다시 확인합니다.
{: .prompt-warning }

## 실습하며 확인하기

- [ ] `mkdir -p`로 여러 단계의 디렉터리를 한 번에 만들기
- [ ] `echo`와 `>`, `>>`로 파일에 내용을 쓰고 `cat`으로 차이 확인하기
- [ ] `cp`, `mv`로 파일을 복사하고 이름을 바꾼 뒤 `ls`로 확인하기
- [ ] `cp -r`로 디렉터리를 통째로 복사해 보기
- [ ] `rm`을 쓰기 전에 `pwd`로 위치를 확인하는 습관 들이기

## 참고 자료

- `man mkdir`, `man cp`, `man mv`, `man rm` — 터미널에서 보는 명령 설명서
