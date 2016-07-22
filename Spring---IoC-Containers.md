스프링 컨테이너는 스프링 프레임워크의 코어이다. 컨테이너는 객체를 만들고, 그 것 들을 연결시켜주며, 그것들을 설정해주고, 생성부터 파괴까지의 라이프 사이클을 관리한다. 스프링 컨테이너는 어플리케이션을 구성하는 컴퍼넌트들을 관리하기 위해서 dependency injection (DI)를 쓴다. 그 객체들을 Spring Beans라고 불린다.

컨테이너는 제공된 설정 메타 데이터를 읽음으로써 조립되고, 설정되고, 어떤 객체가 인스턴스화 되는지 등등의 지시를 가져옵니다. 설정 메타 데이터는 XML, Java 어노테이션 또는 자바 코드으로 표현됩니다. 스프링 IoC 컨테이너가 완전히 구성 되어지고 실행 가능한 시스템이나 응용 프로그램을 생성하기 위해 자바 POJO 클래스와 구성 메타 데이터를 사용합니다.

![](http://www.tutorialspoint.com/spring/images/spring_ioc_container.jpg)

스프링은 두 가지 타입의 컨테이너를 제공합니다.
### Spring BeanFactory Container
DI와 기본적인 지원을 제공하는 가장 간단한 컨테이너이다. org.springframework.beans.factory.BeanFactory 인터페이스로 정의된다. BeanFactory 와 BeanFactoryAware, InitializingBean, DisposableBean 같은 관련된 인터페이스 들은 이전 버전, 다른 많은 프레임워크와의 호환성을 위해 존재한다.

가장 흔하게 사용되는 BeanFactory 구현체는 XmlBeanFactory 클래스 이다. 이 컨테이너는 XML 파일로 된 설정 메타데이터를 읽고 시스템이나 어플리케이션을 구성하는데 사용한다. BeanFactory는 보통 자원이 제한적인 곳에서 선호된다.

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

import org.springframework.beans.factory.InitializingBean;
import org.springframework.beans.factory.xml.XmlBeanFactory;
import org.springframework.core.io.ClassPathResource;

public class MainApp {
   public static void main(String[] args) {

      XmlBeanFactory factory = new XmlBeanFactory
                             (new ClassPathResource("Beans.xml"));

      HelloWorld obj = (HelloWorld) factory.getBean("helloWorld");
      obj.getMessage();
   }
}
```
* XmlBeanFactory() 를 사용하여 Bean을 생성하는 Factory 객체를 만든다.XmlBeanFactory() API는 설정파일에서 언급되는 모든 bean 객체의 생성과 초기화를 처리한다.ClassPathResource() API 를 써서 Bean 설정 파일을 CLASSPATH에서 로드한다.
* 생성된 BeanFactory 의 getBean() 을 사용해서 필요한 Bean 객체를 가져온다. 이 메소드는 실제 객체로 캐스팅 해야되는 객체를 bean ID를 사용하여 가져온다.
* 가져온 객체를 사용한다.
Beans.xml
```
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">

   <bean id="helloWorld" class="com.tutorialspoint.HelloWorld">
       <property name="message" value="Hello World!"/>
   </bean>

</beans>
```

### Spring ApplicationContext Container
Application Context는 스프링의 좀 더 진보된 컨테이너이다. BeanFactory와 유사하게 bean의 정의를 로드하고, bean들을 연결하고, 요청에 따라 bean을 조제한다. 게다가 프로퍼티 파일로 부터 텍스트 메시지들을 분해하는 기능이나 관심있는 이벤트 리스너에 어플리케이션 이벤트를 발행하는 기능이 있다. 이 컨테이너는 org.springframework.context.ApplicationContext 인터페이스로 정의된다. ApplicationContext는 BeanFactory의 모든 기능을 포함한다. 일반적으로 BeanFactory 보다 권장된다.

* FileSystemXmlApplicationContext : 이 컨테이너는 XML 파일로부터 Bean의 정의를 불러들인다. 생성자에 XML bean 설정 파일의 full 경로를 줘야한다.
* ClassPathXmlApplicationContext : 위와 달리, CLASSPATH 에서 bean XML 설정 파일을 찾아낸다.
* WebXmlApplicationContext : 웹 어플리케이션의 모든 객체 정의 파일들을 읽어들인다.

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
import org.springframework.context.support.FileSystemXmlApplicationContext;

public class MainApp {
   public static void main(String[] args) {

      ApplicationContext context = new FileSystemXmlApplicationContext
            ("C:/Users/ZARA/workspace/HelloSpring/src/Beans.xml");

//      ApplicationContext context = 
//             new ClassPathXmlApplicationContext("Beans.xml");

      HelloWorld obj = (HelloWorld) context.getBean("helloWorld");
      obj.getMessage();
   }
}

```
* C:/Users/ZARA/workspace/HelloSpring/src/Beans.xml 처럼 경로를 주는 점이 특이하다.
* 
beans.xml
```
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">

   <bean id="helloWorld" class="com.tutorialspoint.HelloWorld">
       <property name="message" value="Hello World!"/>
   </bean>

</beans>
```
