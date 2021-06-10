# **JSP**
## 1. JSP란
HTML과 JAVA의 문법이 혼합된 형식이다.<br><br>
기본적으로는 HTML 문법, <% %>부분은 JAVA문법<br>
## 2. Request 메시지
1. GET 방식 : 본문은 필요없고, 256byte 한계<br>
  주소 뒤에 파라미터도 같이 날라감<br>
    > 예제 : <www.example.com?id=mommoo&pass=1234>

2. POST방식 : 본문이 같이 전송되며, 한계가 없다. 보안상 유용하다<br>
    > 예제 : <www.example.com>