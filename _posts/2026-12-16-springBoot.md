---
layout: post
title: "Spring boot"
date: 2026-12-16
---


#  Spring boot를 배우게된 이유
한국은 백엔드 프레임워크 중 스프링의 비중이 엄청 크다고 생각한다.<br/>
내가 사용했던 node.js express나 파이썬의 Django, flask등도 있겠지만,<br/>
일단은 스프링은 공부해놔야겠다고 생각해서 해보게 되었다.<br/> 

# 개발환경
내 맥스튜디오 로컬에서 진행하기로 했다.<br/>
OrbStack의 ubuntu에서 하려고 했는데, 스프링 IDE로 많이 쓰는 인텔리제이 IDEA가 원격접속기능을<br/>
사용하려면 유료 라이센스가 필요하다고 한다.<br/> 
자바는 WORA(Wirte Once Run Any Where)라는 개념이 있다.<br/>
한번 작성한 소스코드로 OS, CPU 아키텍쳐 상관없이 실행할 수 있게 해준다는 개념이다.<br/>
그래서 맥에서 작성해도 어디서든 실행될테니 로컬에서 진행하기로 했다.<br/>

제미나이가 말하길 Java는 21버전으로 사용하는게 좋다고 했다.<br/>
Spring Boot 3.x / 4.x 생태계 완벽 호환: 현재 Spring 생태계는 Spring Boot 3 이상이 표준이며,<br/>
Java 17과 21 모두 문제없이 동작해서 Java 21을 설치해 두면 17 기반의 모든 강의, 예제, 프로젝트를 그대로 실행할 수 있다고 함.<br/>
그래서 자바21과 IDEA, 스프링부트 4.2로 해보기로 함.
![pic]({{ site.baseurl }}/assets/images/261216/1.png)<br/><br/>

# 자바와 IDEA 설치하기
둘다 맥의 brew로 아주 손쉽게 설치할 수 있다.<br/>
brew install --cask temurin@21 / brew install --cask intellij-idea
![pic]({{ site.baseurl }}/assets/images/261216/2.png)![pic]({{ site.baseurl }}/assets/images/261216/4.png)<br/><br/>
그리고 JAVA_HOME 환경변수를 path에 꼭 추가해주자.
![pic]({{ site.baseurl }}/assets/images/261216/3.png)<br/><br/>

# Spring 프로젝트 생성
IDEA를 열면 바로 보이는 +New를 누르거나 윗쪽 메뉴에서 file -> New Project를 누르면 아래와 같은 창이 뜬다.<br/>
![pic]({{ site.baseurl }}/assets/images/261216/5.png)<br/><br/>
제네레이터 항목에서 Spring boot, 적당한 프로젝트 이름을 입력해주고, Language는 꼭 java로 타입은 Gradle-Groovy로 패키징은 Jar로 하기.<br/>
![pic]({{ site.baseurl }}/assets/images/261216/6.png)<br/><br/>
Next를 누르면 의존성 어쩌구가 나오는데, Spring Boot DevTools, Lombok, Spring Web 3가지 체크해주자.(스프링 개발툴과 로깅, 디버깅 모듈이랄까)<br/>
생성 후 IDEA의 Run 버튼을 눌렀을 때 오류가 떴었는데,<br/>
맥OS에서 exFAT형식으로 포맷되었으면 발생할 수 있는 오류라고 한다.<br/>
아래 방법대로 해결.<br/>
![pic]({{ site.baseurl }}/assets/images/261216/9.png)<br/><br/>

# Spring의 전체적인 구조
node.js express는 router와 view(html) 그리고 scprits로 구성했었는데, 스프링도 비슷하다.<br/>
들어오는 url에 따라 요청을 분류해주는 해주는 것이 Controller.<br/>
express에서 사용했던 app.use("url", 라우터.js)<br/>
@RequestMapping("주소")로 1차 분류를 해주고<br/>
컨트롤러 클래스 내부에서 @GetMapping({서브주소들})로 세부 라우팅을 정한다.<br/>
view의 경우 클라이언트가 받는 데이터가 된다. (html, json, etc...)<br/>
scripts의 경우 스프링에서 model, service가 되는데, DB 처리나 실제 수행할 로직을 담당한다.<br/>
이번에 나는 front는 예전에 잠깐 배웠던 React로, back은 Spring으로 해보고자 한다.<br/>
넓게 봤을 떄, express와 비슷한데, 조금 더 엄격한 느낌이다.<br/>

# DTO(Data Transfer Object)
Request와 Response를 구조화 시킨 객체이다.<br/>
express에서는 라우터를 정의하면서 request, response 객체를 한번에 인자로 받아서 사용해줬다면<br/>
spring은 정의를 해줘야한다. 요청, 응답 각각, 구조는 개발자 마음대로.<br/>

# Service
서비스는 실제 요청받은 것을 처리하는 파트이다.<br/>
컨트롤러에서 서비스의 메소드를 호출하여 실제 작업을 함.<br/>

