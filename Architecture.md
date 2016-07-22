![](http://www.tutorialspoint.com/spring/images/spring_architecture.png)
### Core Container
코어 컨테이너는 Core, Beans, Context 그리고 Expression Language(EL) 모듈로 이루어져 있다.
* Core : 코어는 IoC와 DI 기능을 포함하고, 프레임워크의 핵심적인 부분이다.
* Bean : 팩토리 패턴을 구현한 BeanFactory를 제공한다.
* Context : 코어와 빈 모듈에 의해 제공되는 견고한 기반을 바탕으로 그것을 정의하고 구성하는 개체에 액세스 할 수있는 매체이다. ApplicationContext에 인터페이스는 컨텍스트 모듈의 중심점이다.
* SpEL은 쿼리 및 런타임 객체 그래프를 조작하기위한 강력한 표현 언어를 제공한다.

### Data Access/Integration
* JDBC : 지루한 JDBC 관련된 코딩을 제거한 JDBC 추상화 계층을 제공한다.
* ORM  : JPA, JDO, Hibernate, iBatis 같은 Object-relational Mapping API 를 위한 통합 계층을 제공한다.
* OXM  : Object와 XML의 매핑을 구현하는 추상 계층. AXB, Castor, XMLBeans, JiBX and XStream.
* JMS  : 자바 메시징 서비스는 메시지 생성 및 사용을 위한 기능이 포함되어 있습니다.
* transaction : 특별한 인터페이스를 구현하는 클래스와 모든 POJO를 위한 프로그램과 선언적인 트랜잭션 관리를 지원합니다.
### Web
* Web : 웹 모듈은 다중 파일 업로드 기능과 서블릿 리스너와 웹 지향 응용 프로그램의 컨텍스트를 사용하여 IoC 컨테이너의 초기화와 같은 기본적인 웹 - 기반 통합 기능을 제공합니다.
* Web-MVC : 스프링의 MVC 웹 어플리케이션 구현이다.
* Web-Socket : 웹소켓 기반으로 웹 어플리케이션에서 클라이언트와 서버 통신 간의 양방향 통신을 지원한다.
* Web-Portlet : 웹 모듈 포틀릿은 포틀릿 환경에서 사용될 MVC 구현을 제공하고, 웹 서블릿 모듈의 기능을 반영한다.
### Miscellaneous
* ㅇ