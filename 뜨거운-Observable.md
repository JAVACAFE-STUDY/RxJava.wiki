# Hot and Cold observables

Observable에는 뜨거운 Observable과 차가운 Observable이 존재

## Cold observables

1. `subscribe()` 함수를 호출하여 구독하지 않으면 데이터를 발행하지 않음
2. (구독자가) 구독하면 준비된 데이터를 처음부터 발행
3. 데이터베이스 쿼리, 파일 읽기, 웹요청(?)에 적합

```java
Observable<Long> cold = Observable.interval(200, TimeUnit.MILLISECONDS);
		
cold.subscribe(i -> System.out.println("First: " + i));
Thread.sleep(500);
cold.subscribe(i -> System.out.println("Second: " + i));
```

```
First: 0
First: 1
First: 2
Second: 0
First: 3
Second: 1
First: 4
Second: 2
...
```

## Hot Observable

1. 구독자 존재 여부와 관계없이 데이터를 발행
2. 구독한 시점부터 Observable에서 발행한 값을 받음
3. 마우스 이벤트, 키보드 이벤트, 시스템 이벤트, 센서데이터와 주식 가격 등에 적합

```java
ConnectableObservable<Long> cold = Observable.interval(200, TimeUnit.MILLISECONDS).publish();
cold.connect();

cold.subscribe(i -> System.out.println("First: " + i));
Thread.sleep(500);
cold.subscribe(i -> System.out.println("Second: " + i));	
```

```
First: 0
First: 1
First: 2
Second: 2
First: 3
Second: 3
First: 4
Second: 4
First: 5
Second: 5
```

### Back pressure

> 배압은 Observable에서 데이터를 발행하는 속도와 구독자가 처리하는 속도의 차이가 클 때 발생
- 뜨거운 Overservable에는 배압을 고려해야 함(?)
- `Flowable`이라는 특화 클래스에서 배압을 처리 (8장에서 자세히)


## Cold Observable을 Hot Observable 객체로 변환 하는 방법

- `Subject` 객체를 만들기 (2.5에서 자세히)
- `ConnectableObservable` 클래스 활용 (2.6에서 자세히)
