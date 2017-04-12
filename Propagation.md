# Propagation (트랜잭션 전파 속성)

### 전파 속성의 종류

##### Spring에서는 트랜잭션을 시작하거나 기존 트랜잭션에 참여하는 방법 설정 할 수 있다.
##### 속성에 대한 정의는 다음과 같다.

#### &nbsp;&nbsp;1. REQUIRED

###### &nbsp;&nbsp;&nbsp;&nbsp;Default로 사용하는 경우가 많은 속성이다.
###### &nbsp;&nbsp;&nbsp;&nbsp;부모 트랜잭션이 존재할 경우 부모 트랜잭션에 참여하며 없을 경우 새로운 트랜잭션을 생성한다.

#### &nbsp;&nbsp;2. REQUIRES_NEW

###### &nbsp;&nbsp;&nbsp;&nbsp;부모 트랜잭션을 있다면 보류시키고 무조건 새로운 트랜잭션이 생성되도록 한다.
###### &nbsp;&nbsp;&nbsp;&nbsp;권한정보를 예로 들자면 모든 요청에 항상 체크되어야 하기 때문에 변경 시 최우선으로 해야하는
###### &nbsp;&nbsp;&nbsp;&nbsp;경우가 있을 때 사용할 수 있다.

#### &nbsp;&nbsp;3. SUPPORT

###### &nbsp;&nbsp;&nbsp;&nbsp;부모 트랜잭션 내에서 실행하며 부모 트랜잭션이 없을 경우에는 트랜잭션 없이 실행된다.

#### &nbsp;&nbsp;4. MANDATORY

###### &nbsp;&nbsp;&nbsp;&nbsp;부모 트랜잭션 내에서 실행되며 부모 트랜잭션이 없을 경우 예외를 발생시킨다.

#### &nbsp;&nbsp;5. NOT_SUPPORT

###### &nbsp;&nbsp;&nbsp;&nbsp; 트랜잭션 없이 실행하며 부모 트랜잭션이 있을 경우에는 일시 보류시키고 완료된 후 실행시킨다.

#### &nbsp;&nbsp;6. NEVER

###### &nbsp;&nbsp;&nbsp;&nbsp;트랜잭션 없이 실행하며 부모 트랜잭션이 있을 경우에는 예외를 발생시킨다.

#### &nbsp;&nbsp;7. NESTED

###### &nbsp;&nbsp;&nbsp;&nbsp;부모 트랜잭션이 존재할 경우 부모와 독립적인 트랜잭션을 시킵니다. 별개로 커밋되거나 롤백될 수 있다.
###### &nbsp;&nbsp;&nbsp;&nbsp;둘러싼 트랜잭션이 없을 경우 REQUIRED와 동일하게 작동한다.

