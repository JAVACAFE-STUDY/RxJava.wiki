 일정 시간 간격으로 데이터 흐름을 생성

## 마블 다이어그램

![](http://reactivex.io/documentation/operators/images/interval.c.png)
interval() 함수는 주어진 시간 간격으로 0부터 1씩 증가하는 Long 객체를 발행

## 원형

```java
@SchedulerSupport(SchedulerSupport.COMPUTATION)
public static Observable<Long> interval(long period, TimeUnit unit)
public static Observable<Long> interval(long initialDelay, long period, TimeUnit unit)
```
- 보통 initialDelay는 초기 지연 시간 없이 바로 데이터를 발행하기 위해 사용 (0으로 입력))
- SchedulerSupport.COMPUTATION은 현재의 스레드가 아닌 계산을 위한 별도의 스레드에서 동작
```java
@SchedulerSupport(SchedulerSupport.CUSTOM)
public static Observable<Long> interval(long period, TimeUnit unit, Scheduler scheduler)
public static Observable<Long> interval(long initialDelay, long period, TimeUnit unit, Scheduler scheduler)
```
## 예제
```java
Observable<Long> source = Observable.interval(100L, TimeUnit.MILLISECONDS)
				.map(data -> (data + 1) * 100)
				.take(5);
source.subscribe(Log::it);
```
```console
RxComputationThreadPool-1 | 298 | value = 100
RxComputationThreadPool-1 | 397 | value = 200
RxComputationThreadPool-1 | 501 | value = 300
RxComputationThreadPool-1 | 597 | value = 400
RxComputationThreadPool-1 | 698 | value = 500
```
```java
Observable<Long> source = Observable.interval(0L, 100L, TimeUnit.MILLISECONDS)
				.map(val -> val + 100)
				.take(5);
source.subscribe(Log::it);
```
```console
RxComputationThreadPool-1 | 180 | value = 100
RxComputationThreadPool-1 | 279 | value = 101
RxComputationThreadPool-1 | 380 | value = 102
RxComputationThreadPool-1 | 480 | value = 103
RxComputationThreadPool-1 | 580 | value = 104
```
초기 값의 차이로 첫번째 출력이 100ms 가량 줄었음