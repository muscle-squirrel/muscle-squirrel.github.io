---
title: "리눅스 프로세스와 패키지 관리 (ps, kill, free, apt)"
description: "실행 중인 프로세스 확인과 종료, 메모리 확인, apt로 프로그램을 설치하는 방법을 정리합니다."
date: 2026-11-30 00:00:00 +0900
categories: [2주차 리눅스 실전 도구, 프로세스와 패키지]
tags: [내용정리]
---

# 프로세스

**프로세스**는 지금 실행 중인 프로그램입니다. 각 프로세스에는 고유 번호인 **PID**가 있습니다.

## `ps -ef` (프로세스 목록)

```bash
ps -ef
```

- `-e`: 모든 프로세스를 보여줍니다.
- `-f`: 사용자, PID, 실행 명령 등을 자세히 보여줍니다.

결과가 매우 길어서 보통 `grep`과 함께 씁니다.

```bash
ps -ef | grep nginx    # nginx 프로세스만 찾기
```

## `kill` (프로세스 종료)

PID를 지정해서 종료 신호를 보냅니다.

```bash
kill 1234        # 정상 종료 요청
kill -9 1234     # 강제 종료 (정상 종료가 안 될 때만 사용)
```

`-9`는 프로세스가 정리할 기회 없이 즉시 끝내므로, 먼저 일반 `kill`을 시도하는 것이 좋습니다.

# 메모리 확인 `free -h`

```bash
free -h
```

`-h`는 사람이 읽기 쉬운 단위(MB, GB)로 보여주는 옵션입니다.

| 항목 | 의미 |
|---|---|
| `total` | 전체 메모리 |
| `used` | 사용 중인 메모리 |
| `free` | 완전히 비어 있는 메모리 |
| `available` | 새 프로그램이 실제로 쓸 수 있는 메모리 |

여유 메모리를 볼 때는 `free`보다 `available`을 기준으로 보는 것이 정확합니다.

# 패키지 관리 `apt`

`apt`는 Ubuntu, Debian 계열에서 프로그램(패키지)을 설치하고 관리하는 도구입니다. 시스템에 변경을 주므로 `sudo`가 필요합니다.

```bash
sudo apt update          # 설치 가능한 패키지 목록을 최신으로 갱신
sudo apt install curl    # curl 설치
```

- `apt update`: 프로그램을 설치하는 것이 아니라 **목록만 갱신**합니다.
- `apt install`: 실제로 프로그램을 설치합니다. 보통 `update`를 먼저 실행한 뒤 `install`을 합니다.

# 참고 자료

- `man ps`, `man kill`, `man free`, `man apt` — 터미널에서 바로 보는 공식 설명서
- [Ubuntu Server 문서](https://documentation.ubuntu.com/server/)
