---
title: 데이터 적재
deprecated: false
hidden: true
metadata:
  robots: index
---
SDK를 통해 소스링크 사용 중 발생하는 사용자 이벤트 및 주문 데이터를 적재하고 추적할 수 있습니다.

<Callout icon="❗️" theme="error">
  **[필수] 앱스킴 수신 후 트래킹 링크 업데이트**

  소스링크의 정확한 성과 추적을 위해, 제휴 상품 앱스킴으로 앱 진입 시 전달되는 **트래킹 파라미터**(slink)를 SDK에 업데이트해야 합니다.

  **slink**는 소스링크를 통해 유입된 사용자 식별을 위한 트래킹 값으로 **소스링크의 ShortUrl에서 앱스킴 호출 시** 함께 전달됩니다.
</Callout>

### 앱스킴을 수신하는 Activity 내에서 업데이트 함수 (updateSlink) 호출

```kotlin
class MainActivity: ComponentActivity() {
  override fun onCreate(savedInstanceState: Bundle?) {          
    val data = intent?.data                                                    
                 
    data?.let {                                                           
      val sLink = it.getQueryParameter("sLink")
      SauceLinkTracking.updateSlink(sLink)
    }                                                                                                   }                                                                                                    }                                                                                                                           
```

| Parameter | Required | Type     | Description             |
| :-------- | :------- | :------- | :---------------------- |
| **slink** | True     | `String` | **앱스킴을 통해 전달된 slink 값** |

<br />

# 이벤트 트래킹

## 상품 상세 페이지 조회

### 사용자가 상품 상세 페이지에 진입했을 때 함수 (trackProductDetail) 호출

```kotlin
class MainActivity: ComponentActivity() {                                                                                   
  override fun onCreate(savedInstanceState: Bundle?) {                                                                      
    SauceLinkTracking.trackProductDetail(상품정보)                                                                          
  }                                                                                                                         
}                                                                                                                           
```

| Parameter    | Required | Type                   | Description                       |
| :----------- | :------- | :--------------------- | :-------------------------------- |
| **product**  | True     | `Product`              | **상품 정보**                         |
| **callback** | False    | `Result<Unit> -> Unit` | **트래킹 API 성공 여부 체크를 위한 Callback** |

#### Product

| Parameter         | Required | Type     | Description  |
| :---------------- | :------- | :------- | :----------- |
| **productId**     | True     | `String` | **상품 코드**    |
| **productName**   | True     | `String` | **상품**       |
| **price**         | True     | `String` | **상품 가격**    |
| **discountPrice** | False    | `String` | **상품 할인 가격** |

<br />

## 주문 완료

### 주문이 완료 됐을 때 함수 (trackOrderComplete) 호출

```kotlin
class MainActivity: ComponentActivity() {                                                                                   
  override fun onCreate(savedInstanceState: Bundle?) {                                                                      
    SauceLinkTracking.trackOrderComplete(주문번호,상품리스트)                                                               
  }                                                                                                                         
}                                                                                                                           
```

| Parameter    | Required | Type                   | Description                       |
| :----------- | :------- | :--------------------- | :-------------------------------- |
| **orderId**  | True     | `String`               | **주문번호**                          |
| **products** | True     | `List<OrderProduct>`   | **상품 정보 리스트**                     |
| **callback** | False    | `Result<Unit> -> Unit` | **트래킹 API 성공 여부 체크를 위한 Callback** |

#### OrderProduct

| Parameter         | Required | Type     | Description  |
| :---------------- | :------- | :------- | :----------- |
| **productId**     | True     | `String` | **상품 코드**    |
| **productName**   | True     | `String` | **상품**       |
| **price**         | True     | `String` | **상품 가격**    |
| **discountPrice** | False    | `String` | **상품 할인 가격** |
| **quantity**      | True     | `Int`    | **상품 수량**    |

<br />

## 주문 취소

### 주문 취소가 된 경우 함수 (trackOrderCancel) 호출

```kotlin
class MainActivity: ComponentActivity() {                                                                                   
  override fun onCreate(savedInstanceState: Bundle?) {                                                                      
    SauceLinkTracking.trackOrderCancel(주문번호,상품리스트)                                                                 
  }                                                                                                                         
}                                                                                                                           
```

| Parameter    | Required | Type                   | Description                       |
| :----------- | :------- | :--------------------- | :-------------------------------- |
| **orderId**  | True     | `String`               | **주문번호**                          |
| **products** | True     | `List<OrderProduct>`   | **상품 정보 리스트**                     |
| **callback** | False    | `Result<Unit> -> Unit` | **트래킹 API 성공 여부 체크를 위한 Callback** |

[OrderProduct](https://docs.sauce.im/docs/null#orderproduct)는 주문 완료와 동일합니다.

<br />

## 장바구니 담기

### 장바구니 담기 버튼 클릭 시 함수(trackAddToCart) 호출

```kotlin
class MainActivity: ComponentActivity() {                                                                                   
  override fun onCreate(savedInstanceState: Bundle?) {                                                                      
    SauceLinkTracking.trackAddToCart(상품리스트)                                                                 
  }                                                                                                                         
}                                                                                                                           
```

| Parameter    | Required | Type                   | Description                       |
| :----------- | :------- | :--------------------- | :-------------------------------- |
| **products** | True     | `List<OrderProduct>`   | **상품 정보 리스트**                     |
| **callback** | False    | `Result<Unit> -> Unit` | **트래킹 API 성공 여부 체크를 위한 Callback** |

<br />

## 회원가입 완료

### 회원가입이 완료 됐을 때 함수(trackSignUp) 호출

```kotlin
class MainActivity: ComponentActivity() {                                                                                   
  override fun onCreate(savedInstanceState: Bundle?) {                                                                      
    SauceLinkTracking.trackSignUp()                                                                 
  }                                                                                                                         
}                                                                                                                           
```

| Parameter    | Required | Type                   | Description                       |
| :----------- | :------- | :--------------------- | :-------------------------------- |
| **callback** | False    | `Result<Unit> -> Unit` | **트래킹 API 성공 여부 체크를 위한 Callback** |
