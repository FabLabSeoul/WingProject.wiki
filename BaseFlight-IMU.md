IMU (Inertia Measurement Unit)

이 글은 Multiwii Baseflight 오픈소스를 분석한 글이다.

Multiwii Baseflight를 Stm32 Value line discovery 보드에 맞게 코드를 재작성하였다. 

Stm32 Value line discovery 보드는 24MHz 속도가 최대이기 때문에, 72MHz 속도의 Naze32보드 환경에서 프로그래밍된 Baseflight 소스가 문제가 발생할 여지가 있다. 특히 시스템 클럭을 이용하는 `micros()` 함수와 `millis()`함수가 문제인데, 현재 시점에서 `micros()` 함수가 잘 작동하지 않는다는 걸 확인 했다. 조만간 문제를 해결하고, 글을 쓸 생각이다. 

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

전체 코드는 다음과 같다. 하나하나씩 분석해보자.

```c++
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


Stme32 Value line discovery 보드의 속도 때문에, `micros()`함수가 중간에 초기화 되는 문제가 있다. 그래서 전 시간과 너무 많이 차이나면 무시하게 하는 코드가 추가 되었다. 어디까지나 임시방편 코드이기 때문에, 수정해야 할 코드다.
```c++
uint32_t currentT = micros();
uint32_t deltaT;
deltaT = currentT - previousT;

if (currentT - previousT > 10000) // 10ms over
{
    previousT = currentT;
    return;
}
```

`gyroADC[axis] * scale;` 코드를 다시 쓰면 `gyroADC[axis] * (4.0f / 16.4f) * (M_PI / 180.0f) * 0.000001f * deltaT;` 와 같다. 각속도 값이 자이로스코프 센서 값을 micro seconds 단위의 라디안 속도 값으로 변환해주는 코드다.  이제 자이로스코프 센서 값은 `deltaGyroAngle[axis]`에 저장된다. 

`cfg.acc_lpf_factor` 전역변수는 4로 초기화 되어 있는 상태이기 때문에, `if (cfg.acc_lpf_factor > 0)` 조건은 성립한다. 블럭 안에 있는 코드는 Low Pass Filter를 뜻하며, 가속도 값의 평균을 구하되, `1/cfg.acc_lpf_factor`크기 만큼의 성분을 가장 최근 값에 비중을 두고, 나머지 `1 - (1/cfg.acc_lpf_factor)` 값만큼 그 전 평균값에 비중을 둔다는 뜻이다.

Low Pass Filtering 된 값은 `accLPF[]` 스태틱 변수와 `accSmooth[]`변수에 저장된다. 로우 패스 필터를 쓰든 쓰지않든, 최종 가속도 센서 값은 `accSmooth[]`변수에 저장된다.

`accMag` 변수는 (가속도 벡터의 크기 X 100) 을 저장한다. 


```c++
int32_t accMag = 0;
static float accLPF[3];
float scale, deltaGyroAngle[3];
deltaT = currentT - previousT;
scale = deltaT * gyro.scale;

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
```




