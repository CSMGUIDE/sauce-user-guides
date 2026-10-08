---
title: 소스라이브 연동
deprecated: false
hidden: true
metadata:
  robots: index
next:
  pages:
    - slug: android-unified-sdk-sauceclip
      title: 소스클립 연동
      type: basic
---
소스라이브 플레이어를 실행하고, 사용자 이벤트를 처리하는 방법을 안내합니다.

# 라이브 플레이어 실행

```kotlin
SauceClient.startLivePlayer(
                    context = this@MainActivity,
                    broadcastId = etLiveId.text.toString(),
                    token = memberToken
                )
```

| Params          | Type    | Description                                                                                                                            |
| :-------------- | :------ | :------------------------------------------------------------------------------------------------------------------------------------- |
| **context**     | Context | 플레이어 실행에 필요한 Android Context로, 일반적으로 Activity를 전달합니다.                                                                                  |
| **broadcastId** | String  | **라이브 방송 ID** 또는 **VOD ID** (어드민 > 생성된 편성표에서 확인)                                                                                       |
| **token**       | String? | **회원 연동을 위한 Token** (선택 항목, 없으면 비회원 상태로 동작, [토큰 생성 가이드](https://docs.sauce.im/v2.0_260319/reference/jwt-token-%EC%83%9D%EC%84%B1)  참고) |

<br />

## 라이브 플레이어 UI 설정

<Callout icon="📘" theme="info">
  라이브 플레이어 UI(플레이어 영역 컬러, 로고, 좋아요 이미지 등)는 Config 기반으로 제어되며, 상세 설정은 별도 문의가 필요합니다.

  설정을 위해서는 [모비두 담당자](mailto:csm@mobidoo.co.kr) 또는 [카카오톡 채널](https://pf.kakao.com/_CKxeSG)로 문의해 주세요.
</Callout>

<br />

# 이벤트 리스너 등록

라이브 플레이어에서 발생하는 사용자 액션(로그인 요청, 쿠폰 다운로드, 장바구니 클릭 등)을 수신하기 위해 이벤트 리스너를 등록합니다.

```kotlin
SauceClient.setLivePlayerCallbackListener(object : LivePlayerCallbackListener {
            override fun onLoginRequest() {
            
            }
            
            override fun onCouponDownload(couponCode: String){
            
            }
        
            override fun onCouponCustom(couponData: String) {
            
            }
            override fun onCart(productId: String) {
            
            }

        })
```

## LivePlayerCallbackListener

* **onLoginRequest( )** : 채팅, 리워드 참여 등 회원 로그인이 필요한 상황에 로그인 팝업에서 버튼 클릭시 콜백 전달
* **onCouponDownload(couponCode: String)** : 라이브 진행 중 등록한 쿠폰의 Type이 Download일 때 등록한 쿠폰 코드 콜백으로 전달
* **onCouponCustom(couponData: String)** : 라이브 진행 중 등록한 쿠폰의 Type이 Custom일 때 등록한 쿠폰 데이터 콜백으로 전달
* **onCart(productId: String)** : 라이브 플레이어에서 상품 장바구니를 클릭 했을 때 상품ID를 콜백으로 전달
