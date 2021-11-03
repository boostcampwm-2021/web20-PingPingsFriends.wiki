### 커밋 컨벤션

[Udacity Nanodegree Style Guide](https://udacity.github.io/git-styleguide/)

- 이슈 넘버는 제목에도 포함
- 제목과 내용은 한글로
    
    ```bash
    type: [#issueNumber] 주제
    
    커밋 내용
    
    footer
    Closes/Resolves: #issueNumber
    ```
- 커밋 전에 포메팅 확인
    
    ```bash
    // 모든 파일 포메팅 cli
    prettier --write .
    
    // prettier 전역으로 깔리지 않았을때
    ./node_modules/.bin/prettier --write .env
    ```


### PR 컨벤션

[Creating a pull request template for your repository - GitHub Docs](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository#adding-a-pull-request-template)

- 제목 : [W1][D1][nickname] 작업
- 작업 내역
- 고민 및 해결
- (필요시) 데모 이미지
- PR template 지정


```
// pull_request_template.md

title : [W1][D3][징징이] 버튼 작업 완료

### 작업 내역
---
- [ ] 로그인 기능 추가

### 고민 및 해결
---


### (필요시) 데모 이미지
---
```