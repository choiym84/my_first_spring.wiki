추상화와 구현을 나누는 작업이다. 구현에 의존하게 된다면 그 구현체가 바뀐다면 그 의존을 전부 다 바꿔줘야하지만 추상화에 의존한다면 설정만 해준다면 별다른 코드의 변경없이 구현체를 바꿔 낄 수 있다. 

그래서 지금까지의 Repository 두 개, JPA와 Memory 레파지토리의 추상화 MemberRepository 인터페이스를 만들면 된다. 그리고 그 두 구현체는 이 인터페이스를 구현하면 된다.

## 문제 발생
그렇게 두 개를 구현체로 두고 서버를 돌렸는데 실행이 되지 않는다. 사실 의도된 에러이다.

`Parameter 0 of constructor in com.example.springstart.service.MemberService required a single bean, but 2 were found:`

`- jpaMemberRepository: defined in file[/Users/choiym/study/spring/springstart/build/classes/java/main/com/example/springstart/repository/JpaMemberRepository.class]`

`- memoryMemberRepository: defined in file [/Users/choiym/study/spring/springstart/build/classes/java/main/com/example/springstart/repository/MemoryMemberRepository.class]`

이렇게 위와 같은 메시지를 주는데 살짝보면 MemberService는 하나의 빈을 요구하는데 2개나 있다는 것을 말한다. 그리고 친절히 찾은 두개를 말해주는데 우리가 만든 2개의 레파지토리이다.

## 이제 해결을 해보자
3가지 방법이 있다고 한다.
1. @Primary 어노테이션 붙이기
2. @Qualifier("jpaMemberRepository")
3. 설정 빈 만들기

여기선 1번 방법을 선택했다. @Primary 어노테이션이 붙어있는 레파지토리 구현체가 우선적으로 주입이 되게 된다. 그래서 위와 같은 문제가 없어지게 된다.

2번 방법은 주입 받는 대상의 파라미터에 붙여서 사용하는데 저 뒤에 "jpaMemberRepository"를 통해서 원하는 구현체 클래스의 이름을 넣어서 그것을 끌어오도록 지정할 수 있다.

3번 방법은 설정클래스는 만들고 거기에서 어떤 객체를 주입할지 설정하는 것이다. 그럼 그것을 Spring이 보고 맞게 넣어준다. 
이 설정 클래스 방식을 쓰려면 @Repository와 같은 자동 빈 등록 어노테이션을 제거해줘야 한다.

###

설정 빈을 수동으로 만드는 경우를 좀 더 자세히 보면

스프링이 돌면 ApplicationContext라는 스프링 표준 컨테이너가 생성된다.

거기서 @Configuration이 붙은 빈 설정 코드에서 설정에 맞게 의존성이 주입된다.

이때는 @Repository, @Service 등 없이 @Bean으로 설정을 하고 메소드 형식으로 주입하면 된다.

@Autowired도 의존성 주입을 하는 에노테이션이긴 한대 설정 파일 없이 그 객체의 생성자에 붙여서 의존성을 넣어줄 수 있다.
