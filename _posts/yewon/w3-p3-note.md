---
title: "도커 컨테이너 실행과 관리 (run, ps, logs, exec)"
description: "컨테이너를 실행하고 확인하고 멈추고 지우는 방법, 포트 매핑, 로그 확인과 내부 접속을 정리합니다."
date: 2026-12-08 00:00:00 +0900
categories: [컨테이너 실행과 관리]
tags: [내용정리]
---

# 컨테이너의 생애

```text
docker run          docker stop          docker rm
이미지 ─────────▶ 실행 중 ─────────▶ 중지됨 ─────────▶ 삭제됨
                 (docker ps)        (docker ps -a)
```

| 명령 | 하는 일 |
|---|---|
| `docker run 이미지` | 이미지로 컨테이너를 만들고 실행합니다. (이미지가 없으면 자동으로 받습니다.) |
| `docker ps` | **실행 중인** 컨테이너 목록을 봅니다. |
| `docker ps -a` | 중지된 것까지 **모든** 컨테이너 목록을 봅니다. |
| `docker stop 컨테이너` | 실행 중인 컨테이너를 멈춥니다. |
| `docker rm 컨테이너` | 중지된 컨테이너를 삭제합니다. |

컨테이너는 이름 또는 `CONTAINER ID`(앞 몇 글자만 써도 됨)로 지정합니다.

# 백그라운드 실행 `-d`

그냥 `docker run nginx`를 하면 터미널이 컨테이너에 붙잡혀서 다른 명령을 칠 수 없습니다. `-d`(detached)를 붙이면 **백그라운드**에서 실행하고 터미널은 바로 돌아옵니다.

```bash
docker run -d nginx
```

# 포트 매핑 `-p 8080:80`

컨테이너는 격리된 네트워크를 쓰기 때문에, 밖에서 접속하려면 **내 컴퓨터의 포트와 컨테이너의 포트를 연결**해야 합니다.

```text
-p  8080  :  80
    ↑        ↑
 내 컴퓨터   컨테이너
 (호스트)    (안쪽)
```

```bash
docker run -d -p 8080:80 --name web nginx
```

- nginx는 컨테이너 안에서 80번 포트를 씁니다.
- 내 컴퓨터의 8080번으로 오는 요청을 컨테이너의 80번으로 전달합니다.
- 브라우저에서 `http://localhost:8080`으로 접속하면 nginx 화면이 보입니다.

```bash
curl localhost:8080
```

`--name web`은 컨테이너에 이름을 붙이는 옵션입니다. 이름을 안 붙이면 도커가 `eager_turing` 같은 이름을 임의로 정합니다.

# 실행하고 관리하는 흐름

```bash
docker run -d -p 8080:80 --name web nginx   # 백그라운드로 실행
docker ps                                    # 실행 중인지 확인
docker stop web                              # 멈춤
docker ps                                    # 목록에서 사라짐
docker ps -a                                 # 중지된 것까지 보면 남아 있음
docker rm web                                # 삭제
```

> `docker stop`만으로는 컨테이너가 **삭제되지 않습니다.** 중지된 컨테이너는 `docker ps -a`에서 계속 보이고, `docker rm`을 해야 사라집니다. 같은 `--name`으로 다시 실행하려면 먼저 지워야 합니다.

# 로그 확인 `docker logs`

컨테이너가 화면에 출력하는 내용을 볼 수 있습니다. 2주차에서 배운 로그 확인과 같은 개념입니다.

```bash
docker logs web          # 지금까지의 로그
docker logs -f web       # 새 로그를 실시간으로 계속 출력 (종료: Ctrl+C)
```

컨테이너가 실행되자마자 꺼지거나 오류가 날 때 원인을 찾는 가장 첫 번째 방법입니다.

# 내부 접속 `docker exec -it`

실행 중인 컨테이너 **안으로 들어가서** 직접 명령을 실행합니다.

```bash
docker exec -it web bash
```

| 옵션 | 의미 |
|---|---|
| `-i` | 입력을 받을 수 있게 합니다. (interactive) |
| `-t` | 터미널 화면을 붙여 줍니다. (tty) |
| `web` | 들어갈 컨테이너 이름 |
| `bash` | 컨테이너 안에서 실행할 명령 (셸) |

들어가면 프롬프트가 바뀌고, 그 안에서는 1주차에 배운 `ls`, `cat` 같은 명령을 그대로 쓸 수 있습니다. 나올 때는 `exit`를 입력합니다.

```bash
docker exec -it web bash
root@a1b2c3d4e5f6:/# ls /usr/share/nginx/html
root@a1b2c3d4e5f6:/# exit
```

이미지에 따라 `bash`가 없는 경우(alpine 등)에는 `sh`를 씁니다.

# 참고 자료

- [docker run 레퍼런스](https://docs.docker.com/reference/cli/docker/container/run/)
- [docker container 명령어](https://docs.docker.com/reference/cli/docker/container/)
- `docker run --help`, `docker exec --help` — 터미널에서 바로 보는 도움말
