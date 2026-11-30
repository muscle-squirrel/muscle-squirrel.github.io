---
title: "리눅스 파일 권한 읽기와 변경 (rwx, chmod, sudo)"
description: "ls -l로 권한을 읽는 법과 chmod, sudo 사용법을 정리합니다."
date: 2026-11-30 00:00:00 +0900
categories: [1주차 리눅스 기본 조작, 권한]
tags: [내용정리]
---

# `ls -l`로 권한 읽기

```bash
ls -l a.sh
# -rwxr-xr-- 1 user group 120 Nov 30 a.sh
```

맨 앞 10글자를 다음과 같이 나눠서 읽습니다.

```text
-   rwx   r-x   r--
↑    ↑     ↑     ↑
종류 소유자 그룹  기타 사용자
```

- 맨 앞 글자: `-`는 파일, `d`는 폴더입니다.
- `r` = 읽기(4), `w` = 쓰기(2), `x` = 실행(1), `-` = 권한 없음

# `chmod` (권한 변경)

## 숫자 방식

각 자리 숫자는 r(4), w(2), x(1)을 더한 값입니다.

| 숫자 | 권한 |
|---|---|
| 7 | rwx (4+2+1) |
| 5 | r-x (4+1) |
| 4 | r-- (4) |

예를 들어 `755`는 소유자 `rwx`, 그룹 `r-x`, 기타 `r-x`입니다.

```bash
chmod 755 a.sh
```

## 기호 방식

```bash
chmod u+x a.sh   # 소유자(user)에게 실행(x) 권한 추가
```

# `sudo`

관리자(root) 권한으로 명령을 실행합니다.

```bash
sudo apt update
```

시스템에 영향을 줄 수 있으므로 어떤 명령인지 이해한 뒤에 사용해야 합니다.

# 참고 자료

- `man chmod`, `man sudo` — 터미널에서 바로 보는 공식 설명서
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/bash.html)
