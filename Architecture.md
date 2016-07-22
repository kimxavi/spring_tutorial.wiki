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
