# 🎈 피어세션 기술 공유 - 2주차
![](https://i.imgur.com/huoAGhT.png)

**Web20 - 핑핑이 친구들**
<br/>
## 🧽 간단 프로젝트 소개
    
동물에 과몰입한 집사들의 SNS, [핑핑이 친구들](https://github.com/boostcampwm-2021/web20-PingPingsFriends)입니다
<br/>
<br/>
# 이번주 개발과정 공유

 개발 과정에 있어서 고민하거나 실패한 경험에 대해 공유해 드리려고 합니다.
<br/>
<br/>
## 🧽 기술 스택 선정: Nest JS를 사용하게 된 이유

<img align="right" src="https://i.imgur.com/d6itFeI.png" width="100" height = "100" />

- 스프링과 비슷해서..
-> 정해져있는 구조를 사용하기 때문에 팀원 간의 의사결정 리소스 감소

![](https://i.imgur.com/1OYQedb.png)
<br />
<`nest g resource users` 결과>
- typescript랑 잘 맞아서
-> 내부 모듈이 typeScript로 작성되어있어서 Type 추론이 수월하다.
- 문서화가 잘되어 있음
-> https://docs.nestjs.kr/

<br/><br/>

## 🧽 브랜치 전략 실패와 고민 (feat. git tag)


### 실패 

- 최종 배포 branch인 main브랜치에 히스토리를 깔끔하게 하고 싶었음
  기록에 배포 버전만 남기기 ex)week1
- 개발 branch인 dev브랜치에서 main브랜치로 squash merge를 시도함
- 처음 squash merge이후 두번째 squash merge를 할때 conflict가 발생함
- 이유 추론: squash merge할때 같은 내용이더라도 commit id가 다르기 때문에
  다른 커밋으로 인식되어 conflict가 발생

![img](https://i.imgur.com/PIYDUP3.png)

<br/>

### 해결

- 히스토리가 꼭 깔끔해져야 하는가?  -> NO PR기록이 남는 것도 좋은 선택임
- 배포 버전을 지정하는 다른 방법 -> git tag
  Git의 태그는 Lightweight 태그와 Annotated 태그로 두 종류가 있으며,
  Lightweight는 특정 커밋의 포인터 역할, Annotated는 해당 커밋 정보를 넣을 수 있다.
  [참고 링크 - git tag](https://git-scm.com/book/ko/v2/Git%EC%9D%98-%EA%B8%B0%EC%B4%88-%ED%83%9C%EA%B7%B8)
<br/>

### 최종 전략 
<img src="https://i.imgur.com/lot87AC.png" width="600"/>

- 매주 목요일 배포 버전을 테스트하고 master 브랜치에 merge
- 각 주차 별로 master에 pr시 week1 처럼 커밋에 Lightweight 태그를 붙인다.

1. 각 팀원은 repository를 fork를 한다.
2. upstream master에서 dev branch를 생성한다.
3. fork된 레포에서 본인 이 개발할 feature branch를 생성한다.
4. 개발이 완료되면 upstream dev branch에 Pull request를 보낸다.
5. 코드리뷰 및 pr 검토가 완료되면 merge를 수행한다.
6. upstream dev와 origin dev를 동기화한다.
7. 3-6을  반복한다.
8. 매주 목요일 스프린트가 종료되면 테스트를 거쳐 upstream dev에서 master branch에 merge 후 배포한다.

<br/><br/>
 
## 🧽 EERD 설계
- ERD 설계중 EERD 회원 아이디 PK vs auto increments에 대해 고민하게 됨
    - 서비스의 기획 및 규칙에 따라 다르게 선택 할 수 있다.
    - DB유연성을 고려했을 때  auto Increments로 생성하는 것이 더 좋아보임
    - 유저의 히스토리를 남길 것인가? 를 고민하여 설계해야함
    - AI로 생성했을때 insert성능이 더 좋다 → 스트링으로 생성할경우 b+Tree가 재정렬됨
    - 분산환경에서는 AI대신 UUID로 설정하는게 좋아보인다.

<br/><br/>


## 🧽 멘토 피드백 사항 , 기술적 도전목록에 대한설명
- 직전 기수 선배님인 멘토님을 만나서 즐겁게 멘토링중 
- 우리가 리스트업한 기술적 도전목록중 추천을 받아서 집중하기로함
    - docker를 이용한 배포 자동화 CI/CD
    - 대용량 데이터 다루기,  쿼리 성능 최적화 , 데이터 베이스 안정성 개선
    - 모든 피처에 대해 제 때에 테스트 코드 작성
    - 프론트 렌더링 성능 최적화
        - 깜빡임 없는 SPA, 비동기 fetch
            - first meaningful paint
        - 서버에 무리가 가지않는 무한스크롤 + fetch 최적화

<br/><br/>


## 🧽 Docker 와 배포

<img align="right" src="https://i.imgur.com/TftDyKS.png" width="300"/>

<br/>
<br/>

- 왜 docker를 선택했나?
    우리는 사실 도커에 대해 아무것도 몰랐다. ~~(사실 지금도 잘 모른다.)~~ 
    주변에서 하도 docker docker 하니, "도대체 도커가 뭘까? 뭐길래 다들 docker를 쓰는 거야?" 라는 호기심으로 공부를 하기 시작했고, docker의 매력을 느끼게 되어 선택하게 되었다.
- 사용해보니 편했다.
    docker를 써보니 환경을 쉽게 통일할 수 있었고, 실행을 하기 위해 필요한 라이브러리들을 직접 다운 받지 않고 컨테이너를 실행시키기만 하면 정확히 동일한 환경을 재현할 수 있었다.
<br/><br/>
### 배포 흐름

배포 과정과 흐름에 대한 이야기 + DB 인스턴스 생성 -> 도커와 볼륨, 우리가 생각한 아키텍쳐 흐름


![](https://i.imgur.com/HvJMKSt.png)


<br/><br/>

## 🧽 협업방식과 비키니시티 주민들
![](https://i.imgur.com/osZSgiK.png)

**저희와 함께 하고싶다면 비키니시티 주민이 되세요!**

<br/><br/>


# 끝..
**들어주셔서 감사합니다 🧽**

![](https://i.imgur.com/fHzrbLq.gif)