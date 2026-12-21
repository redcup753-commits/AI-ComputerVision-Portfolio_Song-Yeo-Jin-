# 2026.12.21 <Git·GitHub 기초 및 버전 관리>

> 📅 2026.12.21 | 의료데이터 기반 AI·Computer Vision 개발자 양성과정

## 오늘 배운 내용 한눈에 보기

- **Git**은 버전을 찍는 카메라(로컬), **GitHub**는 그 기록을 올리는 클라우드 앨범(온라인)이다.
- VS Code 기본 터미널을 **Git Bash**로 바꾸고 `pwd` · `cd ..` · `mkdir` 같은 기본 명령어를 익혔다.
- `git init` → `git add .` → `git commit -m` 으로 버전을 기록하고, `git log`와 Git 그래프로 기록을 확인했다.
- 커밋은 **의미 있는 변경 단위**로, 메시지는 `feat` · `fix` · `docs` 같은 관례를 따라 짧고 구체적으로 쓴다.
- `.gitignore`는 작업 전에 먼저 설정한다.
- GitHub 레포와 연결하고 **add → commit → push** 순서로 올리며, `git pull`로 가져온다.

---

## 1. 왜 버전 관리를 해야 할까

- 그때 그 순간의 기억(파일의 상태)을 관리하기 위해 **Git으로 버전 관리**를 해야 한다.
- 버전 관리를 해 두면 **컴퓨터가 고장 나도 자료가 없어지지 않는다.**
- GitHub에 올려 두면 **공유가 쉬워서 협업할 때 매우 편리하다.**
- **GitHub 자체가 포트폴리오**가 된다.

## 2. 도구 · 용어 정리

| 구분 | 설명 | 비유 · 특징 |
|---|---|---|
| **Git(깃)** | 버전 관리를 해 주는 가장 널리 쓰이는 프로그램. 개발하면 무조건 쓰게 된다 | 사진 찍는 **카메라**. 인터넷이 필요 없다 |
| **GitHub(깃허브)** | Git으로 저장한 기록을 인터넷(클라우드)에 올려 두는 사이트 | **클라우드 앨범**. 인터넷이 필요하다 |
| **VS Code** | 마이크로소프트가 만든 텍스트 편집기. 코드 작성, 파일 관리, 터미널 실행 등 다양한 기능을 제공해 개발자들이 많이 사용한다 | 별도의 코드 에디터 |
| **마크다운(.md)** | 제목, 굵은 글씨 등을 표시할 수 있는 글쓰기 형식. GitHub의 README도 마크다운으로 쓴다 | .txt 확장자의 상위 호환 같은 느낌 |

## 3. VS Code 터미널 설정과 기본 명령어

- **기본 터미널을 Git Bash로 바꾸기**: 윈도우는 기본으로 PowerShell을 쓰지만 Git Bash를 쓰는 것이 좋다.
  - `Ctrl + Shift + P` → `Select Default Profile` 입력 → **Git Bash** 선택
