## STM32 UART

이 예제는 Stm32 Value line discovery 보드를 디버깅용 시리얼포트 통신 소스다. 특히 자이로센서, 가속센서 정보를 포트에서 입력받아 시각화하는 문제를 해결하기위해 연구했다. 센서로부터 받은 아날로그 입력값을 그래프화 시키기위해 시리얼 통신으로 아두이노 보드에 입력하고, 아두이노 보드는 다시 컴퓨터와 시리얼 통신을해서 최종적으로 Processing으로 구현된 Graphic System으로 결과물을 출력하게 한다. 간단한 방법은 Stm32 보드에서 바로 컴퓨터와 시리얼 통신을 하는 것인데, 아직 그 부분은 연구하지 못했다.

USART, UART, Serial 에 관한 문서는 http://en.wikipedia.org/wiki/Universal_asynchronous_receiver/transmitter 에서 확인하자. 간단히 표현하면 다음과 같다. USART > UART > Serial 

이 예제는 **STM32\stm32vldiscovery_package\Project\Examples\Serial** 폴더에 있다. STM32 Value line discovery 용으로 만들어진 예제다. 

### 시리얼 통신 Rx,Tx 설정
PA8-Rx, PA9-Tx 로 포트를 설정한다.

``` java
GPIO_InitTypeDef GPIO_InitStructure;

// RCC Configuration
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);	

// Port 설정
// PA9  - Tx
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_PP;
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_9;
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
GPIO_Init(GPIOA, &GPIO_InitStructure);

// PA10  - Rx
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IN_FLOATING;
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_10;
GPIO_Init(GPIOA, &GPIO_InitStructure);
```

### USART 설정
ADC, DAC 문서를 숙지했다면, USART 또한 크게 다를게 없다는 것을 눈치챘을 것이다. 클럭을 설정하고, USART에 관한 옵션을 선택하고, Enable을 설정하면 된다. USART에 대한 자세한 내용은 매뉴얼을 참조하자.

``` java
USART_InitTypeDef USART_InitStructure;

// RCC Configuration
RCC_APB2PeriphClockCmd(RCC_APB2Periph_USART1, ENABLE );

// UART Port 설정
USART_InitStructure.USART_BaudRate = 9600;
USART_InitStructure.USART_WordLength = USART_WordLength_8b;
USART_InitStructure.USART_StopBits = USART_StopBits_1;
USART_InitStructure.USART_Parity = USART_Parity_No ;
USART_InitStructure.USART_HardwareFlowControl = USART_HardwareFlowControl_None;
USART_InitStructure.USART_Mode = USART_Mode_Rx | USART_Mode_Tx;

USART_Init(USART1, &USART_InitStructure);
USART_Cmd(USART1, ENABLE);
```



================================
### 레퍼런스
http://lifeseed.tistory.com/78 

