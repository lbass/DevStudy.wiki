broker.id=0

listeners=PLAINTEXT://127.0.0.1:20092

num.network.threads=3
num.io.threads=8

socket.send.buffer.bytes=102400
socket.request.max.bytes=104857600

log.dirs=/tmp/kafka-logs

num.partitions=1
num.recovery.threads.per.data.dir=1

offsets.topic.replication.factor=1
transaction.state.log.replication.factor=1
transaction.state.log.min.isr=1


log.flush.interval.messages=10000
log.flush.interval.ms=1000

- 메시지의 수명. 수명이 지나면 메시지가 삭제된다.

    log.retention.hours=168

- Partition의 물리적 최대 크기. 크기를 초과하면 디스크에서 메시지가 삭제된다. log.retention.bytes x partition의 수는 topic의 물리적 최대 크기가 된다. 이 값이 -1이면 크기는 무제한으로 설정된다.
    
    log.segment.bytes=1073741824


log.retention.check.interval.ms=300000

zookeeper.connect=localhost:2181
zookeeper.connection.timeout.ms=6000

group.initial.rebalance.delay.ms=0