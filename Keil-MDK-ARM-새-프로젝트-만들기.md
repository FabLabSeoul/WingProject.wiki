## Keil MDK ARM 새 프로젝트 만들기

Keil MDK-ARM 에서 프로젝트를 만드는 법을 설명한다.

**STM32 Value line discovery** 보드를 사용할 때의 설명이다. 간단한 프로그램이라면 프로젝트를 생성하는 것이 복잡하지 않는데, STM32 라이브러리를 이용하면 복잡해진다. 필요한 라이브러리를 포함시키고, 미리 정의된 define 을 선언해주어야 하고, 라이브러리 경로와 CPU설정, ST-Link 를 설정해줘야 하기 때문이다. 

그래서 이 예제는 STM32 라이브러리가 있는 경우에만 진행할 수 있다. STM32 라이브러리는 깃허브에 올려놓은 상태니 따로 받지 않아도 되낟. STM32 라이브러리를 받는 링크는 [[STM32]]에 설명해 놓았다.

### 프로젝트를 생성하자.
- Menu -> Project -> New uVision Project 선택
- 프로젝트 파일이 저장될 경로를 선택한 후, 프로젝트 이름을 등록한다.
- IAR system, Keil MDK-ARM 등 여러 툴이 쓰일 수 있으니, 현재는 MDK-ARM 폴더를 만들어 프로젝트를 생성한다.

### 디바이스 선택
- STM32 Value line discovery 보드는 STMicroelectronics 사의 STM32F100RB 를 선택한다.
- 디바이스를 선택하면 startup_stm32f10x_md_vl.s 파일을 생성할 것인지 묻는다. 이 파일은 STM32에서 제공하는 라이브러리에 포함되어 있기 때문에 추가하지 않는다.



