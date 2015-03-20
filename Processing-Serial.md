
Processing 프로그램에서 Serial 정보를 파싱하는 부분을 정리한다.

시리얼로 "Start,123,aaa,bbb,ccc,ddd" 형태의 정보가 넘어올 때, 파싱하는 법.

```java
int lf = 10;
String message = myPort.readStringUntil(lf); 
if (message != null)
{
    String [] data  = message.split(","); // 콤마(,) 를 이용하여 받은 데이터를 자른다. 
    if (data[0].equals("Start"))// 자른 데이터중 제일 처음이 Start일 경우
    {
        try {
            int n1 = Integer.parseInt(data[1]);
            String s1 = data[2];
        }
        catch(Throwable t) {
        }
    }
}
```

======================================================

### 참조
http://kocoafab.cc/make/view/175

