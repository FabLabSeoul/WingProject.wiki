I2C 연결. **( !!잊지말자. SCL, SDA 핀에 Pull-Up 저항을 꼭 달아줘야 한다. )**

![](http://upload.wikimedia.org/wikipedia/commons/3/3e/I2C.svg)


I2C(inter integrated circuit)는 선 두가닥만 연결하면 정보를 주고받을 수 있는 통신 프로토콜을 말한다. 두 선을 각각 SCL(Serial Clock Line), SDA(Serial DAta Line)라고 말한다. 통신을 시작하고 끊는 Master와 정보를 주고 받을 수 있는 Slave 역할이 있다. (물론 마스터도 정보를 주고받을 수 있다.) 마스터 하나에 두 개이상의 슬래이브가 붙을 수 있기 때문에, 전자기기의 내부 장치들간 통신에 많이 쓰인다.

하나의 마스터에 두 개이상의 슬래이브가 붙을 수 있기 때문에, 누가 정보를 보내는지에 대한 정보(Address)를 송신해야 한다. 또한 통신의 신뢰성을 높이기위해 HandShake 방식의 프로토콜을 사용하고 있다. 다시말해, 정보를 송신하고 난 후, ACK이벤트를 받아야, 다음 정보를 송신할 수 있다. 접속을 시작하고, 접속을 끊는 것도 마찬가지다.




### 레퍼런스
- http://cafe.daum.net/_c21_/bbs_search_read?grpid=1CJLD&fldid=NRrD&datanum=1
- http://nexp.tistory.com/866
- 예제 **STM32\STM32F10x_StdPeriph_Lib_V3.3.0\Project\STM32F10x_StdPeriph_Examples\I2C\DualAddress**
- 예제 **STM32\STM32F10x_StdPeriph_Lib_V3.3.0\Project\STM32F10x_StdPeriph_Examples\I2C\10bitAddress**

