## 필요한 이유
- RxJava는 Hot Observable과 같이 비동기로 동작하는 코드를 테스트 할 수 있어야 함
- Junit에서 제공하는 메서드만으로는 한계가 있음

## 지원 함수

### assertResult() 
- 예상된 결과와 실제 결과를 비교하는 메서드 (Junit의 assertEquals() 메서드와 같지만, TestObserver에서 지원하는 메서드)

```java
@DisplayName("#1: using TestObserver for Shape.getShape()")
@Test
void testGetShapeUsingTestObserver() { 
	String[] data = {RED, rectangle(BLUE), triangle(YELLOW)}; // 1, 5-R, 2-T
	Observable<String> source = Observable.fromArray(data)
			.map(Shape::getShape);

	String[] expected = {Shape.BALL, Shape.RECTANGLE, Shape.TRIANGLE}; // BALL, RECTANGLE, TRIANGLE
	source.test()
	.assertResult(expected);		
}
```

- test() 함수는 TestObserver 객체를 리턴
  ```java
    @CheckReturnValue
    @SchedulerSupport(SchedulerSupport.NONE)
    public final TestObserver<T> test() {
      TestObserver<T> ts = new TestObserver<T>();
      subscribe(ts);
      return ts;
    }
  ```

### assertFailure() 

- Observable에서 기대했던 에러(onError 이벤트)가 발생하는지 확인하는 코드 (만약 기대했던 에러가 발생하지 않으면 테스트 코드 실패)

```java
@DisplayName("assertFailure() example")
@Test
void assertFailureExample() { 
	String[] data = {"100", "200", "%300"};
	Observable<Integer> source = Observable.fromArray(data)
			.map(Integer::parseInt);
	
	source.test()
	.assertFailure(NumberFormatException.class, 100, 200);
}
```

### assertFailureAndMessage() 

- 기대했던 에러 발생 시 에러 메시지까지 확인

```java
@DisplayName("assertFailureAndMessage() example")
@Test
void assertFailureAndMessage() { 
	String[] data = {"100", "200", "%300"};
	Observable<Integer> source = Observable.fromArray(data)
			.map(Integer::parseInt);
	
	source.test()
	.assertFailureAndMessage(NumberFormatException.class, 
			"For input string: \"%300\"", 
			100, 200);		
}
```

### awaitDone() 

- interval() 함수처럼 비동기로 동작하는 Observable 코드를 테스트
- onComplete() 함수를 호출할 때까지 기다림

```java
@DisplayName("test Observable.interval()")
@Test
void testInterval() { 
	Observable<Integer> source = Observable.interval(100L, TimeUnit.MILLISECONDS)
			.take(5)
			.map(Long::intValue);
	
	source.doOnNext(Log::d)
		.test()
		.awaitDone(1L, TimeUnit.SECONDS)
		.assertResult(0,1,2,3,4);
	CommonUtils.exampleComplete();
}
```

### assertComplete()

- Observable을 정상적으로 완료(onComplete 이벤트)했는지 확인

```java
@DisplayName("assertComplete() example")
@Test
void assertComplete() { 
	Observable<String> source = Observable.create(
		(ObservableEmitter<String> emitter) -> { 
			emitter.onNext("Hello RxJava");
			emitter.onComplete();
		});
	source.test().assertComplete();
}
```