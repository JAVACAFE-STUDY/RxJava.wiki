## Junit 5 특징

### 1. 모듈화

- JUnit 4까지는 단일 jar 파일로 구성

- JUnit 5는 기능에 따라 세부 모듈로 구별
![](https://static.packt-cdn.com/products/9781787285736/graphics/93231e34-6b81-4e81-9d94-e83e7742885e.png)

- Junit 5 환경설정
```gradle
dependencies {
  testCompile 'org.junit.jupiter:junit-jupiter-api:5.0.0-RC2'
  testRuntime 'org.junit.jupiter:junit-jupiter-engine:5.0.0-RC2'
  testCompile 'org.junit.platform:junit-platform-runner:1.0.0-RC2'

  testCompile 'junit:junit:4.12'
}
```

  - JUnit 4까지는 org.junit 패키지
  - JUnit 5부터는 개발자가 사용하는 API를 com.junit.jupiter로 분리
    - build.gradle에 jUnit4를 설정하면, 지금까지 사용하던 JUnit 4도 같은 프로젝트 안에서 활용 가능
    > 단, 같은 자바 파일에서는 함께 사용 불가(JUnit 5에 새로운 라이프 사이클이 추가되었기 때문에)

## 2. @RunWith(JUnitPlatform.class)
- Junit 4까지는 이클립스에서 지원하므로, 별도의 Runner 클래스를 지정할 필요 없음
- Junit 5는 아직 이클립스 미지원하므로, 별도의 Runner 클래스 지정 필요
- Intellij만 유일하게 지원

## 3. @DisplayName 추가
- Junit 4까지는 테스트 클래스 이름과 메서드 이름으로 테스트 케이스를 구별
- Junit 5에서는 @DisplayName을 이용하여 좀 더 직관적으로 테스트 개요를 파악
> ex) 'JUnit5 First Example', 'TC-CMD-001'

## 4. public 키워드 불필요
- 테스트 코드는 테스트 외의 목적으로 실행해서는 안되므로 public보다는 default 키워드를 선언하는 것이 더 적합


```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.platform.runner.JUnitPlatform;
import org.junit.runner.RunWith;

@RunWith(JUnitPlatform.class)
public class JUnit5Basic {
	@DisplayName("JUnit5 First Example")
	@Test 
	void testFirst() { 
		int expected = 3;
		int actual = 1 + 2;
		assertEquals(expected, actual);
	}
}
```