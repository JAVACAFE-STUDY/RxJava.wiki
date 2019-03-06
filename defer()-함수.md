timer() 함수와 비슷하지만, 데이터 흐름 생성을 구독자가 subscribe() 함수를 호출할 때까지 미뤄 데이터 발행

## 마블 다이어그램

![](http://reactivex.io/documentation/operators/images/defer.c.png)

- Observable의 생성이 구독할 때까지 미뤄지기 때문에 **최신 데이터를 얻을 수 있음**
- interval() 함수와 동일하게 Long 객체를 발행

## 원형

```java
@SchedulerSupport(SchedulerSupport.NONE)
public static <T> Observable<T> defer(Callable<? extends ObservableSource<? extends T>> supplier)
```

- 현재 스레드에서 동작
- Callable 객체를 인자로 받아 subscribe()이 호출 할 때까지 call() 메서드의 호출을 미룸

```java
@SchedulerSupport(SchedulerSupport.CUSTOM)
public static Observable<Long> intervalRange(long start, long count, long initialDelay, long period, TimeUnit unit, Scheduler scheduler)
```

## 예제

### #1

```java
Iterator<String> colors = Arrays.asList(RED, GREEN, BLUE, PUPPLE).iterator();   // 1, 3, 5, 7

public void marbleDiagram() {
    Callable<Observable<String>> supplier = () -> getObservable();
    Observable<String> source = Observable.defer(supplier);
    
    source.subscribe(val -> Log.i("Subscriber #1:" + val));
    source.subscribe(val -> Log.i("Subscriber #2:" + val));
}

//번호가 적인 도형을 발행하는 Observable을 생성합니다.
private Observable<String> getObservable() {
    if (colors.hasNext()) {
        String color = colors.next();
        return Observable.just(
            Shape.getString(color, Shape.BALL),         // 
            Shape.getString(color, Shape.RECTANGLE),    // R
            Shape.getString(color, Shape.PENTAGON)); 	// P		
    }

    return Observable.empty();		
}
```

```console
main | value = Subscriber #1:1
main | value = Subscriber #1:1-R
main | value = Subscriber #1:1-P
main | value = Subscriber #2:3
main | value = Subscriber #2:3-R
main | value = Subscriber #2:3-P
```
- Callable<Observable<String>> 타입의 supplier 변수에 람다 표현식을 활용하여 getObservable() 메서드를 호출
- Observable을 생성하여 defer() 함수에 넣고 구독자를 1명씩 추가

### #2

```java
Observable<String> source = getObservable();

source.subscribe(val -> Log.i("Subscriber #1:" + val));
source.subscribe(val -> Log.i("Subscriber #2:" + val));
```

```console
main | value = Subscriber #1:5
main | value = Subscriber #1:5-R
main | value = Subscriber #1:5-P
main | value = Subscriber #2:5
main | value = Subscriber #2:5-R
main | value = Subscriber #2:5-P
```

- 구독자가 달라져도 동일하게 '5'를 출력
### 추가 설명
- 여기에서 다룬 Observable은 모두 차가운 Observable
- defer() 함수를 활용하면 subscribe() 함수를 호출할 때의 상황을 반영하여 데이터 흐름의 생성을 지연하는 효과
  - 구독자가 subscribe()을 호출하면 그때 suppler의 call() 메서드를 호출