# git, github 기초 설명 

### git의 개요

git 은 버전을 관리 해주는 소프트웨어 입니다.

개요, 뭐 이런거는 굳이 지금 공부 할 필요는 없으며,

단순하게 DVCS (Distributed Version Control Systems) 분산 버전 관리, 

스냅샷으로 이루어진 포인트로 분산하여 버전 관리 하는 소프트웨어 입니다.


<br>

### 그럼 github는 뭔가요?

git 은 버전 관리 하는 소프트웨어, 이러한 git 을 원격서버에 저장할 수 있게 제공하는 서비스를 말합니다

github 말고도 gitlab, bitbucket. 등등 

github가 마이크로소프트로 넘어가면서 유료였던 서비스 또는 불편했던 부분을 개선하고 무료화 실시 하는 시점으로 인기가 많아 졌습니다.




#### 여기서는 자세한 내용을 다루지 않습니다.

궁금하시다면 아래 공식 문서 또는 제 개인 블로그 내용을 참고 해주세요.

[git 공식사이트 바로가기](https://git-scm.com)

[baekCo 블로그 - git 정리 사항 바로가기](https://c11.kr/baekCo-git)









<br>


## git 기초 명령어

git 명령어는 앞에 git 이라는 키워드가 붙는다.

git clone [url] : 기존 원격 저장소 복제

git branch [브랜치명] : 브랜치 생성 / 브랜치명이 없으면 브랜치 목록 확인

git checkout [옵션] [브랜치명]:  브랜치 이동

git push : 원격 저장소에 변경 내용을 반영

git pull : 원격 저장소에 내용을 가져옴

git merge [브랜치명] : 해당 브랜치 와 병합

git add [옵션] : 변경 내용을 스테이지에 올림

git commit [옵션] '커밋메세지' : 스테이지에 올라간 것을 스냅샷을 찍고 내용인 커밋메세지를 작성


<br>


### 아주 아주 기초적인 사용법

본인의 PC에서 터미널을 열어줍니다.

(기본적인 터미널 명령어는 아셔야 합니다)

- 먼저 git 소프트웨어를 설치를 해줍니다. https://git-scm.com/downloads
- git 설치가 되었다고 가정하고 아래와 같이 진행합니다.


방과 후 스터디 팀 git 브랜치 전략과 동일한 내용 [git 브랜치 전략 바로가기](https://github.com/after-study-2020/basic-study/wiki/git-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%84%EB%9E%B5)

1. 원격저장소의 내용들을 저장할 위치로 이동해줍니다.

   `git clone https://github.com/after-study-2020/basic-study.git`  본인 pc로 저장소 복사

   github에 있던 파일들이 보여야 합니다.

2. 개인 브랜치를 만듭니다.

   `git branch 브랜치명(영문)`

   예) git branch study

   라고 한다면 git branch 로 브랜치를 확인하면 master 와 study 브랜치가 있어야 합니다.

3. 만든 개인 브랜치로 이동합니다.

   `git checkout 브랜치명`

4. 개인 브랜치로 이동했으니 해당 주차에서 본인 이름으로 된 폴더를 생성해서 작성해주세요.

5. 작업물을 개인 브랜치에서 개인 브랜치로 올려주세요.

   예) index.js 라는 파일을 생성하고 작업을 했다면 (현재 개인 브랜치로 checkout 된상태)

   `git add index.js` (디렉토리 루트가 같다고 가정) 파일을 git 스테이지에 추가 합니다.

   `git commit -m '커밋내용작성'` 커밋 내용을 작성합니다.

   중요, `git push origin 개인브랜치명` 으로 push 해주세요.

   **절대 git push origin master 하시면 안됩니다.**

6. 공부&작성이 완료가 된다면 제가 확인 후 최종 피드백과 함께 master 브랜치로 Pull request 하는법을 알려드리겠습니다.



