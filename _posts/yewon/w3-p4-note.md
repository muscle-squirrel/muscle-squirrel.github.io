---
title: "도커 볼륨과 바인드 마운트로 데이터 유지하기"
description: "컨테이너를 지워도 데이터를 남기는 -v 옵션과, 볼륨과 바인드 마운트의 차이를 정리합니다."
date: 2026-12-08 00:00:00 +0900
categories: [데이터 유지]
tags: [내용정리]
---

# 왜 데이터 유지가 필요할까?

컨테이너 안에서 만든 파일은 이미지 위의 **쓰기 레이어**에 저장됩니다. 그래서 **컨테이너를 삭제하면 그 안의 데이터도 함께 사라집니다.**

```text
컨테이너 삭제 → 쓰기 레이어 삭제 → 데이터베이스 파일, 업로드한 파일도 삭제
```

데이터베이스처럼 지워지면 안 되는 데이터는 컨테이너 **밖**에 저장해야 합니다. 이때 쓰는 것이 `-v` 옵션입니다.

# `-v`로 데이터 유지하기

```text
-v  저장소  :  컨테이너 안의 경로
```

컨테이너 안의 폴더를 밖의 저장소와 연결해서, 그 폴더에 쓰는 내용이 밖에 저장되게 합니다.

## 직접 확인해 보기

```bash
# 1. 볼륨 mydata를 /data에 연결해서 파일을 만들고 컨테이너 종료
docker run --rm -v mydata:/data alpine sh -c "echo hello > /data/a.txt"

# 2. 컨테이너는 이미 삭제됐지만, 새 컨테이너에 같은 볼륨을 연결하면 파일이 남아 있음
docker run --rm -v mydata:/data alpine cat /data/a.txt
# hello
```

`--rm`은 컨테이너가 끝나면 자동으로 삭제하는 옵션입니다. 컨테이너는 지워졌지만 `mydata` 볼륨에 데이터가 남아 있어서 두 번째 실행에서 `hello`가 출력됩니다.

# 볼륨 vs 바인드 마운트

`-v`는 앞에 무엇을 쓰느냐에 따라 두 가지 방식으로 동작합니다.

| 구분 | 볼륨 (volume) | 바인드 마운트 (bind mount) |
|---|---|---|
| 정체 | **도커가 관리하는** 저장소 | **내 컴퓨터의 폴더를 직접** 연결 |
| `-v` 앞부분 | 이름 | 폴더 경로 |
| 예시 | `-v mydata:/data` | `-v /home/user/app:/data` |
| 저장 위치 | 도커가 정함 (리눅스는 `/var/lib/docker/volumes/`) | 내가 정한 폴더 |
| 내가 직접 열어보기 | 불편합니다. | 쉽습니다. 내 폴더라서 바로 열 수 있습니다. |
| 주 용도 | 데이터베이스 등 **운영 데이터 보관** | **개발 중** 코드 수정을 컨테이너에 바로 반영 |

```text
볼륨:       [ 컨테이너 /data ] ⇄ [ 도커가 관리하는 공간 ]
바인드 마운트: [ 컨테이너 /data ] ⇄ [ 내 폴더 /home/user/app ]
```

## 구분하는 방법

`:` 앞부분을 봅니다.

```bash
-v mydata:/data              # 이름만 있으면 → 볼륨
-v /home/user/app:/data      # 경로(/로 시작)이면 → 바인드 마운트
-v ./app:/data               # ./로 시작하는 경로도 바인드 마운트
```

## 바인드 마운트 예시

```bash
docker run -d -p 8080:80 -v /home/user/site:/usr/share/nginx/html nginx
```

내 컴퓨터의 `/home/user/site`에 있는 파일이 nginx가 보여 주는 페이지가 됩니다. 내 폴더의 `index.html`을 고치면 컨테이너를 다시 만들지 않아도 바로 반영됩니다.

현재 폴더를 연결할 때는 셸마다 쓰는 방법이 다릅니다.

```bash
docker run -d -p 8080:80 -v "$(pwd)":/usr/share/nginx/html nginx     # 리눅스, macOS
docker run -d -p 8080:80 -v "${PWD}":/usr/share/nginx/html nginx     # 윈도우 PowerShell
```

## 볼륨 관리 명령어

```bash
docker volume ls               # 볼륨 목록
docker volume rm mydata        # 볼륨 삭제
```

볼륨은 컨테이너를 삭제해도 남기 때문에 필요 없어지면 직접 지워야 합니다.

# 정리

| | 컨테이너 쓰기 레이어 | 볼륨 | 바인드 마운트 |
|---|---|---|---|
| 컨테이너 삭제 시 | 사라짐 | **남음** | **남음** (내 폴더) |
| 관리 주체 | 도커 | 도커 | 나 |

# 참고 자료

- [Docker Storage 개요](https://docs.docker.com/engine/storage/)
- [Docker 볼륨](https://docs.docker.com/engine/storage/volumes/)
- [Docker 바인드 마운트](https://docs.docker.com/engine/storage/bind-mounts/)
- `docker run --help`, `docker volume --help` — 터미널에서 바로 보는 도움말
