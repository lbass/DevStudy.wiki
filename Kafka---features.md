### feature

- 분산 시스템을 기본으로 설계되었기 때문에, 기존 메시징 시스템에 비해 분산 및 복제 구성을 손쉽게 할 수 있다.


- 단순한 메시지 헤더를 지닌 TCP기반의 프로토콜을 사용하여 프로토콜에 의한 오버헤드를 감소시켰다.


- Producer가 broker에게 다수의 메시지를 전송할 때 각 메시지를 개별적으로 전송해야하는 기존 메시징 시스템과는 달리,
  다수의 메시지를 batch형태로 broker에게 한 번에 전달할 수 있어 tcp/ip 라운드트립 횟수를 줄일 수 있다.

    `라운드트립(round trip) - 메세지에 대한 전송부터 응답에 대한 수신까지를 말함`


- 기본적으로 메모리에 저장하는 기존 메시징 시스템과는 달리 메시지를 파일 시스템에 저장한다.
  * 파일 시스템에 메시지를 저장하기 때문에 별도의 설정을 하지 않아도 데이터의 영속성(durability)이 보장된다.
  * 기존 메시징 시스템에서는 처리되지 않고 남아있는 메시지의 수가 많을 수록 시스템의 성능이 크게 감소하였으나,
    Kafka에서는 메시지를 파일 시스템에 저장하기 때문에 메시지를 많이 쌓아두어도 성능이 크게 감소하지 않는다.
    또한 많은 메시지를 쌓아둘 수 있기 때문에, 실시간 처리뿐만 아니라 주기적인 batch작업에 사용할 데이터를
    쌓아두는 용도로도 사용할 수 있다.
  * Consumer에 의해 처리된 메시지(acknowledged message)를 곧바로 삭제하는 기존 메시징 시스템과는 달리
    처리된 메시지를 삭제하지 않고 파일 시스템에 그대로 두었다가 설정된 수명이 지나면 삭제한다.
    처리된 메시지를 일정 기간동안 삭제하지 않기 때문에 메시지 처리 도중 문제가 발생하였거나 처리 로직이
    변경되었을 경우 consumer가 메시지를 처음부터 다시 처리(rewind)하도록 할 수 있다.
      ** todo::
        1. 처리를 rewind 하는 기능에 대해서 check
        2. TTL 설정에 대해서 check


- 기존의 메시징 시스템에서는 broker가 consumer에게 메시지를 push해 주는 방식인데 반해, Kafka는 consumer가
  broker로부터 직접 메시지를 가지고 가는 pull 방식으로 동작한다.
  따라서 consumer는 자신의 처리능력만큼의 메시지만 broker로부터 가져오기 때문에 최적의 성능을 낼 수 있다.


***

### Topic
kafka의 topic은 데이터베이스의 table정도의 개념과 비슷하다. 이름 그대로 공통 되는 주제의 메세지들을 저장하고 topic 단위로 메세지를 쓰거나 읽을 수 있도록 되어있다.

topic은 partition이라는 단위로 쪼개어져 클러스터의 각 서버들에 분산되어 저장되고, 고가용성을 위하여 복제(replication) 설정을 할 수 있다. 이 또한 partition 단위로 각 서버들에 분산되어 복제되고 장애가 발생하면 partition 단위로 fail over가 수행된다. 만약 topic이 3개의 partition으로 분산되어 있다면 메세지는 각 partition에 순차적으로 저장된다.

    partition이 2개 이상일 경우에는 cosumer에서 메세지를 가져올 때에 순서를 보장할 수 없게 된다.
    1 ~ 6 까지의 메세지를 순차적으로 produce 할 경우에 데이터는 아래와 같이 쌓일 수 있다.
    
    partition 1 : [1, 4]
    partition 2 : [2, 6]
    partition 3 : [3, 5]
    
    각 partition에 쌓이는 순서는 순차적이지만 cosumer에서 메세지를 가져갈 때에는 
    어느 partition에서 먼저 꺼내어 갈지 알 수 없으므로 이 순서에 대해서는 보장할 수 없게 된다.


### Partition
Producer가 topic에 메시지를 보낼 때 실제로 어떤 partition으로 전송할지는 사용자가 구현한 partition 분배 알고리즘에 의해 결정된다. 
예를 들어 라운드-로빈 방식의 partition 분배 알고리즘을 구현하여 각 partition에 메시지를 균등하게 분배하도록 하거나, 메시지의 키를 활용하여 알파벳 A로 시작하는 키를 가진 메시지는 P0에만 전송하고, B로 시작하는 키를 가진 메시지는 P1에만 전송하는 형태의 구성도 가능하다.

Kafka에서는 고가용성을 위하여 각 partition을 복제하여 클러스터에 분산시킬 수 있다.
topic의 replication factor를 3으로 설정한 클러스터의 경우 각 partition들은 3개의 replica를 가진다.

    예) 
    [ 3 brokers / 3 partitions(p) / 3 replication factor(r) ] case :
    broker-1 : p-1 (r-leader)    / p-2 (r-follower1) / p-3 (r-follower1)
    broker-2 : p-1 (r-follower1) / p-2 (r-leader)    / p-3 (r-follower2)
    broker-3 : p-1 (r-follower2) / p-2 (r-follower2) / p-3 (r-leader)
    

    [ 3 brokers / 3 partitions(p) / 2 replication factor(r) ] case :
    broker-1 : p-1 (r-leader)    /                   / p-3 (r-follower1)
    broker-2 : p-1 (r-follower1) / p-2 (r-leader)    / 
    broker-3 :                   / p-2 (r-follower1) / p-3 (r-leader)

메세지의 read / write 는 leader에서만 일어난다. 이에 leader가 몰리는 broker의 경우 부하가 발생할 수 있으므로 kafka에서는 각 partition의 leader를 broker마다 균등하게 분배하여 준다. 
partition leader 에 문제가 발생할 경우 partition follower 중 하나가 leader로 변경되며 해당 leader는 follower가 되는 구조이다.

### Replication factor
replication factor는 broker의 갯수보다 클 수 없다. broker 단위로 replica가 생성된다. broker의 갯수 보다 많은 replication factor를 설정할 경우 아래와 같은 오류 메세지가 표시된다.

    Error while executing topic command : replication factor: 3 larger than available brokers: 1
    [2018-04-04 17:12:29,251] ERROR org.apache.kafka.common.errors.InvalidReplicationFactorException: replication factor: 3 larger than available brokers: 1
    (kafka.admin.TopicCommand$)

