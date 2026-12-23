---
title: "3주차. 도커 기본"
description: "도커 개념(VM vs 컨테이너, namespace/cgroup), 이미지와 레이어, 컨테이너 실행과 관리, 볼륨과 바인드 마운트 정리와 브리핑 가이드"
date: 2026-12-07 00:00:00 +0900
categories: [도커 기본, 도커 기본 정리]
tags: [내용정리]
---

> 한 줄 요약: **도커는 "내 PC에선 되는데?"를 없애는 도구다.**
> 앱과 실행 환경을 **이미지**로 통째로 포장하고, 어디서든 **컨테이너**로 똑같이 실행한다.

---

## 파트 1. 도커 개념

### 1-1. 도커가 필요한 이유

| 도커 없이 | 도커 쓰면 |
|---|---|
| 팀원마다 Python/MySQL 버전이 다름 | 모두 같은 이미지로 같은 환경 |
| 새 팀원 환경 세팅에 반나절 | `docker run` 한 줄 |
| "내 PC에선 되는데 서버에선 안 돼요" | 개발/서버 모두 같은 컨테이너로 실행 |
| 프로그램 지우면 찌꺼기가 남음 | 컨테이너 지우면 깔끔히 사라짐 |

**비유: 이삿짐 컨테이너**
배에 짐을 실을 때 물건마다 포장 방식이 다르면 힘들다. 규격 컨테이너에 넣으면
어떤 배, 트럭, 기차든 똑같이 옮길 수 있다. 도커도 앱을 **규격화된 상자**에 넣어 어디서든 똑같이 돌린다.

### 1-2. VM과 컨테이너 구조 비교

```
        가상 머신 (VM)                         컨테이너 (Docker)
┌─────────┬─────────┬─────────┐      ┌─────────┬─────────┬─────────┐
│  App A  │  App B  │  App C  │      │  App A  │  App B  │  App C  │
│ Bins/Lib│ Bins/Lib│ Bins/Lib│      │ Bins/Lib│ Bins/Lib│ Bins/Lib│
│ Guest OS│ Guest OS│ Guest OS│      ├─────────┴─────────┴─────────┤
├─────────┴─────────┴─────────┤      │        Docker Engine        │
│         Hypervisor          │      ├─────────────────────────────┤
├─────────────────────────────┤      │    Host OS (Linux Kernel)   │
│           Host OS           │      ├─────────────────────────────┤
├─────────────────────────────┤      │         Hardware            │
│          Hardware           │      └─────────────────────────────┘
└─────────────────────────────┘
```

| 구분 | VM | 컨테이너 |
|---|---|---|
| OS | 각자 **Guest OS 통째로** 가짐 | 호스트의 **커널을 공유** |
| 크기 | GB 단위 | MB 단위 |
| 시작 속도 | 분 단위 (OS 부팅) | 초 단위 (프로세스 실행) |
| 격리 수준 | 강함 (하드웨어 수준) | 상대적으로 약함 (프로세스 수준) |
| 비유 | 단독주택 (집마다 수도/전기 설비) | 아파트 (기반 설비는 공유, 호실만 분리) |

> 핵심: **컨테이너는 가벼운 VM이 아니라, "격리된 프로세스"다.**

### 1-3. 컨테이너는 namespace + cgroup 위에서 돈다

컨테이너는 새로운 마법이 아니라 **리눅스 커널 기능 두 개**를 조합한 것이다.

| 기능 | 역할 | 한 줄 설명 | 비유 |
|---|---|---|---|
| **namespace** | 격리 | "**무엇이 보이는가**"를 제한 | 아파트 호실의 벽 |
| **cgroup** | 자원 제한 | "**얼마나 쓸 수 있는가**"를 제한 | 호실별 전기/수도 사용량 상한 |

**namespace 종류 (컨테이너가 자기만의 세상이라고 착각하게 만드는 것)**

