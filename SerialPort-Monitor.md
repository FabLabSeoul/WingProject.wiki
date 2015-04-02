
시리얼포트 모니터 프로그램

VisualStudio 2013, MFC로 제작한 프로그램이다. 쓸만한 시리얼포트 모니터 프로그램이 없고, 유료고해서 따로 만들었다. 날개 프로젝트 전용으로 계속 업그레이드 할 예정이다.

소스 파일 경로는 **VisualStudio\SerialMonitor** 에 있다.

포트 단자와 보드 레이트를 입력받아 시리얼포트와 연결한다.


![](https://raw.githubusercontent.com/FabLabSeoul/WingProject/cdda80f0e0dd0a5d63a0ec9e0fee619ccb63ab4c/Picture/serial%20monitor.png)


그래프를 출력하는 기능을 추가했다. 통신으로 넘어온 문자열을 파싱해서, 필요한 값을 그래프로 출력하는 기능이 있다. 이로써, 형식을 가진 모든 시리얼통신 정보를 그래프로 그려낼 수 있다.

![](https://raw.githubusercontent.com/FabLabSeoul/WingProject/e6bf72e48bac1333e01a212fc877197528083c2a/Picture/serial%20monitor2.png)

=====================================
### 참고
- 시리얼포트 열거
    - http://www.codeproject.com/Articles/293273/Ready-to-use-serial-port-enumeration-list-box

