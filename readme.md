# 🚀 skala-intro: Git & GitHub 기초 실습

교육용 저장소 `skala-intro`에 오신 것을 환영합니다! 👋
이 과정은 Git의 핵심 개념을 이해하고, 협업을 위한 가장 기본적인 워크플로우를 직접 실습해 보기 위해 구성되었습니다.

### ⚠️ 시작 전 주의: 브랜치 이름 통일하기
GitHub의 기본 브랜치는 `main`입니다. 로컬 컴퓨터의 기본 브랜치가 `master`로 되어 있다면 아래 명령어를 실행하여 `main`으로 통일해 주세요.
로컬은 master이고 원격(GitHub)은 main으로 이름이 서로 다르면, 나중에 git push나 git pull을 할 때마다 브랜치 이름을 매번 각각 지정해야 하거나 브랜치 꼬임 현상이 발생합니다. 
```bash
git branch -M main
```
#### 왜 이름이 달라졌을까요?
GitHub의 기본값 변경 (main): 예전에는 GitHub도 기본 브랜치명이 master였습니다. 하지만 인종차별적 용어(Master/Slave)를 배제하자는 IT 업계의 운동에 따라, 2020년 말부터 GitHub은 새 저장소를 만들 때 기본 브랜치 이름을 main으로 변경했습니다.
로컬 Git의 기본값 (master): 내 컴퓨터에 설치하는 Git 프로그램은 구버전이거나 PC 환경 설정에 따라 여전히 최초 기본 브랜치명을 과거의 유산인 master로 생성하는 경우가 많습니다.
이 때문에 처음 저장소를 만들고 연결할 때 양쪽의 이름이 어긋나는 현상이 자주 발생합니다.
#### 어떻게 통일하는 것이 맞을까요?
현재 업계 트렌드와 GitHub의 표준에 맞춰 로컬과 원격 모두 main으로 통일하는 것을 강력히 추천합니다. 교육용 저장소라면 더욱이 main으로 통일해 주는 것이 좋습니다.

##### 방법 A. 로컬 Git의 '기본 브랜치명' 자체를 main으로 영구 변경하기 (가장 추천)
```bash
git config --global init.defaultBranch main
```
##### 방법 B. 이미 master로 만들어진 로컬 브랜치 이름을 main으로 바꾸기
```bash
git branch -M main
```

### 원격 저장소(Remote Repository) 연결 확인하기
```bash
git remote -v
```
