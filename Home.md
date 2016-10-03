--------src-----------
controller 패키지
-DoLogin.java : 로그인 페이지의 form을 처리한다. id와 password를 입력받아 login함수를 호출한다.
-DoRegister.java : 회원가입 페이지의 form을 처리한다. 입력받은 정보를 addCustomer함수를 호출하여 회원정보를 저장한다.
-Home.java : index에서 어느 링크를 눌렀는가에 따라 login 혹은 register로 포워딩한다.
model 패키지
-Customer.java : 회원정보를 저장하는 클래스
service패키지
-CustomerService.java : 회원정보에 접근, 추가, 검색하는 함수를 구현해놓은 클래스

--------WebContent--------
view 폴더
-error.jsp : 에러페이지
-loginFail.jsp : 로그인에 실패했을 때 나오는 페이지
-loginForm.jsp : 로그인 페이지 id, password를 입력받는 화면이 나타난다.
-loginSuccess.jsp : 로그인에 성공했을 때 나오는 페이지
-registerForm.jsp : 회원가입 페이지, id, password, name, gender, email을 입력받는 화면이 나타난다.
-registerSuccess.jsp : 가입에 성공했을 때 나오는 페이지
WEB-INF 폴더
-index.jsp : 메인 페이지, 로그인페이지와 회원가입페이지로 이동하는 링크가 있다.

