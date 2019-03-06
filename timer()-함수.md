일정 시간이 지난 후에 한개의 데이터를 발행하고 onComplete() 이벤트 발생

## 마블 다이어그램

![](http://reactivex.io/documentation/operators/images/timer.c.png)

- timer() 함수는 interval() 함수의 첫번째 값인 0L 객체를 발행

## 원형

```java
@SchedulerSupport(SchedulerSupport.COMPUTATION)
public static Observable<Long> timer(long delay, TimeUnit unit)
```

- 현재의 스레드가 아닌 계산을 위한 별도의 스레드에서 동작

## 예제

### #1

```java
Observable<String> source = Observable.timer(500L, TimeUnit.MILLISECONDS)
        .map(notUsed -> { 
            return new SimpleDateFormat("yyyy/MM/dd HH:mm:ss")
                    .format(new Date());
        });
source.subscribe(Log::it);
```

```console
RxComputationThreadPool-1 | 732 | value = 2019/03/06 22:45:33
```

- timer() 함수는 0L 값을 발행하지만 map() 함수에서 활용하지 않으므로, 시간을 표현하는 람다 표현식의 인자 이름을 notUsed라고 지음