---
layout: post
title: "epoll 서버 만들기"
date: 2026-09-06
---


# epoll은 무엇인가.
제미나이가 말하길.<br/>
epoll(Event Poll)은 리눅스 운영체제에서 수많은 네트워크 소켓이나 파일에서 발생하는 입출력(I/O) 이벤트를 매우 빠르고 효율적으로 감시하고 처리하기 위해 만든 고성능 I/O 통지 메커니즘이라고 한다.<br/>
학부시절 기초로 배웠던 select / poll은 이벤트가 발생한 소켓을 순차검색을 해서 처리해줬지만<br/>
epoll은 이벤트가 발생한 소켓만 모아서 처리할 수 있다.<br/>
성능 좋다는 이야기. 시간 복잡도가 빅오1이라던가.<br/>

# epoll 주요 함수
epoll_create(), epoll_ctl(), epoll_wait()<br/>
각각 이벤트가 발생한 소켓을 모아두기 위한 epoll 객체 만들기, epoll 객체에 이벤트 발생 유무를 검사할 소켓을 추가/수정/삭제, 이벤트 발생할때까지 기다렸다가 처리.<br/>

# epoll의 동작방식
epoll_wait에서 실제 이벤트가 발생했는지 판단하는 기준에는 Level Triggered(LT)와 Edge Triggered(ET)가 있다.<br/>
고성능 서버를 지향한다면 엣지트리거를 쓰도록하자.<br/>
데이터가 처음 들어온 순간 딱 한번만 알람을 준다. 알람 체크는 시스템이 알아서하니 우리는 그 타이밍에 처리만 신경쓰자.<br/>

# 시작하기전 vscode에 LLM 연동부터 먼저...
vscode에 continue라는 확장프로그램을 설치하면 LLM에 연동할 수 있다고한다.<br/>
![pic]({{ site.baseurl }}/assets/images/260906/1.png)<br/><br/>
설치하고 config.yaml을 잘 작성해주면 나의 Qwen3.8 27B를 사용할 수 있게된다.
![pic]({{ site.baseurl }}/assets/images/260906/2.png)<br/><br/>

# 코드 작성
Qwen에게 epoll을 따로 클래스로 만들어 달라고 부탁했다. "딸깍"<br/>
일단 헤더부터.<br/>
![pic]({{ site.baseurl }}/assets/images/260906/3.png)<br/><br/>
근데 좀 별로여서 전 직장에서 배운 코드 스타일로 작성했다. 일단 부탁하면 코드 작성을 해주긴 한다.<br/><br/>
socket() 함수로 서버 소켓을 만들어주고, sin_addr 어쩌구들 잘 설정해주고 epoll을 사용하기 위해 중요한 설정 2가지를 해준다.<br/>
![pic]({{ site.baseurl }}/assets/images/260906/4.png)<br/><br/>
fcntl 함수를 이용해서 만들었던 소켓의 플래그에 O_NONBLOCK을 추가해준다. 그래야 엣지트리거 방식을 잘 운용할 수 있다.<br/>
linger는 소켓이 close()되면 버퍼에 남은 데이터를 다 버리는 설정.<br/>
모든 일에는 미련이 없어야한다.<br/>
![pic]({{ site.baseurl }}/assets/images/260906/5.png)<br/><br/>
이제 epoll 객체를 만들어서 이벤트를 감시할 서버 소켓을 등록해준다.
m_event는 이벤트가 발생한 소켓을 모아두는 공간이라고 생각하면 된다.
그리고 루프를 돌면서 epoll_wait으로 이벤트를 기다리기만 하면 끝.<br/>
비동기이기 때문에 typedef로 함수 포인터를 정의하여 callback 처리하기.<br/>

# make 사용하기.
모든 소스를 하나씩 컴파일해서 링킹하기는 귀찮으니 예로부터 전해저온 강력한 툴 make를 이용하기로 한다.<br/>
이것도 Qwen에게 "만들어줘" 시전.<br/>
![pic]({{ site.baseurl }}/assets/images/260906/6.png)<br/><br/>
만들어준 makefile에 내가 좀 수정해서 사용.<br/>
이제 make를 터미널에 타이핑해보면 아래와 같다.<br/>
![pic]({{ site.baseurl }}/assets/images/260906/7.png)<br/><br/>
잘 생성이 되었다.<br/>
테스트는 다음 포스팅에서 간단한 클라이언트 만들고...<br/>
끝.