BeanPostProcessor는 자신의 인스턴스화 로직을 제공하는 것과 그 외 dependency-resolution 로직을 구현하는 콜백 메소드를 정의한다. 스프링 컨테이너가 인스턴스화를 끝내고, 설정하고, 하나 이상의 BeanPostProcessor 구현을 더한 bean의 초기화 와 같은 커스텀 로직을 구현할 수 있다. 많은 BeanPostProcessor 를 설정할 수 있고 Ordered 인터페이스를 implements한 세팅을 프로퍼티에 세팅함으로써 실행 순서를 줄 수 있다. BeanPostProcessors는 bean 이나 객체 인스턴스에서 운영된다. 이것은 스프링 IoC 컨테이너가 bean 인스턴스화 하고 다음에 BeanPostProcessor 인터페이스들이 그 들의 일을 실행한다.

ApplicationContext는 BeanPostProcessor 인터페이스를 상속받은 bean을 자동으로 감지한다. 그리고 컨테이너에서 bean이 생성될 때 적절하게 호출되는 post-processors 로써 bean들에 등록한다.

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
* 이것은 아주 간단한 BeanPostProcessor 구현이다. 이 것은 bean의 이름을 어떠한 bean이든 초기화 전후에 프린트해준다. 

InitHelloWorld.java
```
package com.tutorialspoint;

import org.springframework.beans.factory.config.BeanPostProcessor;
import org.springframework.beans.BeansException;

public class InitHelloWorld implements BeanPostProcessor {
 
   public Object postProcessBeforeInitialization(Object bean, String beanName) throws BeansException {
      System.out.println("BeforeInitialization : " + beanName);
      return bean;  // you can return any other object as well
   }

   public Object postProcessAfterInitialization(Object bean, String beanName) throws BeansException {
      System.out.println("AfterInitialization : " + beanName);
      return bean;  // you can return any other object as well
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

Beans.xml
```
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">

   <bean id="helloWorld" class="com.tutorialspoint.HelloWorld"
       init-method="init" destroy-method="destroy">
       <property name="message" value="Hello World!"/>
   </bean>

   <bean class="com.tutorialspoint.InitHelloWorld" />

</beans>
```

PRINT
```
BeforeInitialization : helloWorld
Bean is going through init.
AfterInitialization : helloWorld
Your Message : Hello World!
Bean will destroy now.
```