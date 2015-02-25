- MPU-6050
    - Gyro 3 Axis + Accel 3 Axis 인식 센서
    - 센서 소개: http://www.invensense.com/mems/gyro/mpu6050.html
    - Spec: http://www.invensense.com/mems/gyro/documents/PS-MPU-6000A-00v3.4.pdf


![](http://playground.arduino.cc/uploads/Main/mpu-6050.jpg)

(GY-521 breakout보드에 MPU-6050이 장착되어 있다.)

STM32 Value line 보드에서 GY-521 breakout 보드를 이용하여 MPU-6050을 테스트 한다. 소스는 **STM32\stm32vldiscovery_package\Project\Examples\MPU-6050** 에 있다. 

MPU-6050과 I2C 통신으로 가속도 x,y,z, 자이로 x,y,z 값을 가져와서 roll, pitch, yaw 각을 계산한다. 계산은 Stm32에서 이뤄지고, 결과를 시리얼 통신으로 보낸다. 시리얼 정보를 받은 컴퓨터는 Processing 프로그램을 통해 3차원 모델로 출력한다.

아직 Stm32 Value line 보드로 컴퓨터와 시리얼통신을 하는 법을 몰라서, 아두이노를 거쳐 컴퓨터에 시리얼 정보를 보낸다. 센서정보는 다음과 같이 흘러간다. GY-521 -> Stm32 -> Arduino -> Computer -> Processing

이 예제를 만들기 두개의 오픈 소스를 사용하였다. MPU-6050에서 I2C 통신으로 자이로, 가속도 값을 받아오는 부분은 https://harinadha.wordpress.com/2012/05/23/mpu6050lib/ 라이브러리를 이용했다.

MPU-6050으로부터 받은 정보를 실제로 쓰일 Roll, Pitch,  Yaw 각으로 바꾸는 계산은 http://m.kocoafab.cc/tutorial/view/239 을 이용했다. 



 


---------------------------------------
### Naze32를 이용한 MPU-6050 센싱

Naze32 보드를 이용해서 MPU-6050을 테스트 한다. http://www.readymaderc.com/store/index.php?main_page=product_info&products_id=3246

Naze32 보드에 대한 자세한 설명은 [[Naze32]]를 참조하자.


- 아두이노에서 MPU-6050 사용하는 법.
    - GY-521를 이용해서 MPU-6050을 사용하는 법
        - http://m.kocoafab.cc/tutorial/view/239