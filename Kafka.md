Kafka 설치

카프카를 다운로드 한후, 압축을 풀면 주키퍼와 카프카가 포함되어 있다. 
카프카는 스칼라로 만들어져 있고, JVM위에서 동작한다. 
일반적인 JAVA 프로그램과 같이 바이너리 압축 해제 후 필요에 따라 config를 설정 한 후 실행하면 된다.

주키퍼의 경우는 카프카에 포함되어 있는 버전을 사용해도 되고, 오픈소스 버전을 이용해도 된다.
간단하게는 카프카에 포함되어 있는 버전을 이용한다.

`tar – zxf kafka_2.11-0.10.1.0.tgz`

`cd kafka_2.11-0.10.1.0`

주키퍼와 카프카의 config 수정을 위해서는 아래 파일들을 수정하면 됩니다.

주키퍼 config

`vi config/zookeeper.properties`

카프카 config

`vi config/server.properties`