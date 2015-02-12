## DAC (Digital to Analog Converter) 프로그래밍

**STM32 Value line discovery 보드용 설명입니다.**

앞으로 설명할 예제코드는 http://elk.informatik.fh-augsburg.de/pub/stm32lab/libs/STM32F10x_StdPeriph_Lib_V3.5.0/Project/STM32F10x_StdPeriph_Examples/Library_Examples.html 웹 페이지에서 DAC -> DAC one channel noise wave 로 찾아볼 수 있다. 좋은 예제가 많으니 도움될 것이다.

DAC는 ADC와 반대의 역할을 한다. 디지털 정보를 아날로그 정보로 바꿔주는 기능을 담당한다. 디지털 정보는 프로그램내에서 쓰이는 double 값이라고 생각하면 된다. 그 값을 포트를 통해 전압의 세기로 변환해 출력한다. DAC에 관련된 문서는 매뉴얼에도 잘 나와 있으나, http://www.st.com/web/en/resource/technical/document/application_note/DM00049125.pdf 문서에도 쉽게 잘 설명되어 있어 도움이 된다. DAC에 대한 자세한 내용은 문서로 확인하고, 여기서는 DAC를 이용해서 noise wave를 출력하는 예제를 설명하겠다.




