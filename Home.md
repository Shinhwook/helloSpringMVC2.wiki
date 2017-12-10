Welcome to the helloSpringMVC2 wiki!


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
	

2) 웹페이지 접속시 인증 유무를 체크한다. 인증된 경우, 아래 3)번 작업을 수행하고 미인증시 인 증을 위한 로그인 폼(username, password)을 출력한다. 
<body onload='document.f.username.focus();'>
	<h3>Custom Login with Username and Password</h3>

	<c:if test="${not empty logoutMsg}">
		<div style="color: #0000ff"><h3>${logoutMsg}</h3>
		</div>
	</c:if> 



	<form name='f' action="<c:url value="/login"/>" method='POST'>

		<c:if test="${not empty errorMsg}">
			<div style="color: #ff0000"><h3>${errorMsg}</h3>
			</div>
		</c:if>

		<table>
			<tr>
				<td>User:</td>
				<td><input type='text' name='username' value=''></td>
			</tr>
			<tr>
				<td>Password:</td>
				<td><input type='password' name='password' /></td>
			</tr>
			<tr>
				<td colspan='2'><input name="submit" type="submit"
					value="Login" /></td>
			</tr>
			<input type="hidden" name="${_csrf.parameterName}"value="${_csrf.token}" />
		</table>
	</form>
 
3) ① 학기별 이수 학점 조회 ② 이수 구분별 학점 조회 ③ 수강 신청하기 ④ 수강 신청 조회 메 뉴가 나온다 
 

① 학년/학기별 이수 총 학점을 보여준다. 
<tr>
			<td>2017</td>
			<td>2</td>
			<td><c:set var="sum" value="0"></c:set> <c:forEach var="course"
					items="${courses}">
					<c:if test="${course.year==2017&&course.semester==2}">
						<c:set var="sum" value="${sum+course.grade}"></c:set>
					</c:if>
				</c:forEach> <c:out value="${sum}"></c:out></td>
			<td><a
				href="${pageContext.request.contextPath}/detailView2017_2">링크</a></td>
		</tr>


② 이수 구분별 학점내역을 보여준다. 
  
 <h2>이수 구분별 학점 조회</h2>
	<hr>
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
		</tr>
③ ‘수강 신청하기’ 메뉴를 만들어 2018년 1학기에 신청할 예상 교과목을 입력받은 후, DB 에 저장한다.  
<sf:form method="post"
		action="${pageContext.request.contextPath}/enrolment"
		modelAttribute="course">
		<table class="formtable">
			<tr>
				<td class="label">년도 :</td>
				<td><sf:input class="control" path="year" type="text"
						value="2017" /><br /> <sf:errors cssClass="error" path="year"></sf:errors></td>
			</tr>
 
이런식으로 각각 년도와 각가의입력을 바꾼후 수정해주면 각각의 입력값으로 된다. 

④ ‘수강 신청 조회” 메뉴를 통해 2018년 1학기 신청 내역을 조회한다. 
<h2>수강 신청 조회 메뉴</h2>
	<hr>
	<table>
		<thead>
			<tr>
				<th>년도</th>
				<th>학기</th>
				<th>과목코드</th>
				<th>과목명</th>
				<th>이수 구분</th>
				<th>학점</th>
			</tr>
		</thead>
		
		<tbody>
		<c:forEach var="course" items="${courses}">
			<tr>
				<c:if test="${course.year==2017&&course.semester==1}">
					<td><c:out value="${course.year}"></c:out></td>
					<td><c:out value="${course.semester}"></c:out></td>
					<td><c:out value="${course.subjectCode}"></c:out></td>
					<td><c:out value="${course.subject}"></c:out></td>
					<td><c:out value="${course.classification}"></c:out></td>
					<td><c:out value="${course.grade}"></c:out></td>
				</c:if>
			<tr>
		</c:forEach>
		</tbody>



