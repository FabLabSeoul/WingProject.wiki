
오픈소스 MultiWii Baseflight 프로젝트에는 3축 지자기 센서인 HMC5883L를 인식하는 라이브러리가 있다. hmc5883l.c,h 파일이 그 것이다. 이 소스를 가져오기 위해서는 i2c, gpio, system, board 파일이 필요하다. i2c, gpio, system은 여러군데에서 쓰이는 기본 라이브러리이기 때문에 같이 가져오면 되고, board는 Naze32보드를 위한 별도의 파일이기 때문에 가져와서 쓸 수 없다. 이 부분은 Stm32 Value line discovery 보드에 맞게 수정되어서 가져와야 한다. 예를들면 LED0, LED1은 Naze32와 Stm32 보드의 핀번호가 다르다. 

때문에 Stm32보드 전용 정의를 구현하는 global.h 파일을 만들어, 전역 변수나 열거형들을 정의한다. board.h를 대신하는 소스라고 생각하면 된다. i2c, gpio, system 라이브러리 파일들은 크게 고치지 않고, 쉽게 소스를 가져다 쓸 수 있다. hmc5883l 소스도 마찬가지다. 

구현된 소스는 **I2C_Baseflight** 프로젝트에 있다.


### 초기화
```java

void setup(void)
{
  gpio_config_t gpio;
	
  systemInit();
	
  SerialSetup();
  init_printf(NULL, putc);
  printf( "Init baseflight i2c\n" );
	
  gpio.pin = Pin_All;
  gpio.speed = Speed_2MHz;
  gpio.mode = Mode_Out_PP;
  gpioInit(GPIOC, &gpio);
	
  i2cInit(I2CDEV_1, 0x00); // Init Master i2c 
  printf( "init i2c\n");
}
```