- **터미널 열기**: `Ctrl` + 백틱(`` ` ``) 키를 함께 누른다. (백틱은 물결(~)과 같은 키에 있음)
- **현재 위치 확인**: 내가 어느 폴더에서 작업 중인지 항상 잘 확인해야 한다 → `pwd`
- **상위 폴더로 이동**: `cd ..`
- **폴더 만들기**: `mkdir 폴더이름` → 해당 이름의 폴더가 만들어진다.
- **폴더 이름 주의**: 한글과 띄어쓰기는 자제한다. 꼭 써야 한다면 이름을 큰따옴표("")로 감싸서 경로를 확실하게 해 준다.
- **폴더 안 내용 보기**: `ls`, `ls -a`, `ls -al` → 폴더에 무엇이 있는지 볼 수 있다.
  - `ls`: 폴더 안의 파일·폴더 목록
  - `ls -a`: 숨김 파일(이름이 .으로 시작하는 파일, 예: .git, .gitignore)까지 모두 보기
  - `ls -al`: 숨김 파일까지 자세한 정보(권한, 크기, 날짜 등)와 함께 보기
- **이전 명령어 다시 불러오기**: 방향키 ↑, ↓를 누르면 아까 입력한 명령어를 그대로 다시 불러올 수 있다.
- **명령 멈추기**: 명령이 끝나지 않고 멈춰 있을 때 `Ctrl + C`를 누르면 중단할 수 있다.

## 3-1. 처음 Git을 사용할 때 설정하기 (git config)

- Git을 처음 쓸 때 한 번만 설정한다. **기록(커밋)을 남기는 사람이 누구인지** Git에 알려 주는 과정이다.

```bash
git config --global user.name "Hong Gildong"       # 기록에 붙을 내 이름
git config --global user.email "hong@example.com"  # GitHub 가입 이메일
git config --global init.defaultBranch main        # 기본 브랜치를 main으로
git config --global pull.rebase false              # pull할 때 merge 방식 사용
```

- `git config --global --list`: 지금까지 설정한 Git 설정을 확인한다.

**[참고] 잘 몰랐던 두 줄 정리**

- `init.defaultBranch main`: `git init`으로 새 저장소를 만들 때 기본 브랜치 이름을 **main**으로 정한다. 설정하지 않으면 예전 이름인 master로 만들어질 수 있는데, GitHub는 main을 기본으로 쓰기 때문에 이름을 맞춰 두는 것이다. (앞에서 쓴 `git branch -M main`을 처음부터 해 두는 셈)
- `pull.rebase false`: `git pull`을 할 때 GitHub의 변경 내용과 내 컴퓨터의 변경 내용이 둘 다 있으면 둘을 합쳐야 한다. 이때 **merge(병합) 방식**으로 합치라고 정해 두는 것이다. 설정하지 않으면 pull할 때 어떤 방식으로 합칠지 묻는 경고가 뜰 수 있다.

## 4. 저장소와 커밋

- **저장소(Repository, 레포)**: Git이 변경 이력을 기록하고 있는 폴더.
- 처음에는 `git-practice` 폴더로 이동한 뒤, 이 폴더를 저장소로 만든다(`git init`).
- `git init`: 폴더에서 한 번 실행하면, 그 순간부터 Git이 이 폴더를 지켜보기 시작한다.
- `git commit -m "테스트 파일 추가"`: 지금의 버전을 기록한 상태가 된다. (GitHub에 올린 것은 아님)
  - `-m`은 message(메시지)의 약자이고, 뒤의 글자는 이 버전이 무엇인지 알아보기 위해 내가 쓰는 메시지다.
- 커밋한 뒤 내용을 수정하고 다시 커밋할 때, 메시지는 이전 커밋과 상관없이 **독자적으로 사진이 찍히는 느낌**이다.
  - 이전 커밋과 메시지를 다르게 써도 되고, 똑같이 써도 Git이 알아서 다른 버전으로 인식한다.
- md 파일의 내용을 수정하거나 바꿨다면 **꼭 저장해야** Git이 변경을 인식한다.
- `git status`: 지금 Git이 어떤 상태인지(수정된 파일, 스테이징된 파일 등) 보는 명령어다.
- `git clone`: 다른 사람이 만든 저장소(템플릿 등)를 내 컴퓨터로 내려받아 쓸 수 있게 하는 명령어다.

## 5. VS Code에서 버전 확인하기

- VS Code 왼쪽 상단(사이드바)의 **나뭇가지처럼 생긴 아이콘(소스 제어)**을 누르면 버전(커밋 기록)을 볼 수 있다.
- 버전(커밋)을 마우스로 누르면 맨 밑에 주민등록번호처럼 **해시(고유번호)**가 표시된다.

## 6. 스테이징과 커밋 기록 보기

| 명령어 | 기능 |
|---|---|
| `git add .` | 수정된 모든 파일을 **스테이징 영역**에 올린다 |
| `git log` | 커밋한 기록이 모두 표시된다 |
| `git log --oneline` | 한 줄씩 훨씬 깔끔하게 볼 수 있다 |

→ 사실 이보다도 **나뭇가지 모양의 Git 그래프**를 눌러서 보는 방법을 더 많이 쓴다.

## 7. 커밋 기준과 메시지 작성법

- 커밋의 기준이 정해져 있는 것은 아니지만, **의미 있는 변경이 있을 때** 커밋하는 것을 추천한다.
  - 전부 다 만든 뒤에 한 번에 커밋하면 무엇이 변경됐는지 알 수 없다.
  - 글자 하나 고칠 때마다 커밋하면 너무 잘게 쪼개져서 커밋이 지나치게 많아진다.
  - 커밋은 협업을 위한 경우가 많기 때문에 기준을 잘 잡는 것이 중요하다.

**협업할 때 관례적으로 쓰는 커밋 메시지 유형**

| 유형 | 의미 | 예시 |
|---|---|---|
| `feat` | 새로운 기능 추가 | feat: 회원가입 기능 추가 |
| `fix` | 오류 수정 | fix: 로그인 오류 수정 |
| `docs` | 문서 작성 및 수정 | docs: 자기소개 파일 작성 |
| `style` | 코드 동작에 영향 없는 서식 변경 | style: 코드 들여쓰기 정리 |
| `refactor` | 기능 변경 없이 코드 구조 개선 | refactor: 중복 코드 정리 |
| `test` | 테스트 코드 작성 및 수정 | test: 로그인 테스트 추가 |
| `chore` | 설정, 빌드 등 기타 작업 | |

- 메시지는 **무엇을 했는지 구체적으로**, 짧고 이해하기 쉽게 쓴다.

## 8. .gitignore

- `.gitignore`는 하나의 파일로, Claude Code의 CLAUDE.md처럼 규칙을 정하는 파일이다. 단, 여기서 정하는 규칙은 **Git이 어떤 파일을 무시할지**이다.
- 이미 커밋된 파일은 `.gitignore`에 적어도 기록에서 지워지지 않기 때문에, **작업을 시작하기 전에 먼저 설정**한다.

## 9. GitHub와 연결하고 올리기(push)

- GitHub에서 새 레포를 만들고, 만들어진 페이지 맨 아래 **…or push an existing repository from the command line** 부분의 3줄을 차례로 VS Code 터미널에 입력하면 서로 연동된다.

```bash
git remote add origin https://github.com/redcup753-commits/git-practice.git
git branch -M main
git push -u origin main
```

- 이 3줄은 GitHub와 연결하고, **main이라는 브랜치**에 올리겠다는 뜻이다. `origin`은 관례적으로 그렇게 부르는 이름이다.
- `git push origin main`: GitHub에 올라간다.
- ⚠️ **커밋하지 않고, 푸시하지 않으면 GitHub에는 절대 올라가지 않으니** 유의한다!

**[git push -u origin main과 git push origin main의 차이]**

- **올리는 내용은 똑같다.** 둘 다 내 main을 GitHub(origin)의 main으로 보낸다.
- 차이는 `-u`가 **"이 짝(내 main ↔ GitHub의 main)을 기억해 둬"라는 설정을 한 번 더 해 준다**는 것뿐이다.

| 명령 | 올리는 것 | 짝 기억 | 다음에 git push만 쳐도 되나? |
|---|---|---|---|
| `git push -u origin main` | 내 main → GitHub main | 기억함 | 된다 |
| `git push origin main` | 내 main → GitHub main | 기억 안 함 | 안 된다 (매번 origin main까지 써야 함) |

- `-u`를 한 번 해 두면 다음부터 짧게 쓸 수 있다.

```bash
git push    # = git push origin main
git pull    # = git pull origin main
```

- `-u` 없이 올린 뒤 `git push`만 치면 "어디로 보낼지 모르겠다"는 오류(`has no upstream branch`)가 난다.
- `-u`는 **처음 한 번만** 붙이면 된다. 짝은 계속 기억되므로 그다음부터는 `git push`만 써도 되고, `git push origin main`처럼 다 써도 똑같이 동작한다.

**[짝 기억과 origin은 저장소(프로젝트 폴더)마다 따로다]**

- 짝 정보는 **각 폴더의 .git 안에 저장**된다. 그래서 git-practice에서 `-u`를 했다고 다른 폴더까지 기억되지는 않는다. ("폴더마다 main은 따로다"와 같은 원리)
- 저장소를 어떻게 만들었는지에 따라 다르다.

| 저장소 | git push -u origin main 필요? |
|---|---|
| `git init`으로 새로 만든 폴더 (예: git-practice) | **필요하다.** 그 폴더에서 첫 push 때 한 번 |
| `git clone`으로 받아온 폴더 (예: 포트폴리오) | **필요 없다.** clone할 때 origin 등록과 짝 기억이 자동으로 되어 있다 |

- `git init`으로 시작한 새 프로젝트마다 거치는 순서:

```
git init                        ← 폴더마다 한 번
git remote add origin 주소       ← 폴더마다 한 번
git push -u origin main         ← 폴더마다 첫 push 때 한 번
git push                        ← 그다음부터는 계속 이것만
```

- `origin`이라는 이름도 폴더마다 따로다. 똑같이 origin이라고 불러도 git-practice의 origin과 포트폴리오의 origin은 **서로 다른 GitHub 주소**를 가리킨다.

## 10. 작업 순서 정리

```
파일 수정/생성 → 저장 → git add → git commit → git push   (내 컴퓨터 → GitHub)
                                         git pull           (GitHub → 내 컴퓨터)
```

- **add → commit → push** 순서다! 파일을 처음 만들 때도, 수정할 때도 이 순서는 바뀌지 않는다.
- 파일 내용을 수정하거나 새 파일을 만들면 **꼭 저장하고 `git add` 하기!!!**
- `git pull origin main`: GitHub에서 수정한 내용을 내 컴퓨터(VS Code)로 가져와 볼 수 있게 한다.
- 앞으로 **매일 배운 내용은 commit하고 push해서 GitHub에 올린다.**

## 11. Git Bash를 쓰는 이유

- 맥·리눅스 환경의 터미널 명령어는 윈도우 PowerShell의 명령어와 많이 다르다. Git Bash를 쓰면 윈도우에서도 맥·리눅스와 같은 명령어를 쓸 수 있다.
- 실무에서는 Git Bash(맥·리눅스식) 명령어를 사용하는 경우가 더 많고 여기에 익숙해지는 것이 맞기 때문에, 수업도 Git Bash로 진행한다.

## 12. 이해가 안 됐던 부분 정리: Git 초기 설정

수업 중 초기 설정들이 잘 이해되지 않아서, 따로 물어보고 정리한 내용이다.

### [git config --global 설정]

```bash
git config --global user.name "redcup753"
git config --global user.email "이메일"
git config --global init.defaultBranch main
git config --global pull.rebase false
```

- `--global`은 **이 컴퓨터, 이 Windows 계정 전체**에 적용된다.
- 설정은 `C:\Users\user\.gitconfig` 파일에 저장된다.
- 새 폴더를 만들어도 다시 할 필요가 없다. **처음 한 번만** 하면 된다.
- 다시 해야 하는 경우:
  - 다른 컴퓨터를 쓸 때
  - 같은 컴퓨터의 다른 Windows 계정을 쓸 때
- 특정 저장소에서만 다르게 쓰고 싶으면, 그 폴더 안에서 `--global` 없이 설정한다.
- 확인 명령: `git config --global --list`

| 설정 | 의미 | 미리 하는 이유 |
|---|---|---|
| `user.name`, `user.email` | 커밋에 남는 내 이름과 이메일 | 없으면 커밋 자체가 안 됨 |
| `init.defaultBranch main` | 새 저장소의 첫 브랜치 이름을 main으로 | GitHub와 이름을 맞추기 위해 |
| `pull.rebase false` | pull할 때 merge 방식으로 합치기 | 나중에 갈라졌을 때 pull이 멈추지 않게 |

### [git init]

- "이 폴더를 이제부터 Git으로 기록하겠다"고 시작하는 명령이다.
- 실행하면 폴더 안에 숨김 폴더 `.git`이 생긴다. 여기에 모든 기록이 저장된다.
- 그 순간부터 Git이 이 폴더를 지켜본다.
- 프롬프트 끝에 `(main)`이 붙으면 Git이 관리하는 폴더라는 표시다.
- 폴더마다 처음 한 번만 하면 된다.
- ⚠️ `.git` 폴더를 지우면 **커밋 기록이 모두 사라진다.**
- ⚠️ sesac 같은 **상위 폴더에서는 하지 않는다.** 꼭 프로젝트 폴더 안에서 해야 한다.

**새 프로젝트를 시작하는 두 가지 방법**

| 시작 방법 | 할 일 |
|---|---|
| 내 컴퓨터에서 새 폴더부터 만들 때 | `git init` |
| GitHub에서 저장소를 먼저 만들었을 때 | `git clone 주소` (.git이 같이 따라오므로 git init 필요 없음) |

### [브랜치와 main]

**공책 비유**

- 커밋 = 일기 한 편
- 브랜치 = 일기를 쓰는 공책
- 브랜치 이름 = 공책 표지의 이름표

**기본 브랜치 이름**

- `git init`을 하면 첫 공책이 자동으로 생기고, 거기에 붙는 이름이 기본 브랜치 이름이다.
- Git의 원래 기본값은 **master**, GitHub의 기본값은 **main**이다.
- 이름이 다르면 `git push origin main`에서 오류가 난다. 그래서 main으로 맞춘다.
- 이 설정은 **앞으로 새로 만드는 저장소에만** 적용된다.

**설정한 기억이 없는데 main이라고 쓰여 있는 이유**

- 실제로는 `git init`보다 설정을 먼저 했다.
- Git을 설치할 때도 기본 이름을 main으로 골라서, 시스템 설정에 이미 들어 있었다.
- 확인 명령: `git config --show-origin --get-all init.defaultBranch`

**⭐ 폴더마다 main은 따로다**

```
📁 sesac                  ← Git 저장소 아님
 ├ 📁 git-practice        → 📒 main (커밋 5개, git init으로 시작)
 └ 📁 AI-ComputerVision-Portfolio_Song-Yeo-Jin-
                          → 📒 main (커밋 4개, git clone으로 받아옴)
```

- 이름만 같은 main이고 **내용은 완전히 별개**다. 서로 섞이지 않는다.

**다른 브랜치를 만드는 이유**

- 원본(main)을 망가뜨리지 않고 **안전하게 실험**하기 위해서다.
- 실험이 성공하면 main에 합치고(merge), 실패하면 그 브랜치만 버리면 된다.
- 새 기능 개발, 버그 수정, 팀 작업에서 쓴다. 혼자 공부할 때는 main 하나로 충분하다.

### [pull.rebase false와 "갈라짐"]

- `git pull` = fetch(원격 커밋 가져오기) + 합치기
- **갈라졌다(diverged)** = 원격과 로컬에 서로 상대방에게 없는 커밋이 각각 생긴 상태다.

```
          ┌─ C   ← 원격에만 있음 (팀원 push, 다른 컴퓨터, GitHub 웹 수정)
A - B ────┤
          └─ D   ← 로컬에만 있음 (내가 커밋)
```

| 상황 | 결과 |
|---|---|
| 원격에만 새 커밋이 있음 | pull하면 앞으로 당기기만 함. 합칠 필요 없음 |
| 로컬에만 새 커밋이 있음 | push만 하면 됨 |
| 양쪽에 각자 새 커밋이 있음 | **갈라짐.** 합쳐야 하고, 이때 이 설정이 쓰임 |

**합치는 두 가지 방법**

- **merge** (false, 지금 설정): 둘을 합친 merge 커밋을 새로 만든다. 이해하기 쉬워서 초보에게 추천한다.
- **rebase** (true): 내 커밋을 원격 커밋 뒤로 옮겨 붙인다. 히스토리는 깔끔하지만 개념이 더 어렵다.

**알아 둘 점**

- 처음에는 갈라질 일이 없다. 나중을 대비해 미리 정해 두는 설정이다.
- 설정이 없으면 갈라졌을 때 `fatal: Need to specify how to reconcile divergent branches` 오류가 나고 pull이 멈춘다.
- 갈라진 상태에서 바로 push하면 **거부(rejected)**된다. 먼저 pull한 뒤 push한다.

### [전체 흐름]

```
1. git config --global ...   → 컴퓨터에 내 정보 등록 (컴퓨터당 처음 한 번)
2. git init / git clone      → 폴더에 기록용 공책 만들기 (폴더마다 한 번)
3. git add / git commit      → 공책에 기록하기 (작업할 때마다)
4. git push                  → GitHub에 올리기
   git pull                  → GitHub의 새 내용 받아오기
```

### [GitHub 연결하고 처음 올리기: 안내 명령어 세 줄]

- git-practice 폴더를 GitHub 저장소와 연결하고 **처음으로 올리는 작업**이다. GitHub에서 빈 저장소를 만들면 화면에 안내해 주는 명령 세 줄이다.
- `git init`으로 시작한 폴더는 아직 GitHub와 아무 연결이 없다. 그래서 이 세 줄로 연결해 준다.
  - `git clone`으로 받아온 포트폴리오 폴더는 처음부터 연결되어 있어서 이 과정이 필요 없었다.

```bash
git remote add origin https://github.com/redcup753-commits/git-practice.git
git branch -M main
git push -u origin main
```

**[첫 번째 줄] git remote add origin 주소 — GitHub 주소 등록(연결)하기**

- "내 폴더와 GitHub 저장소를 연결해 줘"라는 명령이다. 정확히는 **이 주소에 origin이라는 별명을 붙여 등록**하는 것이다.

| 부분 | 뜻 |
|---|---|
| `remote` | 원격 저장소 (인터넷에 있는 GitHub 저장소) |
| `add` | 추가 |
| `origin` | 그 주소에 붙이는 별명 (관례적으로 쓰는 이름) |
| 맨 뒤 주소 | 연결할 GitHub 저장소 주소 |

- 긴 주소를 매번 입력하기 힘드니까 **origin이라는 짧은 별명으로 저장**해 두는 것이다. 그래서 이후에는 `git push origin main`처럼 별명만 쓰면 된다.
- 비유: 휴대폰 연락처에 긴 전화번호를 "엄마"로 저장해 두는 것과 같다.
- ⚠️ 이 명령어는 **주소를 등록만 한다. 실행해도 아무것도 올라가지 않는다.** 실제로 보내는 것은 세 번째 줄의 push다.
- 등록은 **저장소(폴더)마다 따로** 한다.

**[두 번째 줄] git branch -M main — 브랜치 이름을 main으로 맞추기**

- "지금 브랜치 이름을 main으로 바꿔 줘"라는 명령이다. (`-M` = 이름 바꾸기, 강제)
- 혹시 공책(브랜치) 이름이 master로 만들어진 사람도 있으니, GitHub가 안전하게 한 번 더 넣어 주는 명령이다.
- 나는 이미 `init.defaultBranch main` 설정 덕분에 main이었으므로 **실제로는 바뀐 게 없다.** 해도 문제없고, 안 해도 됐던 명령이다.

**[세 번째 줄] git push -u origin main — 첫 업로드 + 짝 기억하기**

- "내 main 공책을 GitHub(origin)의 main으로 올려 줘"라는 명령이다.

| 부분 | 뜻 |
|---|---|
| `push` | 올리기 |
| `origin` | **어디로** 보낼지 = 받는 곳 (첫 번째 줄에서 만든 별명, GitHub 저장소) |
| `main` | **무엇을** 보낼지 = 올릴 브랜치 (내 main 공책) |
| `-u` | "앞으로 이 짝을 기억해 줘"라는 옵션 |

- ⚠️ 헷갈렸던 부분: **origin을 푸시하는 게 아니라, 내 main을 origin으로 푸시하는 것**이다.
- 택배로 비유해서 읽으면 쉽다.

```
git push      origin       main
택배 보내기   받는 주소    보낼 물건
```

  - push → "main 공책을 origin(GitHub) 주소로 보내 줘"
  - pull도 같은 방식으로 읽는다. `git pull origin main` → "origin(GitHub)에 있는 main 공책 내용을 받아와 줘"
- **-u가 중요한 이유**: 처음에 한 번 `-u`를 붙여 두면 Git이 "내 main ↔ GitHub의 main"을 짝으로 기억한다. 그래서 다음부터는 짧게 쓸 수 있다.

```bash
git push    # = git push origin main
git pull    # = git pull origin main
```

**정리**

| 명령 | 의미 | 몇 번? |
|---|---|---|
| `git remote add origin 주소` | 폴더와 GitHub 연결 (별명: origin) | 처음 한 번 |
| `git branch -M main` | 브랜치 이름을 main으로 맞추기 | 처음 한 번 (이번엔 이미 main이었음) |
| `git push -u origin main` | 첫 업로드 + 짝 기억하기 | 처음 한 번 |
| `git push` | 이후 업로드 | 작업할 때마다 |

- 연결 확인 명령: `git remote -v` → 등록한 주소가 보이면 연결된 것이다.
- 지금 git-practice 폴더는 origin → github.com/redcup753-commits/git-practice.git으로 잘 연결되어 있는 것을 확인했다.

**origin 말고 다른 이름을 붙여도 될까?**

- **된다.** origin은 규칙이 아니라 모두가 쓰는 **관례적인 이름**일 뿐이다.

```bash
git remote add github https://github.com/redcup753-commits/git-practice.git
git push github main
```

- 이렇게 다른 이름(예: github)을 붙였다면, push·pull할 때도 origin 자리에 **그 이름을 똑같이** 써야 한다.
- 그래도 **origin을 쓰는 것이 좋다.**
  - 수업 자료, 검색 결과, 다른 사람의 코드가 모두 origin을 기준으로 쓰여 있어서, 이름이 다르면 따라 하다가 헷갈린다.
  - `git clone`으로 받은 저장소는 자동으로 origin이라는 이름이 붙는다.
- 다른 이름을 쓰는 경우는 보통 **원격 저장소가 두 개 이상일 때**다. (예: 남의 저장소를 복사해 와서 내 것은 `origin`, 원래 주인 것은 `upstream`으로 구분)
- 이름 바꾸기: `git remote rename 옛이름 새이름`

### [git init은 언제 하고, git clone으로 가져온 폴더는 왜 안 해도 될까?]

- 폴더에서 `git init`을 한 번 실행하면, **그 순간부터 Git이 이 폴더를 지켜보기 시작한다.**
- `git init`은 새 폴더마다가 아니라 **새 프로젝트를 시작할 때마다** 한다. Git으로 기록하고 싶은 프로젝트 폴더에서 딱 한 번만 하면 된다.
  - 이미 `git init`한 폴더 안에 하위 폴더를 만들 때는 다시 하지 않는다. 바깥 폴더의 `.git`이 하위 폴더까지 함께 지켜보기 때문이다.
  - sesac 같은 상위 폴더에서도 하지 않는다.
- `git clone`으로 가져온 폴더는 **git init이 필요 없다.** clone하면 `.git`까지 통째로 따라오고 origin 연결도 이미 되어 있어서, init도 remote add도 하지 않는다.

**clone과 pull은 다른 명령어다**

| 명령 | 언제 | 하는 일 |
|---|---|---|
| `git clone 주소` | 내 컴퓨터에 그 저장소가 **아직 없을 때** (처음 한 번) | GitHub 저장소를 폴더째 통째로 복사해 옴 |
| `git pull` | 이미 연결된 저장소가 **내 컴퓨터에 있을 때** (필요할 때마다) | GitHub에 새로 생긴 내용만 받아와서 합침 |

- 비유: clone은 공책을 처음 통째로 복사해 오는 것이고, pull은 이미 가진 공책에 새로 쓰인 페이지만 받아오는 것이다.
- 그래서 "pull해서 clone으로 가져왔다"가 아니라 "**clone으로 가져왔다**"가 맞다.