| namespace | 격리 대상 | 결과 |
|---|---|---|
| PID | 프로세스 번호 | 컨테이너 안에서 내 앱이 PID 1 |
| NET | 네트워크 | 컨테이너마다 자기 IP, 포트 |
| MNT | 파일시스템 | 컨테이너마다 자기 `/` 폴더 |
| UTS | 호스트 이름 | 컨테이너마다 자기 hostname |
| IPC | 프로세스 간 통신 | 다른 컨테이너와 메모리 공유 불가 |
| USER | 사용자 ID | 컨테이너 안 root ≠ 호스트 root (설정 시) |

**cgroup 예시**

```bash
docker run -d --memory=512m --cpus=1 nginx   # 메모리 512MB, CPU 1개까지만 사용
```

> 참고: Windows/Mac의 Docker Desktop은 내부에 **작은 리눅스 VM(WSL2 등)**을 띄워서 그 위에서 컨테이너를 돌린다.
> 컨테이너가 리눅스 커널 기능에 의존하기 때문이다.

---

## 파트 2. 이미지

### 2-1. 이미지와 컨테이너 차이

| 이미지 (Image) | 컨테이너 (Container) |
|---|---|
| 실행에 필요한 모든 것을 담은 **설계도/틀** | 이미지로 만든 **실행 중인 인스턴스** |
| 읽기 전용 (변하지 않음) | 쓰기 가능 (실행 중 변경 생김) |
| 하나 | 하나의 이미지로 여러 개 생성 가능 |

**비유**

- 이미지 = **클래스**, 컨테이너 = **객체(인스턴스)**
- 이미지 = **붕어빵 틀**, 컨테이너 = **붕어빵**

```python
# 파이썬으로 비유하면
class NginxImage: ...       # 이미지
c1 = NginxImage()           # 컨테이너 1
c2 = NginxImage()           # 컨테이너 2 (같은 이미지에서 여러 개)
```

### 2-2. 이미지 레이어 구조

이미지는 한 덩어리가 아니라 **읽기 전용 레이어가 층층이 쌓인 구조**다.

```
 ┌─────────────────────────────┐
 │ Container layer (R/W)       │  ← 컨테이너 레이어(쓰기 가능): 실행 시 추가, 삭제하면 같이 사라짐
 ╞═════════════════════════════╡
 │ Layer 4: COPY app code      │  ┐
 │ Layer 3: pip install        │  │ 이미지 레이어
 │ Layer 2: install Python     │  │ (읽기 전용)
 │ Layer 1: Ubuntu base        │  ┘
 └─────────────────────────────┘
```

**왜 레이어로 나눌까?**

1. **재사용**: `python:3.12` 위에 만든 이미지 10개는 Python 레이어를 **한 번만 저장**하고 공유한다.
2. **빠른 다운로드**: `docker pull` 시 이미 있는 레이어는 `Already exists`로 건너뛴다.
3. **빠른 빌드**: 바뀐 레이어부터만 다시 만든다 (캐시).

**Copy-on-Write**: 컨테이너가 이미지 파일을 수정하면, 원본 레이어는 그대로 두고
**맨 위 컨테이너 레이어에 복사본을 만들어 수정**한다. 그래서 이미지는 절대 안 바뀐다.

```bash
docker image history nginx    # 이미지가 어떤 레이어로 이루어졌는지 확인
```

### 2-3. 이미지 명령어: `pull`, `images`, `rmi`

```bash
# 1) 이미지 다운로드 (Docker Hub에서)
docker pull nginx            # 태그 생략하면 nginx:latest
docker pull python:3.12      # 이름:태그 로 버전 지정

# 2) 내 PC의 이미지 목록
docker images
# REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
# nginx        latest    a1b2c3d4e5f6   2 weeks ago   192MB
# python       3.12      f6e5d4c3b2a1   3 weeks ago   1.02GB

# 3) 이미지 삭제
docker rmi nginx
docker rmi a1b2c3d4e5f6      # IMAGE ID로도 가능 (앞 몇 글자만 써도 됨)
```

