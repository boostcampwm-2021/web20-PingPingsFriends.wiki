### 브랜치전략

- 우리의 flow는 알고보니 GitLab Flow 였다...

매주 목요일 배포 버전을 테스트하고 master 브랜치에 pr 후 merge

1. 각 팀원은 repository를 fork를 한다.
2. upstream master에서 production branch를 생성한다.
3. fork된 레포에서 본인 이 개발할 feature branch를 생성한다.
4. 개발이 완료되면 upstream master branch에 Pull request를 보낸다.
5. 코드리뷰 및 pr 검토가 완료되면 merge를 수행한다.
6. upstream master와 origin master를 동기화한다.
7. 2-5를  반복한다.
8. 매주 목요일 스프린트가 종료되면 테스트를 거쳐 upstream master에서 production branch에 stash merge 후 배포한다.