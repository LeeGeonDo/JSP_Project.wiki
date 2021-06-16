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

## 3. 지시어
1. page 지시어<br>
`<%@ page language="java" %>` 스크립트에서 사용할 언어 설정<br>
`<%@ page import="java.util.*, java.io.*" %>` JSP페이지 내에서 사용할 패키지 또는 클래스를 import 하는데 사용
1. include 지시어

1. taglib 지시어