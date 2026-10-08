---
title: SDK 설치
deprecated: false
hidden: true
metadata:
  robots: index
next:
  pages:
    - slug: android-saucelink-sdk-datasync
      title: 데이터 적재
      type: basic
---
# 시작하기 전에

## 개발 환경 요구 사양

안정적인 SDK 동작을 위해 아래의 개발 환경 요구 사양을 확인해 주세요.

| 항목                    | 요구 사양         |
| :-------------------- | :------------ |
| **minSdkVersion**     | 21 이상         |
| **compileSdkVersion** | 34 이상 권장      |
| **targetSdkVersion**  | 고객사 정책에 따라 설정 |

개발 환경을 확인 후 SDK 설치를 시작합니다.

<br />

***

# 설치하기

**STEP 1.** **Project Root** 폴더의 `setting.gradle` 파일에 **Sauce S3** 저장소를 추가합니다.

```kotlin setting.gradle.kts
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        // Saucelink SDK Maven Repository
        maven {
            url = uri("https://sdk.saucelink.im/Android/")
        }
    }
}
```

<br />

**STEP 2.** **'build.gradle'** 파일에 종속성을 추가합니다. [SDK 버전 정보]

```kotlin build.gradle.kts
dependencies {
      implementation("com.saucelink.tracking:saucelink-tracking-sdk:$SDK Version")
}

```

SDK 설치가 완료되면, 다음 단계에서 SDK 초기화를 진행해야 합니다.

***

# 초기화하기

> ❗️ SDK 기능을 사용하기 전에 반드시 초기화가 필요합니다.
>
> **Application**클래스가 없을 경우 새로 생성해야 하고, **AndroidManifest.xml**에도 추가를 진행해야 합니다.

## Application Class 에서 초기화 함수(init) 호출

```kotlin
class Application: Application(){
    override fun onCreate() {
        super.onCreate()
        
        //Callback 미사용 예시 
        SauceLinkTracking.init(context = this, partnerId = "발급받은 파트너ID", sdkToken = "발급받은 SDK토큰",isStage = "스테이지 여부")	
			  //Callback 사용 예시
        SauceLinkTracking.init(context = this, partnerId = "발급받은 파트너ID", sdkToken = "발급받은 SDK토큰",isStage = "스테이지 여부") { result ->
          result.fold(
              onSuccess = {
                  Log.d("SampleApp", "SDK 초기화 성공")
              },
              onFailure = { error ->
                  Log.e("SampleApp", "SDK 초기화 실패: ${error.message}")
              }
          )
        }
    }
}
```

| Parameter           | Required | Type                   | Description                          |
| :------------------ | :------- | :--------------------- | :----------------------------------- |
| **context**         | True     | `Context`              | **API Host 설정 및 Koin model 초기화에 사용** |
| **partnerUniqueId** | True     | `String`               | **모비두 담당자에게 발급받은 파트너 고유 ID**         |
| **sdkToken**        | True     | `String`               | **모비두 담당자에게 발급받은 파트너 SDK 토큰**        |
| **isStage**         | False    | `boolean`              | **스테이지 환경 설정 값 (default: false)**    |
| **callback**        | False    | `Result<Unit> -> Unit` | **트래킹 API 성공 여부 체크를 위한 Callback**    |

<br />

***

# 데이터 적재

SDK 설치와 초기화를 완료했다면 실제 소스링크 데이터를 적재하기 위한 설정을 진행합니다.

<Card title="데이터 적재" href="https://docs.sauce.im/docs/android-saucelink-sdk-datasync" target="_blank" />
