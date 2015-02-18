## STM32 UART

이 예제는 Stm32 Value line discovery 보드를 디버깅용 시리얼포트 통신 소스다. 특히 자이로센서, 가속센서 정보를 포트에서 입력받아 시각화하는 문제를 해결하기위해 연구했다. 센서로부터 받은 아날로그 입력값을 그래프화 시키기위해 시리얼 통신으로 아두이노 보드에 입력하고, 아두이노 보드는 다시 컴퓨터와 시리얼 통신을해서 최종적으로 Processing으로 구현된 Graphic System으로 결과물을 출력하게 한다. 간단한 방법은 Stm32 보드에서 바로 컴퓨터와 시리얼 통신을 하는 것인데, 아직 그 부분은 연구하지 못했다.

이 예제는 **STM32\stm32vldiscovery_package\Project\Examples\Serial** 폴더에 있다. STM32 Value line discovery 용으로 만들어진 예제다. 




================================
### 레퍼런스
http://lifeseed.tistory.com/78 

