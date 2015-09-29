Multiwii BaseFlight CLI (Command Line Interface)

CLI는 짧은 명령어로 쿼드콥터의 상태를 알아오고, 값을 설정하는 용도로 쓰인다. 쉽게 말하면, 예전 DOS창 터미널에서 명령어를 입력하는 것과 똑같다고 생각하면된다.

Naze32 보드를 그대로 사용한다면, CleanFlight나 BaseFlight 프로그램을 사용해서 보드의 상태를 알면되니, 굳이 CLI를 건들 일이 없다. 그러나 BaseFlight 코드를 수정하거나, 추가 기능을 넣고자 한다면, 기존 BaseFlight모니터링 프로그램으로는 한계가 있다.

날개 프로젝트에서는 Naze32 보드의 상태(자세정보, 모터추력정보)를 알아오고, 추가한 소스코드의 변수를 체크하기위해 CLI 프로토콜을 수정해야 했다.

우선 BaseFlight의 CLI 분석해보자.

