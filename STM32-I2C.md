I2C 연결

![](http://upload.wikimedia.org/wikipedia/commons/3/3e/I2C.svg)


I2C(inter integrated circuit)는 선 두가닥만 연결하면 정보를 주고받을 수 있는 통신 프로토콜을 말한다. 두 선을 각각 SCL(Serial Clock Line), SDA(Serial DAta Line)라고 말한다. 통신을 시작하고 끊는 역할을 맡는 Master와 정보를 주고 받을 수 있는 Slave 역할이 있다. 마스터 하나에 두 개이상의 슬래이브가 붙을 수 있다. 이 때문에 전자기기 내부 장치들간의 통신을 I2C로 하는 경우가 많다. 



### 레퍼런스
- http://cafe.daum.net/_c21_/bbs_search_read?grpid=1CJLD&fldid=NRrD&datanum=1
- http://nexp.tistory.com/866
- 예제 **STM32\STM32F10x_StdPeriph_Lib_V3.3.0\Project\STM32F10x_StdPeriph_Examples\I2C\DualAddress**
- 예제 **STM32\STM32F10x_StdPeriph_Lib_V3.3.0\Project\STM32F10x_StdPeriph_Examples\I2C\10bitAddress**

