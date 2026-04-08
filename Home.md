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

## step9
* 지금까지 만든 서비스, 레파지토리 계층을 Controller와 연결해서 Member등록 및 조회 기능 만들기.

같은 주소로 Post, Get 방식의 엔드포인트를 만든다.
Get을 하면 Form.html을 반환하고 Form.html에서 Post 방식으로 form 제출을 하면 들어와서 join()을 진행한다.
Post /member/new 에서 곧바로 html으로 반환하면 브라우저에서 새로고침할 시 똑같은 Post요청이 들어오게 된다.(같은 멤버가 또 계속 생성되는 문제가 생길 수 있다.)
PRG(Post-Redirect-Get)패턴을 통해서 해결할 수 있다.

POST방식은 Request body에 정보를 넣어서 전달한다. key-value형태로 전달한다. controller에서 받아 볼 수 있는 방법이 몇가지 있다.
1. @RequestBody : body에 실려온 json 데이터를 자바 객체로 만들어준다. 객체가 없다면 Map을 통해 key-value형태로 받을 수 있다.
2. @RequestParam("key") : x-www-form-urlencoded 형식으로 들어오면 key이름과 변수명이 같거나 "key"의 값과 폼의 key가 같다면 그 value를 가져온다. 혹은 저 쌍을 Map으로 받을 수도 있다. 
3. DTO와 같은 폼객체를 쓰는 것도 방법이다. 요청 파라미터의 키를 보고 객체에서 같은 이름을 가진 setter/getter가 있다면 스프링에서 알아서 값은 채운 객체를 만들어준다. 즉 다음과 같은 3가지가 맞아야 한다. i) form input의 name 속성. ii) 객체 필드 이름. iii) setter 이름. 이걸 만족하면 Spring에서 자동으로 **바인딩**을 해준다. 사실 이 방식은 @ModelAttribute를 생략한 형태가 되는 것이다.



### PRG란
Post-Redirect-Get의 순서대로 하는 것이다.
* 기존 방식
1. Post /member/new로 보낸다.
2. 객체를 생성해서 메모리에 저장한다.
3. html 파일 반환.
4. 근데 그 상태에서 새로고침을 하면 Post /member/new를 다시 실행하게 된다. 새로고침은 가장 마지막 동작으로 다시 하는 것이다. (Post는 멱등성을 가지지 않음)
5. 새로고침 할 때마다. 동일한 값을 가진 객체가 중복되어 생성된다.

* PRG 패턴
1. Post /member/new로 보낸다.
2. "redirect:/member/members"를 반환한다. 이 작업이 리다이렉트인데 서버에서 브라우저에게 다른 요청을 보내도록 안내하는 것이다.
3. 위와 같이 하면 브라우저는 GET /member/members를 보내게 된다. 이 상태로 새로고침을 하면 마지막 요청인 get요청을 하므로 기존방식에서 생기던 문제를 해결할 수 있다.


## step10
* MemberForm로 Post요청을 처리함. Spring이 알아서 바인딩을 해서 객체를 만들어준다. 거기서 뽑아서 원하는 것만 쓰면 된다.

## step11
* join()에서 이름이 중복 되었을 때 예외를 잡아서 처리한다.
* 가입에 성공했을 때와 실패 했을 때 분기하여 다른 문제를 처리해야 한다.

1. 서비스 계층에서 동일한 이름으로 등록이 들어온다면 IllegalStateException을 터뜨리고 있다.
2. 동일하게 빈 값이 들어오거나 null값이 들어오면 IllegalArgumentException를 떠뜨리고 있다.
지금은 위에 두가지의 문제가 생기면 예외가 그냥 터진다. 어디선가 잡아서 처리를 해줘야 정상적으로 프로그램을 수행할 수 있다.

controller 계층에서 예외를 처리해줘야 한다. try-catch문으로 할 수 있다.
만약 위에 두가지의 문제가 생기면 catch문에서 잡아서 처리를 한다. Model에 값을 넣어준다. 그럼 view에서 처리를 한다. 정상적인 흐름이면 PRG로 흘러갈테지만 예외가 터지면 다시 form을 반환하면 된다. form.html에는 Model에 예외가 있다면 빨간 색으로 예외 메세지를 띄어주는 코드가 들어가 있다.

## step 12
* 이미 있는 이름을 넣어서 제출 했을 때. 폼은 초기화 되는 상태였다.
* 만약 중복된 이름을 넣으면 제출 폼에 그대로 그 이름을 남겨놓는 작업을 진행해보자.

1. 예외가 발생했을 때 form.html을 바로 가져오도록 되어 있다. 그럼 model에 들어온 name을 넣어서 view에서 꺼내서 쓰면 된다.
2. 그렇게 했는데 form.getName()을 해서 name만 넣는 것보다. MemberForm자체를 넘겨서 view에서 타임리프로 꺼내서 쓰는 것으로 했다.

## step 13
* 패키지 정리. Controller따로 모아두는 controller패키지 생성.
* Get /member/new에서 문제가 있었음.

1. step 12에서 중복된 이름이 들어오면 그대로 form 칸에 이름을 남겨 놓는 로직을 썼었음. 그 과정에서 Model에 Memberform객체를 넣어서 html에서 값을 넣어주도록 되어 있음.
2. 현재 Get /member/new를 하면 html의 타임리프가 객체를 꺼낼만한 Model도 없고 객체도 없었음.
3. Get 방식 메소드에서도 Model에 빈 객체를 생성하여 넘겨줘서 바인딩이 되도록 해서 문제를 해결함.

### 하지만 몇 가지 의문이 있음.
1. 매 Get요청마다 쓰이지 않는 MemberForm 인스턴스가 생성되는데 성능이나 리소스에 문제는 없을까?<br>
 * 매우 가벼운 객체를 만드는 것이라 거의 부담이 없음. 오히려 뷰가 깨지는 것이 문제임. 응답이 끝나고 나면 GC에 의해 버려짐.

2. get방식에서 넘겨주는 객체를 그대로 가져와서 post에서 쓰는 것은 불가능한가? 가능하더라도 효율적인가?<br>
 * REST API는 stateless인데 get방식에서의 객체를 서버가 가지고 있다가 post에서 받아서 작업을 하는 것은 stateless가 아니게 됨.

