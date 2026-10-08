---
title: 웹뷰 연동 시 소스라이브 PiP 설정
deprecated: false
hidden: true
metadata:
  robots: index
---
# PiP 깜빡임 제어 (Overlay)

> **적용 대상**: **PiP** 또는 **홈플로팅**을 이미 구현해 적용한 고객사

PiP 전환 애니메이션 과정에서 WebView가 깜빡이는 현상이 발생할 수 있습니다.

이 경우, 전환 전 화면을 캡처하여 이미지로 덮은 뒤, 전환 완료 후 제거하는 방식으로 깜빡임을 방지합니다.

<Callout icon="❗️" theme="error">
  해당 기능은 PiP 상태에서 주기적으로 화면 캡처를 사용하기 때문에 배터리 소모 증가 및 일부 단말에서 성능 저하가 발생할 수 있습니다.

  앱 환경에 따라 캡처 주기를 조절하시기 바랍니다.
</Callout>

<br />

***

## 전체 동작 흐름

PiP 전환 시 발생하는 깜빡임을 방지하기 위해, 진입/유지/복귀 단계에서 Overlay를 활용해 화면을 덮는 방식으로 처리합니다.

<Image align="center" src="https://files.readme.io/a1f78d4ca988061e4d9dc6919e1c3eb726940cb7f92dda6d0adeaeae994f7aff-.png" />

```
[전체화면]
    │
    ├─ 홈버튼 누름 → onUserLeaveHint() → enterPip()
    │       ├─ captureWebViewSnapshot 시작 (비동기)
    │       ├─ enterPictureInPictureMode() 즉시 호출
    │       └─ 캡처 완료 → showOverlay (애니메이션 중 깜빡임 커버)
    │
[PiP 소형 창]
    │   onPictureInPictureModeChanged(true)
    │       ├─ postDelayed(hideOverlay, 100ms)
    │       └─ 주기 캡처 시작 (500ms 간격)
    │
[PiP 확장 창 / 컨트롤 노출]
    │
    └─ 사용자가 확장 버튼 탭
            onPictureInPictureModeChanged(false)
                ├─ 주기 캡처 중지
                ├─ showOverlay(lastPipBitmap) (resize 애니메이션 커버)
                └─ postDelayed(hideOverlay, 100ms)

[전체화면 복귀]
```

<br />

## 설정 단계

### STEP 1. Manifest에 속성을 추가합니다.

기존 PiP 설정이 적용된 Activity에 `hardwareAccelerated`와 `resizeableActivity`를 추가하고, `configChanges`에 `density`를 추가합니다.

```xml
<activity
    android:name=".WebViewActivity"
    android:supportsPictureInPicture="true"
    android:hardwareAccelerated="true"
    android:resizeableActivity="true"
    android:configChanges="screenSize|smallestScreenSize|screenLayout|orientation|density">
</activity>
```

| 추가 속성                 | 이유                        |
| --------------------- | ------------------------- |
| `hardwareAccelerated` | PixelCopy 캡처 API 사용 필수 조건 |
| `resizeableActivity`  | PiP 창 크기 조정 지원            |
| `density`             | 해상도 변화 시 Activity 재시작 방지  |

***

### STEP 2. 레이아웃에 Overlay용 ImageView를 추가합니다.

WebView 위에 동일한 크기로 겹쳐 배치합니다. 평소에는 `gone` 상태로 둡니다.

```xml
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <!-- 기존 WebView -->
    <WebView
        android:id="@+id/webView"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

    <!-- 추가: PiP 전환 깜빡임을 가리는 Overlay -->
    <ImageView
        android:id="@+id/pipSnapshotView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:scaleType="fitXY"
        android:visibility="gone" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

***

<br />

### STEP 3. 내부 구현 코드를 추가합니다.

PiP Overlay 동작에 필요한 주요 함수, 아래 코드를 `WebViewActivity`에 추가합니다.

* **`buildPipParams()`** — PiP 파라미터 구성

```kotlin
private fun buildPipParams(): PictureInPictureParams? {
    if (Build.VERSION.SDK_INT < Build.VERSION_CODES.O) return null

    val rect = Rect()
    binding.webView.getGlobalVisibleRect(rect)
    if (rect.width() <= 0 || rect.height() <= 0) return null

    return PictureInPictureParams.Builder().apply {
        setAspectRatio(Rational(rect.width(), rect.height()))
        setSourceRectHint(rect)
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            setSeamlessResizeEnabled(false)
        }
    }.build()
}
```

* **`captureWebViewSnapshot()`** — PixelCopy 기반 화면 캡처

```kotlin
private fun captureWebViewSnapshot(onCaptured: (Bitmap?) -> Unit) {
    if (Build.VERSION.SDK_INT < Build.VERSION_CODES.O) {
        onCaptured(null)
        return
    }

    val webView = binding.webView
    val location = IntArray(2)
    webView.getLocationInWindow(location)

    val rect = Rect(
        location[0], location[1],
        location[0] + webView.width,
        location[1] + webView.height
    )

    if (rect.width() <= 0 || rect.height() <= 0) {
        onCaptured(null)
        return
    }

    val bitmap = Bitmap.createBitmap(rect.width(), rect.height(), Bitmap.Config.ARGB_8888)
    try {
        PixelCopy.request(window, rect, bitmap, { result ->
            if (result == PixelCopy.SUCCESS) onCaptured(bitmap)
            else { bitmap.recycle(); onCaptured(null) }
        }, Handler(Looper.getMainLooper()))
    } catch (_: IllegalArgumentException) {
        bitmap.recycle()
        onCaptured(null)
    }
}
```

* **`showOverlay()` / `hideOverlay()`** — Overlay 표시/숨김

```kotlin
private fun showOverlay(bitmap: Bitmap) {
    binding.pipSnapshotView.setImageBitmap(bitmap)
    binding.pipSnapshotView.visibility = View.VISIBLE
    binding.pipSnapshotView.bringToFront()
}

