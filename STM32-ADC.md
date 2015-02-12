**STM32 Value line discovery board 용 프로그래밍 튜토리얼 입니다.**

##  ADC(Analog to Digital Converter) 프로그래밍

ADC 예제 프로그램은 STM32\stm32vldiscovery_package\Project\Examples\ADC\ 폴더에 있다.

임베디드 시스템에서 **아날로그 입력**이란 Voltage 값 을 그대로 읽어온다는 의미이다. 대부분의 센서들은 전압의 세기로 정보를 보내기 때문에 센서처리 프로그래밍을 해야 할 경우 ADC 프로그래밍은 필수가 된다. 마찬가지로 임베디드 시스템에서 프로그래밍된 어떤 값을 아날로그 출력으로 보낼 때는 DAC 프로그래밍을 해야한다.

## ADC 프로그래밍 시작.
아날로그 입력을 받기위해 먼저, 포트에 환경설정을 하자. 입출력 환경설정에 관한 자세한 내용은 [[STM32 discovery 프로그래밍]]을 참조하자.

PA6를 아날로그 입력 모드로 설정한다.
``` java
  myGPIO.GPIO_Pin = GPIO_Pin_6; //set to pin 6
  myGPIO.GPIO_Mode = GPIO_Mode_AIN; //set as analog input
  GPIO_Init(GPIOA, &myGPIO); //set to A6
```





#### 레퍼런스
- https://sourcelion.wordpress.com/2014/09/14/stm32-discovery-get-started-tutorial/
