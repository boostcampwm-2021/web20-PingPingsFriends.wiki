query builder를 사용하면서, addSelect가 제대로 적용 안 되는 버그를 발견함

쿼리에는 addSelect 부분이 제대로 날라가지만, 값을 받아올 때는 제대로 받아오지 못함.


## 해결방법
### 1. entity에 가상 칼럼 추가

![image](https://user-images.githubusercontent.com/58130501/142909809-b8189d9f-f912-4696-af43-afcd02d5757f.png)

![image](https://user-images.githubusercontent.com/58130501/142909889-cc8f9351-1f74-43c3-8d33-5c46f9d3b615.png)

![image](https://user-images.githubusercontent.com/58130501/142910063-c80e9ef1-5bb9-43f8-a155-55a9dc83880a.png)

단 이 경우, synchronize: true할 경우, 데이터베이스 초기화됨.

또한, 자신 table의 컬럼을 선택할 수 없음..

데이터베이스 초기화되지 않으려면 readonly: true를 추가해주면 되는데, deprecated임.

<br/>
<br/>

### 2. getMany() 대신 getRawMany() 사용

![image](https://user-images.githubusercontent.com/58130501/142908683-e6dbcf57-0eb9-4f1c-8bb5-9a54ad25a13b.png)

![image](https://user-images.githubusercontent.com/58130501/142908899-269970e6-acc2-4fe5-9400-814e649bca13.png)

select문을 이용하여 자신 table의 이름 변경 가능, 서브쿼리나 함수를 사용한 값의 컬럼명도 변경 가능
제일 좋아보임

<br/>
<br/>

### 3. 날쿼리

![image](https://user-images.githubusercontent.com/58130501/142908305-b049fb00-56bf-47f1-8fd1-22f759ca7f2e.png)

짜기 쉬움, 대신 다른 코드 형식에서 벗어남.

<br/>
<br/>

참고 자료
---
https://github.com/typeorm/typeorm/issues/1822
