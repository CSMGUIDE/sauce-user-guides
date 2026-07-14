---
title: 쇼룸 연동
deprecated: false
hidden: true
metadata:
  robots: index
---
쇼룸을 특정 영역에 로드하고, 사용자 이벤트 및 알림 기능을 연동하는 방법을 안내합니다.

<Callout icon="📘" theme="info">
  쇼룸은 **전체 화면을 강제하지 않고**, 고객사가 지정한 **Fragment Container의 영역**에 맞춰 유연하게 로딩됩니다.
</Callout>

# 쇼룸 연결

## 쇼룸 표시 영역 설정

쇼룸은 Fragment 형태로 제공되므로, 표시할 영역을 위한 Container View(FrameLayout)를 먼저 생성해야 합니다.

쇼룸을 사용할 **Activity의 XML 파일**에, 쇼룸을 표시할 영역 크기에 맞게 **FrameLayout**을 생성합니다. (예시 코드의 fragment_container 참고)

<Callout icon="📘" theme="info">
  FrameLayout의 width, height 값은 고객사 화면 구성에 맞게 설정합니다. (예시 코드는 하단 고객사 영역 제외한 전체 영역에 쇼룸을 표시하는 구조)
</Callout>

<br />

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:id="@+id/root_view">
    <TextView
        android:layout_width="match_parent"
        android:layout_height="100dp"
        android:background="@color/color_ff2d55"
        android:text="헤더 영역"
        android:gravity="center"
        android:textSize="30dp"
        android:textStyle="bold"
        android:visibility="gone"/>

    <FrameLayout
        android:id="@+id/fragment_container"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"/>

    <TextView
        android:layout_width="match_parent"
        android:layout_height="50dp"
        android:background="@color/color_b3b3b3"
        android:text="고객사 영역"
        android:gravity="center"
        android:textSize="30dp"
        android:textColor="@color/white"
        android:textStyle="bold"/>
</LinearLayout>
```

<br />

## 쇼룸 로드

쇼룸을 **사용할 Actiivity Class** 에서 생성한 **쇼룸 Fragment** 영역에 쇼룸 Fragment를 로드하여 화면에 표시합니다.

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        supportFragmentManager.beginTransaction()
            .replace(R.id.fragment_container, SauceClient.getShowroomFragment())
            .commit()
    }
}
```

<br />

<br />

## 이벤트 리스너 등록

쇼룸에서 발생하는 사용자 액션(로그인 요청, 알림 설정, 콘텐츠 클릭 등)을 수신하기 위해 이벤트 리스너를 등록합니다.

```kotlin
SauceClient.setShowroomCallbackListener(this, object: ShowroomCallbackListener {
            override fun onShowroomLoginRequest() {
                // 로그인 요청 처리
                // TODO: 고객사 로그인 로직 구현
                println("로그인이 필요합니다")
            }

            override fun onLiveNotificationToggle(notificationInfo: SauceLiveNotificationInfo) {
                // 알림 설정 토글 처리
                // TODO: 고객사 알림 설정 로직 구현
                println("알림 설정 토글: ${notificationInfo.broadcastId}, 상태: ${notificationInfo.isEnabled}")
                
                // 예시: 알림 설정 성공 후 SDK에 결과 전달
                SauceClient.updateLiveNotificationState(
                    broadcastId = notificationInfo.broadcastId,
                    isEnabled = notificationInfo.isEnabled,
                    isSuccess = true // 실제로는 서버 응답에 따라 결정
                )
            }
            
            // 해당 함수 미선언 시 SauceSDK의 네이티브 라이브 플레이어로 실행
            override fun onClickLivePlayer(broadcastId: String) {

            }
            
            //해당 함수 미선언 시 SauceSDK의 네이티브 클립 플레이어로 실행
            override fun onClickClipPlayer(clipId: String, curationId: String?) {

            }

        })
```

<br />

* **SauceLiveNotificationInfo**

| Field                  | Type    | Description                     |
| :--------------------- | :------ | :------------------------------ |
| **broadcastId**        | String  | **방송 ID**  : 어드민 > 생성된 편성표에서 확인 |
| **broadcastUrl**       | String  | **방송 URL** : 어드민 > 생성된 편성표에서 확인 |
| **memberId**           | String  | **회원 ID**                       |
| **partnerUniqueId**    | String  | **파트너 ID**                      |
| **programmingStartDt** | String  | **방송 시작 시간(UTC)**               |
| **programmingEndDt**   | String  | **방송 종료 시간(UTC)**               |
| **isEnabled**          | Boolean | **알림 설정(true: 켜짐, false: 꺼짐)**  |

<br />

## 알림 설정 연동

쇼룸에서 알림 설정 변경 이벤트가 발생하면, 고객사 서버에서 알림 설정을 처리한 후 그 결과를 SDK에 전달하기 위해 사용하는 함수입니다.

* **updateLiveNotificationState(broadcastId: String, isEnabled: Boolean, isSuccess: Boolean)**

```kotlin
// 예시: 알림 설정 성공 후 SDK에 결과 전달
                SauceClient.updateLiveNotificationState(
                    broadcastId = notificationInfo.broadcastId,
                    isEnabled = notificationInfo.isEnabled,
                    isSuccess = true // 실제로는 서버 응답에 따라 결정
                )
```

| Params          | Type    | Description                                      |
| :-------------- | :------ | :----------------------------------------------- |
| **broadcastId** | String  | **라이브 방송 ID** 또는 **VOD ID** : 어드민 > 생성된 편성표에서 확인 |
| **isEnabled**   | Boolean | **알림 설정 상태 ( true: 켜짐, false: 꺼짐 )**             |
| **isSuccess**   | Boolean | **고객사 서버 설정 성공 여부**                              |
