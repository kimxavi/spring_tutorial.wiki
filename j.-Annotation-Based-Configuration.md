Spring 2.5 부터 dependency injection 을 어노테이션을 이용해서 설정할 수 있도록 됐다. bean wiring을 XML로 하는 대신에 컴퍼넌트 클래스에  annotations을 써서 관련 클래스, 메쏘드, 필드 선언의 사용이 가능하다. 어노테이션 주입은 XML injection보다 먼저 수행된다. 그러므로, XML injection이 어노테이션 주입을 덮어쓴다. 어노테이션은 스프링 컨테이너의 기본 값이 아니다. 그래서, 사용하기 전에 스프링 설정 파일에 아래와 같이 사용 가능하게 해야한다.
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:context="http://www.springframework.org/schema/context"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
    http://www.springframework.org/schema/context
    http://www.springframework.org/schema/context/spring-context-3.0.xsd">

   <context:annotation-config/>
   <!-- bean definitions go here -->

</beans>
```
context:annotation-config 가 설정되면, 코드의 어노테이션을 자동으로 찾아준다.
### @ Required
### @Autowired
### @Qualifier
### JSR-250 Annotations
