I2C 연결. **( !!잊지말자. SCL, SDA 핀에 Pull-Up 저항을 꼭 달아줘야 한다. )**

![](http://upload.wikimedia.org/wikipedia/commons/3/3e/I2C.svg)


I2C(inter integrated circuit)는 선 두가닥만 연결하면 정보를 주고받을 수 있는 통신 프로토콜을 말한다. 두 선을 각각 SCL(Serial Clock Line), SDA(Serial DAta Line)라고 말한다. 통신을 시작하고 끊는 Master와 정보를 주고 받을 수 있는 Slave 역할이 있다. (물론 마스터도 정보를 주고받을 수 있다.) 마스터 하나에 두 개이상의 슬래이브가 붙을 수 있기 때문에, 전자기기의 내부 장치들간 통신에 많이 쓰인다.

하나의 마스터에 두 개이상의 슬래이브가 붙을 수 있기 때문에, 누가 정보를 보내는지에 대한 정보(Address)를 송신해야 한다. 또한 통신의 신뢰성을 높이기위해 HandShake 방식의 프로토콜을 사용하고 있다. 다시말해, 정보를 송신하고 난 후, ACK이벤트를 받아야, 다음 정보를 송신할 수 있다. 접속을 시작하고, 접속을 끊는 것도 마찬가지다.

### I2C 기본 예제
앞으로 설명할 예제는 **STM32\stm32vldiscovery_package\Project\Examples\I2C** 폴더에 있다.

I2C 포트 두 개를 사용하여 서로 통신하는 예제를 보여준다. I2C1은 마스터가 되고, I2C2는 슬래이브가 된다. (I2C를 쉽게 설명하기 위한 예제이지, 같은 MCU에서 I2C 통신하는 경우는 있을 수 없다.)
- PB6 : I2C1_SCL (마스터)
- PB7 : I2C1_SDA (마스터)
- PB10 : I2C2_SCL (슬래이브)
- PB11 : I2C2_SDA (슬래이브)

각 포트는 다음과 연결한다.
- PB6 - PB10
- PB7 - PB11

즉, SCL은 SCL끼리, SDA는 SDA끼리 연결한다. I2C1 에서 I2C2로 데이타를 전송해서, 올바로 전송되었는지 검사하는 예제다.


### 클럭 초기화
I2C도 클럭을 설정해줘야 한다. PB6,7,10,10 포트를 사용하기 때문에, GPIOB 포트 클럭도 설정한다.

``` java
void RCC_Configuration(void)
{
  /* Enable peripheral clocks ------------------------------------------------*/
  /* GPIOB Periph clock enable */
  RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);
  /* I2C1 and I2C2 Periph clock enable */
  RCC_APB1PeriphClockCmd(RCC_APB1Periph_I2C1 | RCC_APB1Periph_I2C2, ENABLE);
}
```

### GPIO 설정
I2C를 사용할 포트 PB6,7,10,11 을 설정한다. I2C 포트는 정해져 있다. 테이블은 다음과 같다.

![](https://raw.githubusercontent.com/FabLabSeoul/WingProject/f1048dcb115dceeb8c4432fe87794e7a222e514e/Picture/STM32/stm32%20i2c%20pin.png)

(Stm32f103응용.pdf, page 220)

I2C1-PB6,7, I2C2-PB10,11 포트를 alternate-function 모드로 설정한다.

``` java
void GPIO_Configuration(void)
{
  GPIO_InitTypeDef GPIO_InitStructure;

  /* Configure I2C1 pins: SCL and SDA ----------------------------------------*/
  GPIO_InitStructure.GPIO_Pin =  GPIO_Pin_6 | GPIO_Pin_7;
  GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
  GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_OD;
  GPIO_Init(GPIOB, &GPIO_InitStructure);

  /* Configure I2C2 pins: SCL and SDA ----------------------------------------*/
  GPIO_InitStructure.GPIO_Pin = GPIO_Pin_10 | GPIO_Pin_11;
  GPIO_Init(GPIOB, &GPIO_InitStructure);
}
```





 





### 레퍼런스
- http://cafe.daum.net/_c21_/bbs_search_read?grpid=1CJLD&fldid=NRrD&datanum=1
- http://nexp.tistory.com/866
- 예제 **STM32\STM32F10x_StdPeriph_Lib_V3.3.0\Project\STM32F10x_StdPeriph_Examples\I2C\DualAddress**
- 예제 **STM32\STM32F10x_StdPeriph_Lib_V3.3.0\Project\STM32F10x_StdPeriph_Examples\I2C\10bitAddress**
