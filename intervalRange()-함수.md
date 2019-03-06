interval() 함수처럼 일정한 시간 간격으로 값을 출력하지만, range() 함수처럼 시작 숫자(n)로부터 m개만큼의 데이터를 발행<br/>
즉, interval() 함수처럼 무한히 데이터 흐름을 발행하지 않음

## 마블 다이어그램

![](http://reactivex.io/documentation/operators/images/intervalRange.png)

- interval() 함수와 동일하게 Long 객체를 발행

## 원형

```java
@SchedulerSupport(SchedulerSupport.COMPUTATION)
public static Observable<Long> intervalRange(long start, long count, long initialDelay, long period, TimeUnit unit)
```

- 현재 스레드가 아닌 계산을 위한 별도의 스레드에서 동작
- 인자 개수가 많아서 직관적이지 못함

```java
@SchedulerSupport(SchedulerSupport.CUSTOM)
public static Observable<Long> intervalRange(long start, long count, long initialDelay, long period, TimeUnit unit, Scheduler scheduler)
```

## 예제

### #1

```java
Observable<Long> source = Observable.intervalRange(1, 
				5, 
				100L ,
				100L, 
				TimeUnit.MILLISECONDS)
source.subscribe(Log::it);
```

```console
RxComputationThreadPool-1 | value = 1
RxComputationThreadPool-1 | value = 2
RxComputationThreadPool-1 | value = 3
RxComputationThreadPool-1 | value = 4
RxComputationThreadPool-1 | value = 5
```

### #2

```java
Observable<Long> source = Observable.interval(100L, TimeUnit.MILLISECONDS)
				.map(val -> val + 1)
				.take(5);
source.subscribe(Log::it);
```

```console
RxComputationThreadPool-1 | value = 1
RxComputationThreadPool-1 | value = 2
RxComputationThreadPool-1 | value = 3
RxComputationThreadPool-1 | value = 4
RxComputationThreadPool-1 | value = 5
```

- Observable 클래스에 존재하는 꽤 많은 함수는 기초 함수 몇가지(map(), take(), filter(), reduce() 등)를 조합하면 만들어 낼 수 있음
- 함수 인자의 개수가 적을수록 그 의미가 더 분명하게 드러남