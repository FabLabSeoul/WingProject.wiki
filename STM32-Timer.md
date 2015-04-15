STM32 value line discovery 보드 전용 글이다.

예제는 **STM32\stm32vldiscovery_package\Project\Examples\Timer** 경로에 있다.

Stm32 에서 타이머를 쓸 때 주의해야 될 점은, 매인 클럭으로 타이머를 처리해야 한다는 점이다. 그리고 인터럽트를 이용할 경우, 인터럽트가 발생된 후에 플래그를 초기화해야 정상적으로 잘 작동한다는 점이다. 

매인 클럭과 타이머 클럭의 차이점은 아래 참고에 있는 동영상 강의를 통해 확인하자. 


타이머를 초기화하는 코드.

```java
TIM_TimeBaseStructure.TIM_Prescaler = 24000 - 1; // 1 milli second 마다 clock 이 발생한다. (24MHz / 24K) 
TIM_TimeBaseStructure.TIM_CounterMode = TIM_CounterMode_Up;
TIM_TimeBaseStructure.TIM_Period = 1000; // 1000 millisecond 가 되면 인터럽트를 발생하게 한다.
TIM_TimeBaseStructure.TIM_ClockDivision = TIM_CKD_DIV1;
TIM_TimeBaseStructure.TIM_RepetitionCounter = 5; // 의미 없음.

TIM_TimeBaseInit(TIM3, &TIM_TimeBaseStructure);	
```



======================================
### 참고
- 박필석님의 동영상 강의가 도움이 되었다.
    - https://www.youtube.com/watch?v=cKSZUy-_NmA
    - https://www.youtube.com/watch?v=XUQsHMFJ6ik
    - https://www.youtube.com/watch?v=1Fn7gumY-6w

- 한글로 된 디테일한 설명
    - http://embejide.tistory.com/86

