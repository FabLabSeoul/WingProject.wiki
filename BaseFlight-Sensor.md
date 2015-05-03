이 글은 오픈소스 Multiwii Baseflight 를 분석한 글이다.

Baseflight는 가속센서, 자이로스코프, 지자기센서를 Sensor라는 라이브러리로 관리한다.

예제 소스는 **STM32\stm32vldiscovery_package\Project\Examples\Sensor_Baseflight\MDK-ARM** 경로에 있다. Baseflight Sensor라이브러리를 이용해 MPU-6050과 HMC5883L 센서를 테스트하는 예제다.

Sensor라이브러리를 이해하기 위해서 Baseflight의 기본 라이브러리를 이해하고 있어야 한다. 밑에 열거한 라이브러리를 어느정도 숙지 하고 있어야 한다.
- drv_system
- drv_gpio
- drv_usart
- drv_serial
- serial
- drv_hmc5883l
- drv_mpu5060
- drv_i2c
- printf

Sensor라이브러리는 위에 열거한 라이브러리를 모두 쓰고 있다. 그리고 추가된 라이브러리는 다음과 같다.
- imu
- util
- sensor

이 글에서는 주로 util, imu, sensor 라이브러리를 설명하고, 전체 흐름을 설명하는데 중점을 두겠다.



### 초기화
```java

void setup()
{
	gpio_config_t gpio;
	bool sensorsOK = false;

	mcfg.emf_avoidance = 0;
	mcfg.gyro_cmpf_factor = 600;    // default MWC	
//	mcfg.gyro_cmpf_factor = 25;    // default MWC	
	mcfg.gyro_cmpfm_factor = 250;   // default MWC
	mcfg.gyro_lpf = 42;             // supported by all gyro drivers now. In case of ST gyro, will default to 32Hz instead
	mcfg.gyro_align = ALIGN_DEFAULT;
	mcfg.acc_align = ALIGN_DEFAULT;
	mcfg.mag_align = ALIGN_DEFAULT;
	mcfg.vbatscale = 110;
	mcfg.currentscale = 400; // for Allegro ACS758LCB-100U (40mV/A)
	mcfg.moron_threshold = 32;


	cfg.mag_declination = 0;    // For example, -6deg 37min, = -637 Japan, format is [sign]dddmm (degreesminutes) default is zero.
	cfg.small_angle = 25;
	cfg.throttle_correction_value = 0;      // could 10 with althold or 40 for fpv
	cfg.throttle_correction_angle = 800;    // could be 80.0 deg with atlhold or 45.0 for fpv
	cfg.accz_lpf_cutoff = 5.0f;
	cfg.acc_lpf_factor = 4;
	cfg.accz_deadband = 40;
	cfg.accxy_deadband = 40;
	
    // Configure clock, this figures out HSE for hardware autodetect
	//SystemInit();
    SetSysClock(mcfg.emf_avoidance);
	
	
	// 클럭, 타이머 초기화
	systemInit();


	// sleep for 100ms
	delay(100);


	// Stm32 보드에 있는 LED3,4를 활성화 한다.
	gpio.pin = Pin_All;
	gpio.speed = Speed_2MHz;
	gpio.mode = Mode_Out_PP;
	gpioInit(GPIOC, &gpio);


	// MPU-6050, HMC5883L과 통신할 i2c를 초기화 한다.
	i2cInit(I2CDEV_1, 0x00); // Init Master i2c 


	sensorsOK = sensorsAutodetect();
	
	// if gyro was not detected due to whatever reason, we give up now.
	if (!sensorsOK)
			failureMode(3);

	// IMU 초기화
	imuInit();

	// 시리얼 통신 초기화.
	serialInit(115200);
}
```
