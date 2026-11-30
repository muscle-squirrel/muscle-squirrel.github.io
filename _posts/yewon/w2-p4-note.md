---
title: "리눅스 환경변수와 셸 스크립트 기초"
description: "환경변수 확인과 설정, 그리고 변수, if, for를 사용한 셸 스크립트 기본을 정리합니다."
date: 2026-11-30 00:00:00 +0900
categories: [2주차 리눅스 실전 도구, 환경변수와 쉘스크립트]
tags: [내용정리]
---

# 환경변수

**환경변수**는 셸과 프로그램이 참고하는 설정값입니다. `이름=값` 형태이고, 값을 쓸 때는 앞에 `$`를 붙입니다.

```bash
echo $HOME        # 내 홈 폴더 경로 출력 (예: /home/user)
echo $USER        # 현재 사용자 이름
echo $PATH        # 명령을 찾는 폴더 목록
```

## `export` (환경변수 설정)

```bash
MY_NAME=철수           # 현재 셸에서만 쓰는 변수
export MY_NAME=철수    # 환경변수로 등록 (실행하는 프로그램도 사용 가능)
echo $MY_NAME
```

- `export`로 등록해야 이 셸에서 실행하는 다른 프로그램과 스크립트에서도 값을 볼 수 있습니다.
- 터미널을 닫으면 사라집니다. 계속 유지하려면 `~/.bashrc` 같은 설정 파일에 적어둡니다.

# 셸 스크립트 기본

여러 명령을 파일에 적어 한 번에 실행하는 방법입니다. 파일 이름은 `.sh`로 끝냅니다.

```bash
#!/bin/bash
name="철수"
echo "안녕, $name"

if [ "$name" = "철수" ]; then
  echo "철수 맞네"
else
  echo "다른 사람이네"
fi

for i in 1 2 3; do
  echo "$i 번째"
done
```

## 문법 정리

| 요소 | 설명 |
|---|---|
| `#!/bin/bash` | 첫 줄에 쓰며, 이 스크립트를 bash로 실행하라는 뜻입니다. |
| 변수 | `이름=값` (**`=` 양옆에 공백 없음**), 사용할 때는 `$이름` |
| `if` | `if [ 조건 ]; then ... fi` (조건 대괄호 안쪽에 공백 필요) |
| `for` | `for 변수 in 목록; do ... done` |

## 실행 방법과 `./`를 쓰는 이유

```bash
chmod +x script.sh   # 실행 권한 부여
./script.sh          # 실행
```

셸은 `PATH`에 등록된 폴더에서만 명령을 찾습니다. 현재 폴더는 보통 `PATH`에 없으므로 `script.sh`만 입력하면 "command not found"가 나옵니다. `./`(현재 폴더)를 붙여 위치를 직접 알려줘야 실행됩니다.

# 참고 자료

- `man bash` — 터미널에서 바로 보는 공식 설명서
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/bash.html)
