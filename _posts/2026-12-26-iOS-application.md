---
layout: post
title: "iOS 앱 만들기"
date: 2026-12-26
---


# iOS 앱을 만들게 된 계기
나는 취미로 자전거를 탄다.<br/>
실내 자전거 트레이너가 있어서 트레이너에 내 자전거를 끼우고 탈 수 있다.<br/>
이 트레이너는 블루투스 또는 Ant+ 통신을 통하여 내가 원하는 저항을 설정할 수 있다.<br/>
ERG라는 기능인데, 내가 페달을 밟으면 발생하는 자전거의 파워(W)의 상단을 제한할 수 있는 기능이다.<br/>
자전거 파워(W)는 내가 밟는 토크 x 페달회전수(케이던스)인데, 이 토크 값을 내가 밟는 회전수에 맞춰서 자동으로 맞춰주는 기능이다.<br/>
ERG만 설정하는 어플은 없고(못 찾았고...) 대부분 fit이라는 트레이너에 적용할 수 있는 워크아웃 파일이 있는데,<br/>
정해진 워크아웃을 진행하면서 같이 ERG 설정을 해준다.<br/>
나는 ERG 설정만 하고 싶어서 제미나이와 함께 만들어보게 되었다.<br/>

# iOS의 구조
나는 애플 진성 유저이지만 iOS, Mac 개발을 한번도 해본적이 없다.<br/>
무려 예전에 Swift 책까지 사놨는데 말이다.<br/>
이번에 제미나이와 함께 진행하면서 느낀 것은 자바 안드로이드 베이스에 리액트 향이 첨가된 느낌이라는 것.<br/>
안드로이드의 액티비티.java와 뷰.xml이 있는 것처럼 iOS에는 뷰를 담당하는 Swift 파일과 순수 액티비티메인 같은 Swift 파일이 있다.<br/>
차이점은 안드로이드와 다르게 뷰 Swift 파일에서 거의 모든 걸 처리하는 것 같다.<br/>
그리고 리액트 향 첨가라고 한 것은 Swift가 스크립트 언어고 뷰가 리액트의 컴포넌트와 비슷한 느낌을 받았기 때문이다.<br/>

# 개발을 위한 환경셋팅
AppStore에서 Xcode를 설치해주자.<br/>
애플계의 Visual Studio랄까.<br/>
그리고 안드로이드처럼 개발하고자 하는 타겟버전의 SDK를 설치하면 끝.<br/>
아니면 본인의 iOS 기기(아이폰, 아이패드)를 이용해서 실제 앱의 동작을 확인하는 것도 가능하다.<br/>
실기기로 테스트할 때는 개인정보 및 보안 메뉴에서 개발자모드를 켜줘야한다. 안드로이드도 개발자 모드 키는 것처럼.<br/>

# 앱 설계
정말 간단한 앱, 기능이 2개뿐이다.<br/>
트레이너의 출력을 조절하는 ERG 설정과 트레이너에서 쏴주는 데이터를 표시하는 것. (마지막에 심박계에서 심박수 받아오기까지)<br/>
통신은 블루투스로. 피트니스 장치들이 사용하는 표준화된 프로토콜이 있다.<br/>
**FTMS (Fitness Machine Service)는 Bluetooth SIG에서 제정한 실내 피트니스 장비용 표준 BLE(Bluetooth Low Energy) 프로토콜**<br/>
구조는 OPCODE + Data이고 코드를 작성하면서 보니까 2byte  단위이다. 그리고 데이터 부분이 리틀엔디안으로 작성되어야함.<br/>
UI도 간단하게 2가지 화면뿐이다. 설정하는 화면과 센서 값 모니터링 화면.<br/>

# 프로젝트 생성
Xcode를 실행하면 아래와 같이 뜨는데, New Project를 눌러 생성해주자.<br/>
![pic]({{ site.baseurl }}/assets/images/261225/6.png)<br/><br/>
iOS 어플이니 App으로하고 Swift 사용하는 것으로.<br/> 
![pic]({{ site.baseurl }}/assets/images/261225/1.png)<br/><br/>
ContentView가 메인 화면을 담당하는 파일이고 App.swift 파일이 뷰를 호출해주는 파일이다.<br/>
거의 View.swift 파일에서 모든 것을 다 하기 때문에 App.swift는 건들지 않았다.<br/>

