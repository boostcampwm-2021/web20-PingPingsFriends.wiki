### 네이밍 컨벤션

- 클래스
    - ClassName
- 변수명
    - camelCase
- 함수명
    - camelCase
- 디렉토리명/파일명
    - 일반적으로 소문자
    - 컴포넌트에 해당하면 파스칼케이스
- 상수명 : 문자는 모두 대문자, 띄어쓰기는 언더스코어 ex) COLOR_RED
- Prettier

### TypeScript

배열 : `Array<string>` || `string[]`

```tsx
const dataList: Array<string> = ['asdfff','dff']
const dataList: string[] = ['asdfff','dff'] // 이걸로~
```

[Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)

- 타입이나 인터페이스는 파스칼케이스

styled-component

- 네이밍 컨밴션 `StyledComponentDiv` : 컴포넌트명과 실제 html 태그명을 붙여서 쓴다


DB 컨벤션

---

SQL 키워드 예약어는 대문자로 작성

테이블명, 컬럼명 등은 소문자로.