---
title: "Ubuntu docker 설치"
description: "Ubuntu cli 환경에서 docker engine 설치 방법을 다룹니다."
date: 2026-12-09 12:25:00 +0900
categories: [도커 기본, 설치]
tags: [내용정리]
---

## 도커 설치 방법

우분투 환경에서 도커를 설치하는 벙법으로는 3가지 방법이 있습니다.  
1. [`apt` 레포지토리를 통한 설치](#apt-레포지토리를-통한-설치)
2. [package를 통한 설치](#package를-통한-설치)
3. [편의 스크립트를 이용한 설치](#편의-스크립트를-이용한-설치)

안정적인 방법은 apt 레포지토리를 이용하는 방법이며,  
테스트, 개발을 위해 간단하게 설치하는 경우에는 스크립트 설치 방법을 이용할 수 있습니다.  

### APT 레포지토리를 통한 설치

docker의 공식 APT 저장소를 등록하여, `apt`를 통해 설치, 업데이트, 의존성 관리를 하는 방법입니다.  
`apt`가 관리하기 때문에 [수동 으로 설치하는 방법](#package를-통한-설치)보다 설치 과정에 문제가 생길 가능성이 적습니다.  
아래 설치 과정은 도커의 [공식 문서](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)을 통해 확인할 수 있습니다.  

1. Docker의 `apt` 레포지토리 등록

    ```bash
    # 도커 공식 gpg키 추가
    sudo apt update
    sudo apt install ca-certificates curl
    sudo install -m 0755 -d /etc/apt/keyrings
    sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
    sudo chmod a+r /etc/apt/keyrings/docker.asc

    # Apt source에 레포지토리 추가
    sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
    Types: deb
    URIs: https://download.docker.com/linux/ubuntu
    Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
    Components: stable
    Architectures: $(dpkg --print-architecture)
    Signed-By: /etc/apt/keyrings/docker.asc
    EOF

    # apt 최신화
    sudo apt update
    ```
2. docker 설치  
    - 최신 버전 설치  
        ```bash
        sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
        ```

    - 특정 버전 설치  
        ```bash
        # 설치 가능 버전 확인
        apt list --all-versions docker-ce

        # 설치 버전 정의
        VERSION_STRING=5:29.10.1-1~ubuntu.24.04~noble
        sudo apt install docker-ce=$VERSION_STRING docker-ce-cli=$VERSION_STRING containerd.io docker-buildx-plugin docker-compose-plugin
        ```


### package를 통한 설치

`debian` 계열인 `ubuntu`의 패키지 파일인 `.deb` 파일을 통해 직접 설치하는 방법입니다.  
관리가 불편하지만, 폐쇄망과 같이 인터넷 연결이 불가한 환경에서 사용될 수 있습니다.  
이 글에서는 다루지 않습니다.

### 편의 스크립트를 이용한 설치

`curl`을 통해 간단하게 docker를 설치하는 방법입니다.  
설치가 매우 간단하지만, 업데이트를 별도로 관리해야하기 때문에 테스트 환경에서 권장됩니다.  

docker의 [quick install 문서](https://docs.docker.com/get-docker/engine/)에서 소개하는 방식입니다.  
설치를 위해서, 아래의 한 줄을 실행하면 됩니다.  
실행에는 root 권한이 필요합니다.  
```bash
curl -fsSL https://get.docker.com | sudo sh
```

## 설치 후 도커 작동 확인  

설치 후에는 아래 명령어를 통해 도커가 작동하는지 확인할 수 있습니다.  
```bash
sudo systemctl status docker
```
`runnning` 상태가 아니라면, 아래 명령어를 통해 직접 실행합니다.  
```bash
sudo systemctl start docker
```
도커가 정삭적으로 실행되는지 확인하기 위해 `hello-world`이미지를 실행합니다.  
```bash
sudo docker run hello-world
```

# 참고 자료

- [Docker DOCS](https://docs.docker.com/engine/install/ubuntu/), Docker Inc., 접속일: 2026.12.09.
