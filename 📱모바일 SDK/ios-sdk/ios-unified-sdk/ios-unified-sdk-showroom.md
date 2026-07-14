---
title: 쇼룸 연동
deprecated: false
hidden: true
metadata:
  robots: index
---
쇼룸(ShowRoom)은 라이브, VOD, 클립 등 다양한 콘텐츠를 한 화면에서 탐색할 수 있는 커머스 허브 기능입니다. 앱의 특정 영역에 로드하여 기존 레이아웃에 자연스럽게 삽입할 수 있으며, `UIView` 형태로 제공됩니다.

<Callout icon="📘" theme="info">
  기능을 사용하기 전에 반드시 `SauceClient.initInstance`를 호출하여 SDK를 초기화해야 합니다.
</Callout>

# 기본 연동

## ShowRoomView 생성 및 레이아웃 추가

`ShowRoomClient.getInstance`는 `ShowRoomView`(`UIView` 서브클래스)를 반환합니다.

```swift
import UIKit
import SauceSDK

class ShowRoomVC: UIViewController {
    private var showRoomView: ShowRoomView?

    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .black
        setupShowRoom()
    }

    private func setupShowRoom() {
        let client = ShowRoomClient.getInstance(
            showRoomID: "쇼룸 ID",
            viewController: self,
            token: "사용자 토큰" // 선택사항
        )
        self.showRoomView = client

        // 뷰 추가 및 레이아웃
        view.addSubview(client)
        client.snp.makeConstraints { make in
            make.edges.equalToSuperview()
        }

        // 콘텐츠 로드 시작
        client.startPlayer()

        // 콜백 설정
        client.onClose = { [weak self] in
            self?.dismiss(animated: true)
        }
    }
}
```

<br />

# getInstance 파라미터

| Parameter        | Type               | Required | Description                                                                                                           |
| ---------------- | ------------------ | -------- | --------------------------------------------------------------------------------------------------------------------- |
| `showRoomID`     | `String`           | ✅        | 표시할 쇼룸 ID                                                                                                             |
| `viewController` | `UIViewController` | ✅        | 쇼룸을 포함하는 뷰 컨트롤러                                                                                                       |
| `token`          | `String?`          | ❌        | 로그인 사용자 토큰 (없으면 비회원 상태로 동작, [토큰 생성 가이드](https://docs.sauce.im/v2.0_260319/reference/jwt-token-%EC%83%9D%EC%84%B1) 참고) |

<br />

# 멤버 정보 설정

토큰 없이 직접 멤버 정보를 설정할 수도 있습니다.

```swift
// 로그인 회원 설정
ShowRoomClient.setMemberInfo(memberID: "회원 ID", memberType: "1")

// 비회원 설정
ShowRoomClient.setMemberInfo(memberID: "", memberType: "0")
```

| `memberType` | Description |
| ------------ | ----------- |
| `"0"`        | 비회원         |
| `"1"`        | 일반 회원       |
| `"2"`        | 프리미엄 회원     |

# 콜백 설정

쇼룸에서 라이브, VOD, 클립 플레이어 실행 요청이 오면 앱에서 해당 플레이어를 직접 열어야 합니다.

```swift
// 닫기
client.onClose = { [weak self] in
    self?.dismiss(animated: true)
}

// 콘텐츠 탭 (클립/라이브 아이템 탭 시 ID 전달)
client.onTouch = { id in
    print("탭한 콘텐츠 ID:", id ?? "")
}

// 라이브 플레이어 실행 요청
client.onLivePlayer = { [weak self] broadcastID, token in
    let liveVC = LivePlayerVC()
    liveVC.broadcastID = broadcastID
    liveVC.token = token
    liveVC.modalPresentationStyle = .overFullScreen
    self?.present(liveVC, animated: true)
}

// VOD 플레이어 실행 요청
client.onVodPlayer = { [weak self] broadcastID, token in
    let liveVC = LivePlayerVC() // VOD도 라이브 플레이어로 재생
    liveVC.broadcastID = broadcastID
    liveVC.token = token
    liveVC.modalPresentationStyle = .overFullScreen
    self?.present(liveVC, animated: true)
}

// 클립 플레이어 실행 요청
client.onClipPlayer = { [weak self] clipRewardToken, token in
    let clipVC = ClipPlayerVC()
    clipVC.clipRewardToken = clipRewardToken
    clipVC.token = token
    clipVC.modalPresentationStyle = .fullScreen
    self?.present(clipVC, animated: true)
}
```

<br />

# 콜백 목록

| callback       | Type                            | Description                           |
| -------------- | ------------------------------- | ------------------------------------- |
| `onClose`      | `(() -> Void)?`                 | 닫기 요청 시 호출                            |
| `onTouch`      | `((String?) -> Void)?`          | 콘텐츠 아이템 탭 시 ID 전달                     |
| `onLivePlayer` | `((String, String?) -> Void)?`  | 라이브 플레이어 실행 요청 (broadcastID, token)   |
| `onVodPlayer`  | `((String, String?) -> Void)?`  | VOD 플레이어 실행 요청 (broadcastID, token)   |
| `onClipPlayer` | `((String?, String?) -> Void)?` | 클립 플레이어 실행 요청 (clipRewardToken, token |

<br />
