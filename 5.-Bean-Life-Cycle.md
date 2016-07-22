스프링 bean의 라이프 사이클은 이해하기 쉽다. bean이 인스턴스화 될 때, 사용 가능한 상태를 얻는 초기화가 요청된다. 유사하게, bean이 더 이상 필요하지 않고 컨테이너에서 제거될 때, cleanup이 요청된다. <bean> 의 init-method, destroy-method 파라미터로 bean의 설치와 분해를 정의한다. init-method는 bean이 인스턴스화 되는 즉시에 불러진다. 유사하게, destroy-method는 컨테이너에서 bean이 제거되기 직전에 불러진다. 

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
   public void init(){
      System.out.println("Bean is going through init.");
   }
   public void destroy(){
      System.out.println("Bean will destroy now.");
   }
}
```
MainApp.java
```
package com.tutorialspoint;

import org.springframework.context.support.AbstractApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class MainApp {
   public static void main(String[] args) {

      AbstractApplicationContext context = new ClassPathXmlApplicationContext("Beans.xml");

      HelloWorld obj = (HelloWorld) context.getBean("helloWorld");
      obj.getMessage();
      context.registerShutdownHook();
   }
}
```
* 여기에 AbstractApplicationContext 에 선언된 registerShutdownHook() 셧다운 hook을 등록해야한다. 이것은 적절한 셧다운과 소멸자를 호출한다.

Beans.xml
```
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">

   <bean id="helloWorld" 
       class="com.tutorialspoint.HelloWorld"
       init-method="init" destroy-method="destroy">
       <property name="message" value="Hello World!"/>
   </bean>

</beans>
```
PRINT
```
Bean is going through init.
Your Message : Hello World!
Bean will destroy now.
```
### Default initialization and destroy methods
만약 bean들이 많을 경우 default-init-method and default-destroy-method를 활용해서 설정해준다.
```
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-3.0.xsd"
    default-init-method="init" 
    default-destroy-method="destroy">

   <bean id="..." class="...">
       <!-- collaborators and configuration for this bean go here -->
   </bean>

</beans>
```