DB와 weapp을 연결시키는 방법

​

흐름 : view > controller > model > DB > VIEW

# 저장

## Newfile.html(view)

```
       <form action="C" onSubmit="return call();" name="form">
		이름 <input name="n">
		<p>
			나이 <input name="a">
		<p>
			<button>저장</button>
	</form>

	<button onclick="location.href='C2'">전체 조회</button>

```


html에서 파라미터 네임을 설정해주고, 컨트롤러로 보내주자

​

## C.java(controller)

```
import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/C")
public class C extends HttpServlet {
	
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		if(!request.getParameterNames().hasMoreElements()) {
			request.getRequestDispatcher("NewFile.html").forward(request, response);
		}
		
		M.reg(request);
		request.getRequestDispatcher("output.jsp").forward(request, response);
	
	
	}
	
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	
	}

}

```

if문으로 파라미터가 없을떄는 Newfilew.hthml로 보내주자

파라미터가 있으면 모델을 실행해주고 output.jsp로 보내주자

모델2개가 필요하기 때문에 모델을 만들자

​

## M.java(model)

```
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

import javax.servlet.http.HttpServletRequest;

public class M {



	public static void reg(HttpServletRequest request) {
		Connection con = null;
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		try {
			// 연결
		
			String sql = "insert into nameage values(?, ?)";
			
			con = DBManager.connection();
			System.out.println("연결성공");

			pstmt = con.prepareStatement(sql);
			// 값 얻기
			pstmt.setString(1, request.getParameter("n"));
			pstmt.setString(2, request.getParameter("a"));
			
			
			//실행
			if (pstmt.executeUpdate() == 1) {
				request.setAttribute("r", "success!");

			} else {
				request.setAttribute("r", "error!");

			}
		} catch (Exception e) {
			request.setAttribute("r", "db server error");

		} finally {
			try {
				DBManager.close(con, pstmt, null);
			} catch (Exception e2) {
			}

		}

	}

}

```

Connection + PreparedStatement + ResultSet을 만들어두자(DB 를 쓸 것이기 때문에)

​

​

+++ DBManager라는 클래스를 사용해서 모듈화처럼 쓰자

​

실행도구인 pstmt 에 sql을 실행시키고, 값을 얻어주자

​

pstmt.executeUpdate는 int이기 때문에 == 1 이면 "success"라는 어트리뷰트를 얻어오게 설정

else와 catch에서는 적절한 오류 사유를 적어주자

​

finally에서는 DBManager 모듈로 close해주자

​

​

```
public class DBManager {
	public static Connection connection() throws SQLException {
		
			// 연결
			String url = "jdbc:oracle:thin:@localhost:1521:xe";
			
			return DriverManager.getConnection(url, "cmw", "cmw");
			
	}
	
	public static void close(Connection con, PreparedStatement pstmt, ResultSet rs) {
		try {
			if(rs != null) {
				
				rs.close();
			}
		} catch (Exception e) {
		}
		
		try {
			
			pstmt.close();
		} catch (Exception e) {
		}
		try {
			con.close();
			
		} catch (Exception e) {
		}
		
	}
}

```
DBManager에서 연결과 종료를 해주는 메서드를 작성해주자.

종료메서드에서  지금 프로젝트는  rs를 따로 쓰지 않을 것이기 때문에 null이 아니면 종료하게만 해주자

​

>>output에서결과확인

​

​
# 조회

NewFile 버튼클릭> C2.java(controller)

​

​

## C2.java(controller)

```
protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		M2.call(request);
		request.getRequestDispatcher("output.jsp").forward(request, response);
	}
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	}

```
이번엔 DBManager라이브러리를 쓰지 않던 원래 방법 대로 진행

​

con pstmt rs이후에 

​

db에 담긴 정보를 보여주기위해서 어레이리스트(가변배열)를 생성

이후, 이름과 나이를 속성으로 가지고 있는 Human 이라고하는 bean을 생성

while문을 써서 모든 이름,나이를 가진 human객체를 어레이리스트에 담아주자

​

이후, humans를 setAttribute 

​

+결과를 setAttribute 

 

finally 를 써서 rs, pstmt, con 을 순서대로 종료

​

## Human.java(빈)

```
public class Human {
	public Human() {
		// TODO Auto-generated constructor stub
	}
	
	private String name;
	private String age;
	
	public Human(String name, String age) {
		super();
		this.name = name;
		this.age = age;
	}
	
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public String getAge() {
		return age;
	}
	public void setAge(String age) {
		this.age = age;
	}
	
	
}

```

기본 생성자 + 오버로딩 생성자 + getter setter + 필드

​

## output.jsp(view)

```
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"  %>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
	${r}<p>
	
	<c:forEach var="a" items="${humans}">
		${ a.name }<p>
		${ a.age }<p>
		<hr>
	</c:forEach>
</body>
</html>

```

결과 메세지 ${r}은el을 쓰고

webapp > web-inf > lib 에 jstl 라이브러리를 추가하고 jstl을 써서 forEach로 해당하는 모든 값 출력  