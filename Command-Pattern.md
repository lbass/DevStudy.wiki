### Command Pattern

##### 프로그램에서는 사용자의 명령어에 맞는 처리를 해야 하는 경우가 있다.
##### 워드프로세서의 경우를 보면 복사, 잘라내기, 붙여넣기, Undo, Redo의 기능이 있다.
##### 각각은 메뉴바의 명령을 선택하여 실행 되며 한번의 명령어에 해당한다.
##### 복사, 잘라내기, 붙여넣기 기능은 상관 없지만 Undo나 Redo의 경우에는 실행한 명령어의 순서가 저장되어 있어야 가능하다.
##### 이러한 기능구현을 위해 사용자의 명령어를 저장하고 각 명령에 맞는 구현체들을 연결해주는 것이 커맨드 패턴이다.
<br>

[예제코드 링크](https://github.com/lbass/DevStudy/tree/master/src/main/java/com/lbass/study/pattern/command)