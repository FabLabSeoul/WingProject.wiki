
이 글은 MultiWii BaseFlight 소스를 분석한 글이다. 원본 소스는 https://github.com/multiwii/baseflight 에서 확인 할 수 있다. 

Stm32는 디버깅을 위해, 자체 printf 함수를 만들어야 한다. c 함수의 printf 기능과 거의 같고, 시리얼통신으로 stm32에서 pc로 전달되게하는 기능을 가진다.

BaseFlight 프로젝트에서는 이를 위해 printf.c, printf.h 를 만들었다. 시리얼 통신이 가능한 환경이라면 printf.c,h 소스를 가져와 거의 수정없이 사용할 수 있다.


