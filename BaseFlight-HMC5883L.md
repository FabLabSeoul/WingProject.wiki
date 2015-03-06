
오픈소스 MultiWii Baseflight 프로젝트에는 3축 지자기 센서인 HMC5883L를 인식하는 라이브러리가 있다. hmc5883l.c,h 파일이 그 것이다. 이 소스를 가져오기 위해서는 i2c, gpio, system, board 파일이 필요하다. i2c, gpio, system은 여러군데에서 쓰이는 기본 라이브러리이기 때문에 같이 가져오면 되고, board는 Naze32보드를 위한 별도의 파일이기 때문에 가져와서 쓸 수 없다. 이 부분은 Stm32 Value line discovery 보드에 맞게 수정되어서 가져와야 한다. 예를들면 LED0, LED1은 Naze32와 Stm32 보드의 핀번호가 다르다. 

때문에 Stm32보드 전용 정의를 구현하는 global.h 파일을 만들어, 전역 변수나 열거형들을 정의한다. board.h를 대신하는 소스라고 생각하면 된다. i2c, gpio, system 라이브러리 파일들은 크게 고치지 않고, 쉽게 소스를 가져다 쓸 수 있다. hmc5883l 소스도 마찬가지다. 

구현된 소스는 **I2C_Baseflight** 프로젝트에 있다.

코드를 완벽히 분석하는 방법은 코드를 가져와 따라 프로그램을 만들어 보는 것이다.


### 초기화
`systemInit()` 함수는 drv_system.h 라이브러리를 초기화하는 함수다. 클럭을 초기화하고, delay, tick 기능이 수행될 수 있게 초기화한다. `SerialSetup()`함수는 PA10,9(Rx,Tx)포트를 시리얼포트로 초기화 한다. `init_printf()`함수는 `printf()`함수를 사용할 수 있게 초기화한다. 다음으로 Stm32 보드에 있는 LED3,4를 활성화하는 코드가 있고, 마지막으로 HMC5883L과 통신할 i2c를 초기화 한다. MCU가 마스터가 되기 때문에 ownAddress값은 0이다.


```java
void setup(void)
{
  gpio_config_t gpio;
	
  // 클럭을 초기화하고, delay, tick 기능이 수행될 수 있게 초기화한다.
  systemInit();
	
  // PA10,9(Rx,Tx)포트를 시리얼포트로 초기화 한다.
  SerialSetup();
	
  // printf()함수를 사용할 수 있게 초기화한다.
  init_printf(NULL, putc);
  printf( "Init baseflight i2c\n" );
	
  // Stm32 보드에 있는 LED3,4를 활성화 한다.
  gpio.pin = Pin_All;
  gpio.speed = Speed_2MHz;
  gpio.mode = Mode_Out_PP;
  gpioInit(GPIOC, &gpio);
	
  // HMC5883L과 통신할 i2c를 초기화 한다.
  i2cInit(I2CDEV_1, 0x00); // Init Master i2c 
  printf( "init i2c\n");
}
```

### 센서 정보 가져오기
HMC5883 센서와 연결되었는지 확인하고, 초기화 과정을 거친 후, 센서 정보를 가져온다. i2c통신이 인터럽트 방식으로 처리되기 때문에 코드가 깔끔해졌다. 센서와의 i2c통신은 drv_i2c에서 처리하고, 이를 받아서 원하는 정보로 바꾸는것은 drv_hmc5883l에서 처리하고 있다.


```java
sensor_t mag;  // mag access functions

void Mag_init(void)
{
    // initialize and calibration. turn on led during mag calibration (calibration routine blinks it)
    LED1_ON;
    mag.init(ALIGN_DEFAULT);
    LED1_OFF;
}

int main()
{
  setup();
	
  // HMC5883L과 연결되었는지 확인.
  if (!hmc5883lDetect(&mag))
  {
     return 1;
  }
	
  // HMC5883L 지자기센서 초기화
  Mag_init();
  printf( "Init Magnetometer\n" );
		
  while(1)
  {
    int16_t Mag[3];

    // 지자기 센서정보를 i2c통신을 통해 읽어온다.
    mag.read(Mag);

    print_byte('S');
    print_short( Mag[ 0] );
    print_short( Mag[ 1] );
    print_short( Mag[ 2] );
		
    delayMicroseconds(10000);		
  }
}
```