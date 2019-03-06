단순히 반복 실행하여 데이터 흐름 생성

## 마블 다이어그램

![](http://reactivex.io/documentation/operators/images/repeat.c.png)

## 원형

```java
@SchedulerSupport(SchedulerSupport.NONE)
public final Observable<T> repeat()
public final Observable<T> repeat(long times)
```

- 현재 스레드에서 동작
- 반복 횟수 지정하여 설정 또는 미지정하여 Long의 최대값으로 반복 횟수 설정

## 예제

### #1

```java
String[] balls = {RED, GREEN, BLUE};    // 1, 3, 5
Observable<String> source = Observable.fromArray(balls)
        .repeat(3);

source.doOnComplete(() -> Log.d("onComplete"))
.subscribe(Log::i);
```

```console
main | value = 1
main | value = 3
main | value = 5
main | value = 1
main | value = 3
main | value = 5
main | value = 1
main | value = 3
main | value = 5
main | debug = onComplete
```
- doOnComplete() 함수를 호출하여 onComplete 이벤트 발생 할때 로그를 출력

### #2

```java
String serverUrl = "https://api.github.com/zen";
		
Observable.timer(2, TimeUnit.SECONDS) 		//2초 후 서버에 ping 날리기
    .map(notUsed -> serverUrl)
    .map(OkHttpHelper::get)
    .repeat()
    .subscribe(res -> Log.it("Ping Result : " + res));
```

```java
public class OkHttpHelper {
	private static OkHttpClient client = new OkHttpClient();
	public static String ERROR = "ERROR";
	
	public static String get(String url) throws IOException { 
		Request request = new Request.Builder()
		        .url(url)
		        .build();
		try {
			Response res = client.newCall(request).execute();
			return res.body().string();
		} catch (IOException e) {
			Log.e(e.getMessage());
			throw e;
		} 
	}

	public static String getT(String url) throws IOException { 
		Request request = new Request.Builder()
		        .url(url)
		        .build();
		try {
			Response res = client.newCall(request).execute();
			return res.body().string();
		} catch (IOException e) {
			Log.et(e.getMessage());
			throw e;
		} 
	}
	
	public static String getWithLog(String url) throws IOException { 
		Log.d("OkHttp call URL = " + url);
		return get(url);
	}	
}
```

```console
RxComputationThreadPool-1 | 3297 | value = Ping Result : It's not fully shipped until it's fast.
RxComputationThreadPool-2 | 5528 | value = Ping Result : Responsive is better than fast.
RxComputationThreadPool-3 | 7759 | value = Ping Result : Design for failure.
RxComputationThreadPool-4 | 9991 | value = Ping Result : Mind your words, they are important.
....
```

- 호출할 때마다 매번 다른 문구들을 무작위 출력하는 serverUrl 사용
- 원래 timer() 함수에 설정하는 0L 값을 serverUrl로 바꿈
- 구독할 때마다 동작하는 스레드가 다름
  - 동작하는 스레드를 동일하게 맞추려면 timer()와 repeat() 함수를 빼고 interval() 함수를 사용

### 추가 설명
- repeat() 함수는 동작이 한번 끝난 다음에 다시 구독하는 방식으로 동작