
이 글은 Stm32 Value line discover 보드 전용 글이다.

예제 소스는 **STM32\stm32vldiscovery_package\Project\Examples\PWM** 경로에 있다.

PWM을 공부하기 앞서 [[STM32 Timer]] 문서로 타이머에 관련된 지식을 습득해야 한다.



- pwmPortData_t 구조체
    - 사용 중인 PWM 포트의 정보를 저장한다. 정확히 말하자면, 포인터를 가지고 있어서 정보를 확인하고, 설정할 수 있다.
    - baseflight 미리 정해진 PWM1 ~ PWM14 포트 중하나를 선택해 입력용과 출력용으로 포트를 설정한다.
    - 각각의 PWM1~14 포트마다 GPIO 와 Pin, Channel이 결정된 상태다. 그래서 어떤 PWM을 쓸건지만 결정되면, 나머지는 자동화되게 설계되었다.
        - const timerHardware_t timerHardware[];

pwmInit() 함수에서 미리 정해져있는 multiPPM, ppmultiPWM 배열로 PWM 포트를 생성한다. 이 때 gps 나 adc 용으로 포트가 쓰인다면, 해당 PWM 포트 넘어가고 다음 PWM 포트를 사용하는데, 최대 PWM14까지 쓸수 있도록 프로그래밍 되었다. 나머지는 일반 PWM 프로그래밍과 똑같다.


