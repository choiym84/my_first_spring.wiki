# step 20 : add Post entity

이제 게시판 만들기의 첫 스텝이다. 먼저 게시글의 도메인으로 Post를 만들려고 한다. Member를 만들 때와 동일하게 만들면 된다.

하지만 setter를 막아두었다. 객체에서 손 쉽게 setter를 통해 값을 변경하도록 여러 둔다면 문제가 발생할 수 있기 때문이다. 그 외에는 별다른 차이점은 없다.

`private Long id;`

`private String title;`

`private String content;`

`private String writer;`

`private LocalDateTime createdAt;`

이렇게 5개의 필드를 만들었다.

id는 @Id와 @generatedvalue를 통해서 db차원에서 값을 1씩 늘려가며 주도록 하였다.