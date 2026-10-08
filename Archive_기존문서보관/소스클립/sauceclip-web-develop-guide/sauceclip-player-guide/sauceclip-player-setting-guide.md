---
title: 소스클립 연동 가이드
excerpt: ''
deprecated: false
hidden: true
link:
  url: https://docs.sauce.im/docs/sauceclip-player-web
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
연동 방법은 **링크 이동 방식**,**라이브러리 연동 방식**,  **iframe 연동 방식**, **Webview 연동 방식**을 사용하는 방법으로 구분됩니다.

<Callout icon="📘" theme="info">
  앱에서 연동하는 경우에는 반드시 **Webview 연동 방식**으로 연동해주세요.
</Callout>

# 컨피그 설정

[모비두 담당자](https://pf.kakao.com/_CKxeSG)에게 문의하여 설정할 수 있으며, 컨피그 항목에 대한 설문 항목을 공유 받을 수 있습니다.

# 링크 이동 방식

직접 플레이어 링크로 이동하는 경우, 이동할 URL에 다음 형식의 값을 지정합니다.

```
https://player.sauceclip.com/player?clipId={{소스클립ID}}&partnerUniqueId={{파트너ID}}
```

<Callout icon="📘" theme="info">
  * 소스클립ID에는 [클립 목록 조회 API](https://docs.sauce.im/reference/%ED%81%B4%EB%A6%BD-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C-v2) 를 통해서나 어드민에서 등록한 클립ID를 입력해 주세요.\* 파트너ID에는 [계정 정보 가져오기 API](https://docs.sauce.im/reference/%EA%B3%84%EC%A0%95-%EC%A0%95%EB%B3%B4-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)를 통해서 확인한 파트너ID를 입력해 주세요.
</Callout>

# 라이브러리 연동 방식

#### **STEP 1.** 페이지 내 적용하려는 위치에 다음과 같은 코드를 추가합니다.

```html
<!doctype html>
<html lang="ko">
  <head>
    <meta charset="utf-8" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=0"
    />
    <script src="https://player.sauceclip.com/static/js/SauceClipPlayerLib.js"></script>
        //(스테이지 환경 사용시 stage.player.sauceclip... 로 변경하시면 됩니다.)
  </head>
  <body>
    <div id="root"></div>
    <script>
      window.addEventListener('load', () => {
        // 파트너 ID와 클립 ID를 입력해주세요
        window.SauceClipPlayerLib.setInit({
          partnerUniqueId: '파트너ID',
          clipId: '클립ID',
          elementId: 'root'
        });
        window.SauceClipPlayerLib.load();
      });
    </script>
  </body>
</html>
```

<Callout icon="📘" theme="info">
  ### 라이브러리 연동 방식에 대해 더 자세한 사항은 [소스클립 라이브러리 정의](https://docs.sauce.im/docs/sauceclip-library) 를 참고해주세요.
</Callout>

# iframe 연동 방식

#### **STEP 1.** 페이지 내 적용하려는 위치에 플레이어 링크를 연결한 iframe태그를 다음과 같이 추가합니다.

* 외부 유입 코드를 사용하지 않는 경우

```Text html
<iframe src="https://player.sauceclip.com/player?clipId={{소스클립ID}}&partnerUniqueId={{파트너ID}}"</iframe>
```

* 외부 유입 코드를 사용하는 경우, 적용하려는 페이지 URL의 쿼리스트링에 존재하는 fc의 값을 추가해주세요.

```Text html
<iframe src="https://player.sauceclip.com/player?clipId={{소스클립ID}}&partnerUniqueId={{파트너ID}}&fc={{fc값}}"></iframe>
```

#### **STEP 2.** window 객체에 message이벤트 핸들러를 구현하여 브릿지를 연동합니다.

```
window.addEventListener(
    "message",
    function(event) {
        console.log(event.data);
    }, false
);
```

<Callout icon="📘" theme="info">
  * 브릿지의 페이로드는 JSON형식의 객체가 문자열로 변환되어 제공됩니다.\* 전달되는 데이터의 브릿지명과 페이로드는 '3. 브릿지' 항목을 참고해주세요.
</Callout>

# Webview 연동 방식

앱에서 웹뷰를 사용하여 연동하는 경우, 특정 동작들에 대해서 브릿지를 구현하여 연동하는 방식입니다.

링크 이동과 관련된 동작들은 반드시 브릿지 구현이 필요합니다.

## Android

안드로이드의 경우 "sauceclip" 이름을 가진 브릿지 중 해당 브릿지가 있는 경우 메시지를 전달하게 되며, 기본 동작은 취소됩니다.

```Text Example (Kotlin)
import android.os.Handler
import android.webkit.JavascriptInterface
import android.widget.Toast
 
class AndroidBridge(private val activity: MainActivity) {
    private val handler = Handler()
 
    @JavascriptInterface
    fun sauceclipEnter() {
        handler.post {
            Toast.makeText(activity, "sauceclipEnter", Toast.LENGTH_SHORT).show()
        }
    }
 
    @JavascriptInterface
    fun sauceclipMoveExit() {
        handler.post {
            Toast.makeText(activity, "sauceclipMoveExit", Toast.LENGTH_SHORT).show()
        }
    }
 
    @JavascriptInterface
    fun sauceclipMoveProduct(message: String) {
        handler.post {
            Toast.makeText(activity, "sauceclipMoveProduct \\n $message", Toast.LENGTH_SHORT).show()
        }
    }

    @JavascriptInterface
    fun sauceclipAddCart(message: String) {
        handler.post {
            Toast.makeText(activity, "sauceclipAddCart \\n $message", Toast.LENGTH_SHORT).show()
        }
    }

    @JavascriptInterface
    fun sauceclipMoveCart() {
        handler.post {
            Toast.makeText(activity, "sauceclipMoveCart", Toast.LENGTH_SHORT).show()
        }
    }
 
    @JavascriptInterface
    fun sauceclipOnShare(message: String) {
        handler.post {
            Toast.makeText(activity, "sauceclipOnShare \\n $message", Toast.LENGTH_SHORT).show()
        }
    }

    @JavascriptInterface
    fun sauceclipPlayerError(message: String) {
        handler.post {
            Toast.makeText(activity, "sauceclipPlayerError \\n $message", Toast.LENGTH_SHORT).show()
        }
    }
 
}
```

<Callout icon="📘" theme="info">
  Android Webview에서 재생 아이콘 표시 없이 영상이 재생되는 것을 원하실 경우에는 아래 코드를 활용해주세요. (해당 가이드는 파트너사 AOS앱 개발팀에서 진행)

  * override fun getDefaultVideoPoster(): Bitmap? \{ return Bitmap.createBitmap(10,10, Bitmap.Config.ARGB_8888) \}
</Callout>

## iOS

```Text Example (Swift)
extension ViewController: WKScriptMessageHandler {
    func userContentController(_ userContentController: WKUserContentController,
                                    didReceive message: WKScriptMessage) {
        switch (message.name) {
            case "sauceclipEnter":
                print("sauceclipEnter")
                break
 
            case "sauceclipMoveExit":
                print("sauceclipMoveExit")
                break
 
            case "sauceclipMoveProduct":
                print("sauceclipMoveProduct")
                print(message.body)
                break
            
            case "sauceclipAddCart":
                print("sauceclipAddCart")
                print(message.body)
                break

            case "sauceclipMoveCart":
                print("sauceclipMoveCart")
                break

            case "sauceclipOnShare":
                print("sauceclipOnShare")
                print(message.body)
                break

            case "sauceclipPlayerError":
                print("sauceclipPlayerError")
                print(message.body)
                break
 
            default:
                print("message.name \\(message.name) not handled.")
        }
    }
}
```

<Callout icon="📘" theme="info">
  iOS X 이상의 기기에서 플레이어 화면 잘림 현상을 방지하기 위해 SafeArea 영역 설정을 필히 진행해 주시기 바랍니다.
</Callout>

Webview 연동 방식에서 확인되는 브릿지 내부 값에 대해서 확인은 아래의 링크를 확인해주세요

[소스클립 브릿지 정의](https://docs.sauce.im/docs/sauceclip-payload-guide)
