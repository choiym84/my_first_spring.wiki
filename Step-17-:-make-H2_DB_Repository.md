Memory DB로 돌아가던 애플리케이션을 H2 DB 레파지토리로 바꾸었다.

일단 여기서의 문제점은 이것을 참조하고 있는 서비스에서 직접 코드를 바꿔야 하는 문제가 있다. 

생성자 주입으로 서비스에 의존성 주입이 되어 있는데 이것을 바꾸려면 코드 전체를 바꿔야 했다.

이래서 인터페이스를 활용해서 구현과 추상화를 나누어서 만드는 것 같다.

## JpaMemberRepository
일단 EntityManager라는 것을 생성자 주입으로 받는다. EntityMananger는 JPA의 핵심 객체이다.

엔티티(객체)를 DB에 넣고 꺼내고 수정하는 모든 것을 대신 해준다.

이미 몇가지 CRUD작업들이 명시되어 있다.
* em.persist(user) : 객체 DB에 저장
* User user = em.find(User.class, 1L) : PK로 조회
* user.setName("kim") : 별도의 update없이 객체에서의 변경을 자동감지하여 적용된다.
* em.remove(user) : 제거

기본적인 CRUD뿐 아니라 직접 커스텀한 JPQL을 활용할 수 있다.

`em.createQuery("SELECT u FROM User u",User.class).getResultList();`

이렇게 하면 원하는 작업을 em단에서 추가해서 진행할 수 있다.

### EntityManager의 핵심 개념
1. 영속성 컨텍스트
em 안에 있는 _캐시 공간_ 이라고 볼 수 있다. 같은 데이터 조회시 DB를 다시 안가도 되고, 객체 동일성을 보장하고, 변경 감지 가능하다.

2. 트랜잭션과 함께 동작
여러 작업을 하나의 단위로 해서 DB에 지속적인 작업을 막고 하나라도 실패시 rollback하는 것이 트랜잭션인데 이렇게 돌아가게 해준다.

`@Transactional`을 통해서 메서드를 하나의 트랜잭션으로 묶을 수 있고 메서드가 정상적으로 끝나면 알아서 commit을 한다.

또한 em은 상태를 가지고 동기화 처리가 안되는 객체이기 때문에 **스레드 안전하지 않다**. 따라서 스레드마다 em은 따로 만들어진다.


## MemberService

레파지토리의 구현체가 바뀜에 따라 service가 주입 받는 레파지토리가 바뀌어야 한다.


***

**JPQL이란?**

테이블이 아니라 엔티티 객체를 대상으로 하는 쿼리 언어이다.

테이블이 아니라 엔티티 클래스로 접근 가능하고 컬럼이 아니라 객체 필드로 접근 가능하다.

SQL : `SELECT * FROM user WHERE age > 20;`<br>
JPQL : `SELECT u FROM User u WHERE u.age > 20`

객체지향적으로 쿼리 작성이 가능하고 DB에 독립적이며 연관관계 활용도 가능하다.


## 최종적으로 우리 작업의 흐름

  1. 컨트롤러가 memberService.join() 호출
  2. @Transactional 이 붙어 있으므로 스프링 AOP 프록시가 먼저 동작
  3. 스프링 트랜잭션 매니저가 트랜잭션 시작
  4. 필요한 경우 커넥션 풀에서 DB Connection 을 가져옴
  5. JPA용 EntityManager 가 현재 트랜잭션에 참여
  6. 리포지토리에서 em.persist(member) 실행
  7. 서비스 메서드가 정상 종료
  8. 트랜잭션 커밋
  9. SQL 반영
  10. Connection 반환