private fun hideOverlay() {
    binding.pipSnapshotView.visibility = View.GONE
    binding.pipSnapshotView.setImageDrawable(null)
}
```

***

### STEP 4. 상수 및 필드를 선언합니다.

```kotlin
companion object {
    // PiP 전환 애니메이션을 가리는 Overlay 유지 시간 (기기별 차이가 있을 경우 조정)
    private const val PIP_ENTRY_OVERLAY_HIDE_DELAY_MS = 100L
    private const val PIP_EXIT_OVERLAY_HIDE_DELAY_MS  = 100L

    // PiP 중 exit Overlay용 프레임 갱신 주기 (값이 작을수록 최신 프레임, 배터리 소모 증가)
    private const val PIP_CAPTURE_INTERVAL_MS = 500L
}

// PiP 종료 후 전체 화면으로 복귀할 때 Overlay에 사용할 마지막 캡처 프레임
private var lastPipBitmap: Bitmap? = null

// PiP 중 주기적으로 프레임을 캡처하여 lastPipBitmap 갱신
private val pipCaptureHandler = Handler(Looper.getMainLooper())
private val pipCaptureRunnable = object : Runnable {
    override fun run() {
        if (!isInPictureInPictureMode) return
        captureWebViewSnapshot { bitmap ->
            lastPipBitmap?.recycle()
            lastPipBitmap = bitmap
        }
        pipCaptureHandler.postDelayed(this, PIP_CAPTURE_INTERVAL_MS)
    }
}
```

***

### STEP 5. PiP 진입 호출을 `enterPip()`으로 교체합니다.

기존에 `enterPictureInPictureMode()`를 직접 호출하던 부분을 아래 `enterPip()` 함수로 교체합니다.  
캡처 → Overlay 표시 → PiP 진입 순서로 처리하여 전환 애니메이션 중 발생하는 화면 깜빡임을 최소화합니다.

```kotlin
fun enterPip() {
    if (Build.VERSION.SDK_INT < Build.VERSION_CODES.O) return

    // 캡처 비동기 시작 — 완료 시 Overlay 표시
    captureWebViewSnapshot { bitmap ->
        if (bitmap != null) {
            lastPipBitmap?.recycle()
            lastPipBitmap = bitmap
            showOverlay(bitmap)
        }
    }
    // PiP 진입은 캡처 완료를 기다리지 않고 즉시 호출
    buildPipParams()?.let { enterPictureInPictureMode(it) }
}
```

* **PiP 구현을 적용한 고객사인 경우** — `sauceflexPictureInPicture` 콜백 내 교체 필요

```kotlin
@JavascriptInterface
fun sauceflexPictureInPicture(payload: String?) {
    activity.runOnUiThread {
        enterPip() // 기존 enterPictureInPictureMode(pipBuilder.build()) 대체
    }
}
```

* **홈플로팅 구현을 적용한 고객사인 경우** — `onPageFinished` 내 교체 필요

```kotlin
override fun onPageFinished(view: WebView?, url: String?) {
    super.onPageFinished(view, url)
    if (isHomeFloating) {
        enterPip() // 기존 enterPictureInPictureMode(pipBuilder.build()) 대체
    }
}
```

***

### STEP 6. 홈 버튼으로 PiP 전환 시 처리를 추가합니다.

사용자가 홈 버튼을 눌러 앱을 백그라운드로 전환하는 경우에도 Overlay가 적용되도록 `onUserLeaveHint()`를 추가합니다.

```kotlin
override fun onUserLeaveHint() {
    super.onUserLeaveHint()
    enterPip()
}
```

***

### STEP 7. `onPictureInPictureModeChanged()`에 Overlay 처리를 추가합니다.

기존 UI 제어 코드에 다음 처리를 추가합니다.

* Overlay 표시 및 제거
* PiP 상태에서의 주기적 화면 캡처

```kotlin
override fun onPictureInPictureModeChanged(
    isInPictureInPictureMode: Boolean,
    newConfig: Configuration
) {
    super.onPictureInPictureModeChanged(isInPictureInPictureMode, newConfig)

    if (isInPictureInPictureMode) {
        // 기존: 전체화면 플레이어 UI 숨김
        binding.webView.evaluateJavascript("dispatchEvent(window.sauceflexPictureInPictureOn);") {}

        // 추가: entry Overlay 제거 및 주기 캡처 시작
        binding.pipSnapshotView.postDelayed({ hideOverlay() }, PIP_ENTRY_OVERLAY_HIDE_DELAY_MS)
        pipCaptureHandler.post(pipCaptureRunnable)
    } else {
        // 기존: 전체화면 플레이어 UI 복원
        binding.webView.evaluateJavascript("dispatchEvent(window.sauceflexPictureInPictureOff);") {}

        // 추가: 주기 캡처 중지 및 exit Overlay 표시 후 제거
        pipCaptureHandler.removeCallbacks(pipCaptureRunnable)
        lastPipBitmap?.let { showOverlay(it) }
        binding.pipSnapshotView.postDelayed({ hideOverlay() }, PIP_EXIT_OVERLAY_HIDE_DELAY_MS)
    }
}
```

***

### STEP 8. `onDestroy()`에 리소스 정리를 추가합니다.

```kotlin
override fun onDestroy() {
    super.onDestroy()
    pipCaptureHandler.removeCallbacks(pipCaptureRunnable)  // 추가
    lastPipBitmap?.recycle()                               // 추가
    lastPipBitmap = null                                   // 추가
    binding.webView.destroy()
}
```

<br />
