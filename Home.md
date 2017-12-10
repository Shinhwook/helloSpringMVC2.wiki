## ### # # Welcome to the helloSpringMVC2 wiki!


1) 본인이 지금까지 수강한 교과목을 MySQL DB에 저장한다. 

public Course mapRow(ResultSet rs, int rowNum) throws SQLException {

		Course course = new Course();

		course.setYear(rs.getInt("year"));
		course.setSemester(rs.getInt("semester"));
		course.setSubjectCode(rs.getString("subjectCode"));
		course.setSubject(rs.getString("subject"));
		course.setClassification(rs.getString("classification"));
		course.setGrade(rs.getInt("grade"));
		return course;

Mysql로 기본 데이터값을 동일하게 설정해주고 이클립스에서도 같은 설정해주어야 서로 error가 없이 동일한 데이터를 주고 받는다.
특히 프리미어키를 입력 할때 정확 하게 알고 기입해야 하면 여기는 과목 코드가 프리미어 키가 된다. 또한 로그인과 관리를 위해서 
유저정보와 관리자 정보도 username 을 프리미어키로 정해서 설정해야 한다.  
	

2) 웹페이지 접속시 인증 유무를 체크한다. 인증된 경우, 아래 3)번 작업을 수행하고 미인증시 인 증을 위한 로그인 폼(username, password)을 출력한다.

접속시 인증 유무를 확인하기 위해서는 sercutity-context.xml 여기서 홈페이지에 들어가는  
<security:intercept-url pattern="/" access="isAuthenticated()" />  값을 회원정보가 입력되면 들어가게
설정해야 한다 .  LoginController 에서 로그인에 관련된 정보를 넣고 error 메세지나 Logout 값을 이 model의 속성값으로 
집어 넣어 적용하면 login 되면 값이 출력 하게 된다.   

 
3) ① 학기별 이수 학점 조회 ② 이수 구분별 학점 조회 ③ 수강 신청하기 ④ 수강 신청 조회 메 뉴가 나온다 
 
helloSpringMVC2/  <-  로그인 하면 다음으로  이 값으로 인해서 학점관리홈페이지로 이동하게 된다.
@RequestMapping(value = "/", method = RequestMethod.GET)
	public String showhome(Locale locale, Model model) {
		return "home";
	}
여기서 홈페이지가 시작 할수 있게 구성한다. 또한 여기서 로그아웃 이라는 값을 출력해서 만들면 위에 4개 
항목과 같이 출력 한다.  
 
① 학년/학기별 이수 총 학점을 보여준다. 
public List<Course> getCoursesDetail(int year, int semester) {
		String sqlStatement = "select * from courses where year=? and semester=?";
		return jdbcTemplateObject.query(sqlStatement, new Object[] { year, semester }, new CourseMapper());
	}
각각 학년과 학기 별 총 학점을 보여주기위해서는 int year,int semester를 선택해서 
sql  문장으로 들어와서 더해주며  jsp 파일로 보여주면 된다. 


② 이수 구분별 학점내역을 보여준다. 
/* <h2>이수 구분별 학점 조회</h2>	<hr>
	<table border="1">
		<thead>
			<tr>
				<td>교필</td>
				<td>핵교</td>
				<td>전지</td>
				<td>전기</td>
				<td>전선</td>
				<td>총학점</td>
			</tr>
		</thead>
		<tr>
			<td><c:out value="${grades.get('교필')}"></c:out></td>
			<td><c:out value="${grades.get('핵교')}"></c:out></td>	
			<td><c:out value="${grades.get('전지')}"></c:out></td>
			<td><c:out value="${grades.get('전기')}"></c:out></td>
			<td><c:out value="${grades.get('전선')}"></c:out></td>
			<td><c:out value="${grades.get('총학점')}"></c:out></td>
		</tr>*/
③ ‘수강 신청하기’ 메뉴를 만들어 2018년 1학기에 신청할 예상 교과목을 입력받은 후, DB 에 저장한다.  
<sf:form method="post"	action="${pageContext.request.contextPath}/enrolment"modelAttribute="course">
		<table class="formtable">
			<tr>	<td class="label">년도 :</td>
			<td><sf:input class="control" path="year" type="text"value="2017" /><br />
이런식으로 각각 년도와 각가의입력을 바꾼후 수정해주면 각각의 입력값으로 된다. 
④ ‘수강 신청 조회” 메뉴를 통해 2018년 1학기 신청 내역을 조회한다. 
public String detailView2017_1(Model model) {
		List<Course> courses = courseService.getDetail(2013, 1);
		model.addAttribute("courses", courses);
		return "detailView";
}각각의 해당년도와 학기를 설정해주고 보여주는 값을 설정해서 하나씩 링크 를  클릭할시에 mapping 하여 값을 설정하여 화면에 보여준다.