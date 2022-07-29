# 사용방법

+ 화면 파라미터 입력 및 조회방식
  + 실행 시 보이는 첫 화면에서 종목코드, 시작일자, 종료일자를 입력합니다.

![image](https://user-images.githubusercontent.com/49933934/181859221-de7b4f70-d05e-40be-a745-1d7ae09ab595.png)

  + 검색버튼을 클릭하면 해당 종목의 가격정보가 조회됩니다.

![image](https://user-images.githubusercontent.com/49933934/181859268-4267f011-1bdf-423b-b53b-72c08f28a913.png)

+ RestApi 방식
  + postman 이나 빈 웹 브라우저를 화면에 띄우고 해당 url을 입력 형식에 맞게 입력합니다.
    + http://localhost:8080/stock/{종목코드}/{시작일자}/{종료일자}
    + http://localhost:8080/stock/TSLA/20200203/20201231

![image](https://user-images.githubusercontent.com/49933934/181859408-e4d98c0d-84f9-42cc-a0a0-da635c3b5e10.png)

  + send 버튼(postman) 이나 엔터(웹브라우저) 를 클릭하면 결과가 조회됩니다.

![image](https://user-images.githubusercontent.com/49933934/181859492-5d3defc5-8b70-4989-be6c-4f6f4753ae05.png)

![image](https://user-images.githubusercontent.com/49933934/181859888-a063c7ca-f53c-434c-ac65-c44f8e1308cc.png)