# ContentView 작성
리액트의 컴포넌트처럼 뷰에서 다른 뷰를 보여줄 수 있고, 뷰에서 사용하던 값들을 하위 뷰로 넘겨줄 수 있다.<br/>
그리고 리액트의 state처럼 @state 어노테이션을 변수 앞에 붙힘으로 값이 변할때마다 뷰도 갱신된다.<br/>
"var body: some view{}"로 선언된 부분이 있는데, 리액트 컴포넌트의 return()과 동급.<br/>
![pic]({{ site.baseurl }}/assets/images/261225/7.png)<br/><br/>
변수는 var로 선언하고 상수는 let이다. JS에서는 둘다 변수였지만 swift는 다르니 잘 기억해두자.<br/>
ZStack이나 Tabview는 안드로이드의 LinearLayout같은 레이아웃 종류이다.<br/>
그중 탭뷰는 여러 뷰를 담고 화면을 스와이프함으로 전환할 수 있는 레이아웃. 이번에 이걸 사용했다.<br/>
안에 보이는 ControlView와 DashBoardView가 실제 조작하고 모니터링할 화면이다.<br/>
변수도 리액트의 props처럼 전달했다.<br/>
그리고 여기서 좀 siwft만의 신기한 문법이 나오는데, {}안에 액션을 지정해두면 그걸 하위 뷰가 받아서 호출할 수 있고<br/>
.을 이용해 속성들을 덧붙힐 수 있다. 덕분에 들여쓰기랑 괄호를 햇갈리지 않게 주의해야한다.<br/>
.sheet는 일종의 팝업창이다. iOS에서 기본 제공되는 것이 있지만, .sheet를 이용해 커스텀하는게 보편적인 것 같다.<br/>
sheet도 사진처럼 따로 swift파일을 만들어서 컴포넌트처럼 불러오거나 직접 작성할 수 있다.<br/>
.overlay를 통해 버튼을 띄우고 블루투스 연결하는 팝업뷰를 연결해줬다.<br/>
여기서 제일 중요한 것은 "@StateObject private var btManager = ConnectBT()" 이부분이다.<br/>
블루투스 객체인데, StateObject를 통해 싱글톤 패턴처럼 유일한 객체로 만들어주고 받은 센서값들을 뷰의 변수들로 뿌려준다.<br/>

# ControlView
트레이너에 ERG 값을 설정해서 보내는 화면.<br/>
![pic]({{ site.baseurl }}/assets/images/261225/8.png)<br/><br/>
컨트롤뷰에서 중요한 것은 @Binding과 onSetTapped 부분이다. 바인딩은 상위 뷰에서 넘겨준 값을 받을때 사용하는 어노테이션이다.<br/>
그리고 onSetTapped는 ContentView()를 호출할 때, {}안에 넣었던 동작을 받는다. C/C++로 따지면 콜백함수이다. <br/>
여러개를 넘기고 싶을땐 아래 사진과 같이 하면된다.<br/>
![pic]({{ site.baseurl }}/assets/images/261225/9.png)<br/><br/>
여기서는 onSetTapped를 호출하게 되면 실제로는 btManager.setTargetPWR()가 호출된다.<br/>
실제 장치로 내가 설정한 ERG 값이 보내지게 되는 것.<br/>
Grid 레이아웃을 통해 버튼을 배치했고, Target 밑의 숫자를 터치하면 직접 값을 입력할 수 있는 sheet도 만들어두었다.<br/>
여기서는 따로 view.swift를 만들지는 않고 직접 작성했다.<br/>
레이아웃을 작성하고 나면 아래와 같은 사진처럼 Canvas라는 화면에 렌더링이 된다.<br/>
![pic]({{ site.baseurl }}/assets/images/261225/10.png)<br/><br/>
이제 값을 입력하고 SET버튼을 입력하면 onSetTapped가 호출되어 실제 트레이너로 요청을 보내게 된다.<br/>

# DashBoardView
![pic]({{ site.baseurl }}/assets/images/261225/11.png)<br/><br/>
DashBoardView는 블루투스를 통해 받은 값들을 보여주는 화면이다.<br/>
여기는 @Binding이 아닌 let 상수 선언을 했는데, 읽기전용으로 받아온다고 생각하자.<br/>
그리고 버튼 같은 걸 함수화해서 UI에 사용할 수도 있다. metricBox 함수를 보면 내부는 Text()로 되어있다.
![pic]({{ site.baseurl }}/assets/images/261225/12.png)<br/><br/>

