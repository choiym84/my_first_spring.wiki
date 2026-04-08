# H2 데이터베이스
가볍고 빠르게 사용할 수 있어서 학습/테스트 용으로 많이 쓰이는 데이터베이스라고 한다. 3가지 방법으로 쓸 수 있다.
1. In-Memory : JVM 메모리에 띄워서 쓴다. Spring 서버가 내려가면 휘발된다.
2. 파일 db : 파일에 정보를 저장해두는 것 같다.(자세히는 모름) 서버가 내려가도 휘발되지 않을 것 같다.
3. server : mysql처럼 db서버를 띄우고 spring 서버와 tcp소켓으로 네트워크 연결을 해서 쓰는 방식이다.

1,2번은 Embedded방식인데 JVM에 올려서 RAM에서 돌아가게 한다. 1번은 JVM을 내리면 사라지는데 2번에선 파일 db는 디스크에 정보를 저장해두었으니 나중에 또 쓸 수 있다.

이번 step14에선 1번 방식인 In-Memory 방식을 사용할 예정이다. 아래는 설정 방법이다.

먼저 build.gradle에서 의존성을 추가해주어야 한다.<br>
`implementation 'org.springframework.boot:spring-boot-starter-data-jpa'`<br>
`runtimeOnly 'com.h2database:h2'`<br>
`runtimeOnly 'org.springframework.boot:spring-boot-h2console'`<br>
을 추가해준다. (runtimeOnly:실행시에만 필요한경우, implementation:실행 + 코드)

h2database의 드라이버와 UI를 위한 콘솔을 가져온다. 하지만 이것만으론 부족하다. db설정은 했지만 실제 db 연결은 하지 않을 수 있기 때문이다.

그래서 JPA도 끌고 오는데 그렇게되면 Spring이 알아서 DB Source 생성 -> EntityManagerFactory 생성 (JPA 준비) -> Hibernate 초기화 (JPA 구현체 동작 시작) -> DB connection 실제 오픈 (여기서 mem DB 생성됨) 까지 하게 되어 db와 연결이 되게 된다.

파일 db나 서버 db는 연결이 되지 않아도 파일이 존재하거나 생성하는데 메모리 db는 연결 자체가 생성 조건이기 때문에 반드시 연결까지 시도해야 한다.

***

이제 application.properties에는 아래와 같이 추가한다.<br>
1. `spring.h2.console.enabled=true`<br>
2. `spring.datasource.url=jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1`<br>
3. `spring.datasource.driver-class-name=org.h2.Driver`<br>
4. `spring.datasource.username=sa`<br>
5. `spring.datasource.password=`<br>
6. `spring.jpa.database-platform=org.hibernate.dialect.H2Dialect`<br>
7. `spring.jpa.hibernate.ddl-auto=create-drop`<br>

1번은 h2-console UI를 띄어주는 설정이다.<br>
2번은 db를 연결할 주소인데 jdbc로 연결하고 h2 데이터베이스를 쓰고 메모리에 testdb라는 db를 쓰겠다는 것이다.뒤에 DB_CLOSE_DELAY=-1 앱이 있는동안은 db가 유지된다는 뜻.<br>
3번은 h2 데이터베이스의 드라이버를 쓰겠다는 것이다.<br>
4번,5번은 그냥 기본 설정이다.<br>
6번은 JPA 구현체인 Hibernate에서 H2를 쓰고 있다는 것을 알려주는 것인데 JPA는 db를 객체를 다루게 해주는 규격인데 sql문법은 RDB마다 다르므로 알려줘야 맞게 쓸 수 있다.<br>
7번은 자동으로 테이블 생성/삭제를 하는 것이다.<br>
