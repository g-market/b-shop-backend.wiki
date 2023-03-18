# 1. 소개

> 가비아 굿즈를 소개하면서 상품, 주문을 관리할 수 있는 API 서버를 제작한다

간단한 소개

---
# 2. 프로젝트 일정

[![2023-02-07.png](https://i.postimg.cc/zftFV1Wn/2023-02-07.png)](https://postimg.cc/d7Cyxp51)

**프로젝트 완료 예상 : 2023-03-13**

|작업|시작일|종료일|
|------|---|---|
|백엔드 개발|2023-02-01|2023-02-22|
|프론트엔드 개발|2023-02-13|2023-03-03|
|테스트 및 버그픽스|2023-03-06|2023-03-13|

- <details>
  <summary>계획_previous</summary>
  <div markdown="1">

- 2023-02-01
![2023-02-01.png](https://i.postimg.cc/KYcxftLp/2023-02-01.png)

  </div>

  <div markdown="1">
![2023-02-01.png](https://i.postimg.cc/7Yc2pYXN/2023-02-01.png)

**프로젝트 완료 예상 : 2023-03-13**

|작업|시작일|종료일|
|------|---|---|
|백엔드 개발|2023-02-01|2023-02-22|
|프론트엔드 개발|2023-02-13|2023-03-03|
|테스트 및 버그픽스|2023-03-06|2023-03-13|
  </div>
  </details>

# 3. 설계 문서

- [요구사항 명세서](https://docs.google.com/spreadsheets/d/1D3msOqFlDn56cpEK7gpjG3vZ0YlrxhClL3Rwe2XgfOg/edit#gid=283869447)
- [기능 명세서(Process flowchart)](https://mentoring-gitlab.gabia.com/mentee/mentee_2023.01/team/gabia_b_shop_backend/-/wikis/%EA%B8%B0%EB%8A%A5%EB%AA%85%EC%84%B8%EC%84%9C(Process-flow-chart))
- [ERD](https://mentoring-gitlab.gabia.com/mentee/mentee_2023.01/team/gabia_b_shop_backend/-/wikis/ERD)
- [시스템 아키택처 설계](https://mentoring-gitlab.gabia.com/mentee/mentee_2023.01/team/gabia_b_shop_backend/-/wikis/%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%95%84%ED%82%A4%ED%83%9D%EC%B2%98-%EC%84%A4%EA%B3%84)
- [API documentation](https://documenter.getpostman.com/view/25518655/2s935isRVY#638ca835-f292-4360-afa2-a9d38a5ccd7f)
- [화면 설계](https://mentoring-gitlab.gabia.com/mentee/mentee_2023.01/team/gabia_b_shop_backend/-/wikis/%ED%99%94%EB%A9%B4-Wireframe)

# 4. TODO  

## 01.31(화)
- minio를 사용하는 이유에 대해 좀 더 생각해보기
- 장바구니 기능 `redis`를 사용해야 하는 이유에 대해 생각해보기  
~~- 코드 컨벤션 기술 선정(`Done`)~~
    - `spotless` -> `checkstyle`
- 코드 커버리지를 적용할지 의논
~~- 프로젝트 일정 업데이트~~

## 02.07(수)
- `CD` workflow 구현
- 서버 인프라 구성
- `Exception handling` 방법 고민
- `layered architecture` 조사

## 숙제
- [아이템 데이터 넣기](https://mentoring-gitlab.gabia.com/mentee/mentee_2023.01/team/g-market/gabia_b_shop_backend/-/wikis/%EC%88%99%EC%A0%9C)