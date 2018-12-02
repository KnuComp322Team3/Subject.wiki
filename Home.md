### 1. [JSP개발] 회원가입 DB연동
http://all-record.tistory.com/114

### 2. Git, 가장 쉽게 사용하기 
https://tmondev.blog.me/220759303637

### 3. mysql jdbc 연동 

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
 
public class DBA {
  static final String JDBC_DRIVER = "com.mysql.jdbc.Driver";  // jdbc 드라이버 주소
  static final String DB_URL = "jdbc:mysql://localhost:3306/dbpro?useSSL=false"; // DB 접속 주소
  //localhost는 접속하려는 데이터베이스 주소를 입력하시면 됩니다. localhost를 사용하면 됩니다.
  //3306은 데이터베이스에 접속할때 사용하는 포터번호입니다. 설치할때 설정한 포트번호를 사용합니다.
  //databasename에는 접속하려는 database의 name을 입력해줍니다.
  static final String USERNAME = "knu"; // DB ID
  static final String PASSWORD = "comp322"; // DB Password
> 

### 4. 로그인 세션 유지
 http://blog.naver.com/PostView.nhn?blogId=ndb796&logNo=220639529942&parentCategoryNo=33&categoryNo=&viewDate=&isShowPopularPosts=true&from=search

### 5. 세션 유지
http://hyeonstorage.tistory.com/125