# BTDevuceSheet
![pic]({{ site.baseurl }}/assets/images/261225/14.png)<br/><br/>
이 화면은 ContentView에서 .overlay로 띄운 버튼의 실제 화면이다.<br/>
ContentView에서 btManager를 넘겨주었는데, 객체는 ObservedObject로 받는다.<br/>
btManager에서 연결되어있는 디바이스들을 ForEach문을 통해 표시해준다.<br/>
Section을 통해 리스트를 표시해주고 터치 했을때 isDeviceConnected 변수를 통해서 연결과 해제를 처리하도록 했다.<br/>
밑에 ToolbarItem을 통해 장치의 스캔과 취소 기능도 넣었다.<br/>
![pic]({{ site.baseurl }}/assets/images/261225/13.png)<br/><br/>

# ConnectBT (중요함)
이 앱의 제일 핵심이라고 할 수 있는 부분이다.<br/>
iOS 개발을 해본적이 없음으로 전적으로 이부분은 제미나이의 도움을 받았고, 모르는 것은 찾아가면서 코드를 이해했다.<br/>
C/C++에서 사용했던  enum을 통해. 상수들을 정의해준다.<br/>
![pic]({{ site.baseurl }}/assets/images/261225/15.png)<br/><br/>
CBUUID 자료형은 iOS에서 제공하는 UUID를 저장하는 객체 자료형이고 앞의 CB는 CoreBluetooth의 약자이다.<br/>
2Byte 16진수4개를 사용한다.<br/>
![pic]({{ site.baseurl }}/assets/images/261225/16.png)<br/><br/>
뷰를 담당하는 swift 파일들은 struct로 시작했지만, 기능만 있는 swift는 class로 시작한다.(중요)<br/>
선언한 변수들, NSObject는 블루투스를 사용하기 위해 상속해야되는 클래스고 여기선 상속받은 ObservableObject와 @Published가 중요하다.<br/>
DashBoardView에서 let으로 선언한 변수가 갱신되는 이유가 바로 이 Published로 선언한 변수들 때문이다.<br/>
ConnectBT는 블루투스를 통해 트레이너가 보낸 값을 받아 Published 변수에 저장하게 되면 변경된 것을 ObservableObject객체가 알려주고<br/>
StateObject로 생성된 ConnectBT의 변화를 ContentView가 알아차리고 화면을 갱신하게 된다.<br/>
그리고 CBPeripheral, CBCentralManager, CBCharacteristic는 각각 연결 대상 블루투스 기기 객체, iOS와 기기간의 이벤트를 관리하는 객체,받은 데이터가 들어오는 버퍼정도 되겠다.<br/>
![pic]({{ site.baseurl }}/assets/images/261225/17.png)<br/><br/>
블루투스 장치 검색과 연결 함수들.<br/>
startScan 함수에서 scanForPeripherals의 인자로 미리 정의한 enum을 넘겨주어 해당 장치만 검색하게 만든다.<br/>
CBCentralManager의 내부 함수들을 호출해 실제 장치와 상호작용을 함.<br/>
![pic]({{ site.baseurl }}/assets/images/261225/18.png)<br/><br/>
위의 사진은 앱 -> 트레이너로 데이터를 보내는 부분.<br/>
ERG 설정을 하려면 먼저 트레이너로 0x00을 보내서 제어권을 요청해야한다. (응답으로 0x80(128, 응답), 0x00(0, 보낸명령), 0x01(1, 성공)을 받는다)<br/>
실제 장치와의 연결 객체인 CBPeripheral의 writeValue 함수를 이용하여 데이터를 보내고 .withResponse 인자로 응답까지 받는다.<br/>
다음으로 startWorkout()함수에서 0x07을 보내어 ERG 설정하겠다는 1바이트를 보낸다.<br/>
setTargetPWR 함수를 보면 설정하라는 0x05와 함께 내가 설정한 값을 2자리의 16진수로 나누어서 보낸다.<br/>
OPCODE + Data의 형식인데, 리틀엔디안의 형식으로 보내야 함으로 시프트 연산을 통해 4비트의 low와 4비트의 high 순으로 보낸다.<br/>
제어를 요청하는 통신의 순서는 이렇게 된다.<br/>
0x00(권한요청) -> 0x07(데이터를 보내겠다는 요청) -> 0x05(유저데이터)<br/>
![pic]({{ site.baseurl }}/assets/images/261225/19.png)<br/><br/>
위 사진의 함수들은 받은 데이터에서 사용할 값들을 파싱하는 함수다.<br/>
받은 데이터들도 OPCODE + DATA로 구성되어 있고 리틀엔디안 형식.<br/>
심박 데이터의 경우 OPCODE + 2byte의 리틀엔디안 data로 들어온다.</br>
트레이너가 보내준 데이터는 첫 2byte를 비트단위로 체크하여 해당하는 데이터가 함께 붙어온다.<br/>
내가 필요한 것은 2,6번 bit인 순간속도와 순간파워값이다. if문을 통해 해당 부분만 읽도록 했다.<br/>


