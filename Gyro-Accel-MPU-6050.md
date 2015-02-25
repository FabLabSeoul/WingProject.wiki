- MPU-6050
    - Gyro 3 Axis + Accel 3 Axis 인식 센서
    - 센서 소개: http://www.invensense.com/mems/gyro/mpu6050.html
    - Spec: http://www.invensense.com/mems/gyro/documents/PS-MPU-6000A-00v3.4.pdf


![](http://playground.arduino.cc/uploads/Main/mpu-6050.jpg)

(GY-521 breakout보드에 MPU-6050이 장착되어 있다.)

STM32 Value line 보드에서 GY-521 breakout 보드를 이용하여 MPU-6050을 테스트 한다. 소스는 **STM32\stm32vldiscovery_package\Project\Examples\MPU-6050** 에 있다. 

MPU-6050과 I2C 통신으로 가속도 x,y,z, 자이로 x,y,z 값을 가져와서 roll, pitch, yaw 각을 계산한다. 계산은 Stm32에서 이뤄지고, 결과를 시리얼 통신으로 보낸다. 시리얼 정보를 받은 컴퓨터는 Processing 프로그램을 통해 3차원 모델로 출력한다.

아직 Stm32 Value line 보드로 컴퓨터와 시리얼통신을 하는 법을 몰라서, 아두이노를 거쳐 컴퓨터에 시리얼 정보를 보낸다. 센서정보는 다음과 같이 흘러간다. GY-521 -> Stm32 -> Arduino -> Computer -> Processing

이 예제를 만들기위해 두개의 오픈 소스를 사용하였다. MPU-6050에서 I2C 통신으로 자이로, 가속도 값을 받아오는 부분은 https://harinadha.wordpress.com/2012/05/23/mpu6050lib/ 라이브러리를 이용했다.

MPU-6050으로부터 받은 정보를 실제로 쓰일 Roll, Pitch,  Yaw 각으로 바꾸는 계산은 http://m.kocoafab.cc/tutorial/view/239 을 이용했다. 

회로구성은 https://harinadha.wordpress.com/tag/stm32/ 을 참고하자. Stm32 I2C포트로 쓰일 PB10,11을 GY-521의 SCL, SDA 핀에 연결하면 된다. 정확히는 다음과 같다.
- GY-521 Vcc -> 3.3V or 5V
- GY-521 Gnd -> Ground
- Stm32 PB10(I2C2 SCL) -> GY-521 SCL 
- Stm32 PB11(I2C2 SDA) -> GY-521 SDA
- SCL, SDA Pull-up 저항 추가.


### I2C 설정
MPU-6050과 통신을 하기 위한 I2C 초기화 코드다. 이는 [[STM32 I2C]]문서와 크게 다르지 않다. PB10,11 포트는 MPU-6050과의 통신을 위해 쓰이고, I2C주소를 0x68로 설정한다. 이는 MPU-6050이 I2C 통신으로 목적지 0x68에 센서정보를 계속 보낸다는 의미다. 

이 소스코드는 Harinadha Reddy가 짠 코드의 일부다. (https://harinadha.wordpress.com/about/)

```java
#define MPU6050_I2C                  I2C2
#define MPU6050_I2C_RCC_Periph       RCC_APB1Periph_I2C2
#define MPU6050_I2C_Port             GPIOB
#define MPU6050_I2C_SCL_Pin          GPIO_Pin_10
#define MPU6050_I2C_SDA_Pin          GPIO_Pin_11
#define MPU6050_I2C_RCC_Port         RCC_APB2Periph_GPIOB
#define MPU6050_I2C_Speed            100000 // 100kHz standard mode

MPU6050_I2C_Init();

/**
 * @brief  Initializes the I2C peripheral used to drive the MPU6050
 * @param  None
 * @return None
 */
void MPU6050_I2C_Init()
{
    I2C_InitTypeDef I2C_InitStructure;
    GPIO_InitTypeDef GPIO_InitStructure;

    /* Enable I2C and GPIO clocks */
    RCC_APB1PeriphClockCmd(MPU6050_I2C_RCC_Periph, ENABLE);
    RCC_APB2PeriphClockCmd(MPU6050_I2C_RCC_Port, ENABLE);

    /* Configure I2C pins: SCL and SDA */
    GPIO_InitStructure.GPIO_Pin = MPU6050_I2C_SCL_Pin | MPU6050_I2C_SDA_Pin;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_OD;
    GPIO_Init(MPU6050_I2C_Port, &GPIO_InitStructure);

    /* I2C configuration */
    I2C_InitStructure.I2C_Mode = I2C_Mode_I2C;
    I2C_InitStructure.I2C_DutyCycle = I2C_DutyCycle_2;
    I2C_InitStructure.I2C_OwnAddress1 = MPU6050_DEFAULT_ADDRESS; // MPU6050 7-bit adress = 0x68, 8-bit adress = 0xD0;
    I2C_InitStructure.I2C_Ack = I2C_Ack_Enable;
    I2C_InitStructure.I2C_AcknowledgedAddress = I2C_AcknowledgedAddress_7bit;
    I2C_InitStructure.I2C_ClockSpeed = MPU6050_I2C_Speed;

    /* Apply I2C configuration after enabling it */
    I2C_Init(MPU6050_I2C, &I2C_InitStructure);
    /* I2C Peripheral Enable */
    I2C_Cmd(MPU6050_I2C, ENABLE);
}
```

### I2C를 통한 MPU-6050 초기화
MPU-6050과 I2C통신을해서 옵션을 설정한다. 자세한 내용은 MPU-6050 매뉴얼에서 확인하자.

```java
/** Power on and prepare for general usage.
 * This will activate the device and take it out of sleep mode (which must be done
 * after start-up). This function also sets both the accelerometer and the gyroscope
 * to their most sensitive settings, namely +/- 2g and +/- 250 degrees/sec, and sets
 * the clock source to use the X Gyro for reference, which is slightly better than
 * the default internal clock source.
 */
void MPU6050_Initialize()
{
    MPU6050_SetClockSource(MPU6050_CLOCK_PLL_XGYRO);
    MPU6050_SetFullScaleGyroRange(MPU6050_GYRO_FS_250);
    MPU6050_SetFullScaleAccelRange(MPU6050_ACCEL_FS_2);
    MPU6050_SetSleepModeStatus(DISABLE);
}
```

### MPU-6050과 정상적으로 연결되었는지를 확인하고, 센서 정보를 가져온다.
MPU-6050과 정상적으로 연결이 되었다면, MPU6050_GetRawAccelGyro() 함수로 센서 정보를 가져온다. 6개의 정수값은 순서대로 가속도 x,y,z 자이로센서 x,y,z 값을 가져온다.


```java
int16_t  AccelGyro[6]={0};

if (MPU6050_TestConnection() != 0)
{
 // connection success
}
else
{
	 // connection failed
	return 0;
}
 	
MPU6050_GetRawAccelGyro(AccelGyro);
```

### MPU-6050 센서정보를 Roll,Pitch,Yaw 각으로 변환
계속~



---------------------------------------
### 레퍼런스
- https://harinadha.wordpress.com/2012/05/23/mpu6050lib/
- 아두이노에서 MPU-6050 사용하는 법.
    - GY-521를 이용해서 MPU-6050을 사용하는 법
        - http://m.kocoafab.cc/tutorial/view/239
