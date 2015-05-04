IMU (Inertia Measurement Unit)

이 글은 Multiwii Baseflight 오픈소스를 분석한 글이다.

Multiwii Baseflight를 Stm32 Value line discovery 보드에 맞게 코드를 재작성하였다.

Baseflight 에서 imu.c 라이브러리는 Sensor 라이브러리를 이용해 계산된 센서 정보를 토대로, 더 신뢰성 높은 센서값을 구하는 역할을 한다. imu 라이브러리의 주요함수는 다음과 같다.

- imuInit
    - IMU 초기화
- computeIMU
    - 가속도,자이로,지자기 센서 값을 이용해 최종 결과값 계산
- getEstimatedAttitude()
    - 센서 값을 이용해 최종 결과값을 계산, computeIMU에서 호출한다.


### imuInit() 함수

```java
void imuInit(void)
{
    smallAngle = lrintf(acc_1G * cosf(RAD * cfg.small_angle));
    accVelScale = 9.80665f / acc_1G / 10000.0f;
    throttleAngleScale = (1800.0f / M_PI) * (900.0f / cfg.throttle_correction_angle);

    fc_acc = 0.5f / (M_PI * cfg.accz_lpf_cutoff); // calculate RC time constant used in the accZ lpf

    Mag_init();
}
```
`lrintf()`함수는 float 값을 소수점이하 값을 잘라서 int형으로 변환 한다.



### computeIMU() 함수

Baseflight `imu::computeIMU()` 함수는 다음과 같다.

```java
void computeIMU(void)
{
    Gyro_getADC();
    ACC_getADC();
    getEstimatedAttitude();

    gyroData[YAW] = gyroADC[YAW];
    gyroData[ROLL] = gyroADC[ROLL];
    gyroData[PITCH] = gyroADC[PITCH];
}
```

가속도, 자이로스코프 센서 값을 읽어온 후, `getEstimatedAttitude()`함수를 호출한다.


### getEstimatedAttitude() 함수





