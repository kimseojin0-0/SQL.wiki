## **모든 데이터 가져오기**

 `SELECT *`

 `FROM 테이블명`


 예제: https://www.hackerrank.com/challenges/select-all-sql/problem?isFullScreen=true 


 Q: Query all columns (attributes) for every row in the CITY table.


 The CITY table is described as follows:


![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbakIh5%2FbtskAGVlicn%2FKusz7QQO27ulAIUlSkwFL1%2Fimg.jpg)

 A: 

  `SELECT *`

  `FROM city`


 !! 가독을 위해 명령어는 대문자로, 테이블명이나 칼럼명은 소문자로 써준다.



## **특정 칼럼의 데이터 가져오기**


`SELECT 칼럼명1, 칼럼명2, ...`

`FROM 테이블명`


예제: https://www.hackerrank.com/challenges/weather-observation-station-1/problem?isFullScreen=true


Q: Query a list of CITY and STATE from the STATION table.


The STATION table is described as follows:

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbELhoV%2FbtskAG2T1Ej%2FLubPNn5YvdiLVRNsiKYRjk%2Fimg.jpg)


A:

`SELECT city, state`

`FROM station`






## **데이터 샘플만 간단히 확인할 때**


`SELECT * 또는 칼럼명`

`FROM 테이블명`

`LIMIT 10`


  - 10개만 뽑아오는 경우