# 예제 작성
![pic]({{ site.baseurl }}/assets/images/261216/13.png)<br/><br/>
일단 GET(HomeContrloller), POST(TaskControllerTask1) 예제만 작성했다. 구성은 위의 사진과 같다.<br/>
같은 URL이라면 하나의 컨트롤러 파일안에 GET과 POST 맵핑을 작성하는게 맞지만, 일단 2개로 나누어 작성했다.<br/>
UPDATE나 DELETE는 POST와 비슷할 것이라고 예상.<br/>
dto는 각 컨트롤러에서 사용하는 요청,응답 객체의 설계도. record 타입으로 선언하면 알아서 json으로 변환해서 전달해준다고 한다.<br/>
옛날 학부에서 자바 배울때 썼던, 클래스 내부 값을 얻는 Getter, 클래스 변수를 설정하는 Setter도 자동으로 만들어준다고 함.<br/>
Get의 경우 응답만 해주면 되니까 dto에서 HomeResponse 파일 한개만 생성했고, Post의 경우 처리를 위해 유저가 보낸 값들이 필요함으로 request, response 2개를 만들었다.<br/>

# HomeController (GET)
![pic]({{ site.baseurl }}/assets/images/261216/16.png) ![pic]({{ site.baseurl }}/assets/images/261216/16-1.png)<br/><br/>
@RestController는 HTML 화면(View) 대신 JSON이나 XML 같은 순수 데이터(객체)를 응답으로 반환하는 컨트롤러를 지정하는 어노테이션이다.<br/>
@RequestMapping()은 당연 요청할 때의 Url. /api로 시작하는 Request는 HomeController로 온다.<br/>
@GetMpping({})는 RequestMapping으로 분류된 url중 중괄호에 해당하는 주소를 포함하고 있는 요청을 처리하도록 지정해준다.<br/>
유저가 요청을 보내면 1차로 RequestMapping으로 분류하고 2차로 GetMapping으로 분류하는 것.<br/>
클래스 내부를 보면 ResponseEntity<자료형>이라는 객체가 반환형으로 지정되어 있는데,<br/>
dto에서 정의한 response 객체를 전달하기 위한 템플릿정도로 생각하자<br/>
그래서 홈 컨트롤러를 풀어보면, http://도메인/api로 들어오는 요청을 받고,<br/>
그 중에서 /api, /api/, /api/home의 주소를 가진 요청이 들어올 경우 home() 메소드가 호출되는 것이다.<br/>
HomeResponse에서 구성을 status, msg, serviceName, serverTime 이렇게 4개를 json으로 응답하도록 구성했다.<br/>
그래서 컨트롤러를 보면 각 key값에 맞는 value를 작성해서 returen 해주었다.

# TaskControllerTask1 (POST)
![pic]({{ site.baseurl }}/assets/images/261216/17-1.png) ![pic]({{ site.baseurl }}/assets/images/261216/17-2.png)<br/><br/>
![pic]({{ site.baseurl }}/assets/images/261216/17.png)<br/><br/>

POST 요청의 경우, 유저가 보낸 데이터를 3개로 정의했다. jobId, actin, userId. 페이지에서 사용하고 싶은 내용에 맞춰 변경하면 된다.<br/>
응답의 경우 알려주고 싶은 내용들을 정의하면 된다.<br/>
TaskController도 데이터를 주는 컨트롤러이니 RestController 어노테이션을 했고 RequestMapping으로 요청받을 url을 지정해주었다.<br/>
위에도 적었지만 원래대로라면 /api를 처리하는 HomeController에서 PostMapping을 사용해야하지만 일단 나눠놨다.<br/>
@RequiredArgsConstructor의 경우 의존성 주입(DI)를 간략화해준다고 하는데, final이나 @NonNull이 붙은 변수를 바로 사용할 수 있게 해주는 것.<br/>
POST 요청을 처리할 때, 붙혀주면 될것 같다.<br/>
이번에도 메소드의 반환형으로 ResponseEntity<자료형타입>을 적어주고 메소드를 작성함.<br/>
dto에 정의한 Task1Request를 인자로 받는다.<br/>
어노테이션 덕분에 taskService의 메소드 registerTask를 바로 호출할 수 있다.<br/>
그렇게하여 생성된 response 객체를 응답해주면 끝.<br/>

# Task1Service
![pic]({{ site.baseurl }}/assets/images/261216/18.png)<br/><br/>
실제 응답을 만들어주는 클래스.<br/>
서비스 어노테이션은 스프링에게 실제 로직을 처리하는 클래스라는 것을 알려주고 스프링 부트가 제공하는 기능들을 사용할 수 있게 해준다고 한다.<br/>
Skf4j는 lombok의 로깅 모듈이다.<br/>
반환값으로 Task1Response에서 정의한 구조 그대로 작성.<br/>


# 동작확인
터미널에서 curl로 요청을 보내보자.<br/>
POST 요청의 경우 -d 옵션을 주어 미리 정의했던 Task1Request에 맞는 값들을 넣어주자.<br/>
![pic]({{ site.baseurl }}/assets/images/261216/14.png)<br/><br/>
![pic]({{ site.baseurl }}/assets/images/261216/15.png)<br/><br/>

다음은 받은 json들을 React 화면에 띄워보기를 할 예정이다.
끝.