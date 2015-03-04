Stm32 Value line discovery 보드는 PC와 USB로 시리얼통신하는 기능이 없다. 그래서 시리얼통신 전용 케이블을 통해 통신해야 한다. 시중에 Serial to USB 보드들이 많으니 이를 이용하면 된다. 아래 보드는 기능이 많아서 가격이 3만원이다. 밑에것은 더 싸다.

![](http://www.devicemart.co.kr/skin/goods/detail/15656.jpg)

![](http://eleparts.co.kr/data/shopimages/EPX/47F/0350110010000001272.jpg)

http://eleparts.co.kr/EPX47FVV


만약 Serial to USB 케이블이 있다면, 이 것을 이용하면 된다.

![](http://clubimg.auction.co.kr/clubimg/cafe/wizwig/2008/07/25/20080725110148270208550827.jpg)
![](http://cfs5.tistory.com/upload_control/download.blog?fhandle=YmxvZzExMjYzMEBmczUudGlzdG9yeS5jb206L2F0dGFjaC8wLzE1MDAwMDAwMDAwMi5qcGc%3D)


핀 배치를 확인해서 Rx,Tx 포트를 맞춰주면 된다. 그러나 위에 나온 케이블은 RS232 프로토콜을 사용하고 있어서, 중간에 TTL to RS232 컨버터가 있어야 한다. 똑같은 시리얼통신 계열이지만, 내부적으로는 약간씩 다르다. MCU에서 내보내는 TTL 시리얼통신은 0~5V사이지만, RS232는 +-10V사이 전압을 필요로한다. 이를 컨버팅 해주는 칩이 Max3232, Max232 칩이다.

![](http://i00.i.aliimg.com/wsphoto/v0/1767387982_1/Mini-RS232-to-TTL-MAX3232-Serial-Port-Converter-Adaptor-Module-Board-MAX3232CSE-chip-120kbps-for-electrical.jpg)

![](http://www.devicemart.co.kr/skin/fogoods/detail/1112601.jpg)

http://www.devicemart.co.kr/1112601


Serial To USB 케이블은 있지만 Max3232칩이 없다면, 위에 것만 사면된다. 싸다. 5500원

여러가지 시리얼통신 종류를 확인하려면 문서 RS232통신.pdf 문서를 보자.


-----------------------------------------
###레퍼런스
- http://pepsiman.tistory.com/43
- http://poplinux.tistory.com/73
- RS232통신.pdf