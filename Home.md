Welcome to the Team- wiki!

# WEB HACKING
## What is XSS?
  Cross-Site Scripting(XSS)의 말 뜻 부터 해석해보자. Cross-Site, 사이트가 교차될 때, 즉 2 이상의 사용자가 하나의 사이트(접점)에 대해서 접근할 때, Scripting을 실행한다. 그러므로 위 내용을 토대로 해석해보면, 공격자가 사이트에 스크립트가 실행될 수 있는 장치를 심어놓은 후 다른 사용자가 해당 페이지 접근시 스크립트가 실행되는 공격기법을 의미한다.
## How to work out XSS
  간단하게 말해 사용자의 입력값을 웹 페이지에서 보여줄 수 있을 때 발생한다. 그 방법이 서버에 저장되었다가 사용자의 요청이 들어왔을 때 해당 입력값을 reply해주면 stored-xss인거고, 사용자의 입력에 대해서 바로 reply하면 reflected-xss인 것이다. Reflected-xss는 보통 악성 URL을 통해 시작된다. Reflected-xss는 사용자가 요청한 데이터에 악성 스크립트를 더해 reply하기 때문에 사회공학적 기법을 섞어 데이터를 요청하도록 유도해야한다.
## 그래서 스크립트를 실행시켜서 뭐할건데?
  기본적으로 쿠키 값 탈취가 있고 아직은 자바스크립트를 공부안해서 모르겠지만, 무엇이든 탈취할 수 있을 것 같다.

> 여담으로 Stored-XSS를 Persistent-XSS라고 부르기도 하는데, 서버에 저장된 데이터가 삭제되지 않는 이상 Stored-XSS는 계속해서 공격에 이용될 수 있다. 그에 비해 Reflected-XSS는 일시적이어서 Stored-XSS를 Persistent-XSS라고 부르는 것 같다.

DOM XSS도 있는데 얘는 홈페이지 URL을 통해서 공격하는거라고 한다(악성 URL) 일단 알아두기만 하장

## XSS에 이용되는 대표적인 태그 5가지

1. 가장 기본적인 태그 : \<script\>\</script\><br>
    1-1 script 태그를 일차적으로 필터링하는 것을 우회하는 법 : <scr<script>ipt>alert("xss");</scr</script>ipt>
2. HTML 태그1 이미지 태그 : \<img\><br>
    2-1 예제 : \<img src="x" onerror=alert(1)\><br>
        예제2 : \<img src="javascript:alert(1)"\>
3. HTML 태그2 하이퍼링크 태그 : \<a\>\</a\><br>
    3-1 예제 : \<a href="javascript:alert(1)"\>xss\</a\><br>
        예제2 : \<a onmouseover=alert(1)\>xss\</a\>
4. HTML 태그3 iframe 태그 : <iframe></iframe><br>
4-1 예제 : <iframe src="javascript:alert(1)" width="0" height="0"></iframe>
5. HTML 태그4 video 태그 : \<video\>\</video\><br>
5-1 예제 : \<video oncanplay=alert(1)\>\<source src="validvideo.mp4" type="video/mp4"\>\</video\>