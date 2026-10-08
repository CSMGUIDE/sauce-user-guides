---
title: SDK 설치
deprecated: false
hidden: true
metadata:
  robots: index
---
# 시작하기 전에

## 개발 환경 요구 사양

안정적인 SDK 동작을 위해 아래의 개발 환경 권장 사양을 확인해 주세요.

| 항목        | 요구 사양   |
| :-------- | :------ |
| **iOS**   | 13.0 이상 |
| **Xcode** | 14.0 이상 |
| **Swift** | 5.0 이상  |

개발 환경을 확인 후 SDK 설치를 시작합니다.

<br />

## 활성화 키 발급

SDK를 사용하려면 **활성화 키(Activation Key)** 가 필요합니다.

[모비두 담당자](mailto:csm@mobidoo.co.kr) 또는 [카카오톡 채널](https://pf.kakao.com/_CKxeSG)로 문의해 주세요.

***

# 설치하기

iOS 통합 SDK는 아래 방법 중 하나를 선택하여 설치할 수 있습니다.

* **CocoaPods**
* **Swift Package Manager**
* **직접 다운로드(XCFramework)**

## CocoaPods

<Callout icon="📘" theme="info">
  CocoaPods가 설치되어 있지 않은 경우, `sudo gem install cocoapods`를 먼저 실행해 주세요.
</Callout>

<br />

`Podfile`에 아래 내용을 추가한 후 `pod install`을 실행합니다.

```ruby
pod 'SauceSDK', 'SDK Version'
```

```bash
pod install
```

<br />

## Swift Package Manager

Xcode에서 **File → Add Package Dependencies...** 를 선택한 후 아래 URL을 입력합니다.

```
https://github.com/mobidoo-official/SauceSDK_iOS-Binary
```

또는 `Package.swift`에 직접 추가할 수 있습니다.

```swift
dependencies: [
    .package(url: "https://github.com/mobidoo-official/SauceSDK_iOS-Binary", from: "SDK Version")
]
```

<br />

## 직접 다운로드 (XCFramework)

**STEP 1.** GitHub Releases에서 `SauceSDK.xcframework.zip`을 다운로드합니다.

**STEP 2.** 압축 해제 후 Xcode 프로젝트에 `SauceSDK.xcframework`를 추가합니다.

**STEP 3.** **Targets → General → Frameworks, Libraries, and Embedded Content** 에서 **Embed & Sign**로 설정합니다.

<Callout icon="❗️" theme="error">
  **Embed & Sign** 설정을 하지 않으면 런타임 오류가 발생할 수 있습니다.
</Callout>

<br />

SDK 설치가 완료되면, 다음 단계에서 SDK 초기화를 진행해야 합니다.

***

# 초기화하기

<Callout icon="❗️" theme="error">
  앱 시작 시 `AppDelegate` 또는 `SceneDelegate`에서 `SauceClient.initInstance(activationKey:apiHost:)`를 호출하여 SDK를 초기화합니다.
</Callout>

<br />

```swift
import SauceSDK

// AppDelegate.swift
func application(_ application: UIApplication,
                 didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {

    SauceClient.initInstance(
        activationKey: "YOUR_ACTIVATION_KEY",
        apiHost: .prod  // 운영: .prod / 개발: .stage
    )

    return true
}


```

## 기능별 활성화 확인

활성화 키에 따라 허용된 기능이 다를 수 있습니다. 초기화 후 아래 메서드를 통해 기능 활성화 여부를 확인할 수 있습니다.

```swift
SauceClient.isLiveEnabled()      // 소스라이브 활성화 여부
SauceClient.isClipEnabled()      // 소스클립 활성화 여부
SauceClient.isShowroomEnabled()  // 쇼룸 활성화 여부
```

<br />

***

<br />

# 각 솔루션 연동

SDK 설치와 초기화를 완료했다면 사용하는 솔루션에 따라 해당 연동 페이지로 이동해 세부 기능을 설정합니다.

<Cards>
  <Card title="소스라이브 연동하기" href="https://docs.sauce.im/docs/ios-unified-sdk-saucelive">
    라이브 플레이어를 연동하고 이벤트 리스너를 등록합니다.
  </Card>

  <Card title="소스클립 연동하기" href="https://docs.sauce.im/docs/ios-unified-sdk-sauceclip">
    클립 플레이어를 연동하고 이벤트 리스너를 등록합니다.
  </Card>

  <Card title="쇼룸 연동하기" href="https://docs.sauce.im/docs/ios-unified-sdk-showroom" target="_blank">
    라이브와 클립 콘텐츠를 모아 전시하는 쇼룸을 연동합니다.
  </Card>
</Cards>
