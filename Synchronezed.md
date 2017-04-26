### Synchronezed

##### Java에서 여러 개의 스레드가 한 개의 자원을 사용하고자 하는 경우가 있다.
##### 자원에 대한 접근을 한번에 한 스레드만 허용을 하도록 설정이 가능한대 이때 사용하는 키워드이다.
##### 변수와 메소드 또는 메소드의 블럭 단위로 선언이 가능하다.
##### 강력하지만 그만큼 스레드 간에 병목이 발생할 수 있으므로 사용시에 주의가 필요하다.
 
##### 아래 예제는 다수의 스레드에서 User객체를 공유할 때 발생하는 문제를 보여준다.
<br>
<img src="https://github.com/lbass/DevStudy/blob/master/src/main/java/com/lbass/study/thread/sync/image_01.png" width="600">
<img src="https://github.com/lbass/DevStudy/blob/master/src/main/java/com/lbass/study/thread/sync/image_02.png" width="600">

##### 메인 메소드를 실행하면 3개의 스레드에서 User 객체를 공유한다.
##### 실행 중인 스레드들은 User의 add 메소드를 통해 userInfo에 데이터를 담는다.
##### printData로 결과를 찍어보면 동시 접근으로 인해 예상과는 다른 엉뚱한 결과를 보여준다.
##### 스레드들이 동시에 add에 접근을 시도하면서 User의 userNo을 공유하기 때문인데 자세히 보자.

###### &nbsp;&nbsp;&nbsp;&nbsp;1. t1(스레드1)이 userNo를 2를 만드는 동시에 t2가 userNo을 증가시켜 3을 만든다.
###### &nbsp;&nbsp;&nbsp;&nbsp;2. t1과 t2는 userInfo에 key 3으로 똑같이 데이터를 담는다.

##### 이와 같은 현상을 해결하기 위해서는 한번에 하나의 스레드만 자원에 접근이 가능하도록 제한을 해야한다.
##### synchronezed 를 Uset의 add 메소드에 추가하면 간단하게 해결된다.

<img src="https://github.com/lbass/DevStudy/blob/master/src/main/java/com/lbass/study/thread/sync/image_03.png" width="600">

##### 위와 같이 수정 한후 실행하면 예상의 결과가 출력된다.

[예제링크](https://github.com/lbass/DevStudy/tree/master/src/main/java/com/lbass/study/thread/sync)