I2C 연결

![](http://upload.wikimedia.org/wikipedia/commons/3/3e/I2C.svg)


I2C(inter integrated circuit)는 선 두가닥만 연결하면 정보를 주고받을 수 있는 통신 프로토콜을 말한다. 두 선을 각각 SCL(Serial Clock Line), SDA(Serial DAta Line)라고 말한다. 통신을 시작하고 끊는 Master와 정보를 주고 받을 수 있는 Slave 역할이 있다. (물론 마스터도 정보를 주고받을 수 있다.) 마스터 하나에 두 개이상의 슬래이브가 붙을 수 있다. 이 때문에 전자기기 내부 장치들간의 통신을 I2C로 하는 경우가 많다. 

하나의 마스터에 두 개이상의 슬래이브가 붙을 수 있기 때문에, 마스터가 보내는 정보를 누가 받을지에 대한 주소를 송신해야 한다. 또한 통신의 신뢰성을 높이기위해 HandShake 방식의 프로토콜을 사용하고 있다. 즉, 정보를 송신하고 난 후, ACK이벤트를 받아야, 다음 정보를 송신하는 메커니즘이다. 접속을 시작하고, 접속을 끊는 것도 마찬가지다.




### 레퍼런스
- http://cafe.daum.net/_c21_/bbs_search_read?grpid=1CJLD&fldid=NRrD&datanum=1
- http://nexp.tistory.com/866
- 예제 **STM32\STM32F10x_StdPeriph_Lib_V3.3.0\Project\STM32F10x_StdPeriph_Examples\I2C\DualAddress**
- 예제 **STM32\STM32F10x_StdPeriph_Lib_V3.3.0\Project\STM32F10x_StdPeriph_Examples\I2C\10bitAddress**

