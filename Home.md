# RXJava 프로그래밍
## 사전 학습
* [Reactive Programming vs Reactive Streams](./Reactive-Programming-vs-Reactive-Streams)
* [자바 람다 표현식](자바_람다_표현식)
* [메서드 레퍼런스](메서드-레퍼런스)
* [스트림](https://github.com/JAVACAFE-STUDY/RxJava/wiki/Stream)
* [함수형 인터페이스](%ED%95%A8%EC%88%98%ED%98%95-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4)
## Chapter 1 리액티브 프로그래밍 소개 
* 1.1 리액티브 프로그래밍 
  * 1.1.1 자바 언어와 리액티브 프로그래밍 
  * 1.1.2 리액티브 프로그래밍 개념 잡기 
* 1.2 RxJava를 만들게 된 이유 
* 1.3 RxJava 처음 시작하기 
  * 1.3.1 io.reactivex 
  * 1.3.2 Observable 클래스 
  * 1.3.3 just() 함수 
  * 1.3.4 subscribe() 함수 
  * 1.3.5 System.out::println 
  * 1.3.6 emit() 메서드 
* 1.4 RxJava를 어떻게 공부할 것인가 
* 1.5 마블 다이어그램 보는 법 
* 1.6 마치며 
## Chapter 2 Observable 처음 만들기 
* [2.1 Observable 클래스](2.1-Observable-클래스) 
  * [2.1.1 just() 함수](2.1.1-just()-함수)
  * [2.1.2 subscribe() 함수와 Disposable 객체](2.1.2-subscribe()-함수와-Disposable-객체)
  * [2.1.3 create() 함수](2.1.3-create()-함수)
  * [2.1.4 fromArray() 함수](2.1.4-fromArray()-함수)
  * [2.1.5 fromIterable() 함수](2.1.5-fromIterable()-함수)
  * [2.1.6 fromCallable() 함수](2.1.6-fromCallable()-함수)
  * [2.1.7 fromFuture() 함수](2.1.7-fromFuture()-함수)
  * [2.1.8 fromPubilsher() 함수](2.1.8-fromPubilsher()-함수)
* [2.2 Single 클래스](2.2)
  * [2.2.1 just() 함수](2.2#just-함수)
  * [2.2.2 Observable에서 Single 클래스 사용](2.2#observable에서-single-클래스-사용) 
  * [2.2.3 Single 클래스의 올바른 사용 방법](2.2#single-클래스-올바른-사용-방법)
* [2.3 Maybe 클래스](2.3-Maybe-클래스)
* [2.4 뜨거운 Observable](%EB%9C%A8%EA%B1%B0%EC%9A%B4-Observable)
* [2.5 Subject 클래스](2.5-Subject-클래스)
  * 2.5.1 AsyncSubject 클래스 
  * 2.5.2 BehaviorSubject 클래스 
  * 2.5.3 PublishSubject 클래스 
  * 2.5.4 ReplaySubject 클래스 
* [2.6 ConnectableObservable 클래스](2.6-ConnectableObservable-클래스)
* 2.7 마치며 
## Chapter 3 리액티브 연산자 입문 
* [3.1 map() 함수](3.1-map()-함수) 
* [3.2 flatMap() 함수](3.2-flatMap()) 
  * [3.2.1 구구단 만들기](3.2-flatMap()) 
* [3.3 filter() 함수](3.3-filter()-함수) 
* [3.4 reduce() 함수](3.4-reduce%28%29-함수) 
  * 3.4.1 데이터 쿼리하기 
* 3.5 마치며 
## Chapter 4 리액티브 연산자의 활용 
* [4.1 생성 연산자](생성-연산자)
  * [4.1.1 interval() 함수](interval()-함수)
  * [4.1.2 timer() 함수](timer()-함수)
  * [4.1.3 range() 함수](range()-함수)
  * [4.1.4 intervalRange() 함수](intervalRange()-함수)
  * [4.1.5 defer() 함수](defer()-함수)
  * [4.1.6 repeat() 함수](repeat()-함수)
* [4.2 변환 연산자](4.2)
  * [4.2.1 concatMap() 함수](4.2#concatmap-함수)
  * [4.2.2 switchMap() 함수](4.2#switchmap-함수)
  * [4.2.3 groupBy() 함수](4.2#groupby-함수)
  * [4.2.4 scan() 함수](4.2#scan-함수)
* [4.3 결합 연산자](4.3-결합-연산자)
  * [4.3.1 zip() 함수](4.3.1-zip()-함수) 
  * [4.3.2 combineLatest() 함수](4.3.2-combineLatest()-함수)
  * [4.3.3 merge() 함수](4.3.3-merge()-함수)
  * [4.3.4 concat() 함수](4.3.4-concat()-함수)
* [4.4 조건 연산자](4.4-조건-연산자)
  * [4.4.1 amb() 함수](4.4.1-amb()-함수)
  * [4.4.2 takeUntil() 함수](4.4.2-takeUntil()-함수)
  * [4.4.3 skipUntil() 함수](4.4.3-skipUntil()-함수)
  * [4.4.4 all() 함수](4.4.4-all()-함수)
* [4.5 수학 및 기타 연산자](4.5-수학-및-기타-연산자)
  * 4.5.1 수학 함수 
  * 4.5.2 delay() 함수 
  * 4.5.3 timeInterval() 함수 
* 4.6 마치며 
## Chapter 5 스케줄러 
* [5.1 스케줄러 개념 배우기](스케줄러-개념-배우기)
* [5.2 스케줄러의 종류](5.2-스케줄러의-종류)
  * [5.2.1 뉴 스레드 스케줄러](5.2.1-뉴-스레드-스케줄러)
  * [5.2.2 계산 스케줄러](5.2.2-계산-스케줄러)
  * [5.2.3 IO 스케줄러](5.2.3-IO-스케줄러)
  * [5.2.4 트램펄린 스케줄러](5.2.4-트램펄린-스케줄러)
  * [5.2.5 싱글 스레드 스케줄러](5.2.5-싱글-스레드-스케줄러) 
  * [5.2.6 Executor 변환 스케줄러](5.2.6-Executor-변환-스케줄러)
* 5.3 스케줄러를 활용하여 콜백 지옥 벗어나기 
* [5.4 observeOn() 함수의 활용](5.4)
* 5.5 마치며 
## Chapter 6 안드로이드의 RxJava 활용 
* 6.1 RxAndroid 소개 
  * 6.1.1 리액티브 라이브러리와 API 
  * 6.1.2 안드로이드 스튜디오 환경 설정 
* 6.2 RxAndroid 기본 
  * 6.2.1 Hello world 예제 
  * 6.2.2 제어 흐름 
  * 6.2.3 RxLifecyle 라이브러리 
  * 6.2.4 UI 이벤트 처리 
* 6.3 RxAndroid 활용 
  * 6.3.1 리액티브 RecyclerView 
  * 6.3.2 안드로이드 스레드를 대체하는 RxAndroid 
  * 6.3.3 REST API를 활용한 네트워크 프로그래밍 
* 6.4 메모리 누수 
  * 6.4.1 해결책 1: Disposable 인터페이스를 이용하여 명시적으로 자원 해제 
  * 6.4.2 해결책 2: RxLifecycle 라이브러리 이용 
  * 6.4.3 해결책 3: CompositeDisposable 클래스 이용 
* 6.5 마치며 
## Chapter 7 디버깅과 예외 처리 
* [7.1 디버깅](7.1-디버깅) 
  * [7.1.1 doOnNext(), doOnComplete(), doOnError() 함수](7.1-디버깅#711-doonnext-dooncomplete-doonerror-함수)
  * [7.1.2 doOnEach() 함수](7.1-디버깅#712-dooneach-함수)
  * [7.1.3 doOnSubscribe(), doOnDispose(), 기타 함수](7.1-디버깅#713-doonsubscribe-doondispose-기타-함수)
* [7.2 예외 처리](7.2-예외-처리)
  * [7.2.1 onErrorReturn() 함수](7.2.1-onErrorReturn()-함수) 
  * [7.2.2 onErrorResumeNext() 함수](7.2.2-onErrorResumeNext()-함수)
  * [7.2.3 retry() 함수](7.2.3-retry()-함수)
  * [7.2.4 retryUntil() 함수](7.2.4-retryUntil()-함수)
  * [7.2.5 retryWhen() 함수](7.2.5-retryWhen()-함수)
* [7.3 흐름 제어](7.3-흐름제어)
  * [7.3.1 sample() 함수](7.3-흐름제어)
  * [7.3.2 buffer() 함수](7.3-흐름제어)
  * [7.3.3 throttleFirst()와 throttleLast() 함수](7.3-흐름제어)
  * [7.3.4 window() 함수](7.3-흐름제어)
  * [7.3.5 debounce() 함수](7.3-흐름제어)
* 7.4 마치며 
## Chapter 8 테스팅과 Flowable 
* [8.1 JUnit 5 활용](JUnit-5-활용)
* [8.2 TestObserver 클래스](TestObserver-클래스)
* [8.3 비동기 코드 테스트](비동기-코드-테스트)
* [8.4 Flowable 클래스 ](8.4)
  * [8.4.1 Observable과 Flowable의 선택 기준 ](8.4#observable과-flowable의-선택기준)
  * [8.4.2 Flowable을 활용한 배압 이슈 대응 ](8.4#flowable-배압-이슈-대응)
* 8.5 마치며