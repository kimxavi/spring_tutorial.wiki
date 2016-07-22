Bean은 인스턴스화되고, 조립되고, Spring IoC container에 관리되는 객체이다. 이 bean들을 컨테이너에 공급하는 설정 메타데이터 예를 들어, <bean/> 과 같은 XML 폼에 의해 생성된다.
bean 정의는 설정 메타데이터에 정보를 포함한다.

* bean이 어떻게 생성되는지
* bean의 라이프 사이클 상세
* bean의 의존성(dependencies)

### Properties
* class : 이 속성은 의무적이다. bean의 생성에 사용될 클래스를 명시한다.
* name : bean 의 고유의 identifier 이다. XML 설정 메타데이터에서 id 그리고/또는 name 속성으로 bean을 명시한다.
* scope : 이 속성을 생성된 객체의 범위를 지정한다.
* constructor-arg, properties, autowiring mode : 이것은 의존성 주입에 사용된다.
* lazy-initialization mode : lazy-initialized bean 은 시작할 때 보다, 첫 요청 때 bean 인스턴스가 생성되도록 IoC 컨테이너에 요청합니다.
* initialization method : bean에 필요한 모든 속성들이 컨테이너에 의해 세팅된 후에 불러지는 콜백
* destruction method : 컨테이너가 bean이 소멸되어지는 것을 포함할 때 불러지는 콜백

### Spring Configuration Metadata
* XML 기반의 설정 파일
* 어노테이션 기반의 설정
* 자바 기반의 설정

XML 기반 설정 파일 예시
```
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">

   <!-- A simple bean definition -->
   <bean id="..." class="...">
       <!-- collaborators and configuration for this bean go here -->
   </bean>

   <!-- A bean definition with lazy init set on -->
   <bean id="..." class="..." lazy-init="true">
       <!-- collaborators and configuration for this bean go here -->
   </bean>

   <!-- A bean definition with initialization method -->
   <bean id="..." class="..." init-method="...">
       <!-- collaborators and configuration for this bean go here -->
   </bean>

   <!-- A bean definition with destruction method -->
   <bean id="..." class="..." destroy-method="...">
       <!-- collaborators and configuration for this bean go here -->
   </bean>

   <!-- more bean definitions go here -->

</beans>
```


