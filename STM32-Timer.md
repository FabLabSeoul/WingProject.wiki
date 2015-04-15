STM32 value line discovery 보드 전용 글이다.

예제는 **STM32\stm32vldiscovery_package\Project\Examples\Timer** 경로에 있다.

Stm32 에서 타이머를 쓸 때 주의해야 될 점은, 매인 클럭으로 타이머를 처리해야 한다는 점이다. 그리고 인터럽트를 이용할 경우, 인터럽트가 발생된 후에 플래그를 초기화해야 정상적으로 잘 작동한다는 점이다. 

매인 클럭과 타이머 클럭의 차이점은 아래 참고에 있는 동영상 강의를 통해 확인하자. 

간단하게 살펴보면, Stm32vldiscovery는 24MHz MPU 다. 1초에 24,000,000번 펄스가 발생한다는 의미다. 만약 이 펄스를 통해 밀리세컨드 단위로 카운팅을 하고 싶다면 24MHz에 24000 을 나눠주면 된다. 다시말하면, 24,000번 펄스마다 한번씩 카운터를 증가시키면 된다는 의미다. 이 때 24,000 값을 prescaler 이라고 말한다. 정확히는 24000-1 을 한 값, 23999 값을 prescale 값으로 넣어주면, 타이머 카운터는 정확히 밀리세컨드 단위로 카운터가 올라가게 된다.

그렇다면 4초마다 한 번씩 이벤트를 받고 싶다면 어떻게 해야할까? 위에 설명한대로 계산해서하면 되지만, 복잡하다. 그래서 나온게 period 다. 미리 prescaler 값을 타이머 카운터가 올라가게 만든다면, 일반적으로 밀리세컨드 단위로 한다. period 값으로 주기를 정할 수 있다. 4초 후에 인터럽트를 받고 싶다면, period를 4000 으로 설정하면 된다. prescaler를 24,000 으로 설정했을 때의 얘기다. 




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

