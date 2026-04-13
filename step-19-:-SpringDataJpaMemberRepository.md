# SpringDataJpaMemberRepository

레파지토를 SpringData의 JPA로 구현해보고자 한다.

JpaRepository<T, ID>와 MemberRository를 상속받는 인터페이스 SpringDataJpaMemberRepository를 생성한다.

그리고 이 인터페이스에 @Primary를 달아주고 이 외에 아무런 변경없이 서버를 띄어도 아무런 문제 없이 돌아간다. 어떻게 된 것일까?

## 과정

`JpaRepository<T, ID>`을 상속받는다면 스프링이 런타임이 구현체를 만들어낸다.

이 인터페이스에 메서드를 명시할 수 있다. 이 메서드에는 마법이 있다. 메서드 명을 기반으로 쿼리를 만들어준다. 예시를 들어보면

Member findByName(String name);이라는 메서드를 선언해두면 저것을 바탕으로 쿼리를 만드는데 Member라는 엔티티의 name이라는 필드를 가져오는 쿼리를 알아서 만들게 된다.

**그럼 다른 메서드들은?**

사실 기본적인 메서드(`findAll()`, `save()` 등)는 JpaRepository가 이미 갖고 있어서 따로 선언하지 않아도 된다.

어찌 되었든 JpaRepository를 쓰면 직접 EntityManager 나 JPQL을 안 써도 됩니다.