> ⚠️ 그 이미지로 만든 컨테이너가 있으면 `rmi`가 실패한다.
> → 컨테이너를 먼저 `docker rm` 하고 이미지를 지우자.

---

## 파트 3. 컨테이너 실행과 관리

### 3-1. 컨테이너 생명주기

```
 docker run ─┐
             ▼
   [created] → [running] ──docker stop──▶ [exited] ──docker rm──▶ (삭제됨)
                   ▲                         │
                   └──────docker start───────┘
```

### 3-2. 기본 명령어: `run`, `ps`, `stop`, `rm`

```bash
# 실행: 이미지가 없으면 자동으로 pull → 컨테이너 생성 → 시작
docker run nginx                     # 포그라운드 실행 (터미널 점유, Ctrl+C로 종료)
docker run --name web nginx          # 이름 붙여서 실행 (안 붙이면 랜덤 이름)

# 목록 보기
docker ps                            # 실행 중인 컨테이너만
docker ps -a                         # 멈춘 컨테이너까지 전부 (-a = all)

# 멈추기 / 다시 시작
docker stop web
docker start web

# 삭제 (멈춘 컨테이너만 삭제 가능)
docker rm web
docker rm -f web                     # 실행 중이어도 강제 삭제
```

> 💡 `docker ps`에 안 보인다고 지워진 게 아니다! 멈춘 컨테이너는 `docker ps -a`에서 보인다.

### 3-3. 백그라운드 실행 `-d`, 포트 매핑 `-p`

```bash
docker run -d -p 8080:80 --name web nginx
```

| 옵션 | 의미 |
|---|---|
| `-d` | **detached**: 백그라운드 실행, 터미널을 돌려줌 |
| `-p 8080:80` | **내 PC 8080 포트 → 컨테이너 80 포트** 연결 |
| `--name web` | 컨테이너 이름 지정 |

```
  브라우저                내 PC (호스트)              컨테이너
localhost:8080  ──────▶   포트 8080   ──────▶   포트 80 (nginx)
```

> 외우는 법: **`-p 호스트:컨테이너`** = "**밖:안**"
> 컨테이너는 NET namespace로 격리되어 있어서, 포트 매핑을 안 하면 밖에서 접근할 수 없다.

브라우저에서 `http://localhost:8080` 접속 → "Welcome to nginx!" 확인.

### 3-4. 로그 보기, 내부 접속: `logs`, `exec -it`

```bash
# 로그 보기 (-d로 실행하면 출력이 안 보이니까 이걸로 확인)
docker logs web
docker logs -f web          # -f: 실시간으로 계속 보기 (Ctrl+C로 빠져나옴)

# 컨테이너 안으로 들어가기
docker exec -it web bash    # bash가 없는 이미지(alpine 등)는 sh
root@a1b2c3:/# ls /usr/share/nginx/html
root@a1b2c3:/# exit         # 나와도 컨테이너는 계속 실행됨
```

| 옵션 | 의미 |
|---|---|
| `-i` | interactive: 키보드 입력을 컨테이너로 전달 |
| `-t` | tty: 터미널 화면처럼 보이게 |
| `-it` | 둘 다 → "컨테이너 안에서 셸을 쓰겠다" |

> `run` vs `exec`: `run`은 **새 컨테이너**를 만든다. `exec`는 **이미 실행 중인 컨테이너** 안에서 명령을 실행한다.

---

## 파트 4. 데이터 유지

### 4-1. 문제: 컨테이너를 지우면 데이터도 사라진다

파트 2에서 본 것처럼 컨테이너에서 생긴 변경은 **컨테이너 레이어**에 저장되고,
`docker rm` 하면 이 레이어도 같이 사라진다. DB 컨테이너를 지웠더니 데이터가 전부 날아가는 이유다.

