---
title: iOS 연동 가이드
excerpt: 소스라이브 플레이어 iOS WebView 연동 가이드
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
라이브 URL로 접근했을 때 보여지는 페이지이며, 라이브를 시청할 수 있습니다.

라이브 전에는 편성표로 이동하고, 라이브가 시작되었다면 바로 플레이어로 이동합니다.

# iOS WebView에 연동 방법

* 로그인 페이지 URL과 소스라이브 페이지로 복귀하는 방식을 제공합니다.
* WebView 에 Player URL을 추가합니다.

## 자사몰 로그인 페이지 URL

* [https://player.sauceflex.com/broadcast/\{라이브주소}?accessToken=\{생성된accessToken}](https://player.sauceflex.com/broadcast/\{라이브주소}?accessToken=\{생성된accessToken}) 형태의 URL입니다.
* 로그인 페이지 URL과 소스라이브 페이지로 복귀 (returnUrl 등의 query string을 이용한 방법)
* 로그인 이후, 서버와의 연동을 통하여 생성한 accessToken를 다음과 같이 returnUrl 등을 통해 전달 받은 주소에 query string 으로 붙여서 페이지 이동을 시킬 수 있습니다.

# iOS 브릿지 통신 방법

## 프로젝트 설정

**STEP 1.** **Xcode**에서 새로운 프로젝트를 생성합니다.

**STEP 2.** **WKWebView**를 생성합니다.

## 웹 페이지 생성

간단한 웹 페이지 (`index.html`)를 만들어서 프로젝트에 추가합니다. 예제로 다음과 같은 웹 페이지를 사용합니다.

```Text html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>JS Bridge Example</title>
</head>
<body>

<button onclick="sendMessageToiOS('Hello from Web!')">Send Message to iOS</button>

<script>
    function sendMessageToiOS(message) {
        window.webkit.messageHandlers.bridge.postMessage(message);
    }
</script>

</body>
</html>
```

## `WKWebView` 설정

`ViewController.swift`에서 `WKWebView`를 설정해 웹 페이지를 로드하고 JavaScript와의 통신을 준비합니다.

```swift

import UIKit
import WebKit

class ViewController: UIViewController, WKScriptMessageHandler {
    
    @IBOutlet weak var webView: WKWebView!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        let contentController = WKUserContentController()
        contentController.add(self, name: "bridge")
        
        let config = WKWebViewConfiguration()
        config.userContentController = contentController
        
        webView.configuration.userContentController = contentController
        
        if let url = Bundle.main.url(forResource: "index", withExtension: "html") {
            webView.loadFileURL(url, allowingReadAccessTo: url.deletingLastPathComponent())
        }
    }
}

extension ViewController: WKScriptMessageHandler {
    func userContentController(_ userContentController: WKUserContentController,
                                    didReceive message: WKScriptMessage) {
        switch (message.name) {
            case "sauceflexEnter":   // 처음 플레이어 진입시
                print("sauceflexEnter")
                break
 
            case "sauceflexMoveExit":   // 닫기 버튼 눌러 팝업에서 나가기시
                print("sauceflexMoveExit")
                break
 
            case "sauceflexMoveLogin":   // 로그인 팝업에서 확인시
                print("sauceflexMoveLogin")
                break
 
            case "sauceflexMoveProduct":   // 상품 클릭시
                print("sauceflexMoveProduct")
                print(message.body)
                break
 
            case "sauceflexOnShare":   // 공유하기
                print("sauceflexOnShare")
                print(message.body)
                break
 
            case "sauceflexPictureInPicture":   // PIP 전환 버튼 클릭시, PIP 보기 전환시 보여주고 있는 컴포넌트 GONE 처리를 자동으로 처리합니다. (좋아요 버튼 등 플레이어 위에 보여지는 버튼들)
                print("sauceflexPictureInPicture")
                print(message.body)
                break
            
              // case "sauceflexPictureInPictureNoEvent":   // PIP 전환 버튼 클릭시, PIP 보기 전환시 보여주고 있는 플레이어 컴포넌트에 대해서는 직접적으로 GONE 처리 event 스크립트를 호출해야 합니다.
                //print("sauceflexPictureInPictureNoEvent")
                //print(message.body)
                //break
 
            // * PIP 버튼 브릿지 연동시에는 sauceflexPictureInPicture 또는 sauceflexPictureInPictureNoEvent 중 하나만 선언하여 사용해야 합니다.
 
            case "sauceflexMoveBanner":   // 배너 클릭시 bannerId (배너 고유 아이디), linkUrl (배너에 등록된 URL), broadcastIdx (방송 번호)
                print("sauceflexMoveBanner")
                print(message.body)
          break

						case "sauceflexBannerIosScheme":   // 배너 iOS 앱스킴 링크
                print("sauceflexBannerIosScheme")
                print(message.body)
                break
					
						case "sauceflexProductIosScheme":   // 상품 iOS 앱스킴 링크
                print("sauceflexProductIosScheme")
                print(message.body)
                break

						case "sauceflexMoveSlotBanner":   // 슬롯 배너 데이터
                print("sauceflexMoveSlotBanner")
                print(message.body)
                break
 
            default:
                print("message.name \\(message.name) not handled.")
        }
    }
}
```

# iOS PIP 모드 구현 방법

## PIP 모드 소개

Picture-in-Picture(PIP) 기능은 비디오 플레이어를 작은 화면으로 전환하여 다른 작업을 하면서도 영상을 계속 시청할 수 있게 하는 기능입니다. 플로팅 뷰는 이와 유사한 사용자 지정 뷰를 제공하며, 필요에 따라 더욱 다양한 사용자 경험을 제공합니다.

### 플로팅 커스텀뷰 구현

* 앱 내 플레이어 실행 시 애플에서 제공해주는 PIP 기능과 유사하게 커스텀 된 플로팅뷰 기반으로 작동합니다.
* 모비두 서비스에는 PIPKit이라는 오픈소스를 활용해 플로팅 기능과 PIP 기능을 구현했습니다.  
  [https://github.com/mobidoo-official/PIPKit-iOS](https://github.com/mobidoo-official/PIPKit-iOS)
* PIPKit은 아래 이미지를 참고해주세요.

<Image align="center" border={false} width="200px" src="https://files.readme.io/5acfe95-resize.gif" />

## 플레이어 PIP 버튼 노출 설정 방법

플레이어 내에서 PIP 버튼을 노출하는 방법은 2가지가 있습니다.

### 컨피그(Config)로 설정

파트너사 설정 값에 모비두가 PIP 버튼을 노출하도록 설정하는 방법입니다.  
파트너사별 Config 설정 (ex, Login URL 등록, Close 버튼 이동 URL 등록 등)을 할 때 PIP 버튼 노출을 요청합니다.

### 직접 설정

파트너사에서 직접 PIP 버튼 노출 처리를 할 수 있으며, 직접 관리하기 때문에 쉽게 설정할 수 있습니다.  
(아래 설명 참조)

* 앱과 Webview 간의 JavaScript 통신 방법 구현  
  해당 Event 처리 시점은 sauceflexEnter 시점에 아래와 같이 PIP 버튼 노출을 처리합니다.
* 웹뷰에 플레이어가 로드 되는 시간이 길어지는 경우 sauceflexEnter 시점에 javascript를 호출해도 적용이 안되는 경우가 발생할 수 있습니다. 해당 케이스의 경우 Javascript의 호출에 딜레이를 주어 적용을 확인합니다.

```swift
// PIP 사용 true 설정시 PIP 버튼 노출
myWebView?.evaluateJavaScript("(function() { window.dispatchEvent(sauceflexPictureInPictureUse(true)); })();")

// PIP 사용 false 설정시 PIP 버튼 미노출
myWebView?.evaluateJavaScript("(function() { window.dispatchEvent(sauceflexPictureInPictureUse(false)); })();")
```

## PIP 모드 진입 방법

### 요구사항

* iOS 13.0+
* Swift 5.0+

### 설치

#### Swift Package Manager

Xcode에서:

1. File > Add Package Dependencies...
2. URL 입력: `https://github.com/mobidoo-official/PIPKit-iOS.git`

#### CocoaPods

```ruby
pod 'PIPKit-iOS', :git => 'https://github.com/mobidoo-official/PIPKit-iOS.git', :tag => '1.0.1'
```

### PIP 모드 활성화

PIPUsable 프로토콜을 구현하여 PIP 기능을 사용합니다.

```swift
import PIPKit

class PlayerViewController: UIViewController, PIPUsable {

    // PIP 창 크기
    var pipSize: CGSize {
        return CGSize(width: 150, height: 267)  // 9:16 비율
    }

    // 초기 상태 (full 또는 pip)
    var initialState: PIPState {
        return .full
    }

    // 초기 위치
    var initialPosition: PIPPosition {
        return .bottomRight
    }

    // 상태 변경 콜백
    func didChangedState(_ state: PIPState) {
        switch state {
        case .pip:
            myWebView?.evaluateJavaScript("(function() { window.dispatchEvent(sauceflexPictureInPictureOn); })();")
        case .full:
            myWebView?.evaluateJavaScript("(function() { window.dispatchEvent(sauceflexPictureInPictureOff); })();")
        }
    }
}

// PIP 창 표시
let playerVC = PlayerViewController()
PIPKit.show(with: playerVC)

// PIP 모드 전환 (ViewController 내부에서)
startPIPMode()

// 전체 화면으로 전환
stopPIPMode()

// PIP 창 해제
PIPKit.dismiss(animated: true)
```

<br />

### PIP 모드 플레이어 UI 숨김 처리

sauceflexPictureInPicture 브릿지를 통해 PIP 모드에 진입하는 경우에는 자동으로 UI가 숨김 처리되지만, 이 외의 진입 시에는 UI 숨김 처리를 위한 Javascript 호출이 필요합니다.

```swift
func userContentController(_ userContentController: WKUserContentController,
                           didReceive message: WKScriptMessage) {
    switch message.name {
    case "sauceflexPictureInPicture":
        // PIP 모드로 전환
        startPIPMode()

    case "sauceflexPictureInPictureNoEvent":
        // PIP 모드로 전환 (UI 숨김 처리 직접 호출 필요)
        myWebView?.evaluateJavaScript("(function() { window.dispatchEvent(sauceflexPictureInPictureOn); })();")
        startPIPMode()

    default:
        break
    }
}
```

> **참고**: PIP 버튼 브릿지 연동시에는 `sauceflexPictureInPicture` 또는 `sauceflexPictureInPictureNoEvent` 중 하나만 선언하여 사용해야 합니다.

<br />


# 공유하기 기능 구현 방법

## iOS 공유하기 기본 시스템 뷰 구현

<Image align="center" alt="linkUrl 사용" border={false} caption="linkUrl 사용" src="https://files.readme.io/d780d532638bbb846471372043fdc6ac060bd1d91c1586395b646e7f48cb42b3-Simulator_Screen_Recording_-_iPhone_16_-_2025-01-13_at_17.49.35.gif" width="350px" />

<Image align="center" alt="shortUrl 사용" border={false} caption="shortUrl 사용" src="https://files.readme.io/8e74e0c4411a09e77b34e35a8c02b5d48a996bd265eba2a6ebc27436e5a2869a-Simulator_Screen_Recording_-_iPhone_16_-_2025-01-14_at_14.48.47.gif" width="350px" />

<br />

sauceflexOnShare 브릿지를 통해 공유하기 기능 구현

```swift
extension ViewController: WKScriptMessageHandler {
    func userContentController(_ userContentController: WKUserContentController,
                               didReceive message: WKScriptMessage) {
        switch (message.name) {
        case "sauceflexOnShare":
            if let messageBody = message.body as? String,
               let messageData = messageBody.data(using: .utf8) {
                do {
                    if let parsedJSON = try JSONSerialization.jsonObject(with: messageData, options: []) as? [String: Any] {
                        var shareURL: URL?
                        
                        if let linkURLString = parsedJSON["linkUrl"] as? String {  // shortUrl 사용 시 parsedJSON["shortUrl"]으로 대체 가능
                            shareURL = URL(string: linkURLString)
                        }
                        
                        if let url = shareURL {
                            let itemsToShare = [url]
                            let activityViewController = UIActivityViewController(activityItems: itemsToShare, applicationActivities: nil)
                            activityViewController.popoverPresentationController?.sourceView = self.view
                            self.present(activityViewController, animated: true, completion: nil)
                        } else {
                            print("공유 가능한 URL이 없습니다.")
                        }
                    }
                } catch {
                    print("JSON 파싱 오류: \(error)")
                }
            }
        default:
            print(message.name)
        }
    }
}
````