---
title: SDK 설치
deprecated: false
hidden: true
metadata:
  robots: index
---
# 시작하기 전에

## 개발 환경 요구 사항

안정적인 SDK 동작을 위해 아래의 개발 환경 요구 사양을 확인해 주세요.

<br />

| 항목                        | 요구 사양      |
| :------------------------ | :--------- |
| **iOS Deployment Target** | 14.0 이상    |
| **Swift**                 | 5.5 이상     |
| **Xcode**                 | 13.0 이상 권장 |

개발 환경을 확인 후 SDK 설치를 시작합니다.

<br />

***

# 설치하기

iOS 소스링크 SDK는 아래 방법 중 하나를 선택하여 설치할 수 있습니다.

* **CocoaPods**
* **Swift Package Manager**
* **직접 다운로드 (XCFramework)**

## CocoaPods

<Callout icon="📘" theme="info">
  CocoaPods가 설치되어 있지 않은 경우, `sudo gem install cocoapods`를 먼저 실행해 주세요.
</Callout>

<br />

`Podfile`에 아래 내용을 추가한 후 `pod install`을 실행합니다.

```ruby
pod 'SauceLinkSDK'
```

```bash
pod install
```

<br />

## Swift Package Manager

Xcode에서 **File → Add Package Dependencies...** 를 선택한 후 아래 URL을 입력하세요.

```
https://github.com/mobidoo-official/SauceLinkSDK-iOS.git
```

또는 `Package.swift`에 직접 추가할 수 있습니다.

```swift
dependencies: [
    .package(url: "https://github.com/mobidoo-official/SauceLinkSDK-iOS.git", from: "1.0.0")
]
```

<br />

## 직접 다운로드 (XCFramework)

**STEP 1.** GitHub Releases에서 `SauceLinkSDK.xcframework.zip`을 다운로드합니다.

**STEP 2.** 압축 해제 후 Xcode 프로젝트에 `SauceLinkSDK.xcframework`를 추가합니다.

**STEP 3.** **Targets → General → Frameworks, Libraries, and Embedded Content** 에서 **Embed & Sign**으로 설정합니다.

<Callout icon="❗️" theme="error">
  **Embed & Sign** 설정을 하지 않으면 런타임 오류가 발생할 수 있습니다.
</Callout>

SDK 설치가 완료되면, 다음 단계에서 SDK 초기화를 진행해야 합니다.

***

# 초기화하기

<br />

> ❗️ SDK 기능을 사용하기 전에 반드시 초기화가 필요합니다.
>
> **AppDelegate** 또는 **SwiftUI App** 의 진입점에서 `configure`를 호출해 주세요.

<br />

## SauceLink.shared.configure

| Parameter           | Required | Type                          | Description                                |
| :------------------ | :------- | :---------------------------- | :----------------------------------------- |
| **partnerUniqueId** | True     | `String`                      | **모비두로부터 발급 받은 파트너 고유 ID입니다**              |
| **sdkToken**        | True     | `String`                      | **모비두로부터 발급 받은 파트너 SDK 토큰입니다**             |
| **environment**     | False    | `Environment`                 | **API 환경 설정 (.stage / .prod), 기본값: .prod** |
| **completion**      | False    | `Result<Void, Error> -> Void` | **트래킹 API 성공 여부 체크를 위한  Callback**         |

## UIKit (AppDelegate)

```swift
import SauceLinkSDK

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(_ application: UIApplication,
                     didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?)
-> Bool {

        // Callback 미사용 예시
        SauceLink.shared.configure(
            partnerUniqueId: "발급받은 파트너ID",
            sdkToken: "sla_발급받은_SDK토큰"
        )

        // Callback 사용 예시
        SauceLink.shared.configure(
            partnerUniqueId: "발급받은 파트너ID",
            sdkToken: "sla_발급받은_SDK토큰",
            environment: .prod
        ) { result in
            switch result {
            case .success:
                print("SDK 초기화 성공")
            case .failure(let error):
                print("SDK 초기화 실패: \(error.localizedDescription)")
            }
        }

        return true
    }
}
```

## SwiftUI

```swift
import SwiftUI
import SauceLinkSDK

@main
struct MyApp: App {
    init() {
        SauceLink.shared.configure(
            partnerUniqueId: "발급받은 파트너ID",
            sdkToken: "sla_발급받은_SDK토큰"
        )
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```
