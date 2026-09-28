---
title: 네이티브 연동
excerpt: 소스클립의 네이티브 플레이어 연동 가이드 입니다.
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
# 시스템 요구 사항

* iOS 13.0 이상
* Xcode 11.0 이상
* Swift 5 이상

# 네이티브 플레이어 설치

## CocoaPods

SauceClip\_iOS는 CocoaPods을 통해 사용할 수 있습니다. Podfile에 다음 라인을 추가하여 설치하세요.

```ruby
pod 'SauceClip_iOS'
```

## Swift Package Manager

SauceClip\_iOS는 Swift Package Manager를 통해서도 설치할 수 있습니다. Xcode에서 프로젝트를 열고, File > Swift Packages > Add Package Dependency...를 선택 후 레포지토리 URL을 입력하세요.

```ruby
https://github.com/mobidoo-official/SauceClip_iOS.git
```

그 다음, 원하는 버전의 SDK를 선택하고 프로젝트에 추가합니다.

# 네이티브 플레이어 초기화

> ❗️ 사용 전 가장 먼저 추가 되어야 하는 코드 입니다.

1. **SauceClipKit를`AppDelegate`에 Import 하고 초기화 함수 호출**

```swift
import UIKit
import SauceClipKit

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {
    var window: UIWindow?
    
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        ...
        SauceClipPlayerClient.initInstance(partnerID: "파트너 ID")
        return true
    }
}

```

* [파트너 ID 가져오기 API](https://docs.sauce.im/reference/%EA%B3%84%EC%A0%95-%EC%A0%95%EB%B3%B4-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)

# 네이티브 플레이어 사용

### SauceClipPlayerClient.getInstance() : SauceClipPlayerClient

* 클립 네이티브 플레이어 재생 및 UI 설정들을 위해 필요한 객체

#### 플레이어 사용이 필요한 곳에서 호출

 ex) 클립 플레이어 재생

**`SauceNativePlayerViewController`의 서브클래스를 생성하여 동작을 커스터마이징합니다.** 

```swift
import SauceClipKit

class MyViewController: UIViewController {
  let sauceClipPlayerClient = SauceClipPlayerClient.getInstance()
  sauceClipPlayerClient.delegate = self
  sauceClipPlayerClient.startPlayer(in: self)
}
```

## 이벤트 Callback Listener 등록

### setCallbackListener(playerCallback: SauceClipPlayerCallbackListener)

* 웹 플레이어의 브릿지 역할을 대신 하는 콜백 리스너

```swift
extension MyViewController: SauceClipPlayerCallbackListener {
    func clickChannel(info: SauceChannelInfo) {...}
    
    func clickShare(info: SauceShareInfo){...}
    
    func clickProduct(info: SauceProductInfo) {...}
    
    func clickCartProduct(info: SauceCartInfo) {...}
    
    func onError(info: SauceError) {...}
}
```

#### PlayerCallbackListener

1. clickShare(shareInfo: SauceShareInfo) : 공유하기 기능이 커스텀일 때 SauceShareInfo 를 전달

* **SauceShareInfo**

| Field            | Type         | Description              |
| :--------------- | :----------- | :----------------------- |
| **clipId**       | String       | **공유할 클립의 고유 식별자**       |
| **partnerId**    | String       | **파트너의 고유 식별자**          |
| **linkUrl**      | String       | **공유할 클립에 접근할 수 있는 URL** |
| **thumbnailUrl** | String       | **썸네일 이미지의 URL**         |
| **title**        | String       | **공유할 클립의 제목**           |
| **tags**         | List`<String>` | **공유할 클립의 태그 목록**        |

2. clickProduct(productInfo: SauceProductInfo) : 상품 클릭 옵션이 커스텀일 때 SauceProductInfo를 전달

* **SauceProductInfo**

| Field                 | Type    | Description                        |
| :-------------------- | :------ | :--------------------------------- |
| **clipIdx**           | String | **제품과 연관된 클립의 고유 식별자**             |
| **linkUrl**           | String  | **제품에 접근할 수 있는 URL**               |
| **externalProductId** | String? | **외부 시스템에서의 제품 고유 식별자 (nullable)** |
| **productId**         | Int     | **제품의 고유 식별자**                     |

3. clickCartProduct(cartInfo: SauceCartInfo) : 상품 장바구니 클릭시 SauceCartInfo를 전달 

* **SauceCartInfo**

| Field                 | Type    | Description                        |
| :-------------------- | :------ | :--------------------------------- |
| **clipIdx**           | String  | **제품과 연관된 클립의 고유 식별자**             |
| **productId**         | String  | **제품의 고유 식별자**                     |
| **productName**       | String  | **제품의 이름**                         |
| **productImg**        | String  | **제품 이미지의 URL**                    |
| **price**             | String  | **제품의 가격**                         |
| **productCode**       | String? | **제품의 코드 (nullable)**              |
| **optionCode**        | String? | **옵션의 코드 (nullable)**              |
| **externalProductId** | String? | **외부 시스템에서의 제품 고유 식별자 (nullable)** |

4. onError(error: SauceErrorInfo) : 에러 발생 시 SauceErrorInfo를 전달

* **SauceErrorInfo**