```bash
docker run -d --name test nginx
docker exec test sh -c "echo hello > /tmp/a.txt"
docker rm -f test
docker run -d --name test nginx
docker exec test cat /tmp/a.txt     # ❌ No such file or directory
```

→ 해결: 데이터를 **컨테이너 밖**에 저장하고 연결한다. 그게 `-v`다.

### 4-2. 볼륨 `-v`로 데이터 유지

```bash
docker volume create mydata                    # 볼륨 만들기 (생략해도 run 시 자동 생성)

# 컨테이너 1: 볼륨에 파일 쓰고 종료 (--rm: 종료되면 컨테이너 자동 삭제)
docker run --rm -v mydata:/data alpine sh -c "echo hello > /data/a.txt"

# 컨테이너 2: 완전히 새 컨테이너인데 파일이 남아 있음
docker run --rm -v mydata:/data alpine cat /data/a.txt
# hello  ✅

docker volume ls                               # 볼륨 목록
docker volume inspect mydata                   # 실제 저장 위치 등 확인
docker volume rm mydata                        # 볼륨 삭제 (이때 데이터도 삭제됨)
```

> 형식: **`-v 볼륨이름:컨테이너경로`**
> 컨테이너는 지워져도 **볼륨은 따로 지우기 전까지 남는다.**

실전 예시 (MySQL 데이터 유지):

```bash
docker run -d --name db -e MYSQL_ROOT_PASSWORD=1234 -v mysql-data:/var/lib/mysql mysql:8
```

### 4-3. 볼륨 vs 바인드 마운트

| 구분 | 볼륨 (Volume) | 바인드 마운트 (Bind Mount) |
|---|---|---|
| 한 줄 정의 | **도커가 관리하는 저장소** | **내 PC 폴더를 직접 연결** |
| 문법 | `-v mydata:/data` (이름) | `-v C:\project\html:/data` (경로) |
| 저장 위치 | 도커 내부 영역 (신경 안 써도 됨) | 내가 지정한 폴더 |
| 내가 직접 파일 수정 | 불편함 | 편함 (에디터로 바로 수정) |
| 주 용도 | **DB 데이터** 등 보관용 | **개발 중 소스 코드** 실시간 반영 |
| 비유 | 은행 금고 (은행이 관리) | 내 서랍을 그대로 연결 |

