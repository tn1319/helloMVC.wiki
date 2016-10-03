controller 패키지
* DoLogin.java : 로그인 페이지의 form을 처리한다. id와 password를 입력받아 login함수를 호출한다.
* DoRegister.java : 회원가입 페이지의 form을 처리한다. 입력받은 정보를 addCustomer함수를 호출하여 회원정보를 저장한다.
* Home.java : index에서 어느 링크를 눌렀는가에 따라 login 혹은 register로 포워딩한다.

***

model 패키지
* Customer.java : 회원정보를 저장하는 클래스

***

service패키지
* CustomerService.java : 회원정보에 접근, 추가, 검색하는 함수를 구현해놓은 클래스