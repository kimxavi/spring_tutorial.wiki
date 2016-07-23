스프링 컨테이너는 <constructor-arg> 와 <property> 없이 관계를 autowire할 수 있다.

## Autowiring Modes
bean 에 autowire mode를 명시해준다.
* no : default. 아무 autowire 가 없다.
* autodetect : constructor로 첫 시도 후 안 되면 byType 시도함.
* byName
* byType
* constructor

byType 나 constructor를 사용함으로써 배열이나 다른 컬렉션을 사용할 수 있다.

### byName
property name을 가지고 Autowiring. 스프링 컨테이너가 XML 설정 파일에 byName로 auto-wire 값이 설정된 bean 들을 찾는다. 그 다음에 설정 파일에 같은 이름을 가진 bean을 주입해준다. 만약 없다면 예외가 발생한다.

예를 들어, spellChecker의 프로퍼티를 가질 때, spellChecker의 이름을 가진 bean을 찾고 세팅해준다.
```
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">

   <!-- Definition for textEditor bean -->
   <bean id="textEditor" class="com.tutorialspoint.TextEditor">
      <property name="spellChecker" ref="spellChecker" />
      <property name="name" value="Generic Text Editor" />
   </bean>

   <!-- Definition for spellChecker bean -->
   <bean id="spellChecker" class="com.tutorialspoint.SpellChecker">
   </bean>

</beans>
```
위의 XML을 autowire를 사용해서 아래와 같이 만들 수 있다.
```
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">

   <!-- Definition for textEditor bean -->
   <bean id="textEditor" class="com.tutorialspoint.TextEditor" 
      autowire="byName">
      <property name="name" value="Generic Text Editor" />
   </bean>

   <!-- Definition for spellChecker bean -->
   <bean id="spellChecker" class="com.tutorialspoint.SpellChecker">
   </bean>

</beans>
```
 
### byType
property type을 가지고 autowiring 해준다. 스프링 컨테이너는 byType로 autowire 값이 되어 있는 것을 찾고 그 다음에 type 매치를 통해서 값을 설정해준다. 없을 경우 예외 발생.
예를 들어, spellChecker의 타입이 SpellChecker 일 경우에 bean의 정의가 SpellChecker인 것을 찾는다. 그리고 그 것을 주입해준다. 
```
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">

   <!-- Definition for textEditor bean -->
   <bean id="textEditor" class="com.tutorialspoint.TextEditor">
      <property name="spellChecker" ref="spellChecker" />
      <property name="name" value="Generic Text Editor" />
   </bean>

   <!-- Definition for spellChecker bean -->
   <bean id="spellChecker" class="com.tutorialspoint.SpellChecker">
   </bean>

</beans>
```
위의 XML을
```
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">

   <!-- Definition for textEditor bean -->
   <bean id="textEditor" class="com.tutorialspoint.TextEditor" 
      autowire="byType">
      <property name="name" value="Generic Text Editor" />
   </bean>

   <!-- Definition for spellChecker bean -->
   <bean id="SpellChecker" class="com.tutorialspoint.SpellChecker">
   </bean>

</beans>
```
이렇게 변환 시키면 된다.
bean의 id 값이 spellChecker 에서 타입을 명시하여 SpellChecker로 바뀐 것을 볼 수 있다.

### constructor
이것은 byType과 유사하다. 그러나 이것은 생성자에 공급해준다.

TextEditor.java
```
package com.tutorialspoint;

public class TextEditor {
   private SpellChecker spellChecker;
   private String name;

   public TextEditor( SpellChecker spellChecker, String name ) {
      this.spellChecker = spellChecker;
      this.name = name;
   }
   public SpellChecker getSpellChecker() {
      return spellChecker;
   }
   public String getName() {
      return name;
   }

   public void spellCheck() {
      spellChecker.checkSpelling();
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

   <!-- Definition for textEditor bean -->
   <bean id="textEditor" class="com.tutorialspoint.TextEditor" 
      autowire="constructor">
      <constructor-arg value="Generic Text Editor"/>
   </bean>

   <!-- Definition for spellChecker bean -->
   <bean id="SpellChecker" class="com.tutorialspoint.SpellChecker">
   </bean>

</beans>
```

### Limitations with autowiring
autowiring은 프로젝트에서 일관되게 사용될 때 가장 잘 작동합니다. 만약 autowiring을 잘 사용하지 않는 경우, 개발자에게 혼동을 줄 수 있습니다. 제한점과 단점을 알고 사용해야 합니다.
* Overriding possibility : <constructor-arg> 와 <property>를 명시함으로써 autowiring을 덮어쓸 수 있다.
* Primitive data types : primitives, Strings, and Classes 와 같은 간단한 프로퍼티에는 사용이 불가합니다.
* Confusing nature : 명시적으로 wiring 해주는 것보다 부정확하다.