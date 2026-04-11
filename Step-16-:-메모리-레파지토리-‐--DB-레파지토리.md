`@Entity`<br>
`@Id`<br>
`@GeneratedValue(strategy = GenerationType.IDENTITY)`<br>
를 활용해서 DB를 연결할 수 있다.

1. `@Entity`<br>
 해당 클래스가 DB테이블임을 선언한다. JPA는 이걸 보고 **Member 클래스 = member 테이블** 이라고 판단하게 된다.
 내부적으로 아래와 같은 동작이 이루어진다.
 * JPA가 클래스 분석
 * 테이블 구조 생성
 * 객체 ↔ 테이블 매핑

 `@Entity(name="~~")`을 하면 엔티티에 이름을 줄 수 있다. **테이블에 이름을 다는 것이 절대 아니다.**

 @Table(name = "member")을 통해 테이블 이름을 붙일 수 있다.


2. `@Id`<br> 
 필드 위에 붙여서 쓸 수 있는 애노테이션이고 테이블의 PK역할을 부여한다. 이것이 없으면 절대 안된다. 이것을 통해 객체를 구분하기 때문이다.

3. `@GeneratedValue(strategy = GenerationType.IDENTITY)`
 PK 값(ID값)을 어떻게 생성해 나갈지 그 전략을 결정하는 에노테이션이다.
 * IDENTITY : db에서 생성하는 대로 받아오는데 보통 1씩 증가하는 방식. 직관적이긴 하지만 insert()를 해야 그 값을 알 수 있다. (batch 처리 불가)
 * SEQUENCE : db의 시퀀스 객체를 사용. 미리 그 값을 알 수 있음. (batch)가능
 * AUTO : JPA가 db별로 알아서 선택함.
 * TABLE : ID를 위한 테이블을 따로 만듦.
위와 같은 전략들이 있다. 보통 IDENTITY방식을 많이 사용함.


🍅`@Columns`

이 어노테이션을 쓰면 객체의 필드와 테이블의 컬럼을 매칭할 수 있다.
추가로 여러 옵션을 줘서 not null이나 unique등을 객체의 필드에 지정해 줄 수 있다.



