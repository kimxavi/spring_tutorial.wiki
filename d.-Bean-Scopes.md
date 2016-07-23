스프링에서 <bean/> 을 정의할 때, scope에 대한 선언을 할 수 있다. 예를 들어, 스프링에서 새로운 bean의 인스턴스를 하나가 필요할 때마다 생산하는 것은 bean의 scope 속성을 prototype 으로 선언한다. 같은 방법으로 같은 bean 인스턴스를 필요할 때마다 반환 받도록 하려면 scope를 singleton로 선언한다.
다섯 가지의 속성이 있는데 그 중에 세 가지는 web-aware ApplicationContext를 사용할 때만 쓸 수 있다.
* singleton : Spring IoC 컨테이너마다 하나의 인스턴스.(default)
* prototype : 얼마든지 객체 인스턴스를 생성해서 가질 수 있다.
* request : HTTP 요청에 정의된다. 
* session : HTTP 세션.
* global-session : global HTTP 세션.

### The singleton scope
만약 scope가 singleton으로 설정되면, 스프링 IoC 컨테이너는 정확히 하나의 객체 인스턴스만을 생성한다. 이 하나의 인스턴스는 singleton beans 에 캐시로 저장된다 그리고 그 다음의 모든 요청과 참조들은 캐시된 객체가 반환됩니다.
```
<!-- A bean definition with singleton scope -->
<bean id="..." class="..." scope="singleton">
    <!-- collaborators and configuration for this bean go here -->
</bean>
```

HelloWorld.java
```
package com.tutorialspoint;

public class HelloWorld {
   private String message;

   public void setMessage(String message){
      this.message  = message;
   }

   public void getMessage(){
      System.out.println("Your Message : " + message);
   }
}
```
MainApp.java
```
package com.tutorialspoint;

import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class MainApp {
   public static void main(String[] args) {
      ApplicationContext context = new ClassPathXmlApplicationContext("Beans.xml");

      HelloWorld objA = (HelloWorld) context.getBean("helloWorld");

      objA.setMessage("I'm object A");
      objA.getMessage();

      HelloWorld objB = (HelloWorld) context.getBean("helloWorld");
      objB.getMessage();
   }
}
```
* 한 번 값을 세팅한 것이 다음에 bean을 가져왔을 때도 그대로 설정되어 있다.

Beans.xml
```
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">

   <bean id="helloWorld" class="com.tutorialspoint.HelloWorld" 
      scope="singleton">
   </bean>

</beans>
```
PRINT
```
Your Message : I'm object A
Your Message : I'm object A
```

### The prototype scope
만약 scope가 prototype로 설정되어 있다면, 스프링 IoC 컨테이너는 요청이 올 때마다 객체의 bean 인스턴스를 생성한다. state-full 은 prototype이 쓰이고 stateless는 singleton으로 사용한다. 

HelloWorld.java
```
package com.tutorialspoint;

public class HelloWorld {
   private String message;

   public void setMessage(String message){
      this.message  = message;
   }

   public void getMessage(){
      System.out.println("Your Message : " + message);
   }
}
```
MainApp.java
```
package com.tutorialspoint;

import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class MainApp {
   public static void main(String[] args) {
      ApplicationContext context = new ClassPathXmlApplicationContext("Beans.xml");

      HelloWorld objA = (HelloWorld) context.getBean("helloWorld");

      objA.setMessage("I'm object A");
      objA.getMessage();

      HelloWorld objB = (HelloWorld) context.getBean("helloWorld");
      objB.getMessage();
   }
}
```
Beans.xml
```
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">

   <bean id="helloWorld" class="com.tutorialspoint.HelloWorld" 
      scope="prototype">
   </bean>

</beans>
```

PRINT
```
Your Message : I'm object A
Your Message : null
```