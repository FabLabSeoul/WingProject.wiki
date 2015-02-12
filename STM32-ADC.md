**STM32 Value line discovery board 용 프로그래밍 튜토리얼 입니다.**

##  ADC(Analog to Digital Converter) 프로그래밍

ADC 예제 프로그램은 STM32\stm32vldiscovery_package\Project\Examples\ADC\ 폴더에 있다.

Analog Input 초기화 코드. 입출력 환경설정에 관한 자세한 내용은 [[STM32 discovery 프로그래밍]]을 참조하자.

PA6를 analog input 모드로 설정한다.
``` java
  myGPIO.GPIO_Pin = GPIO_Pin_6; //set to pin 6
  myGPIO.GPIO_Mode = GPIO_Mode_AIN; //set as analog input
  GPIO_Init(GPIOA, &myGPIO); //set to A6
```





#### 레퍼런스
- https://sourcelion.wordpress.com/2014/09/14/stm32-discovery-get-started-tutorial/
