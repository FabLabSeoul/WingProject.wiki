IMU (Inertia Measurement Unit)

이 글은 Multiwii Baseflight 오픈소스를 분석한 글이다.

Multiwii Baseflight를 Stm32 Value line discovery 보드에 맞게 코드를 재작성하였다.

Baseflight 에서 imu.c 라이브러리는 Sensor 라이브러리를 이용해, 더 신뢰성 높은 센서값을 구하는 역할을 한다. imu 라이브러리의 주요함수는 다음과 같다.

- imuInit()
    - IMU 초기화
- computeIMU()
    - 가속도,자이로,지자기 센서 값을 읽어오고, `computeIMU()` 함수를 호출한다.
- getEstimatedAttitude()
    - 가속도, 자이로스코프, 지자기 센서 값을 이용해, 멀티콥터의 Roll,Pitch,Yaw각을 계산한다.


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
`getEstimatedAttitude()` 함수에서는 `accADC[]`, `gyroADC[]`, `magADC[]` 변수를 토대로 멀티콥터의 Roll,Pitch,Yaw 각을 계산한다. 


```java
static void getEstimatedAttitude(void)
{
    int32_t axis;
    int32_t accMag = 0;
    static t_fp_vector EstM;
    static t_fp_vector EstN = { .A = { 1.0f, 0.0f, 0.0f } };
    static float accLPF[3];
    static uint32_t previousT;
    uint32_t currentT = micros();
    uint32_t deltaT;
    float scale, deltaGyroAngle[3];
    deltaT = currentT - previousT;
    scale = deltaT * gyro.scale;
	
	// TO: dont understand
	// 시간이 초기화 되는 버그 때문에 추가함.
	// 이유는 아직 모르겠음.
	// 현재시간과 전 시간 차이가 너무 크면 연산하지 않는다.
	if (currentT - previousT > 10000) // 10ms over
	{
	    previousT = currentT;
		return;
	}

    previousT = currentT;	
	
    // Initialization
	for (axis = 0; axis < 3; axis++)
	{
        deltaGyroAngle[axis] = gyroADC[axis] * scale;
        if (cfg.acc_lpf_factor > 0) 
		{
            accLPF[axis] = accLPF[axis] * (1.0f - (1.0f / cfg.acc_lpf_factor)) + accADC[axis] * (1.0f / cfg.acc_lpf_factor);
            accSmooth[axis] = accLPF[axis];
        } 
		else 
		{
            accSmooth[axis] = accADC[axis];
        }
				
        accMag += (int32_t)accSmooth[axis] * accSmooth[axis];
    }
    accMag = accMag * 100 / ((int32_t)acc_1G * acc_1G);

    rotateV(&EstG.V, deltaGyroAngle);

    // Apply complimentary filter (Gyro drift correction)
    // If accel magnitude >1.15G or <0.85G and ACC vector outside of the limit range => we neutralize the effect of accelerometers in the angle estimation.
    // To do that, we just skip filter, as EstV already rotated by Gyro
    if (72 < (uint16_t)accMag && (uint16_t)accMag < 133) {
        for (axis = 0; axis < 3; axis++)
            EstG.A[axis] = (EstG.A[axis] * (float)mcfg.gyro_cmpf_factor + accSmooth[axis]) * INV_GYR_CMPF_FACTOR;
    }

    f.SMALL_ANGLE = (EstG.A[Z] > smallAngle);

    // Attitude of the estimated vector
    anglerad[ROLL] = atan2f(EstG.V.Y, EstG.V.Z);
    anglerad[PITCH] = atan2f(-EstG.V.X, sqrtf(EstG.V.Y * EstG.V.Y + EstG.V.Z * EstG.V.Z));
    angle[ROLL] = lrintf(anglerad[ROLL] * (1800.0f / M_PI));
    angle[PITCH] = lrintf(anglerad[PITCH] * (1800.0f / M_PI));

	if (0)
	{
        rotateV(&EstM.V, deltaGyroAngle);
       for (axis = 0; axis < 3; axis++)
            EstM.A[axis] = (EstM.A[axis] * (float)mcfg.gyro_cmpfm_factor + magADC[axis]) * INV_GYR_CMPFM_FACTOR;
       heading = calculateHeading(&EstM);
    } 
	else 
	{
        rotateV(&EstN.V, deltaGyroAngle);
        normalizeV(&EstN.V, &EstN.V);
        heading = calculateHeading(&EstN);
	}

    acc_calc(deltaT); // rotate acc vector into earth frame

    if (cfg.throttle_correction_value) 
	{
        float cosZ = EstG.V.Z / sqrtf(EstG.V.X * EstG.V.X + EstG.V.Y * EstG.V.Y + EstG.V.Z * EstG.V.Z);

        if (cosZ <= 0.015f) 
		{ // we are inverted, vertical or with a small angle < 0.86 deg
            throttleAngleCorrection = 0;
        } 
		else 
		{
            int deg = lrintf(acosf(cosZ) * throttleAngleScale);
            if (deg > 900)
                deg = 900;
            throttleAngleCorrection = lrintf(cfg.throttle_correction_value * sinf(deg / (900.0f * M_PI / 2.0f)));
        }
    }		
}
```





