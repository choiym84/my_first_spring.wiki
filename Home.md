# My first spring 프로젝트를 하면서 시도해보게 된 것들을 기록해두는 곳입니다.

## step0

* spring initializer에서 스프링 프로젝트 생성.
* github 레파지토리와 프로젝트 연결.

### 인텔리제이에서 git 연결과정
1. settings에서 github 계정 추가.
2. 상단 메뉴 VCS - Enable Version Control Integration - git 선택
3. github에서 my_first_spring 레파지토리 생성 - git remote add origin "~"으로 내 로컬 레파지토리와 깃허브 레파지토리 연결.
4. 로컬에서 커밋을 했다면 git push origin master를 통해 master브랜치에 push 할 수 있음.

⚽️ 해당과정에서 터미널에서 진행하다보니 다시 git 인증을 요구했다.github의 developer settings에서 Personal access tokens- Tokens(classic) - Generate new token (classic)로 발급받아 진행하면 된다.

## step1

* controller만들어서 요청 받아보기
HelloController.java 파일을 만들어서 요청을 받는 엔드포인트 생성. @Controller로 등록하고 @GetMapping("/hello")로 요청 받으면 문자열 출력해줌.
1. @Controller : 요청을 처리는 컨트롤러임을 알리고 bean 등록을 한다. 각 엔드포인트의 리턴값에 해당하는 view를 찾아서 반환한다.
2. @ResponseBody : return 값 그대로를 응답으로 보냄


## step2

* html을 반환하는 엔드포인 /hello-view 만들기.
HelloController에 hello_view() 메소드의 반환으로 "hello"를 줌. 그럼 template/hello.html을 찾아서 반환해줌.

## step3

* 요청 파라미터를 받아서 처리하기.
/hello-mvc로 요청이 들어온다.

1. @RequestParam()으로 url에 있는 쿼리파라미터의 값을 가져올 수 있다. value를 통해서 키 이름으로 가져오거나 변수명을 동일하게 맞춰서 그냥 가져올 수도 있다.(심지어 int, Spring같은 기본타입이면 @RequestParam 자체를 생략할 수도 있다.)
2. Model을 파라마터로 받는다. 요청이 들어오면 스프링에서 model을 만들어준다. model.addArrtibute를 통해서 값을 넣을 수 있다.
3. view에서 타임리프 탬플릿을 통해 Model에 있는 변수를 꺼내와서 화면에 출력해줄 수 있다. th:text로 가능.

## step4
* html에서 form 제출 하고 그것을 그대로 hello-mvc로 받는다.

1. /form 을 통해서 form.html을 반환한다. 여기서 /hello-mvc로 get방식으로 form제출할 수 있다.
2. 그럼 step3의 방식과 마찬가지로 화면에 쿼리파라미터로 받은 값을 출력할 수 있다.

## step5
* 컨트롤러에서 service계층을 분리하기
1. service/HelloService.java에 서비스계층을 분리한다. @Service를 붙여서 스프링에 알린다. 그럼 bean으로 등록된다.
2. controller 필드에 service를 만들고 생성자 주입으로 받아오도록 한다. 그럼 spring에서 보고 알아서 service를 찾아서 넣어준다.

## step6
* Member 도메인 만들기
* Memory로 돌아가는 MemoryMemberRepository만들기.

1. 회원이라는 것을 나타낼 객체가 필요하다. 그것이 Member.java 객체이다. 필드로는 현재는 id와 name만 만든다. 변경을 막기 위해 getter/setter를 생성하여 필드에 접근할 수 있도록 함.(아직 완전한 캡슐화는 아님)
2. MemoryMemberRepository에서 HashMap<Long,Member>로 멤버객체를 저장한다.
3. save(), findAll(), findByname() 의 함수를 구현한다.

## step7
* memberService 만들기, join() 기능과 findMember() 기능 구현.

생성자 주입으로 MemberService에 MemoryMemberRepository를 넣었다.
1. join()에선 같은 이름을 가진 멤버가 들어오면 가입에 실패하는 로직을 구현한다.
2. findMember()는 저장된 모든 멤버를 List<Member> 형식으로 반환한다.
=> repository계층에선 데이터 저장/조회 역할을 하고 service계층에선 가입 규칙을 정의 하고 있다.

## step8
* memberService 테스트 코드 작성하기.

join()이 잘 되는지, join()할 때 같은 이름으로 시도하면 잘 막히는지, findMembers()하면 전부다 찾아 오는 지 확인하는 테스트 코드 작성. 아래 라이브러리의 assert를 통해 검증

  1. assertEquals(expected, actual) 기대한 값과 실제 값이 같은지 assertEquals(2, members.size()); assertEquals("kim", found.getName());
  2. assertNotNull(value) null이 아닌지 assertNotNull(found);
  3. assertNull(value) null인지 assertNull(found);
  4. assertTrue(condition) 조건이 참인지, assertTrue(members.size() > 0);
  5. assertSame(expected, actual) 같은 객체인지
  6. assertThrows(Exception.class, () -> ...) 예외가 발생하는지


