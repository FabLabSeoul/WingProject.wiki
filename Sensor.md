## Sensor
가속센서 + 자이로센서 + 지자기센서 + 고도센서 로 구성된 시스템을 어떻게 처리할지에 대한 내용을 정리한다.

- 핵심 질문들
 - 센서 입력은 어떻게 들어오는가?
 - 어떻게 필터링 할 것인가?
 - 결과 값을 무엇으로 표현하는가?

- 부품들
 - 6축가속센서 MPU6050, (3축 가속도 + 3축 자이로)
 - 가속센서 MMA8452
 - 지자기센서 HMC5883
 - 고도센서(기압센서) MS5611

### I2C 통신
MCU와 센서들 간에 I2C 통신으로 정보를 주고 받는다. MCU는 마스터가 되고, 센서들은 슬래이브가 된다.
- [[Stm32 I2C]]
- [[Baseflight I2C]]

## Sensor Test
- Gyro Sensor
    - [[Gyro IDG-650]]
- Gyro + Accel Sensor
    - [[Gyro+Accel MPU-6050]]
- Magnetometer Sensor
    - [[HMC5883L]]
    - [[BaseFlight HMC5883L]]
- Baseflight Sensor
    - [[BaseFlight Sensor]]

-----------------------------
### 참조 링크

- 아두이노와 멀티콥터 (자이로, 가속센서에 대한 얘기를 한다.)
 - 요약: PID, 센서 역할을 간략히 설명.
 - http://cafe.naver.com/arduinostory/28710



- MPU6050 센서, 마호니 필터 이용. (mahony filter)
 - http://www.youtube.com/watch?v=MSWkyjHze4k&feature=youtu.be

- mahony filter
 - http://www.olliw.eu/2013/imu-data-fusing/

- MPU6050 자이로3+가속3 소스.
 - http://davidegironi.blogspot.it/2013/02/avr-atmega-mpu6050-gyroscope-and.html#.VJ-nz14gJE

- MPU 6050
 - 10 DOM 소스, 자이로3 + 가속3 + 지자기3 + 고도1 이용한 소스
 - http://davidegironi.blogspot.kr/2013/02/avr-atmega-10dof-imu-attitude.html#.VJ-pJF4gJE

- 자이로3 + 가속3 + 지자기3 을 이용한 각도 알아오는 소스 (matlab)
 - 쿼터니언을 사용한 확장 칼만필터 이용.
 - https://code.google.com/p/9dof-orientation-estimation/

- mpu6050 센서 칼만필터 적용 코드. (arduino)
 - http://www.hardcopyworld.com/ngine/aduino/index.php/archives/126


- 쿼터니언을 사용한 확장 칼만필터 논문.
 - A Efficient Orientation Filter for IMUs and MARG Sensor Arrays
 - http://www.scribd.com/doc/29754518/A-Efficient-Orientation-Filter-for-IMUs-and-MARG-Sensor-Arrays


- 상보필터를 이용한 자세 측정.
 - http://users.cecs.anu.edu.au/~Jonghyuk.Kim/pdf/2008_Euston_iros_v1.04.pdf
 - http://www.nt.ntnu.no/users/skoge/prost/proceedings/cdc-ecc05/pdffiles/papers/1889.pdf

