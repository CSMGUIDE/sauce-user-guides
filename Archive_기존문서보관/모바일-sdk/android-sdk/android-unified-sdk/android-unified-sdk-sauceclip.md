---
title: 소스클립 연동
deprecated: false
hidden: true
metadata:
  robots: index
---
소스클립 플레이어를 실행하고, 사용자 이벤트를 처리하는 방법을 안내합니다.

# 클립 플레이어 실행

```kotlin
SauceClient.startClipPlayer(
                    context = this@MainActivity,
                    clipId = etClipId.text.toString(),
                    accessToken = memberToken
                )
```

| Params          | Type    | Description                                                                                                                             |
| :-------------- | :------ | :-------------------------------------------------------------------------------------------------------------------------------------- |
| **context**     | Context | 플레이어 실행에 필요한 Android Context로, 일반적으로 Activity를 전달합니다.                                                                                   |
| **clipId**      | String? | **클립ID** (어드민 > 등록 클립 상세 화면에서 확인, 미입력 시 가장 최신 클립 실행)                                                                                    |
| **accessToken** | String? | **회원 연동을 위한 Token** (선택 항목, 없으면 비회원 상태로 동작, [토큰 생성 가이드](https://docs.sauce.im/v2.0_260319/reference/jwt-token-%EC%83%9D%EC%84%B1)   참고) |

<br />

## 클립 플레이어 UI 설정

<Callout icon="📘" theme="info">
  클립 플레이어 UI(상품 타입, 좋아요 아이콘, 공유 아이콘 등)는 Config 기반으로 제어되며, 상세 설정은 별도 문의가 필요합니다.

  설정을 위해서는 [모비두 담당자](mailto:csm@mobidoo.co.kr) 또는 [카카오톡 채널](https://pf.kakao.com/_CKxeSG)로 문의해 주세요.
</Callout>

<br />

## 리워드 토큰 설정

클립 플레이어에서 일정 시간 동안 시청하면 시청자에게 혜택을 제공하는 **리워드** 기능을 사용하는 경우에 설정합니다.

```kotlin
sauceClipPlayerClient.setRewardToken("$rewardToken")
```

<br />

# 이벤트 리스너 등록

클립 플레이어에서 발생하는 사용자 액션(로그인 요청, 공유, 상품 클릭 등)을 수신하기 위해 이벤트 리스너를 등록합니다.

```kotlin
SauceClient.setClipPlayerCallbackListener(object : ClipPlayerCallbackListener {
            override fun onLoginRequest() {
            
            }
            
            override fun clickShare(shareInfo: SauceShareInfo) {
            
            }
        
            override fun clickProduct(productInfo: SauceProductInfo) {
            
            }
            override fun clickCartProduct(cartInfo: SauceCartInfo) {
            
            }
            override fun clickChannel(channelUrl: String) {
                    
            }
            override fun onError(error: SauceErrorInfo) {
                     
            }


        })
```

## 콜백 데이터 모델

### onLoginRequest

* 로그인이 필요한 서비스 클릭 시 콜백
* 따로 데이터 없음

<br />

### clickShare

* **SauceShareInfo**

| Field            | Type           | Description              |
| :--------------- | :------------- | :----------------------- |
| **clipId**       | String         | **공유할 클립의 고유 식별자**       |
| **partnerId**    | String         | **파트너의 고유 식별자**          |
| **linkUrl**      | String         | **공유할 클립에 접근할 수 있는 URL** |
| **thumbnailUrl** | String         | **썸네일 이미지의 URL**         |
| **title**        | String         | **공유할 클립의 제목**           |
| **tags**         | List`<String>` | **공유할 클립의 태그 목록**        |

### clickProduct

* **SauceProductInfo**

| Field                 | Type    | Description                        |
| :-------------------- | :------ | :--------------------------------- |
| **clipIdx**           | String  | **제품과 연관된 클립의 고유 식별자**             |
| **linkUrl**           | String  | **제품에 접근할 수 있는 URL**               |
| **externalProductId** | String? | **외부 시스템에서의 제품 고유 식별자 (nullable)** |
| **productId**         | Int     | **제품의 고유 식별자**                     |

<br />

### clickCartProduct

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

<br />

### clickChannel

* 클립 플레이어 내 채널 클릭 시 콜백

| Field          | Type   | Description |
| :------------- | :----- | :---------- |
| **channelUrl** | String | **채널 URL**  |

<br />

### onError

onError 콜백을 통해 에러 정보를 확인하고, 사용자 안내 또는 로그 처리를 수행할 수 있습니다.

* **SauceErrorInfo**

| Field            | Type    | Description              |
| :--------------- | :------ | :----------------------- |
| **errorType**    | String? | **에러의 타입 (nullable)**    |
| **errorCode**    | String? | **에러의 코드 (nullable)**    |
| **errorDetails** | String? | **에러의 상세 정보 (nullable)** |
