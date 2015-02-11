## Keil MDK-ARM 설치

MDK-ARM Professional Version: 4.73 을 사용한다. 파일은 https://www.keil.com/download/product/ 에서 다운 받을 수 있다. 평가판은 실행파일 용량이 제한되어 있기 때문에 사용할 수 없다. 정식버젼을 사용해야 프로젝트 소스를 컴파일 할 수 있다.

- STM32 Value line discovery 보드 전용 프로그램을 개발하기 위해서는 몇가지 설정할 옵션들이 있다.
 - 일단 간단히 stm32vldiscovery_package/project/examples/GPIOTest/MDK-ARM/ 폴더의 프로젝트 파일을 열자. MDK-ARM은 uvproj 확장자로 되어 있다.
 - 프로젝트를 열고 난 후 ALT+F7 을 눌러 옵션 창을 띄우게 한다.
 - Device tab -> STM32F100C4를 선택한다.
 - Debug tab -> ST-Link Debugger 를 선택한다.
 - Debug tab -> ST-Link Debugger 항목 옆에 Settings를 선택한다.
 - Settings -> Debug tab -> Port -> SW 을 선택한다.
 - Utilities tab -> ST-Link Debugger 를 선택한다.




