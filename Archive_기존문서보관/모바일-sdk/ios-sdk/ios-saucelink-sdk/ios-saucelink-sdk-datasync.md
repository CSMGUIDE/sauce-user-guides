---
title: 데이터 적재
deprecated: false
hidden: true
metadata:
  robots: index
---
SDK를 통해 소스링크 사용 중 발생하는 사용자 이벤트 및 주문 데이터를 적재하고 추적할 수 있습니다.

# 소스링크 트래킹 링크 업데이트

<Callout icon="❗️" theme="error">
  **[필수] 앱스킴 수신 후 트래킹 링크 업데이트**

  소스링크의 정확한 성과 추적을 위해, 제휴 상품 앱스킴으로 앱 진입 시 전달되는 **트래킹 파라미터**(slink)를 SDK에 업데이트해야 합니다.

  **slink**는 소스링크를 통해 유입된 사용자 식별을 위한 트래킹 값으로 **소스링크의 ShortUrl에서 앱스킴 호출 시** 함께 전달됩니다.
</Callout>

### SauceLink.shared.updateSlink

| Parameter | Required | Type      | Description             |
| :-------- | :------- | :-------- | :---------------------- |
| **slink** | True     | `String?` | **앱스킴을 통해 전달된 slink 값** |

### AppDelegate

```swift
import SauceLinkSDK

func application(_ app: UIApplication,
                 open url: URL,
                 options: [UIApplication.OpenURLOptionsKey: Any] = [:]) -> Bool {

    let components = URLComponents(url: url, resolvingAgainstBaseURL: false)
    let slink = components?.queryItems?.first(where: { $0.name == "slink" })?.value

    SauceLink.shared.updateSlink(slink)

    return true
}
```

### SceneDelegate

```swift
import SauceLinkSDK

func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
    guard let url = URLContexts.first?.url else { return }

    let components = URLComponents(url: url, resolvingAgainstBaseURL: false)
    let slink = components?.queryItems?.first(where: { $0.name == "slink" })?.value

    SauceLink.shared.updateSlink(slink)
}
```

### SwiftUI

```swift
import SauceLinkSDK

@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
                .onOpenURL { url in
                    let components = URLComponents(url: url, resolvingAgainstBaseURL: false)
                    let slink = components?.queryItems?.first(where: { $0.name == "slink" })?.value

                    SauceLink.shared.updateSlink(slink)
                }
        }
    }
}
```

<br />

# 이벤트 트래킹

## 상품 상세 페이지 조회

### 사용자가 상품 상세 페이지에 진입했을 때 함수 (trackProductDetail) 호출

```swift
let product = ProductDetailInfo(
    product_id: "상품코드",
    product_name: "상품명",
    price: "10000",
    discount_price: "8500"
)

SauceLink.shared.trackProductDetail(product: product)
```

| Parameter      | Required | Type                          | Description                       |
| :------------- | :------- | :---------------------------- | :-------------------------------- |
| **product**    | True     | `ProductDetailInfo`           | **상품 정보**                         |
| **completion** | False    | `Result<Void, Error> -> Void` | **트래킹 API 성공 여부 체크를 위한 Callback** |

#### ProductDetailInfo

| Parameter          | Required | Type     | Description  |
| :----------------- | :------- | :------- | :----------- |
| **product_id**     | True     | `String` | **상품 코드**    |
| **product_name**   | True     | `String` | **상품명**      |
| **price**          | True     | `String` | **상품 가격**    |
| **discount_price** | False    | `String` | **상품 할인 가격** |

<br />

## 주문 완료

### 주문이 완료 됐을 때 함수 (trackOrderComplete) 호출

```swift
let orderId = "주문번호"
let products = [
    OrderProductInfo(
        product_id: "상품코드",
        product_name: "상품명",
        price: "10000",
        discount_price: "8500",
        quantity: 1
    )
]

SauceLink.shared.trackOrderComplete(orderId: orderId, products: products)
```

| Parameter      | Required | Type                          | Description                       |
| :------------- | :------- | :---------------------------- | :-------------------------------- |
| **orderId**    | True     | `String`                      | **주문번호**                          |
| **products**   | True     | `[OrderProductInfo]`          | **상품 정보 리스트**                     |
| **completion** | False    | `Result<Void, Error> -> Void` | **트래킹 API 성공 여부 체크를 위한 Callback** |

#### OrderProductInfo

| Parameter          | Required | Type     | Description  |
| :----------------- | :------- | :------- | :----------- |
| **product_id**     | True     | `String` | **상품 코드**    |
| **product_name**   | True     | `String` | **상품명**      |
| **price**          | True     | `String` | **상품 가격**    |
| **discount_price** | False    | `String` | **상품 할인 가격** |
| **quantity**       | True     | `Int`    | **상품 수량**    |

<br />

## 주문 취소

### 주문 취소가 된 경우 함수 (trackOrderCancel) 호출

```swift
let orderId = "주문번호"
let products = [
    OrderProductInfo(
        product_id: "상품코드",
        product_name: "상품명",
        price: "10000",
        discount_price: "8500",
        quantity: 1
    )
]

SauceLink.shared.trackOrderCancel(orderId: orderId, products: products)
```

| Parameter      | Required | Type                          | Description                       |
| :------------- | :------- | :---------------------------- | :-------------------------------- |
| **orderId**    | True     | `String`                      | **주문번호**                          |
| **products**   | True     | `[OrderProductInfo]`          | **상품 정보 리스트**                     |
| **completion** | False    | `Result<Void, Error> -> Void` | **트래킹 API 성공 여부 체크를 위한 Callback** |

[OrderProductInfo](#orderproductinfo)는 주문 완료와 동일합니다.

<br />

## 장바구니 담기

### 장바구니 담기 버튼 클릭 시 함수 (trackAddToCart) 호출

```swift
let products = [
    OrderProductInfo(
        product_id: "상품코드",
        product_name: "상품명",
        price: "10000",
        discount_price: "8500",
        quantity: 1
    )
]

SauceLink.shared.trackAddToCart(products: products)
```

| Parameter      | Required | Type                          | Description                       |
| :------------- | :------- | :---------------------------- | :-------------------------------- |
| **products**   | True     | `[OrderProductInfo]`          | **상품 정보 리스트**                     |
| **completion** | False    | `Result<Void, Error> -> Void` | **트래킹 API 성공 여부 체크를 위한 Callback** |

[OrderProductInfo](#orderproductinfo)는 주문 완료와 동일합니다.

<br />

## 회원가입 완료

### 회원 가입이 완료 됐을 때 함수 (trackSignUp) 호출

```swift
SauceLink.shared.trackSignUp()
```

| Parameter      | Required | Type                          | Description                       |
| :------------- | :------- | :---------------------------- | :-------------------------------- |
| **completion** | False    | `Result<Void, Error> -> Void` | **트래킹 API 성공 여부 체크를 위한 Callback** |

<br />
