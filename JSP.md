# **JSP**
## 1. JSP와 Servlet의 차이<br>
* JAVA<br>
HTML코드안에 JAVA의 문법이 혼합된 형식이다.<br>
presentation(View)에 좋다.<br>
기본적으로는 HTML 문법, <% %>부분은 JAVA문법<br><br>
* Servlet<br>
 JAVA코드안에 HTML의 문법이 혼합된 형식이다.<br>
 data processing(Controller)에 좋다.<br>
 DB와의 통신, Business Logic 호출, 데이터를 읽고 확인하는 작업 등에 유용하다.<br>

## 2. Request 메시지
1. GET 방식 : 본문은 필요없고, 256byte 한계<br>
  주소 뒤에 파라미터도 같이 날라감<br>
    > 예제 : <www.example.com?id=mommoo&pass=1234>

2. POST방식 : 본문이 같이 전송되며, 한계가 없다. 보안상 유용하다<br>
    > 예제 : <www.example.com>

## 3. 지시어 <%@ %>
**지시어**란 JSP에서 해당 페이지를 어떻게 처리할 것인가에 대한 설정 정보들을 지정

### 1. page 지시어<br>
 * `<%@ page language="java" %>`
 스크립트에서 사용할 언어 설정<br>
 * `<%@ page import="java.util.*, java.io.*" %>` 
 JSP페이지 내에서 사용할 패키지 또는 클래스를 import 하는데 사용<br>
 * `<%@ page contentType="text/html" %>` 
 JSP페이지를 주고 받을 때 사용되는 문서형식 ( 그 외 image/gif, video/avi식의 type/subtype으로 지정가능하다 )<br>
 * `<%@ page pageEncoding="euc-kr" %>`
 문자셋 인코딩 방식을 지정해준다. <br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<%@ page contentType="text/html;charset=euc-kr" %>` 과 같이 쓸 수 있다.
 * `<%@ page info="다음과 같이 이페이지에 대해서 설명" %>` 
 해당 전체 페이지에 대해서 설명해주고 싶은 주석<br>

### 2. include 지시어<br>
 * `<%@ include file="header.jsp" %>` 다른 파일의 jsp의 소스파일을 가져와서 쓸 수 있다.

### 3. taglib 지시어<br>
?????????????????????

