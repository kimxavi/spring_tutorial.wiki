자바 기반 설정 옵션은 스프링의 대부분의 설정을 XML없이 약간의 자바 어노테이션을 사용해서 쓸 수 있게 한다.
### @Configuration & @Bean Annotations:
클래스에 @Configuration를 명시하면 그 클래스는 bean의 정의 소스로써 IoC 컨테이너에 의해 사용된다. @Bean 어노테이션은 Spring 어플리케이션 context 에 bean 으로  스프링에게 