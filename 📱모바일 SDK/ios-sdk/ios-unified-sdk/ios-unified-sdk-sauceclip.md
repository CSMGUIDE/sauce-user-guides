---
title: 소스클립 연동
deprecated: false
hidden: true
metadata:
  robots: index
---
소스클립 플레이어를 실행하고, 주요 사용자 이벤트를 처리하는 방법을 안내합니다.

<Callout icon="📘" theme="info">
  이 기능을 사용하기 전에 반드시 `SauceClient.initInstance`를 호출하여 SDK를 초기화해야 합니다.
</Callout>

# 기본 연동

## ViewController 설정

`SauceClipPlayerClient`는 `UIViewController`를 상속합니다. 별도의 `UIViewController`를 생성하고 해당 뷰 컨트롤러에서 클라이언트를 초기화합니다.

```swift
import UIKit
import SauceSDK

class ClipPlayerVC: UIViewController {
    private var clipClient: SauceClipPlayerClient?

    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .black
        setupClipPlayer()
    }

    private func setupClipPlayer() {
        // 인스턴스 생성
        clipClient = SauceClipPlayerClient.getInstance(
            viewController: self,
            token: "사용자 토큰",       // 선택사항
            startClipId: "시작 클립 ID" // 선택사항
        )

        guard let client = clipClient else { return }

        // 플레이어 시작
        client.startPlayer()

        // 콜백 설정
        client.onClose = { [weak self] in
            self?.dismiss(animated: true)
        }
    }
}
```

## 플레이어 실행

```swift
// 전체화면으로 present
let clipVC = ClipPlayerVC()
clipVC.modalPresentationStyle = .fullScreen
present(clipVC, animated: true)
```

<br />

# getInstance 파라미터

| Parameter        | Type               | Required | Description                                                                                                           |
| ---------------- | ------------------ | -------- | --------------------------------------------------------------------------------------------------------------------- |
| `viewController` | `UIViewController` | ✅        | 플레이어를 표시할 뷰 컨트롤러                                                                                                      |
| `token`          | `String?`          | ❌        | 로그인 사용자 토큰 (없으면 비회원 상태로 동작, [토큰 생성 가이드](https://docs.sauce.im/v2.0_260319/reference/jwt-token-%EC%83%9D%EC%84%B1) 참고) |
| `startClipId`    | `String?`          | ❌        | 재생을 시작할 특정 클립 ID (어드민 > 등록 클립 상세 화면에서 확인)                                                                             |

# 플레이어 설정

플레이어 옵션은 `startPlayer()` 호출 전에 설정합니다.

## PIP (Picture-in-Picture)

```swift
client.setPIP(isUsed: true)
```

## 리워드 토큰

쇼룸에서 클립 플레이어로 진입 시 클립 리워드 토큰을 설정합니다.

(문장 확인 필요) 클립 플레이어에서 일정 시간 동안 시청하면 시청자에게 혜택을 제공하는 리워드 기능을 사용하는 경우에 설정합니다.

```swift
client.setRewardToken("리워드 토큰")
```

# 콜백 설정

플레이어 실행 중 발생하는 사용자 액션은 콜백으로 처리할 수 있습니다.

```swift
// 공유 버튼 탭
client.onShare = { shareInfo in
    print("공유 URL:", shareInfo.linkUrl)
}

// 상품 탭
client.onProduct = { productInfo in
    print("상품 URL:", productInfo.linkUrl)
    if let url = URL(string: productInfo.linkUrl) {
        UIApplication.shared.open(url)
    }
}

// 장바구니 담기
client.onCartProduct = { cartInfo in
    print("상품명:", cartInfo.productName)
    print("상품 ID:", cartInfo.externalProductId)
}

// 채널 이동
client.onChannel = { channelInfo in
    if let url = URL(string: channelInfo.channelUrl) {
        UIApplication.shared.open(url)
    }
}

// 에러 발생
client.onError = { error in
    print("에러 타입:", error.errorType)
    print("에러 상세:", error.errorDetails)
    print("에러 코드:", error.errorCode)
}

// 닫기 버튼 탭
client.onClose = { [weak self] in
    self?.dismiss(animated: true)
}

// 로그인 요청
client.onLogin = {
    // 로그인 화면으로 이동
}
```

<br />

# 콜백 데이터 모델

## SauceShareInfo

| Property       | Type       | Description |
| -------------- | ---------- | ----------- |
| `linkUrl`      | `String`   | 공유 URL      |
| `clipId`       | `String`   | 클립 ID       |
| `partnerId`    | `String`   | 파트너 ID      |
| `thumbnailUrl` | `String`   | 썸네일 이미지 URL |
| `title`        | `String`   | 클립 제목       |
| `tags`         | `[String]` | 태그 목록       |

## SauceProductInfo

| Property            | Type     | Description |
| ------------------- | -------- | ----------- |
| `linkUrl`           | `String` | 상품 페이지 URL  |
| `clipIdx`           | `String` | 클립 인덱스      |
| `externalProductId` | `String` | 외부 상품 ID    |
| `productId`         | `String` | 상품 ID       |

## SauceCartInfo

| Property            | Type     | Description |
| ------------------- | -------- | ----------- |
| `productName`       | `String` | 상품명         |
| `productId`         | `String` | 상품 ID       |
| `externalProductId` | `String` | 외부 상품 ID    |
| `price`             | `String` | 가격          |
| `productImg`        | `String` | 상품 이미지 URL  |
| `productCode`       | `String` | 상품 코드       |
| `optionCode`        | `String` | 옵션 코드       |
| `clipIdx`           | `String` | 클립 인덱스      |

## SauceError

| Property       | Type     | Description |
| -------------- | -------- | ----------- |
| `errorType`    | `String` | 에러 유형       |
| `errorDetails` | `String` | 에러 상세 내용    |
| `errorCode`    | `String` | 에러 코드       |
