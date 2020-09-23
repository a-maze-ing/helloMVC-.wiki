# Java
> Model

Customer.java
* 홈페이지 회원들의 정보(id, password, name, gender, email)를 멤버변수로 가지는 클래스 
* getter,setter,생성자에 대한 코드를 lombok 라이브러리를 이용해 @getter,@setter,@AllArgsConstructor 로 씀
> service

CustomerService.java
* 회원들의 홈페이지 이용을 도울 수 있는 로직들을 담음
* DB처럼 회원들을 관리하기위한 Map<String,customer> 
* _addCustomer(Customer customer)_로 HashMap에 회원의 <id,customer> 저장
* _findCustomer(String id)_로 회원이 맞는지 아닌지 확인하고 회원을 찾음
* _login(String id,String password)_로 Customer 객체를 하나 만들고 회원들중 loginform.jsp에서 입력한 id의 회원이 있는지, 있다면 입력한 id와 password가 일치하는지 확인하고 맞으면 customer 객체 리턴, 없거나 틀리면 null 리턴
> controller

DoLogin.java
* /dologin page
* request의 값으로 id,password를 받음
* CustomerService의 login()을 이용해 로그인이 가능한지 확인하고 customer 객체가 리턴된다면 로그인 성공 페이지로, null 값이 리턴된다면 실패 페이지로 지정
* 그 후 지정된 페이지로 이동

DoRegister.java
* /doRegister page
* 회원가입할 id,password,name,gender,email를 request로 받음
* 그 정보들로 회원가입을 함(addCustomer)
* id, password, name, gender, email이 모두 입력 되었다면 회원가입 성공 페이지로 그렇지않다면 회원가입 실패 페이지로 지정
* 그 후 지정된 페이지로 이동

Home.java
* /home page
* index.jsp에서 login을 눌렀는지 register를 눌렀는지 값을 받음
* login을 눌렀다면 loginform 페이지로 register를 눌렀다면 registerform 페이지로 지정 그것도 아니라면 error 페이지로 지정
* 그 후 지정된 페이지로 이동


***

# JSP
> view

error.jsp
* This is an error page.라는 문구가 뜨는 에러페이지
* try again을 누르면 index.jsp로 이동

loginFail.jsp
* 로그인을 시도한 id가 존재하지않는다고 뜨며
* go to home page를 누르면 index.jsp로 이동

loginForm.jsp
* id와 password를 입력할 수 있는 로그인 폼이 뜨는 페이지

loginSuccess.jsp
* 로그인한 회원의 이름과 함께 로그인이 성공했다고 뜨는 페이지
* go to home page를 누르면 index.jsp로 이동

registerform.jsp
* id,password,name,email을 입력할 수 있는 회원가입 폼이 뜨는 페이지
* gender는 입력방식이 아닌 라디오 버튼으로 선택

registerSuccess.jsp
* 회원가입시 입력한 정보들과 함께 회원가입에 성공했다고 뜨는 페이지
* go to home page를 누르면 index.jsp로 이동

