## STM32 ADC Multi Channel Using DMA

아날로그 입력을 두개 이상을 받아야 할 때 ADC 채널을 이용할 수 있다. STM32 Value line discovery 보드는 ADC1, ADC2 두개의 A/D 컨버터가 있지만, 채널을 사용하면 ADC1 하나로 두 개 이상의 아날로그 데이타를 받을 수 있다. 문제는 ADC1에서 아날로그를 디지털 정보로 바꾼 후, ADC1->DR 레지스터에 저장되는데, 두 개이상의 아날로그 입력을 동시에 포트로부터 받게되면, ADC1->DR 정보가 덮어씌워지기 때문에, 기존 방식대로 사용해서는 안된다. 이 때 사용하는 것이 DMA(Direct Memory access Controller) 다. 포트로 아날로그 정보를 받은 후, ADC1 컨버터를 거쳐 변환된 정보를 지정된 메모리에 저장하게 하는 기능이다. 2개의 아날로그 입력을 받고 싶다면, 두 개의 정보를 받을 메모리를 만들고, 해당 메모리를 ADC 채널에 연결시켜주기만 하면된다. 유용하고, 간단한 기능이기 때문에 자주사용하게 될 것이다. 간단한 개념은 http://egloos.zum.com/recipes/v/5152867 사이트를 참조하자. 

앞으로 설명할 MultiChannel ADC using DMA 예제는 **STM32\stm32vldiscovery_package\Project\Examples\ADC_Channel2** 폴더에 있다. 

이 예제는 포트 PC1, PC2 로부터 아날로그 신호를 받아, 각각의 포트의 전압이 2V 이상이되면, PC9, PC8 LED를 켜게한다. 이 예제를 실행해 보려면, 가변저항 두 개가 있어야 한다. 자세한 회로 설계는 각자 알아서 하길 바란다.

### 아날로그 입력 초기화
PC1, PC2 를 아날로그 입력으로 받는다. 굳이 PC 포트를 쓴 이유는, ADC1 간에 채널을 연결하기 위해서다. ADC1 채널마다 정해진 포트가 있다. 

| Channel |      Port      |
|----------|:-------------:|
| ADC1_IN0 | PA0 |
| ADC1_IN1 | PA1 |
| ADC1_IN2 | PA2 | 
| ADC1_IN3 | PA3 |
| ADC1_IN4 | PA4 |
| ADC1_IN5 | PA5 |
| ADC1_IN6 | PA6 |
| ADC1_IN7 | PA7 |
| ADC1_IN8 | PB0 |
| ADC1_IN9 | PB1 |
| ADC1_IN10 | PC0 |
| ADC1_IN11 | PC1 |
| ADC1_IN12 | PC2 |
| ADC1_IN13 | PC3 |
| ADC1_IN14 | PC4 |
| ADC1_IN15 | PC5 |




``` java
myGPIO.GPIO_Pin = GPIO_Pin_1 | GPIO_Pin_2; //set to pin 1, 2
myGPIO.GPIO_Mode = GPIO_Mode_AIN; //set as analog input
GPIO_Init(GPIOC, &myGPIO); //set to A1, A2
```

