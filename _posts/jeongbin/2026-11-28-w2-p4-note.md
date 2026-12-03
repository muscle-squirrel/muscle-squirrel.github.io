---
title: "환경변수와 셸 스크립트 기초"
description: "echo·export·unset으로 환경변수를 다루는 방법과 변수·if·for를 쓰는 셸 스크립트 기초, 스크립트를 ./로 실행하는 이유를 정리합니다."
date: 2026-11-28 09:30:00 +0900
categories: [리눅스 실전 도구, 환경변수와 쉘스크립트]
tags: [내용정리]
---

프로그램이 실행될 때 참고하는 설정값인 환경변수와, 여러 명령을 파일에 묶어 한 번에 실행하는 셸 스크립트의 기초를 정리합니다.

## 환경변수는 코드 밖에 두는 설정값

환경변수는 운영체제와 프로그램이 실행될 때 참고하는 **이름 = 값** 형태의 설정입니다. 예를 들어 AI 서비스의 API 키를 코드에 직접 적으면, 코드를 GitHub에 올리는 순간 키도 함께 공개됩니다.

```python
api_key = "sk-xxxxxxxx"   # 이렇게 코드에 적으면 저장소와 함께 노출됨
```

그래서 비밀값은 환경변수에 두고, 코드는 실행할 때 그 값을 읽어 오도록 만듭니다. 환경변수는 이름 앞에 `$`를 붙여 값을 꺼냅니다.

| 명령 | 하는 일 | 결과 예 |
| :--- | :--- | :--- |
| `echo $HOME` | 내 홈 디렉터리 출력 | `/home/ubuntu` |
| `echo $PATH` | 명령어 실행 파일을 찾는 디렉터리 목록 출력 | `/usr/local/bin:/usr/bin:/bin:...` |
| `export MY_NAME="Linux Student"` | 환경변수 만들기 | |
| `echo $MY_NAME` | 값 확인 | `Linux Student` |
| `unset MY_NAME` | 환경변수 지우기 | 이후 `echo`하면 빈 줄 |

`PATH`는 `python`, `curl`처럼 명령 이름만 입력했을 때 셸이 실행 파일을 찾아보는 디렉터리 목록입니다. 아래에서 만들 셸 스크립트를 `./hello.sh`처럼 실행해야 하는 이유도 현재 디렉터리가 `PATH`에 없기 때문입니다.

## 설정을 계속 유지하려면 `~/.bashrc`

`export`로 만든 환경변수는 **현재 셸과 그 셸에서 실행한 프로그램**에만 전달되고, 터미널을 닫으면 사라집니다. 계속 쓰고 싶다면 셸이 시작할 때마다 읽는 설정 파일에 적어 둡니다.

```console
$ nano ~/.bashrc                         # 파일 맨 끝에 아래 한 줄 추가
export MY_NAME="Linux Student"
$ source ~/.bashrc                       # 지금 열린 터미널에도 바로 적용
```

> API 키나 DB 비밀번호를 `.env` 파일로 관리한다면 `.gitignore`에 `.env`를 꼭 등록해 GitHub에 올라가지 않도록 합니다.
{: .prompt-warning }

## 명령을 묶어 실행하기 — 셸 스크립트

셸 스크립트는 여러 명령을 파일에 작성해 한 번에 실행하는 방법입니다. 반복 작업을 매번 입력하는 대신 스크립트로 묶을 수 있습니다. `.sh`는 셸 스크립트에 자주 붙이는 확장자입니다.

```bash
#!/bin/bash

NAME="study"
echo "안녕, $NAME"

if [ -d "$HOME/study" ]; then
  echo "study 폴더가 이미 있습니다."
else
  mkdir -p "$HOME/study"
fi

for i in 1 2 3; do
  touch "$HOME/study/day$i.txt"
done
```

### 스크립트를 이루는 부분

| 부분 | 뜻 |
| :--- | :--- |
| `#!/bin/bash` | 첫 줄에 적어 이 파일을 Bash로 실행하라고 알려 주는 표시 |
| `NAME="study"` | 변수 대입. `=` 양쪽에 공백을 넣으면 오류가 납니다 |
| `$NAME`, `$HOME` | 변수 값 꺼내기. 위에서 본 환경변수와 같은 방식입니다 |
| `if [ 조건 ]; then … else … fi` | 조건문. `-d 경로`는 그 디렉터리가 있으면 참입니다 |
| `for i in 1 2 3; do … done` | 반복문. `i`에 1, 2, 3을 차례로 넣어 같은 작업을 반복합니다 |

> `[ -d "$HOME/study" ]`처럼 대괄호 안쪽 양옆에는 반드시 공백을 넣습니다. `[-d ...]`처럼 붙여 쓰면 명령을 찾지 못해 오류가 납니다.
{: .prompt-warning }

### `./`를 붙여 실행하는 이유

스크립트에 실행 권한을 준 뒤 `./`를 붙여 실행합니다. 셸은 명령 이름만 입력하면 `PATH`에 등록된 디렉터리에서만 실행 파일을 찾고, 현재 디렉터리는 보통 그 목록에 포함되지 않기 때문입니다. `./`는 "현재 디렉터리에 있는 이 파일"이라고 경로를 직접 알려 주는 표시입니다.

```console
$ chmod +x hello.sh
$ ./hello.sh
안녕, study
$ ./hello.sh               # 두 번째 실행에서는 폴더가 이미 있으므로
안녕, study
study 폴더가 이미 있습니다.
$ ls ~/study
day1.txt  day2.txt  day3.txt
```

실행 권한을 주지 않았다면 `bash hello.sh`처럼 Bash에 파일을 직접 넘겨 실행할 수도 있습니다.

## 실습하며 확인하기

- [ ] `echo $HOME`, `echo $PATH`로 기본 환경변수 확인하기
- [ ] `export`로 환경변수를 만들고 `echo`로 확인한 뒤 `unset`으로 지우기
- [ ] `~/.bashrc`에 환경변수를 추가하고 `source`로 적용하기
- [ ] 위 예제를 `hello.sh`로 저장하고 `chmod +x` 후 `./hello.sh`로 실행하기

## 참고 자료

- `man bash` — 터미널에서 보는 셸 설명서
- [GNU Bash 매뉴얼](https://www.gnu.org/software/bash/manual/bash.html)
