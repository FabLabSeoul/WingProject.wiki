예제 소스는 **VisualStudio\JoyPad** 에 있다.

Cyvox Dx를 이용해서 큐브를 제어한다. (가장 저렴해서~)

Cyvox의 두 아날로그 스틱을 이용한다.

- Headless 조종
 - 왼쪽 스틱: 수평 이동, 수평면 x,y축에 대응해서 움직임
 - 왼쪽 스틱 + Left Shoulder 버튼 : 수직 이동, 수직면 y,z축에 대응해서 움직임
 - 오른쪽 스틱: headless 회전

- Normal 조종
 - 오른쪽 스틱 + Right Shoulder 버튼 : 큐브 앞면이 수직 축으로 회전한다.
 - 왼쪽 스틱 + Right Shoulder 버튼: 큐브의 앞면 축을 중심을 회전한다.

===============================================

JoyPad는 Windows API를 이용해서 구현한다. 예전에는 DirectX Input을 이용했지만, 최근에 더 쉽게 할 수있는 인터페이스가 개발되었다.
- http://www.codeproject.com/Articles/185522/Using-the-Raw-Input-API-to-Process-Joystick-Input

RegisterRawInputDevices 함수 설명. 한글
- http://egloos.zum.com/javahawk/v/10855658
	- 조이스틱 뿐만아니라 마우스나 키보드도 가능하다.

RegisterRawInputDevices 레퍼런스
- https://msdn.microsoft.com/en-us/library/windows/desktop/ms645600(v=vs.85).aspx

