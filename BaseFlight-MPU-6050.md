
이 글은 오픈소스 MultiWii BaseFlight 프로젝트를 분석한 글이다.

Baseflight 의 MPU-6050 라이브러리를 이용한 가속도, 자이로 센서 소스는 **STM32\stm32vldiscovery_package\Project\Examples\MPU-6050_Baseflight**경로에 있다.


MPU-6050 센서의 정보를 읽기위해, 처음 거쳐야 과정은 drv_mpu6050.c 라이브러리의 `mpu6050Detect()` 함수에 나와있다.

### mpu6050Detect() 함수

`mpu6050Detect()`함수는 넘어온 인자 acc, gyro, scale 값을 채워넣어서 리턴하는 함수다. 실패하면 false를 리턴한다. lpf값은 low pass filter 값으로, 기본적으로 42값을 넣는다.

이 함수를 차근차근 따라가보자. 

- 우선 MPU-6050과 연결되었는지 확인하는 과정을 거친다. MPU-6050의 `MPU_RA_WHO_AM_I`레지스터에 접근해 값을 확인한다. 이 때 값은 0x68 이어야 한다.

- 다음 과정은 MPU-6050의 revision, product id를 가져오는 부분이다. 이 부분은 MPU-6050의 register map에도 문서화 되지 않은 내용이라 확실히 모르겠다. 일단 넘어가자.

- 가속도 센서를 이용하기 위한 변수들을 초기화하는 함수, 가속도 센서 값을 가져오는 함수, 자이로스코프 정보를 초기화하고, 값을 가져오는 함수 포인터를 설정한다. 다양한 센서들을 적용하기 쉽게하기위한 코드라고 보면된다.

- 자이로스코프 값을 간단하게 읽어오기 위한 스케일값 초기화 (MPU-6050_Baseflight에서는 이 값을 사용하지 않는다.)
```java
// 16.4 dps/lsb scalefactor
gyro->scale = (4.0f / 16.4f) * (M_PI / 180.0f) * 0.000001f;
````

- +-2000도 초당 각속도를 읽어오게 설정되어 있으므로, 센서 출력으로 나온 값을 16.4(scale factor)라 나누어야 한다. 각속도이므로, 라디안 단위로 바꾸기 위해 (M_PI/180.0f) 를 곱한다. Stm32에서 micro seconds 단위로 시간을 계산하고 있으므로, 초당각속도에 0.000001f를 곱한다.

- x4 의 의미는 아직 모르겠다.

- low pass filter 값에 42를 넣고, 센서 초기화 코드는 끝난다.


```java
extern uint16_t acc_1G;
static uint8_t mpuAccelHalf = 0;

bool mpu6050Detect(sensor_t *acc, sensor_t *gyro, uint16_t lpf, uint8_t *scale)
{
    bool ack;
    uint8_t sig, rev;
    uint8_t tmp[6];

    delay(35);                  // datasheet page 13 says 30ms. other stuff could have been running meanwhile. but we'll be safe

    ack = i2cRead(MPU6050_ADDRESS, MPU_RA_WHO_AM_I, 1, &sig);
    if (!ack)
        return false;

    // So like, MPU6xxx has a "WHO_AM_I" register, that is used to verify the identity of the device.
    // The contents of WHO_AM_I are the upper 6 bits of the MPU-60X0뭩 7-bit I2C address.
    // The least significant bit of the MPU-60X0뭩 I2C address is determined by the value of the AD0 pin. (we know that already).
    // But here's the best part: The value of the AD0 pin is not reflected in this register.
	// 정상적으로 작동한다면 sig 값은 1101000(b) = 0x68 값을 가진다. 
    if (sig != (MPU6050_ADDRESS & 0x7e))
        return false;

    // determine product ID and accel revision
    i2cRead(MPU6050_ADDRESS, MPU_RA_XA_OFFS_H, 6, tmp);
    rev = ((tmp[5] & 0x01) << 2) | ((tmp[3] & 0x01) << 1) | (tmp[1] & 0x01);
    if (rev) {
        /* Congrats, these parts are better. */
        if (rev == 1) {
            mpuAccelHalf = 1;
        } else if (rev == 2) {
            mpuAccelHalf = 0;
        } else {
            failureMode(5);
        }
    } else {
        i2cRead(MPU6050_ADDRESS, MPU_RA_PRODUCT_ID, 1, &sig);
        rev = sig & 0x0F;
        if (!rev) {
            failureMode(5);
        } else if (rev == 4) {
            mpuAccelHalf = 1;
        } else {
            mpuAccelHalf = 0;
        }
    }

    acc->init = mpu6050AccInit;
    acc->read = mpu6050AccRead;
    gyro->init = mpu6050GyroInit;
    gyro->read = mpu6050GyroRead;

    // 16.4 dps/lsb scalefactor
    gyro->scale = (4.0f / 16.4f) * (M_PI / 180.0f) * 0.000001f;

    // give halfacc (old revision) back to system
    if (scale)
        *scale = mpuAccelHalf;

    // default lpf is 42Hz
    if (lpf >= 188)
        mpuLowPassFilter = INV_FILTER_188HZ;
    else if (lpf >= 98)
        mpuLowPassFilter = INV_FILTER_98HZ;
    else if (lpf >= 42)
        mpuLowPassFilter = INV_FILTER_42HZ;
    else if (lpf >= 20)
        mpuLowPassFilter = INV_FILTER_20HZ;
    else if (lpf >= 10)
        mpuLowPassFilter = INV_FILTER_10HZ;
    else
        mpuLowPassFilter = INV_FILTER_5HZ;

    return true;
}

```

