## STM32

STM32는 STMicroelectronics사가 개발한 32비트 마이크로 프로세서 계통을 뜻한다. 내부에 플래쉬와 램이 포함되어 있기 때문에, 프로그램을 저장해서 독립적으로 실행 가능하다. 이를 흔히 MCU(Micro Controller Unit)라고 한다. CPU, MCU, MPU차이점은 http://www.hackerschool.org/Sub_Html/HS_University/HardwareHacking/06.html 문서를 참조하자. 

STM32 위키페디아 내용은  http://en.wikipedia.org/wiki/STM32 에서 확인할 수 있다.

우리는 STM32 Value line discovery 보드를 이용해서 프로그램을 개발하고 있다.


## STM32 Value line discovery 보드 개발 환경 구축

- stm32-discovery 보드를 사용하기 위한 기본적인 내용을 정리한다.
 - 개발 도구는 Keil MDK-ARM으로 사용한다. (예전에는 IAR system을 사용함)
 - [[IAR System 설치]]
 - [[IAR System Q&A]]
 - [[Keil MDK-ARM]]

- STM32-discovery 웹사이트
 - www.st.com/stm32-discovery

- 읽어야할 pdf
 - Product Specifications
 - User Manual
 - Related Tools and Software
 - http://www.signaltech.co.kr/base/img/arm/stm32f103.pdf

- IAR System을 시작하기 전에 읽어야할 문서.
 - Developing your STM32VLDISCOVERY application

- Stm32 evoluation board 를 위한 문서 (stm32-discovery 보드와는 다르다.)
 - GS-ST-LINK-3

- Related Tools and Software
 - STSW-STM32078STM32VLDISCOVERY firmware package (AN3268) 를 다운받자.
 - 라이브러리와 예제소스가 있다. 

- STM32-discovery 프로그래밍
 - [[STM32 Study]]
 - [[STM32-discovery 프로그래밍]]
