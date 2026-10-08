---
title: SDK 설치
deprecated: false
hidden: true
metadata:
  robots: index
next:
  pages:
    - slug: android-unified-sdk-saucelive
      title: 소스라이브 연동
      type: basic
---
# 시작하기 전에

## 개발 환경 요구 사양

안정적인 SDK 동작을 위해 아래의 개발 환경 권장 사양을 확인해 주세요.

| 항목                    | 요구 사양         |
| :-------------------- | :------------ |
| **minSdkVersion**     | 26 이상         |
| **compileSdkVersion** | 34 이상 권장      |
| **targetSdkVersion**  | 고객사 정책에 따라 설정 |

개발 환경을 확인 후 SDK 설치를 시작합니다.

<br />

***

# 설치하기

**STEP 1.** **Project Root** 폴더의 '`setting.gradle`' 파일에 **mavenCentral** 저장소를 추가합니다.

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
```

**STEP 2.** **'build.gradle'** 파일에 종속성을 추가합니다. [SDK 버전 정보]()

```kotlin
dependencies {
	implementation("io.github.mobidoo-official:Sauce:$SDK Version")
}
```

SDK 설치가 완료되면, 다음 단계에서 SDK 초기화를 진행해야 합니다.

***

# 초기화하기

> ❗️ SDK 기능(라이브/클립 플레이어, 쇼룸)을 사용하기 전에 반드시 초기화가 필요합니다.
>
> **Application**클래스가 없을 경우 새로 생성해야 하고, **AndroidManifest.xml**에도 추가를 진행해야 합니다.

## Application Class 에서 초기화 함수(init) 호출

```kotlin
class Application: Application(){
    override fun onCreate() {
        super.onCreate()
        
        SauceClient.init(context = this, partnerToken = "발급 받은 파트너 토큰", stageMode = "스테이지 여부")	
    }
}
```

| Parameter        | Required | Type      | Description                          |
| :--------------- | :------- | :-------- | :----------------------------------- |
| **context**      | True     | `Context` | **API Host 설정 및 Koin model 초기화에 사용** |
| **partnerToken** | True     | `String`  | **모비두 담당자에게 발급 받은 파트너 토큰**           |
| **stageMode**    | False    | `boolean` | **스테이지 환경 설정 값 (default: false)**    |

<br />

<Callout icon="📘" theme="info">
  partnerToken 발급은 [모비두 담당자](mailto:csm@mobidoo.co.kr) 또는 [카카오톡 채널](https://pf.kakao.com/_CKxeSG)로 문의해 주세요.
</Callout>

<br />

***

# 각 솔루션 연동

SDK 설치와 초기화를 완료했다면 사용하는 솔루션에 따라 해당 연동 페이지로 이동해 세부 기능을 설정합니다.

<Cards>
  <Card title="소스라이브 연동하기" href="https://docs.sauce.im/docs/android-unified-sdk-saucelive">
    라이브 플레이어를 연동하고 이벤트 리스너를 등록합니다.
  </Card>

  <Card title="소스클립 연동하기" href="https://docs.sauce.im/docs/android-unified-sdk-sauceclip">
    클립 플레이어를 연동하고 이벤트 리스너를 등록합니다.
  </Card>

  <Card title="쇼룸 연동하기" href="https://docs.sauce.im/docs/android-unified-sdk-showroom" target="_blank">
    라이브와 클립 콘텐츠를 모아 전시하는 쇼룸을 연동합니다.
  </Card>
</Cards>
