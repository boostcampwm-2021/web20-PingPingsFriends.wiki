# 깃 브랜치 전략

- 매주 목요일 배포 버전을 테스트하고 master 브랜치에 pr 후 merge
- 각 주차 별로 master에 pr시 week1 처럼 커밋에 Lightweight 태그를 붙인다.
- [참고 링크 - git tag](https://git-scm.com/book/ko/v2/Git%EC%9D%98-%EA%B8%B0%EC%B4%88-%ED%83%9C%EA%B7%B8)

1. 각 팀원은 repository를 fork를 한다.
2. upstream master에서 dev branch를 생성한다.
3. fork된 레포에서 본인 이 개발할 feature branch를 생성한다.
4. 개발이 완료되면 upstream dev branch에 Pull request를 보낸다.
5. 코드리뷰 및 pr 검토가 완료되면 merge를 수행한다.
6. upstream dev와 origin dev를 동기화한다.
7. 2-5를  반복한다.
8. 매주 목요일 스프린트가 종료되면 테스트를 거쳐 upstream dev에서 master branch에 merge 후 배포한다.