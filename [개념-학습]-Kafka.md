## Kafka 카프카
Pub-Sub 모델의 분산 메시징 시스템

<br>

### 1. Pub-Sub 모델
- **Producer** : 생산자
- **Consumer** : 소비자
- **Broker** : 중재자
- Producer가 Broker를 통해 메시지 발행 (**Publish**)
- 관련 메시지를 구독할 Consumer가 Broker에 요청 (**Subscribe**)
- Producer는 Consumer가 누구인지 모름. Consumer가 메시지를 Pull 하는 방식
- 메시지 등록 및 구독 대상 : **Topic**
![](https://data-flair.training/blogs/wp-content/uploads/sites/2/2018/04/Kafka-Architecture.png)
![](https://blog.kakaocdn.net/dn/DYlxF/btqLSOMTMrB/1If3z8yuCkzKydJjc6Iv2K/img.png)

<br>

### 2. 특징
- 다중 Producer, 다중 Consumer : 1:N, M:1, M:N 유연하게 구성 가능
- 파일시스템에 저장
   - 기존 메시징 시스템 : Broker의 메모리 위의 큐로 메시지 관리
   - 카프카 : Broker 서버의 파일 시스템에 저장
- 확장성
- 고성능 : 높은 처리량에 집중하여 불필요한 기능 포기 (ex. 트랜잭션 기능 : 메시지 간 Atomically 전달 설정)

<br>

### 3. 설치
1. https://kafka.apache.org 접속하여 Scala 2.13 Download
2. 압축 해제
3. cmd로 kafka_2.13-2.8.0 폴더 진입
4. Zookeeper 실행
```sh
bin\windows\zookeeper-server-start.bat config\zookeeper.properties 
```
5. 카프카 서버 실행
```sh
bin\windows\kafka-server-start.bat config\server.properties
```
6. 토픽 생성
```sh
bin\windows\kafka-topics.bat --create --topic kanubucks --zookeeper localhost:2181 --partitions 1 --replication-factor 1
```
7. 컨슈머 생성
```sh
bin\windows\kafka-console-consumer.bat --bootstrap-server localhost:9092 --topic kanubucks
```
8. 프로듀서 생성 및 메시지 보내기
```sh
bin\windows\kafka-console-producer.bat --broker-list localhost:9092 --topic kanubucks
```
