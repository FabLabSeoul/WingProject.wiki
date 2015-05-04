
이 글은 Multiwii Baseflight 오픈소스를 분석한 글이다.

Stm32 value line discovery 보드에 맞게 코드를 재작성 했다.

이 글은 Baseflight의 Sensor 라이브러리를 분석한 글이다. Sensor 초기화에 관련된 글은 Sensor 첫 번째 문서 [[BaseFlight Sensor]] 문서를 참조하자.

Sensor에 관한 글이 길어져 두 문서로 나누었다. 여기서는 센서 값을 읽어오는 코드를 주로 분석한다.

Sensor 라이브러리에서 센서 값을 가져오는 함수는 다음과 같다.
- ACC_Common()
    - 가속도 센서 값을 읽어온다.
- GYRO_Common()
    - 자이로스코프 값을 읽어온다.
- Mag_getADC()
    - 지자기 센서 값을 읽어온다.



