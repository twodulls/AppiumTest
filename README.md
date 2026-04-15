# AppiumTest

Android UI 자동화 테스트 프레임워크. Appium + TestNG + Page Factory 패턴 기반으로 구성되어 있으며, 두 대의 Android 기기를 동시에 제어하는 멀티 디바이스 테스트를 지원합니다.

## 기술 스택

| 라이브러리 | 버전 | 용도 |
|---|---|---|
| Appium Java Client | 8.3.0 | Android 디바이스 자동화 |
| Selenium Java | 4.8.1 | WebDriver 기반 요소 탐색 |
| TestNG | 7.7.1 | 테스트 실행 프레임워크 |
| SnakeYAML | 2.0 | YAML 기반 테스트 데이터 로드 |
| Lombok | 1.18.26 | 보일러플레이트 코드 제거 |
| AssertJ | 3.24.2 | 유연한 assertion |
| Logback | 1.4.5 | 로깅 |
| ReportNG | 1.1.4 | HTML 테스트 리포트 생성 |

## 프로젝트 구조

```
AppiumTest/
├── pom.xml
└── src/test/
    ├── java/com/test/ui/
    │   ├── common/
    │   │   ├── AppiumUtils.java     # 공통 유틸리티 (wait, sleep 등)
    │   │   └── BaseTest.java        # Appium 서비스 초기화 및 capabilities 설정
    │   ├── pagefactory/
    │   │   └── MainPage.java        # 메인 화면 Page Object
    │   ├── testdata/
    │   │   └── TestData.java        # YAML 테스트 데이터 모델
    │   └── uitest/
    │       └── UITest.java          # 테스트 클래스
    └── resources/
        ├── data.yml                 # 테스트 계정 정보
        ├── logback.xml              # 로그 설정
        └── suite.xml                # TestNG 스위트 설정
```

## 사전 요구사항

- Java 8 이상
- Maven 3.x
- [Appium Server](https://appium.io) (Node.js 기반 설치 또는 Appium Inspector)
- Android SDK 및 `adb` 명령어 사용 가능한 환경
- 테스트 대상 Android 기기 또는 에뮬레이터 (USB 디버깅 활성화)

## 설정

### 1. 테스트 계정 설정

`src/test/resources/data.yml` 파일에 테스트 계정 정보를 입력합니다.

```yaml
id: your_test_id
pw: your_test_password
```

### 2. 디바이스 UDID 설정

`src/test/java/com/test/ui/uitest/UITest.java`의 `setUp()` 메서드에서 실제 디바이스 UDID로 변경합니다.

```java
aliceDriver = new AndroidDriver(new URL("http://127.0.0.1:4723/wd/hub"), setCapability("실제_UDID_1"));
bobDriver   = new AndroidDriver(new URL("http://127.0.0.1:4723/wd/hub"), setCapability("실제_UDID_2"));
```

UDID는 `adb devices` 명령어로 확인할 수 있습니다.

```bash
adb devices
```

### 3. 앱 패키지/액티비티 설정

`BaseTest.java`의 `setCapability()` 메서드에서 대상 앱 정보를 변경합니다.

```java
caps.setCapability("appPackage",  "com.your.application");
caps.setCapability("appActivity", "com.your.application.MainActivity");
```

## 실행

### 기본 실행

```bash
mvn test
```

### 환경별 프로파일 실행

```bash
# QA 환경
mvn test -P qa

# Beta 환경
mvn test -P beta

# 운영(Prod) 환경
mvn test -P prod
```

테스트 리포트는 `report/` 디렉토리에 HTML 형식으로 생성됩니다.

## 주요 컴포넌트

### BaseTest

- `@BeforeSuite`: Appium 로컬 서비스를 `127.0.0.1:4723`에서 자동 시작하고, YAML에서 테스트 계정 정보를 로드합니다.
- `@AfterSuite`: Appium 서비스를 종료합니다.
- `setCapability(udid)`: UiAutomator2 기반 Android capabilities를 반환합니다.

### AppiumUtils

| 메서드 | 설명 |
|---|---|
| `sleep(ms)` | 지정된 밀리초 동안 대기 |
| `waitUntilElementTextNotEmpty` | 요소의 텍스트가 채워질 때까지 대기 (최대 20초) |
| `waitUntilElementNotToBeEnable` | 요소가 비활성화될 때까지 대기 (최대 20초) |
| `waitUntilElementContainsText` | 요소가 특정 텍스트를 포함할 때까지 대기 (최대 20초) |
| `waitForElementVisible` | 요소가 화면에 보일 때까지 대기 |
| `waitForElementInVisible` | 요소가 화면에서 사라질 때까지 대기 |
| `hideKeyboard(driver)` | 소프트 키보드가 열려 있으면 닫기 |

### MainPage (Page Factory)

`@AndroidFindBy` 어노테이션으로 UI 요소를 선언하고 `PageFactory`로 초기화합니다.

```java
@AndroidFindBy(id = "id")
public WebElement idElement;

@AndroidFindBy(id = "pw")
public WebElement pwElement;

public void login(String id, String pw) { ... }
```

## 멀티 디바이스 테스트

`UITest`는 `aliceDriver`와 `bobDriver` 두 개의 `AndroidDriver` 인스턴스를 생성하여 두 대의 기기를 동시에 제어할 수 있습니다. 이를 통해 사용자 간 상호작용(예: 채팅, 결제 확인 등)을 검증하는 시나리오를 작성할 수 있습니다.
