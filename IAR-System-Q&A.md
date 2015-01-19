## IAR System Q&A

IAR System을 사용하면서 몇 가지 발생했던 문제들을 정리한다.

- st.com/stm32-discovery 의 Related Tools and Software 소스를 받아 컴파일 해보면 에러가 발생한다. 이 때는 아래와 같이 처리하자.
 - 문제내용 : Error[Pe147]: declaration is incompatible with "__nounwind __interwork __softfp unsigned long __get_PSP(void)" 
 - 해결책 : https://my.st.com/public/STe2ecommunities/mcu/Lists/STM32Discovery/Flat.aspx?RootFolder=https%3a%2f%2fmy%2est%2ecom%2fpublic%2fSTe2ecommunities%2fmcu%2fLists%2fSTM32Discovery%2fGetting%20start%20with%20IAR%206%2e30&FolderCTID=0x01200200770978C69A1141439FE559EB459D75800084C20D8867EAD444A5987D47BE638E0F&currentviews=4685

- Please follow the following steps: 
 - under project options:
 - 1- on the "General Options" option in the "Library Configuration" tab 
   check the checkbox “Use CMSIS”
 - 2- on the "C/C++ Compiler" option in the "Preprocessor" tab 
   remove the include directory of CM3 "$PROJ_DIR$\..\..\Libraries\CMSIS\CM3\CoreSupport"
