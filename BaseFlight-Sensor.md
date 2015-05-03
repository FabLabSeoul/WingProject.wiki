이 글은 오픈소스 Multiwii Baseflight 를 분석한 글이다.

Baseflight는 가속센서, 자이로스코프, 지자기센서를 Sensor라는 라이브러리로 관리한다.

예제 소스는 **STM32\stm32vldiscovery_package\Project\Examples\Sensor_Baseflight\MDK-ARM** 경로에 있다. Baseflight Sensor라이브러리를 이용해 MPU-6050과 지자기 센서를 테스트하는 예제다.

