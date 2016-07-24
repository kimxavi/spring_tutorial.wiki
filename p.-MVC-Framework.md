스프링 웹 MVC 프레임워크 model-view-controller 아키텍쳐를 제공하고 유연하고 느슨하게 연결된 웹 어플리케이션을 개발할 수 있는 컴퍼넌트들을 준비해준다. MVC 패턴은 어플리케이션의 다양한 측면(입력 로직, 비즈니스 로직, UI 로직)을 분리하도록  초래한다.
* Model : 어플리케이션을 캡슐화 한다. 일반적으로 POJO로 구성할 것이다.
* View : 모델을 렌더링할 책임이 있다. 일반적으로 브라우저에서 해석할 수 있는 HTML 출력을 만든다.
* Controller : 유저의 요청을 처리하고 적합한 모델을 만들고 뷰에 렌더링을 하도록 전달한다.

### The DispatcherServlet
스프링 웹 MVC 프레임워크는 모든 HTTP 요청과 응답을 다루는 DispatcherServlet 으로 디자인된다. 아래 그림 참조.
![](http://www.tutorialspoint.com/spring/images/spring_dispatcherservlet.png)