> 구분법: `-v` 앞부분이 **이름**이면 볼륨, **경로**(`/`, `C:\`, `${PWD}`)면 바인드 마운트.

**바인드 마운트 실습: 내 HTML을 nginx로 띄우기**

```powershell
# PowerShell 기준
mkdir html
"<h1>Hello Docker 3주차!</h1>" | Out-File -Encoding utf8 html\index.html
docker run -d -p 8080:80 --name myweb -v ${PWD}\html:/usr/share/nginx/html nginx
```

`http://localhost:8080` 접속 → 내 HTML이 보인다.
`html\index.html`을 수정하고 새로고침하면 **컨테이너 재시작 없이 바로 반영**된다.

---

## 명령어 치트시트

| 분류 | 명령어 | 설명 |
|---|---|---|
| 이미지 | `docker pull 이름:태그` | 이미지 다운로드 |
| | `docker images` | 이미지 목록 |
| | `docker rmi 이름` | 이미지 삭제 |
| 컨테이너 | `docker run -d -p 8080:80 --name web nginx` | 백그라운드 + 포트 매핑 실행 |
| | `docker ps` / `docker ps -a` | 실행 중 / 전체 목록 |
| | `docker stop web` / `docker start web` | 멈춤 / 재시작 |
| | `docker rm web` / `docker rm -f web` | 삭제 / 강제 삭제 |
| | `docker logs -f web` | 실시간 로그 |
| | `docker exec -it web bash` | 컨테이너 내부 접속 |
| 데이터 | `docker run -v 볼륨명:/경로 ...` | 볼륨 연결 |
| | `docker run -v ${PWD}\폴더:/경로 ...` | 바인드 마운트 |
| | `docker volume ls` / `docker volume rm 이름` | 볼륨 목록 / 삭제 |

**실습 끝나고 정리**

```bash
docker rm -f web myweb test db     # 실습 컨테이너 삭제
docker volume rm mydata mysql-data # 실습 볼륨 삭제
```

---

## 브리핑 가이드

> 약 10분 분량. 파트별 **핵심 한 문장**만 전달해도 성공.

### 파트별 핵심 메시지

| 파트 | 핵심 한 문장 | 시연 |
|---|---|---|
| 1. 개념 | 컨테이너는 가벼운 VM이 아니라, **namespace로 격리하고 cgroup으로 자원 제한한 프로세스**다. | VM/컨테이너 그림 |
| 2. 이미지 | 이미지는 **읽기 전용 레이어의 묶음(틀)**, 컨테이너는 그 위에 **쓰기 레이어를 얹은 실행본**이다. | `docker pull` 시 `Already exists` 보여주기 |
| 3. 실행/관리 | `run -d -p 밖:안`으로 띄우고, `logs`로 보고, `exec -it`로 들어간다. | nginx 띄우고 브라우저 접속 |
| 4. 데이터 | 컨테이너는 지우면 끝, **남길 데이터는 `-v`로 밖에 저장**한다. | 볼륨 2개 컨테이너 실습 |

### 발표 흐름 예시

1. **(1분) 문제 제기**: "내 PC에선 되는데 서버에선 안 되는 경험 있으시죠?" → 도커가 필요한 이유
2. **(2분) 구조**: VM vs 컨테이너 그림 → "OS를 통째로 vs 커널 공유" → namespace(벽) / cgroup(사용량 상한)
3. **(2분) 이미지**: 붕어빵 틀/붕어빵 비유 → 레이어 그림 → 레이어 덕분에 빠르고 가볍다
4. **(3분) 라이브 데모**: `docker run -d -p 8080:80 --name web nginx` → 브라우저 → `logs` → `exec -it`
5. **(2분) 데이터**: 컨테이너 지우면 파일 사라짐 시연 → 볼륨으로 해결 → 볼륨 vs 바인드 마운트 표

### 예상 질문 & 답변

**Q. 컨테이너가 VM보다 무조건 좋은가요?**
A. 아니요. 커널을 공유하므로 격리는 VM보다 약하고, 리눅스 컨테이너는 리눅스 커널이 필요합니다. 가볍고 빠른 대신 격리 수준을 일부 양보한 것입니다.

**Q. Windows에서는 리눅스 커널이 없는데 어떻게 도나요?**
A. Docker Desktop이 WSL2로 작은 리눅스 VM을 띄우고, 컨테이너는 그 안에서 돕니다.

**Q. `docker stop` 하면 데이터가 날아가나요?**
A. 아니요. `stop`은 멈추기만 하고 컨테이너 레이어는 남습니다. **`rm` 해야** 사라집니다.

**Q. `docker run`을 두 번 하면요?**
A. 컨테이너가 **두 개** 생깁니다. 기존 걸 다시 켜려면 `docker start`를 씁니다. (같은 `--name`이면 이름 충돌 에러)

**Q. 볼륨이랑 바인드 마운트 중 뭘 써야 하나요?**
A. DB처럼 **보관**이 목적이면 볼륨, 소스 코드처럼 **내가 직접 수정**해야 하면 바인드 마운트.

**Q. `-p 8080:80`에서 순서를 바꾸면?**
A. `-p 80:8080`은 내 PC 80번 → 컨테이너 8080번이라, 컨테이너 안에서 8080을 듣는 프로그램이 없으면 접속이 안 됩니다. **밖:안** 순서!
