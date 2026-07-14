---
title: 시작하기
deprecated: false
hidden: true
metadata:
  robots: index
---
<Callout icon="📘" theme="info">
  통합 SDK를 설치하면 **소스라이브, 소스클립, 쇼룸** 솔루션을 하나의 SDK로 연동할 수 있습니다.

  SDK 설치 및 초기화 이후에는 사용하는 기능에 따라 필요한 연동 가이드만 선택하여 진행할 수 있습니다.
</Callout>

<br />

# 개발 환경 요구 사항

안정적인 SDK 동작을 위해 아래의 개발 환경 권장 사양을 확인해 주세요.

| 항목        | 요구 사    |
| --------- | ------- |
| **iOS**   | 13.0 이상 |
| **Xcode** | 14.0 이상 |
| **Swift** | 5.0 이상  |

<br />

위 환경을 확인 후 SDK 설치를 시작합니다.

# 활성화 키 발급

SDK를 사용하려면 **활성화 키(Activation Key)**가 필요합니다. Mobidoo 담당자에게 문의하여 발급받으세요.

# SDK 초기화

앱 시작 시 `AppDelegate` 또는 `SceneDelegate`에서 `SauceClient.initInstance(activationKey:apiHost:)`를 호출하여 SDK를 초기화합니다.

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

기능별 활성화 확인

활성화 키에 따라 허용된 기능이 다를 수 있습니다. 초기화 후 아래 메서드로 확인할 수 있습니다.

SauceClient.isLiveEnabled()      // 소스라이브 활성화 여부
SauceClient.isClipEnabled()      // 소스클립 활성화 여부
SauceClient.isShowroomEnabled()  // 쇼룸 활성화 여부
```
