 주어진 값(n)부터 m개의 데이터를 발행

## 마블 다이어그램

![](http://reactivex.io/documentation/operators/images/range.c.png)

- range() 함수는 timer(), interval() 함수와 다르게 Integer 객체를 발행

## 원형

```java
@SchedulerSupport(SchedulerSupport.NONE)
public static Observable<Integer> range(final int start, final int count)
```

- 별도 스레드가 아닌 현재 스레드에서 실행 (스케줄러에서 실행되지 않음)
- 반복문(for, while)을 대체할 수 있음

## 예제

### #1

```java
Observable<Integer> source = Observable.range(1, 10)
			.filter(number -> number % 2 == 0);
source.subscribe(Log::it);
```
```console
main | value = 2
main | value = 4
main | value = 6
main | value = 8
main | value = 10
```

- range() 함수를 통해 1부터 10까지 숫자 생성하고, filter() 함수를 호출하여 짝수만 필터