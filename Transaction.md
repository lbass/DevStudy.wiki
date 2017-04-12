# Isolation Level (격리수준)

### 격리 이슈의 종류

##### 격리수준에 대한 이해를 위해서는 사전에 어떠한 이슈들이 있었는지 알아야한다.
##### 격리와 관련한 이슈는 다음과 같다.

#### &nbsp;&nbsp;1. lost update

###### &nbsp;&nbsp;&nbsp;&nbsp;두 개의 트랜잭션이 하나의 데이터에 업데이트를 할 때 나중에 업데이트한 트랜잭션이 롤백 되어버리면
###### &nbsp;&nbsp;&nbsp;&nbsp;첫 번째 트랜잭션이 커밋한 데이터가 유실된다.

#### &nbsp;&nbsp;2. dirty read

###### &nbsp;&nbsp;&nbsp;&nbsp;A 트랜잭션이 B 트랜잭션의 커밋하지 않은 데이터를 읽은 상황에 B 트랜잭션이 롤백을 시도하게 되면
###### &nbsp;&nbsp;&nbsp;&nbsp;A의 트랜잭션의 데이터문제가 발생할 수 있다.

#### &nbsp;&nbsp;3. unrepeatable read

###### &nbsp;&nbsp;&nbsp;&nbsp;하나의 트랜잭션이 두 번 같은 데이터를 읽어왔는데 그 사이에 다른 트랜잭션이 해당 데이터를 조작하여
###### &nbsp;&nbsp;&nbsp;&nbsp;그 값이 다를 수 있다.

#### &nbsp;&nbsp;4. second lost updates problem

###### unprepeatble read의 한가지 형태로 첫 번째 트랜잭션이 데이터에 쓰기를 하고 커밋을 했는데 다른 트랜잭션이
###### &nbsp;&nbsp;&nbsp;&nbsp;같은 데이터에 쓰기를 하고 커밋을 시도하면 앞선 트랜잭션의 결과가 손실된다.

&nbsp;&nbsp;**5. phantom read**

###### &nbsp;&nbsp;&nbsp;&nbsp;A 트랜잭션이 같은 쿼리를 두 번 실행 할 경우 그 사이에 B 트랜잭션이 A 트랜
###### &nbsp;&nbsp;&nbsp;&nbsp;잭션의 대상이 되는 데이터 영역에데이터를 추가하거나 삭제하면 그 결과가 달라
###### &nbsp;&nbsp;&nbsp;&nbsp;질 수 있다.

<br>

## 격리 레벨의 종류
##### 위와 같은 각각의 격리 이슈 허용 여부에 따라 격리 레벨을 분류되게 된다.
##### 이제 격리 레벨에 대해 알아보자.

#### &nbsp;&nbsp;1. READ UNCOMMITTED

| dirty read | unrepeatable read | phantom read |
|:-------:|:-------:|:------:|
| O | O | O |

###### &nbsp;&nbsp;&nbsp;&nbsp;물리적으로 손상된 데이터만 읽지 않도록 트랜잭션을 격리하는 최하위 수준.
###### &nbsp;&nbsp;&nbsp;&nbsp;다른 트랜잭션에 의해 커밋되지 않은 데이터에 쓰기 작업을 할 수 없다. 하지만
###### &nbsp;&nbsp;&nbsp;&nbsp;읽기는 가능하다.
###### &nbsp;&nbsp;&nbsp;&nbsp;어떤 사용자가 A라는 데이터를 B라는 데이터로 변경하는 동안 다른 사용자는 B라
###### &nbsp;&nbsp;&nbsp;&nbsp;는 아직 완료되지 않은 데이터 B를 읽을 수 있다.

#### &nbsp;&nbsp;2. READ COMMITTED

| dirty read | unrepeatable read | phantom read |
|:-------:|:-------:|:------:|
| X | O | O |

###### &nbsp;&nbsp;&nbsp;&nbsp;보통 Default로 사용하는 격리 레벨이다.
###### &nbsp;&nbsp;&nbsp;&nbsp;Commit된 내역을 읽을 수 있는 상태로, 트랜잭션이 다르더라도 특정 타 트랜잭
###### &nbsp;&nbsp;&nbsp;&nbsp;션이 Commit을 수행하면 해당 데이터를 Read할 수 있음. unrepeatable 
###### &nbsp;&nbsp;&nbsp;&nbsp;read가 발생할 수 있다.
###### &nbsp;&nbsp;&nbsp;&nbsp;예를 들면 A트랜잭션에서 데이터 조회 후 트랜잭션이 유지되는 상황하에 B트랜잭션에서 해당 데이터를 변경하게 되면 A트랜잭션이 유지되고 있다하여도 같은 쿼리에서 다른 결과가 나올 수 있다.  

#### &nbsp;&nbsp;3. REPEATABLE READ

| dirty read | unrepeatable read | phantom read |
|:-------:|:-------:|:------:|
| X | X | O |

###### &nbsp;&nbsp;&nbsp;&nbsp;트랜잭션이 완료될 때까지 SELECT된 모든 데이터의 수정이 불가능하다. 트랜잭션은 그 영역에 해당
###### &nbsp;&nbsp;&nbsp;&nbsp;되는 데이터에 대한 수정을 막는다. 가령, Select col1 from A where col1 between
###### &nbsp;&nbsp;&nbsp;&nbsp;1 and 10을 수행하였고 이 범위에 해당하는 데이터가 2건이 있는 경우 (col1=1과 5) 다른 사용
###### &nbsp;&nbsp;&nbsp;&nbsp;자가 col1이 1이나 5인 Row에 대한 UPDATE이 불가능하다. 하지만, col1이 1과 5를 제외한 나
###### &nbsp;&nbsp;&nbsp;&nbsp;머지 이 범위에 해당하는 Row를 INSERT하는 것이 가능하다.
###### &nbsp;&nbsp;&nbsp;&nbsp;다만 Oracle 에서는 명시적으로 지원하지는 않는다. 다만 for update 절을 사용하여 구현이 가능하다.

#### &nbsp;&nbsp;4. SERIALIZABLE
| dirty read | unrepeatable read | phantom read |
|:-------:|:-------:|:------:|
| X | X | X |

###### &nbsp;&nbsp;&nbsp;&nbsp;트랜잭션이 서로 완전히 격리되는 최상위 수준이다.
###### &nbsp;&nbsp;&nbsp;&nbsp;트랜잭션이 완료될 때까지 SELECT 문장이 사용하는 모든 데이터에 접근을 막는다. 다른 트랜잭션은 
###### &nbsp;&nbsp;&nbsp;&nbsp;그 영역에 해당되는 데이터에 대한 수정 및 입력이 불가능하다. 예를 들어, Repeatable Read의
###### &nbsp;&nbsp;&nbsp;&nbsp;경우는 1에서 10 사이에 해당되는 데이터에 대한 INSERT가 가능하지만. 하지만 이 Level에서는 
###### &nbsp;&nbsp;&nbsp;&nbsp;INSERT 작업도 허용되지 않는다.