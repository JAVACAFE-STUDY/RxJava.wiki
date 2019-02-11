# Reactive Programming vs. Reactive Streams
### Reactive Programming
* A programming paradigm (just like object-oriented programming, functional programming, or procedural programming)
### Reactive Streams
* A specification (just like JPA or JDBC)
# Reactive Programming
### Why?
* Seconds of response time -> millisecond response times
* Hours of offline maintenance -> 100% uptime
* Tens of servers -> Thousands of servers
* Gigabytes of data -> Petabytes of data
### Reactive Manifesto (https://www.reactivemanifesto.org)
![](https://www.reactivemanifesto.org/images/reactive-traits.svg)
* Responsive (응답성)
  * 시스템이 가능한 즉각적으로 응답하는 것
* Resilient (탄력성)
  * 시스템이 장애에 직면하더라도 응답성을 유지 하는 것
* Elastic (유연성)
  * 시스템이 작업량이 변화하더라도 응답성을 유지하는 것
* Message Driven
  * 리액티브 시스템은 비동기 메시지 전달에 의존하여 구성 요소 사이에서 느슨한 결합, 격리, 위치 투명성 을 보장
  * 시스템에 메시지 큐를 생성하고, 모니터링하며 필요시 배압을 적용함으로써 유연성을 부여하고, 부하 관리와 흐름제어
> Responsive, Resilient, Elastic는 시스템 아키텍쳐 관점과 연관이 높음 (Microservices, Docker, Kubernates)
<br/>상대적으로 Message Driven이 프로그래밍 관점과 연관이 높음 (Failures as Messages, Back Pressure, Non-Blocking)
# Reactive Streams
### Reactive Stream API for JAVA
* Publisher
```java
public interface Publisher<T> {
    public void subscribe(Subscriber<? super T> s);
}
```
* Subscriber
```java
public interface Subscriber<T> {
    public void onSubscribe(Subscription s);
    public void onNext(T t);
    public void onError(Throwable t);
    public void onComplete();
}
```
* Subscription
```java
public interface Subscription {
    public void request(long n);
    public void cancel();
}
```
* Processor
```java
public interface Processor<T, R> extends Subscriber<T>, Publisher<R> {
}
```
### Reactive Streams Implementations for Java
* RxJava
* Reactor
* Akka Streams
* Ratpack
* Vert.x
### Reactive Streams and JVM Releases
* Reactive Streams for Java 1.9
  * java.util.concurrent.Flow