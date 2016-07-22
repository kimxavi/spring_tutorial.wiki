### Core Container
코어 컨테이너는 Core, Beans, Context 그리고 Expression Language(EL) 모듈로 이루어져 있다.
* Core : 코어는 IoC와 DI 기능을 포함하고, 프레임워크의 핵심적인 부분이다.
* Bean : 팩토리 패턴을 구현한 BeanFactory를 제공한다.
* Context : 코어와 빈 모듈에 의해 제공되는 견고한 기반을 바탕으로 그것을 정의하고 구성하는 개체에 액세스 할 수있는 매체이다. ApplicationContext에 인터페이스는 컨텍스트 모듈의 중심점이다.
* SpEL은 쿼리 및 런타임 객체 그래프를 조작하기위한 강력한 표현 언어를 제공한다.