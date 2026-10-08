---
title: 소스라이브 연동
deprecated: false
hidden: true
metadata:
  robots: index
---
소스라이브 플레이어를 실행하고, 주요 이벤트를 처리하는 방법을 안내합니다.

<Callout icon="📘" theme="info">
  이 기능을 사용하기 전에 반드시 `SauceClient.initInstance`를 호출하여 SDK를 초기화해야 합니다.
</Callout>

# 기본 연동

## ViewController 설정

`SauceLivePlayerClient`는 `UIViewController`를 상속합니다.

소스라이브 플레이어를 실행하려면 별도의 `UIViewController`를 생성하고 해당 뷰 컨트롤러에서 클라이언트를 초기화합니다.

```swift
import UIKit
import SauceSDK

class LivePlayerVC: UIViewController {
    private var liveClient: SauceLivePlayerClient?
    var broadcastID: String = ""
    var token: String?

    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .clear
        setupLivePlayer()
    }

    private func setupLivePlayer() {
        liveClient = SauceLivePlayerClient.getInstance(
            broadcastID: broadcastID,
            token: token,         // 선택사항
            viewController: self
        )

        guard let client = liveClient else { return }

        // 플레이어 시작
        client.startPlayer()

        // 콜백 설정
        client.onClose = { [weak self] in
            self?.dismiss(animated: true)
        }
    }

    deinit {
        liveClient = nil
    }
}
```

<br />

## 플레이어 실행

생성한 뷰 컨트롤러를 `present`하여 소스라이브 플레이어를 실행합니다.

플로팅 모드를 사용하려면 반드시 `modalPresentationStyle`을 `.overFullScreen`으로 설정해야 합니다.

```swift
let liveVC = LivePlayerVC()
liveVC.broadcastID = "방송 ID"
liveVC.token = "사용자 토큰" // 선택사항
liveVC.modalPresentationStyle = .overFullScreen
liveVC.modalTransitionStyle = .coverVertical
present(liveVC, animated: true)
```

<br />

# getInstance 파라미터

| Parameter        | Type               | Required | Description                                                                                               |
| ---------------- | ------------------ | -------- | --------------------------------------------------------------------------------------------------------- |
| `broadcastID`    | `String`           | ✅        | 재생할 방송 ID (어드민 > 생성된 편성표에서 확인)                                                                            |
| `token`          | `String?`          | ❌        | 로그인 사용자 토큰 (없으면 비회원 상태로 동작, [토큰 생성 가이드](https://docs.sauce.im/reference/jwt-token-%EC%83%9D%EC%84%B1) 참고) |
| `viewController` | `UIViewController` | ✅        | 플레이어를 표시할 뷰 컨트롤러                                                                                          |

<br />

# 콜백 설정

플레이어 실행 중 발생하는 주요 이벤트는 콜백으로 처리할 수 있습니다.

```swift
// 에러 발생
client.onError = { error in
    print("에러:", error.localizedDescription)
}

// 닫기 버튼 탭
client.onClose = { [weak self] in
    self?.dismiss(animated: true)
}

// 로그인 요청
client.onLogin = {
    // 로그인 화면으로 이동
}

// 쿠폰 이벤트
client.onCouponEvent = { urlString in
    guard let urlString = urlString, let url = URL(string: urlString) else { return }
    UIApplication.shared.open(url)
}

// 장바구니 담기
client.onCartProduct = { externalProductId in
    print("장바구니 상품 ID:", externalProductId)
    // 장바구니 추가 처리
}

// 닉네임 변경
client.onNicknameChange = { newNickname in
    print("변경된 닉네임:", newNickname)
}
```

<br />

# 콜백 목록

| Callback           | Type                   | Description           |
| ------------------ | ---------------------- | --------------------- |
| `onError`          | `((Error) -> Void)?`   | 에러 발생 시 호출            |
| `onClose`          | `(() -> Void)?`        | 닫기 버튼 탭 시 호출          |
| `onLogin`          | `(() -> Void)?`        | 로그인 요청 시 호출           |
| `onCouponEvent`    | `((String?) -> Void)?` | 쿠폰 이벤트 발생 시 URL 전달    |
| `onCartProduct`    | `((String) -> Void)?`  | 장바구니 담기 시 외부 상품 ID 전달 |
| `onNicknameChange` | `((String) -> Void)?`  | 닉네임 변경 시 새 닉네임 전달     |

<br />

# 플로팅 모드

소스라이브는 라이브 방송 시청 중 앱의 다른 화면을 함께 탐색할 수 있도록 플로팅 모드를 지원합니다.

플로팅 모드를 사용하려면 아래 조건을 확인해 주세요.

<Callout icon="📘" theme="info">
  * iOS 15.0 이상
  * 라이브 방송 중에만 동작 (VOD 미지원)
  * `modalPresentationStyle = .overFullScreen` 설정이 필수
</Callout>

<br />

플로팅 모드는 아래 메서드로 제어할 수 있습니다.

```swift
// 플로팅 모드 시작 (라이브 방송 중 다른 화면으로 이동 시)
client.startFloatingMode()

// 플로팅 모드 종료 (플로팅 창에서 다시 전체화면으로 복귀 시)
client.stopFloatingMode()
```

플로팅 모드가 시작되면 플레이어가 화면 우측 하단에서 소형 창으로 전환됩니다.

사용자는 플로팅 상태에서 앱의 다른 화면을 탐색할 수 있으며, 플로팅 창을 탭하면 전체 화면 플레이어로 다시 복귀할 수 있습니다.

<br />

# 플레이어 종료

플레이어를 종료할 때는 화면을 닫고, 필요 시 클라이언트 참조를 해제합니다.

```swift
// 외부에서 플레이어 강제 종료 시
client.closePlayer()
```
