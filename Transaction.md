# Isolation Level (격리수준)

&nbsp;&nbsp;격리수준에 대한 이해를 위해서는 사전에 왜 이런 수준이 나오게 되었는가에 대한 이슈에 대해 알아야한다.

&nbsp;&nbsp;격리 이슈는 다음과 같다.

## 격리 이슈의 종류
&nbsp;&nbsp;**1. lost update**

    두 개의 트랜잭션이 하나의 데이터에 업데이트를 할 때 나중에 업데이트한 트랜잭션이 롤백 되버리면 첫 번째 트랜잭션이 커밋한 데이터가 유실된다.

&nbsp;&nbsp;**2. dirty read**

    A 트랜잭션이 B 트랜잭션의 커밋하지 않은 데이터를 읽은 상황에 B 트랜잭션이 롤백을 시도하게 되면 A의 트랜잭션의 데이터문제가 발생할 수 있다.

&nbsp;&nbsp;**3. unrepeatable read**

    하나의 트랜잭션이 두 번 같은 데이터를 읽어왔는데 그 사이에 다른 트랜잭션이 해당 데이터를 조작하여 그 값이 다를 수 있다.

&nbsp;&nbsp;**4. second lost updates problem**

    unprepeatble read의 한가지 형태로 첫 번째 트랜잭션이 데이터에 쓰기를 하고 커밋을 했는데 다른 트랜잭션이 같은 데이터에 쓰기를 하고 커밋을 시하면 앞선 트랜잭션의 결과가 손실된다.

&nbsp;&nbsp;**5. phantom read**

    A 트랜잭션이 같은 쿼리를 두 번 실행 할 경우 그 사이에 B 트랜잭션이 A 트랜잭션의 대상이 되는 데이터 영역에데이터를 추가하거나 삭제하면 그 결과가 달라 질 수 있다.

&nbsp;&nbsp;위와 같은 각각의 격리 이슈 허용 여부에 따라 격리 레벨을 분류되게 된다.

&nbsp;&nbsp;이제 격리 레벨에 대해 알아보자

## 격리 레벨의 종류
&nbsp;&nbsp;**1. READ UNCOMMITTED** ( dirty read(O) | unrepeatable read(O) | phantom read(O) )
    커밋되지 않은 읽기 - 물리적으로 손상된 데이터만 읽지 않도록 트랜잭션을 격리하는 최하위 수준
    lost update X
    dirty read O
    다른 트랜잭션에 의해 커밋되지 않은 데이터에 쓰기 작업을 할 수 없다. 하지만 읽기는 가능하다.
    exclusive write lock을 사용한다.
    * SELECT 문장을 수행하는 경우 해당 데이터에 Shared Lock이 걸리지 않는 Level이다.
      따라서, 어떤 사용자가 A라는 데이터를 B라는 데이터로 변경하는 동안 다른 사용자는 B라는 아직 완료되지
      않은(Uncommitted 혹은 Dirty) 데이터 B를 읽을 수 있습니다.

&nbsp;&nbsp;**2. READ COMMITTED** ( dirty read(X) | unrepeatable read(O) | phantom read(O) )

    커밋된 읽기 - 데이터베이스 엔진의 기본 수준
    * 보통 Default로 사용하는 Isolation Level이다. 이 Level에선 SELECT 문장이
      수행되는 동안 해당 데이터에 Shared Lock이 걸린다. 그러므로, 어떠한 사용자가 A라는 데이터를 B
      라는 데이터로 변경하는 동안 다른 사용자는 해당 데이터에 접근할 수 없다.

&nbsp;&nbsp;**3. REPEATABLE READ** ( dirty read(X) | unrepeatable read(X) | phantom read(O) )

    반복 읽기 - A 트랜잭션의 대상이 되는 조건에 포함되는 데이터의 업데이트(!)나 삭제가 불가능하다.
    * 트랜잭션이 완료될 때까지 SELECT 문장이 사용하는 모든 데이터에 Shared Lock이 걸리므로 다른
      사용자는 그 영역에 해당되는 데이터에 대한 수정이 불가능합니다. 가령, Select col1 from A
      where col1 between 1 and 10을 수행하였고 이 범위에 해당하는 데이터가 2건이 있는 경우
      (col1=1과 5) 다른 사용자가 col1이 1이나 5인 Row에 대한 UPDATE이 불가능합니다. 하지만,
      col1이 1과 5를 제외한 나머지 이 범위에 해당하는 Row를 INSERT하는 것이 가능합니다.
    * Oracle 에서는 명시적으로 지원하지는 않는다. 다만 for update 절을 사용하여 구현이 가능하다.

&nbsp;&nbsp;**4. SERIALIZABLE** ( dirty read(X) | unrepeatable read(X) | phantom read(X) )

    직렬화 가능 - 트랜잭션이 서로 완전히 격리되는 최상위 수준
    * 트랜잭션이 완료될 때까지 SELECT 문장이 사용하는 모든 데이터에 Shared Lock이 걸리므로 다른
      사용자는 그 영역에 해당되는 데이터에 대한 수정 및 입력이 불가능하다. 예를 들어, Repeatable
      Read의 경우 1에서 10 사이에 해당되는 데이터에 대한 INSERT가 가능하지만. 하지만 이 Level
      에서는 INSERT 작업도 허용하지 않습니다.