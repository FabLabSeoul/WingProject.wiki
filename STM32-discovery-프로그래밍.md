## STM32-discovery 프로그래밍

STM32-discovery 보드는 STM32F100xx 계열의 프로세서를 사용한다. 프로그래밍하기 전에 먼저 기본 레퍼런스 매뉴얼을 확인하자.

레퍼런스 매뉴얼 링크: http://www.st.com/web/catalog/mmc/FM141/SC1169/SS1031/LN775/PF216844#
- Design Resources 탭에서 RM0041 문서를 다운로드 받자.

문서를 찾는 경로는 STM32F100RB search -> Design Resources -> Reference Manual -> RM0041
- STM32-discovery 보드는 STM32F100RB 프로세서를 사용하고 있다.


### 입출력 처리 (GPIO, General Purpose Input Output)
STM32F100xx 계열의 프로세서로 input/output 을 처리하기 위해서는 각각의 포트에 옵션을 설정해줘야 한다. 포트는 STM32-discovery 에서 GPIOA, GPIOB, GPIOC, GPIOD 로 이름지어졌다. GPIO -> General purpose input output 의 약자이며, 접두사 A,B,C,D 가 합쳐진 상태다. 
 - GPIOA는 PA0 ~ PA15 까지 총 16개
 - GPIOB는 PB0 ~ PB15 까지 총 16개
 - GPIOC는 PC0 ~ PC15 까지 총 16개
 - GPIOD는 PD0 ~ PD2 까지 3개 (눈으로 확인한 결과 3개 밖에 없음)




