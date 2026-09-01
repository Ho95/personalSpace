---
layout: post
title: "리눅스 개발 환경 in Mac"
date: 2026-09-01
---


# 리눅스 개발 환경 셋팅의 목적.
비록 업무의 대부분이 유지보수였지만 어쨋든 리눅스 환경에서 개발을 하긴 했다.<br/>
언제 다시 일을 하게 될지 모르겠지만 그래도 가끔식 해보면서 감은 익혀두고 있어야지<br/>
게다가 전 직장의 개발 환경은 무려 CentOS 6.10... 운영 환경도 CentOS 6.10과 7이었다.<br/>
CentOS는 이제 Stream인가 뭔가 엔터프라이즈용인 레드햇에 적용전 마루타 버전이 되었다고 해서<br/>
우분투로 셋팅해보기로 했다.<br/>  

# 가상화 툴의 선택
당연 Docker를 사용하려고 했으나 맥에서는 OrbStack이 좀 더 성능이 좋다나 뭐라나<br/>
바로 OrbStack 홈페이지로 가서 설치했다. 다운로드 클릭 ㄱ<br/>
![pic]({{ site.baseurl }}/assets/images/260901/1.png)<br/><br/>
dmg 파일을 이용하거나 brew를 이용해 설치할 수 있다.

# OrbStack 초기셋업
![pic]({{ site.baseurl }}/assets/images/260901/2.png)<br/>
나는 dmg 파일을 이용하여 설치했고, 앱을 실행하면 위와 같은 화면이 뜬다.<br/><br/>
![pic]({{ site.baseurl }}/assets/images/260901/3.png)<br/>
다음을 눌러주면 위와 같은 화면이 뜬다.<br/>
일단 나는 리눅스 개발 환경을 구성할 예정이니 제일 오른쪽 리눅스 선택<br/>
저기서 뚝딱뚝딱하고 만든 binary를 왼쪽의 docker로 실행하면 되지 않을까?<br/><br/>
![pic]({{ site.baseurl }}/assets/images/260901/4.png)<br/>
OS 고르고 버전 고르고 아키텍쳐 고르고 유저네임 추가해주고 크리에이트 클릭하면 끝<br/>
![pic]({{ site.baseurl }}/assets/images/260901/5.png)<br/>
그러면 요런 느낌으로 창이 나온다. 그리고 VM이 실행중.<br/>
이제 접속을 해보자.<br/><br/>
![pic]({{ site.baseurl }}/assets/images/260901/6.png)<br/>
터미널을 열고 orb -m VM이름을 타이핑해준다. 나는 VM만들때 이름을 ubuntu로해서 그대로 적어줬다.<br/>
uname -a 해보면 리눅스 어쩌구 커널이라고 뜬다. 성공<br/><br/>
![pic]({{ site.baseurl }}/assets/images/260901/7.png)<br/>
실제 VM의 FS는 로그인한 맥 계정의 홈 디렉토리 아래 OrbStack/VM이름에 구성되어있다.<br/><br/>
![pic]({{ site.baseurl }}/assets/images/260901/8.png)<br/>
일단 아무것도 없어서 gcc랑 네트워크 툴 설치.<br/>  

# vscode 원격접속
이전 직장의 경우 메인 개발 서버가 CentOS6를 사용했기 때문에 vscode로 원격접속을 못 했고,<br/>
대신 putty나 SecureCRT를 이용하여 ssh 접속 후, vi로 직접 개발했다.<br/>
전 직장 홈페이지 만들 때 사용하던 CentOS7은 그나마 vscode로 원격을 붙힐 수 있었기 때문에 매우 편리하게 사용햇었는데,<br/>
와 vscode 쓰다가 vi쓰려니 역체감이 엄청났다.<br/>
TMI는 여기까지하고, vscode의 확장프로그램으로 리모트 디벨롭 어쩌구를 설치하면 orbstack에 만들어 둔 내 VM이 자동으로 잡혀있더라.<br/>
바로 눌러서 접속. 그리고 터미널에서 VM으로 진입하고 vscode에서 임시파일을 만들어서 제대로 접속된 건지 확인하기<br/>
![pic]({{ site.baseurl }}/assets/images/260901/9.png)<br/>
잘 생성되었다.<br/><br/>

끝.