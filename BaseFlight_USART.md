
오픈소스 Multiwii BaseFlight의 USART 라이브러리를 분석한 글이다.

이 글은 Stm32 value line discovery 보드를 토대로 하고 있다.

예제는 **STM32\stm32vldiscovery_package\Project\Examples\Serial_Baseflight** 경로에 있다. Base flight의 USART 라이브러리를 이용해 PC와 시리얼 통신하는 예제다. 시작하면 Start 문자열을 보내고, 열 개의 문자를 받으면, 그 문자 그대로 재전송하는 예제다.

###Baseflight USART

baseflight의 USART는 여러 라이브러리가 묶여있는 형태다.
- drv_uart.c,h : usart 생성 및 초기화, 인터럽트 처리
- drv_serial.c,h : usart 추상화
- serial.c : baseflight 전용 시리얼통신 처리, CLI(command line interface)

실제 baseflight의 USART 부분만 가져다 쓰고 싶으면, drv_uart.c,h 라이브러리만 있으면 된다. 나머지 두 개는 baseflight에서 쓰이기 위해 모듈화 된 형태로 되어있다.

### drv_uart.c,h
USART 통신을 위한 핵심 구조체가 선언되어있다.

```java
typedef struct {
    serialPort_t port;

    // FIXME these are uart specific and do not belong in here
    DMA_Channel_TypeDef *rxDMAChannel;
    DMA_Channel_TypeDef *txDMAChannel;

    uint32_t rxDMAIrq;
    uint32_t txDMAIrq;

    uint32_t rxDMAPos;
    bool txDMAEmpty;

    USART_TypeDef *USARTx;
} uartPort_t;
```