| Field            | Type    | Description              |
| :--------------- | :------ | :----------------------- |
| **errorType**    | String? | **에러의 타입 (nullable)**    |
| **errorCode**    | String? | **에러의 코드 (nullable)**    |
| **errorDetails** | String? | **에러의 상세 정보 (nullable)** |

<br />

# 플레이어 UI 설정

> 📘 플레이어 UI 설정 기능은 선택사항입니다.
>
> 플레이어 UI 설정 기능들은 선택사항이므로 미설정 시 UI 설정별 Default 값으로 동작합니다.
>
> 설정 시 플레이어 재생 전에 호출하여야 합니다.

## 공유하기 버튼 설정

### setShare(shareType: ShareType, shortUrl: String (optional))

* 공유하기 버튼 노출 및 동작 설정 

```swift
 sauceClipPlayerClient.setShare(.defaultType,"shortUrl")
```

* **ShareType**
  1. DEFAULT - (shortUrl + 클립의 shortHash) String 값을 클립보드에 복사 / Toast 메시지로 복사 문구 노출 (***Default***)
  2. CUSTOM - ShareInfo 값을 ClickShare 콜백으로 전달
  3. NONE - 공유하기 버튼 미노출
* **ShortUrl**\
  기본 설정값 = “[https://sclip.us/v2/”](https://sclip.us/v2/”)

<br />

## 좋아요 버튼 설정

### setLike(isUsed: Boolean)

* 좋아요 버튼 노출 설정 

```swift
sauceClipPlayerClient.setLike(true)
```

* **isUsed**
  1. True - 좋아요 버튼 노출 (***Default***)
  2. False - 좋아요 버튼 미노출

<br />

## 닫기 버튼 설정

### setClose(isUsed: Boolean, closeImageUrl: String (optional))

* 닫기 버튼 노출 설정 및 이미지 변경

```swift
sauceClipPlayerClient.setClose(isUsed: true,closeImageUrl: "closeImageUrl")
```

* **isUsed**
  1. True - 닫기 버튼 노출 (***Defalut***)
  2. False - 닫기 버튼 미노출
* **closeImageUrl**
  1. 미입력 : 기본 이미지
  2. 입력 : Url 이미지로 변경

<br />

## 튜토리얼 화면 설정

### setTutorial(tutorialType: TutorialType)

* 튜토리얼 화면 설정 

```swift
 sauceClipPlayerClient.setTutorial(tutorialType: .once)
```

* **TutorialType**
  1. ONCE - 최초 실행 시 한 번만 노출 (***Default***)
  2. ALWAYS - 실행 시 항상 노출 
  3. NONE - 미노출

<br />

## 딤 화면 설정

### setDim(isUsed: Boolean, dimColor: Int (optional), dimAlpha: Int (optional))

* 플레이어 하단 Dim 배경 사용 설정 및 색상, 투명도 설정

```swift
sauceClipPlayerClient.setDim(isUsed: true,dimColor: "FF0000",dimAlpha: 0.5)
```

* **isUsed**
  1. True - Dim 배경 사용 
  2. False - Dim 배경 미사용 (***Default***)
* **dimColor**
  1. 미입력 : 000000 (검정색 기본)
  2. 입력 : RGB 형식의 입력한 색상 값으로 적용
* **dimAlpha**
  1. 미입력 : 0.5 ( 50% 적용)
  2. 입력 : 0.0\~1.0 사이의 입력한 값으로 적용

<br />

## 상품 테마 설정

### setProductTheme(productTheme: ProductTheme)

* 상품 영역의 테마 설정

```swift
sauceClipPlayerClient.setProductTheme(productTheme: .transparent)
```

* **ProductTheme**
  1. TRANSPARENT - 투명 테마 (***Default***)
  2. WHITE - 흰색 테마

<br />

# 기능 설정

> 📘 기능 설정은 선택 사항 입니다.
>
> 기능 설정은 선택사항으로 미설정 시 동작하지 않습니다.
>
> 설정 시 플레이어 재생 전에 호출하여야 합니다.

## 리워드 토큰 설정

### setRewardToken(rewardToken: String)

* 리워드 기능 사용을 위한 토큰 설정 

```swift
sauceClipPlayerClient.setRewardToken("rewardToken")
```

* [리워드 토큰 발급 가이드]()

<br />

## 상품 이동 설정

### setProductMoveCustom(isUsed: Boolean)

* 상품 클릭 시 동작 커스텀을 위한 설정

```swift
sauceClipPlayerClient.setProductMoveCustom(isUsed: false)
```

* **isUsed**
  1. True - ClickProduct 콜백으로 SauceProductInfo  전달 
  2. False - 외부 브라우저로 상품 URL 이동 (***Default***)

<br />

## 스테이지 모드  설정

### setStageMode(isUsed: Boolean)

* 테스트를 위한 스테이지 모드 설정

```swift
sauceClipPlayerClient.setStageMode(isUsed: false)
```

* **isUsed**
  1. True - 스테이지 환경 
  2. False - 운영 환경 (***Default***)

# 플레이어 불러오기

* 클립 플레이어 시작

```swift
 sauceClipPlayerClient.startPlayer(in: self)
```