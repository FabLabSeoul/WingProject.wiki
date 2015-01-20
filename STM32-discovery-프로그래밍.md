## STM32-discovery 프로그래밍

STM32-discovery 보드는 STM32F100xx 계열의 프로세서를 사용한다. 프로그래밍하기 전에 먼저 기본 레퍼런스 매뉴얼을 확인하자.

레퍼런스 매뉴얼 링크: http://www.st.com/web/catalog/mmc/FM141/SC1169/SS1031/LN775/PF216844#
- Design Resources 탭에서 RM0041 문서를 다운로드 받자.

문서를 찾는 경로는 STM32F100RB search -> Design Resources -> Reference Manual -> RM0041
- STM32-discovery 보드는 STM32F100RB 프로세서를 사용하고 있다.


### 입출력 처리 (GPIO, General Purpose Input Output)
(다음 내용은 RM0041문서의 99 페이지부터 나온다.)


STM32F100xx 계열의 프로세서로 input/output 을 처리하기 위해서는 각각의 포트에 옵션을 설정해줘야 한다. 포트는 STM32-discovery 에서 GPIOA, GPIOB, GPIOC, GPIOD 로 이름지어졌다. GPIO -> General purpose input output 의 약자이며, 접미사 A,B,C,D 를 합쳐놓았다. 
 - GPIOA는 PA0 ~ PA15 까지 총 16개 포트
 - GPIOB는 PB0 ~ PB15 까지 총 16개 포트
 - GPIOC는 PC0 ~ PC15 까지 총 16개 포트
 - GPIOD는 PD0 ~ PD2 까지 총 3개 포트 (눈으로 확인한 결과 3개 밖에 없음)

각각의 포트를 제어하기 위해 레지스터에 옵션을 설정한다. 포트 레지스터 종류는 다음과 같다. (GPIOx는 GPIOA ~ GPIOD까지를 나타낸다.)
 - GPIOx_CRL : 32bit configuration register low
 - GPIOx_CRH : 32bit configuration register high
 - GPIOx_IDR : 32bit input data register
 - GPIOx_ODR : 32bit output data register
 - GPIOx_BSRR : 32bit set/reset register
 - GPIOx_BRR : 16bit reset register (소스코드 상에서는 32bit로 처리된다.)
 - GPIOx_LCKR : 32bit locking register

st.com에서 제공하는 라이브러리 소스에서 포트 레지스터를 표현하는 구조체는 다음과 같다.
```sh
/** 
  * @brief General Purpose I/O
  */
typedef struct
{
  __IO uint32_t CRL;
  __IO uint32_t CRH;
  __IO uint32_t IDR;
  __IO uint32_t ODR;
  __IO uint32_t BSRR;
  __IO uint32_t BRR;
  __IO uint32_t LCKR;
} GPIO_TypeDef;
```

### 입출력 환경 설정
(다음 내용은 RM0041문서의 110 페이지부터 나온다.)

GPIOx 핀에 입력을 받거나 출력을 주기 위해서는 환경설정을 해야한다. 환경설정에서는 크게 두 가지를 설정해야 한다.
- input/output (핀 입출력 설정)
- input (핀이 입력일 때 설정)
 - analog mode
 - float input
 - input with pull-up / pull-down
- output (핀이 출력일 때 설정)
 - general purpose output push-pull / push-down
 - alternate function output push-pull / push-down

간단하게 시작해보자. GPIOA 의 두 번째 핀. 즉, PA1 을 출력 핀으로 설정하고 싶다면, GPIOA 를 가르키는 메모리의 CRL 레지스터의 값을 바꾸면 된다. GPIOA를 가르키는 메모리 주소는 0x40010800 이다. GPIOA->CRL 메모리를 가르키기 위해서는 오프셋주소 0x00 만큼 더해주면 된다. 마찬가지로 GPIOA->CRH 메모리를 접근하기 위해서는 0x04 만큼 더해주면 된다. 그래서 GPIOA->CRH 주소는 0x40010804 이다. 왜냐하면 CRL 레지스터가 4바이트를 차지하기 때문이다. 이렇게 레지스터마다 주소를 설정하는 것이 번거롭기 때문에 구조체 GPIO_TypeDef 를 사용하고 있다.

그렇다고해서 매번 이렇게 메모리 주소로 프로그래밍하게 되면 힘드니까 ST.com에서 제공하는 Stm32-discovery 라이브러리를 사용하자. (http://www.st.com/web/en/catalog/tools/PF257914 에서 STSW-STM32078 을 다운받자.)

가장 간단한 예제인 GPIOToggle 샘플을 실행 시켜보면, 
(stm32vldiscovery_package\Project\Examples\GPIOToggle\EWARMv5\GPIOToggle.eww 파일을 IAR System 프로그램으로 열어보자.)

`#define` 으로 선언된 이름으로 GPIOA, GPIOB, GPIOC, GPIOD 등이 눈에 띌 것이다. 