# extension (제일 핵심, 제일 중요)
작성한 ConnectBT를 보면 파싱 함수를 호출하는 부분이 없다. 그럼 어디서 하느냐..!<br/>
extension 키워드를 통해 따로 정의하여 호출했다. 제미나이가 그렇게 했다...(코드는 ConnectBT.swift에 같이 작성됨)<br/>
**Swift에서 extension은 이미 선언되어 있는 클래스(또는 구조체)의 본문을 건드리지 않고, 기능(메서드, 프로토콜 채택 등)을 바깥에 따로 떼어내어 덧붙이는 문법입니다.**<br/>
2개의 익스텐션을 작성했다.<br/>
CBCentralManager는 이벤트를 관리하는 객체라고 했는데, CBCentralManagerDelegate는 iOS 기기의 이벤트를 관리하는 객체이다.<br/>
CBPeripheralDelegate는 장치로부터 이벤트를 관리하는 객체라고 생각하자.<br/>
![pic]({{ site.baseurl }}/assets/images/261225/20.png)<br/><br/>
먼저 iOS 이벤트.<br/>
centralManagerDidUpdateState는 iOS에서 앱이 켜졌을 때, 또는 아이패드의 블루투스 상태가 바뀔 때 자동으로 호출되는 콜백함수이다.<br/>
여기서 poweredOn이 검색 가능한 상태값이고 ConnectBT 클래스안에서 정의한 startScan()를 호출하게 된다.<br/>
밑의 3가지 centralManager 함수를 보면 2번째 인자값을 잘 확인해야한다. didDiscover, didConnect, didDisconnect를 확인할 수 있다.<br/>
각각 검색, 연결, 해제할 때 호출되는 콜백 함수들이고, startScan으로 장치를 발견하게되면 didDiscover 콜백이 호출되어<br/>
ConnectBT 클래스 내부에 선언한 배열 m_discoverBTDevice에 append된다.<br/>
클래스의 connect 함수를 호출하고 완료되면 didConnect가 실행되고 기기가 트레이너인지, 심박계인지 검사하게된다.<br/>
마지막 didDisconnect는 연결을 해제하고 호출되는데, 사용했던 클래스 변수들을 초기화 시켜준다.<br/>
![pic]({{ site.baseurl }}/assets/images/261225/21.png)<br/><br/>
이제 장치 이벤트 콜백을 살펴보자.<br/>
첫번째 didDiscoverServices는 위의 iOS 콜백에서 기기가 트레이너인지, 심박계인지 검사하는 부분이 끝나면 호출된다.<br/>
discoverCharacteristics(서비스)의 호출이 끝나면 두번째 콜백인 didDiscoverCharacteristicsFor가 실행된다.<br/>
이 함수에서는 장치가 보낸 데이터를 iOS가 알아차리도록 설정하는 부분이다. 총 3가지이다. 트레이너의 응답, 트레이너가 보내는 케이던스와 파워, 심박계<br/>
마지막 콜백 didUpdateValueFor는 장치가 데이터를 보냈을 때, 설정한 3가지로 분류하고 대응하는 루틴을 실행한다.<br/>
이 콜백에서 내가 클래스 내부에 작성했던 파싱 함수들을 호출하여 데이터가 뷰에 출력되게 된다.<br/>

# 동작확인
![pic]({{ site.baseurl }}/assets/images/261225/22.jpg)<br/><br/>
![pic]({{ site.baseurl }}/assets/images/261225/23.jpg)<br/><br/>
첫번째 사진을 보면 ERG는 100W로 설정했고 3초 평균파워 99W, 케이던스 106이 표시되고 있는데,<br/>
속도계에서 케이던스와 3초파워(1w는 오차..?) 또한 같은 값을 보여주고 있다.<br/>
두번째 사진에서도 wahoo 티커핏 심박계를 이용하여 심박수가 들어오는 것을 확인!<br/>
글이 너무 길어져서 정보량이 방대하고 레이아웃도 난해하지만... 잘 소화 하셨으리라 믿습니다:D<br/>
끝.