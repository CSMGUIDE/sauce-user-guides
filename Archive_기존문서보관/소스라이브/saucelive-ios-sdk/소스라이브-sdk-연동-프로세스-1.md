---
title: 소스라이브 SDK 연동 프로세스
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
# 플레이어 화면 구성

```Text xml
 <com.mobidoo.saucelive.SauceLiveView
    android:id="@+id/sauceView"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />

```

```Text Kotlin
...
sauceview = findViewById(R.id.sauceView)
...
```

# 방송연동 SDK

##### 방송 id 속성을 구성합니다.

```Text Kotlin
sauceView.setBroadcastId("your broadcast id")
```

##### (Optional) 사용자 연동을 위한 token 속성을 구성합니다.

```Text Kotlin
sauceView.setUserAccessToken("your user token")
```

##### view의 속성을 구성한뒤 load() 함수를 호출하여 플레이어를 로드합니다.

```Text Kotlin
sauceView.load()
```

# 결제 트래킹 연동

#### 결제 트래킹 등록

```Text Kotlin
sauceView.createPaymentTracker(params...)
```

#### 결제 트래킹 복수 등록

```Text Kotlin
sauceView.createPaymentListTracker(params...)
```

#### 결제 트래킹 수정

```Text Kotlin
sauceView.updatePaymentTracker(params...)
```

#### 결제 트래킹 삭제

```Text Kotlin
sauceView.deletePaymentTracker(params...)
```
