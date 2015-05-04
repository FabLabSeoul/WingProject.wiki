
이 글은 Multiwii Baseflight 오픈소스를 분석한 글이다.

Stm32 value line discovery 보드에 맞게 코드를 재작성 했다.

이 글은 Baseflight의 Sensor 라이브러리를 분석한 글이다. Sensor 초기화에 관련된 글은 Sensor 첫 번째 문서 [[BaseFlight Sensor]] 문서를 참조하자.

Sensor에 관한 글이 길어져 두 문서로 나누었다. 여기서는 센서 값을 읽어오는 코드를 주로 분석한다.

Sensor 라이브러리에서 센서 값을 가져오는 함수는 다음과 같다.
- ACC_Common()
    - 가속도 센서 값을 읽어온다.
- GYRO_Common()
    - 자이로스코프 값을 읽어온다.
- Mag_getADC()
    - 지자기 센서 값을 읽어온다.


### ACC_Common() 함수

```java
#define CALIBRATING_ACC_CYCLES              400

int16_t gyroADC[3], accADC[3], accSmooth[3], magADC[3];
uint16_t calibratingA = CALIBRATING_ACC_CYCLES;      // the calibration is done is the main loop. Calibrating decreases at each cycle down to 0, then we enter in a normal mode.
uint16_t acc_1G = 256;          // this is the 1G measured acceleration.

static void ACC_Common(void)
{
    static int32_t a[3];
    int axis;

    if (calibratingA > 0) {
        for (axis = 0; axis < 3; axis++) {
            // Reset a[axis] at start of calibration
            if (calibratingA == CALIBRATING_ACC_CYCLES)
                a[axis] = 0;
            // Sum up CALIBRATING_ACC_CYCLES readings
            a[axis] += accADC[axis];
            // Clear global variables for next reading
            accADC[axis] = 0;
            mcfg.accZero[axis] = 0;
        }
        // Calculate average, shift Z down by acc_1G and store values in EEPROM at end of calibration
        if (calibratingA == 1) {
            mcfg.accZero[ROLL] = (a[ROLL] + (CALIBRATING_ACC_CYCLES / 2)) / CALIBRATING_ACC_CYCLES;
            mcfg.accZero[PITCH] = (a[PITCH] + (CALIBRATING_ACC_CYCLES / 2)) / CALIBRATING_ACC_CYCLES;
            mcfg.accZero[YAW] = (a[YAW] + (CALIBRATING_ACC_CYCLES / 2)) / CALIBRATING_ACC_CYCLES - acc_1G;
            cfg.angleTrim[ROLL] = 0;
            cfg.angleTrim[PITCH] = 0;
            //writeEEPROM(1, true);      // write accZero in EEPROM
        }
        calibratingA--;
    }

    accADC[ROLL] -= mcfg.accZero[ROLL];
    accADC[PITCH] -= mcfg.accZero[PITCH];
    accADC[YAW] -= mcfg.accZero[YAW];
}
```
