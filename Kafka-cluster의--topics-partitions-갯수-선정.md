topic의 partition은 Kafka의 병렬 처리 단위이다.
producer와 broker 측면에서 서로 다른 partition에 write를 병렬로 수행 할 수 있다. 
따라서 압축과 같은 비용이 높은 작업은 더 많은 하드웨어 리소스를 활용할 수 있다.
consumer 측면에서 Kafka는 항상 하나의 partition 데이터를 하나의 consumer thread에 제공한다.
따라서 consumer (cosumer group 내)의 병렬 처리 정도는 consumer에 의해 소비되고 있는 partition의 수에 의해 제한됩니다.
따라서 일반적으로 Kafka cluster에 partition이 많을수록 처리량은 높아집니다.


partition 수를 선택하는 대략적인 공식은 처리량을 기반으로합니다.
생산(p)과 소비(c)를 위해 하나의 파티션에서 처리량을 측정합니다.
목표 처리량이 t라고 가정 해 볼때 Max(t/p, t/c)개의 파티션이 있어야 합니다. 