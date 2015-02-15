## Keil MDK-ARM
Keil MDK-ARM은 임베디드 어플리케이션 개발용 프로그램이다. 공짜는 아니지만 제공하는 기능이 좋기 때문에 많은 사람들이 사용하고 있다. 

## Keil MDK-ARM 설치

MDK-ARM Professional Version: 4.73 을 사용한다. 파일은 https://www.keil.com/download/product/ 에서 다운 받을 수 있다. 평가판은 실행파일의 용량이 제한되어 있기 때문에 사용할 수 없다. 정식버전을 사용해야 프로젝트 소스를 컴파일 할 수 있다. (stm32 라이브러리 파일을 포함하면 용량이 크기 때문에 컴파일 제한이 걸린다.)

#### MDK-ARM 프로젝트 옵션 설정 (STM32 Value line discovery 용)
- STM32 Value line discovery 보드 전용 프로그램을 개발하기 위해서는 몇가지 설정할 옵션들이 있다. **(여기서의 설명은 이미 stm32vldiscovery_package/project/examples 경로에 있는 예제를 수정할 때를 얘기한다. 만약 새 프로젝트를 만든다면 [[Keil MDK-ARM 새 프로젝트 만들기]] 를 참조하자.)**
 - 일단 간단히 stm32vldiscovery_package/project/examples/GPIOTest/MDK-ARM/ 폴더의 프로젝트 파일을 열자. MDK-ARM 프로젝트 파일은 uvproj 확장자로 되어 있다. 
 - 프로젝트를 열고 난 후 Menu -> Project -> Option for target '~~' 를 선택해 옵션 창을 띄운다.
 - Device tab -> STM32F100C4를 선택한다.
 - Target tab -> Code Generation -> Use Micro Lib 선택한다.
 - Debug tab -> 오른쪽 use 라디오 버튼을 선택한다.
 - Debug tab -> ST-Link Debugger 를 선택한다.
 - Debug tab -> ST-Link Debugger 항목 옆에 Settings를 선택한다.
 - Settings -> Debug tab -> Port -> SW 을 선택한다.
 - Utilities tab -> Use Debug Driver 을 해제한다.
 - Utilities tab -> ST-Link Debugger 를 선택한다.

#### MDK-ARM 컴파일 및 디버깅
- F7 : 컴파일
- Ctrl + F5 : 디버깅
- Load 아이콘을 눌러 실행파일을 플래쉬 메모리에 저장시킬 경우, 보드에 reset 버튼을 눌러야 프로그램이 시작된다.

#### MDK-ARM 새 프로젝트 만들기
- [[Keil MDK-ARM 새 프로젝트 만들기]]



