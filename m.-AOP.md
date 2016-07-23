스프링 프레임워크의 중요한 요소 중에 하나가 Aspect oriented programming (AOP) 관점 지향 프로그래밍 이다. AOP는 프로그램 로직을 관심사에 따라 별개의 부분으로 나눈다. 어플리케이션의 여러 곳에 걸쳐 있는 기능은  cross-cutting concerns 이라 불리어진다. 그리고 그 것들의 cross-cutting concerns은 비즈니스 로직으로부터 개념적으로 나누어진다. 로깅, 트랜잭션, 시큐리티, 캐시, 그외 등등 측면의 많은 예가 있다. OOP에서 모듈화의 핵심 단위는 클래스이다. 그에 반해, AOP의 모듈화 단위는 aspect이다. Dependency Injection은 객체를 서로로 부터 분리시켜주는 걸 돕는다 그리고 AOP는 그 객체들이 영향을 끼치는 것으로 부터 cross-cutting concerns 을 분리시켜준다. 스프링 AOP 모듈은 어플리케이션을 intercept하는 intercepter를 제공한다. 예를 들어, 메소드가 실행될 때 메소드 실행 전/후 추가 기능을 추가 할 수있다.

### AOP Terminologies
* Aspect : cross-cutting되는 요구를 제공하는 API 들의 집합 모듈. 예를 들어, 로깅 모듈은 로깅을 위한 AOP의 Aspect를 호출 할 것이다. 어플리케이션은 필요에 따라 aspect의 수에는 제한이 없습니다.
* Join point : 이것은 어플리케이션의  AOP aspect 를 플러긴 할 시점을 표현한다. 스프링 AOP 프레임워크를 사용하여 동작하는 실제 장소이다.
* Advice : 이는 실제 메소드 실행 전/후에 가져지는 실제 작업이다. 이 실제 코드 부분은 스프링 AOP 프레임워크에 의해 프로그램 실행 중에 호출된다.
* Pointcut : advice 가 실행되야하는 하나 이상의 Join point 집합이다. expressions 이나 patterns 을 사용해서 명시해준다.
* Introduction : Introduction는 새로운 메소드나 어트리뷰트를 이미 존재하는 클래스에 더해주는 것을 허락한다.
* Target object : 하나 이상의 aspect들에 의해 Advice 가 작동할 객체. 이 객체는 항상 proxied object 이다. 또한, advised object로서 언급된다.
* Weaving : Weaving은 다른 어플리케이션의 타입들과 aspect 들을 연결해주는 과정 또는 advised object를 만드는 객체이다. compile time, load time, 또는 runtime 에 마무리된다.
### Types of Advice
* before : 메소드 실행 전에 advice가 실행된다.
* after : 이 것의 결과에 상관 없이 메소드 실행 후에 advice가 실행된다.
* after-returning : 메소드가 성공적으로 실행 됐으면 메소드 실행 후에 advice가 실행된다.
* after-throwing : 메소드에 예외가 발생 했으면 메소드 실행 후에 advice가 실행된다.
* around : 메소드 호출 전후에 advice가 실행된다.

### Custom Aspects Implementation
