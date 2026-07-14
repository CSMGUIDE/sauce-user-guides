---
title: Web + Mobile 통신 가이드 (Bridge)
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
웹과 모바일의 "Bridge(브릿지)"는 특히 하이브리드 앱이나 네이티브 모듈을 포함한 웹 애플리케이션에서 웹 콘텐츠와 네이티브 코드 사이의 통신을 도와주는 연결 코드를 지칭합니다.

이러한 Bridge를 사용하면 웹 기술로 작성된 코드가 모바일 기기의 네이티브 기능, 예를 들면 카메라, GPS, 파일 시스템 등에 접근하거나 이를 조작할 수 있게 됩니다. 이를 통해 웹 기술을 활용하여 플랫폼 간 코드 재사용성을 높이면서 네이티브와 같은 성능과 사용자 경험을 제공하는 앱을 구축할 수 있습니다.

***

# 1. iOS Bridge 설정

## 프로젝트 설정

**STEP 1. Xcode**에서 새로운 프로젝트를 생성합니다.

**STEP 2.** WKWebView를 생성합니다.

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

`ViewController.swift`에서 `WKWebView`를 설정하여 웹 페이지를 로드하고 JavaScript와의 통신을 준비합니다.

```Text Swift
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
    
    func userContentController(_ userContentController: WKUserContentController, didReceive message: WKScriptMessage) {
        if message.name == "bridge", let messageBody = message.body as? String {
            print("Received message from web: \(messageBody)")
            // 필요한 작업 수행
        }
    }
}
```

***

# 2. Android Bridge 설정

## 프로젝트 설정

**STEP 1.** Android Studio를 사용하여 새로운 프로젝트를 생성합니다

**STEP 2.** AndroidManifest.xml에 Bridge사용을 위한 권한을 추가합니다.

```Text xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

```

**STEP 3.** `activity_main.xml`에 `WebView`를 추가합니다.

```Text xml
 <WebView
    android:id="@+id/webview"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />

```

## 웹페이지 생성

프로젝트의 `assets` 폴더에 `index.html` 파일을 생성합니다.

```Text html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>JS Bridge Example</title>
    </head>
    <body>

        <button onclick="sendMessageToAndroid()">Send Message to Android</button>

        <script>
            function sendMessageToAndroid() {
                AndroidBridge.showMessage("Hello from Web!");
            }
        </script>

    </body>
</html>

```

## `WebView` 설정

`MainActivity.java` 또는 `MainActivity.kt`에서 WebView를 설정합니다.

```Text Java
class MainActivity extends AppCompatActivity {

    private WebView webView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        webView = findViewById(R.id.webview);

        // JavaScript 활성화
        webView.getSettings().setJavaScriptEnabled(true);

        // JavaScript 인터페이스 추가
        webView.addJavascriptInterface(new WebAppInterface(this), "sauceclip");

        // Asset 폴더의 HTML 파일 로드
        webView.loadUrl("file:///android_asset/index.html");
    }

    public class WebAppInterface {
        Context mContext;

        WebAppInterface(Context c) {
            mContext = c;
        }

        @JavascriptInterface
        public void showMessage(String message) {
             // 처리 코드를 여기에 추가
        }
    }
}

```

```Text Kotlin
MainActivity : AppCompatActivity() {

    private lateinit var webView: WebView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        webView = findViewById(R.id.webview)

        // JavaScript 활성화
        webView.settings.javaScriptEnabled = true

        // JavaScript 인터페이스 추가
        webView.addJavascriptInterface(WebAppInterface(this), "sauceclip")

        // Asset 폴더의 HTML 파일 로드
        webView.loadUrl("file:///android_asset/index.html")
    }

    class WebAppInterface(private val mContext: Context) {

        @JavascriptInterface
        fun showMessage(message: String) {
             // 처리 코드를 여기에 추가
        }
    }
}

```

***

# 3. Player Bridge 연동 가이드 (웹 → 앱 통신)

기본 가이드대로 코딩 후 플랫폼 별로 코드를 추가하여 적용해 주세요.

## 플레이어 Bridge 추가

### iOS

```Text Swift
...
let contentController = WKUserContentController()
contentController.add(self, name: "sauceclipEnter")
contentController.add(self, name: "sauceclipMoveExit")
contentController.add(self, name: "sauceclipMoveLogin")
contentController.add(self, name: "sauceclipOnShare")
contentController.add(self, name: "sauceclipMoveProduct")
contentController.add(self, name: "sauceclipMoveCart")
...
```

### Android

```Text Java
...
webView.addJavascriptInterface(new WebAppInterface(this), "sauceclip");
...
```

```Text Kotlin
...
webView.addJavascriptInterface(WebAppInterface(this), "sauceclip")
...
```

## 통신 되는 Bridge 기능 추가

### iOS

```Text Swift
extension ViewController: WKScriptMessageHandler {
    func userContentController(_ userContentController: WKUserContentController,
                                    didReceive message: WKScriptMessage) {
        switch (message.name) {
            case "sauceclipEnter":   // 클립 입장 시
                print("sauceclipEnter")
                break
 
            case "sauceclipMoveExit":   // 클립 종료 버튼 클릭 시
                print("sauceclipMoveExit")
                break
 
            case "sauceclipMoveLogin":   // 로그인 버튼 클릭 시
                print("sauceclipMoveLogin")
                break
 
            case "sauceclipMoveProduct":   //상품 클릭 시
                print("sauceclipMoveProduct")
                print(message.body)
                break
 
            case "sauceclipOnShare":   // 공유 버튼 클릭 시
                print("sauceclipOnShare")
                print(message.body)
                break
 
            case "sauceclipMoveCart":   // 장바구니 클릭 시
                print("sauceclipMoveCart")
                print(message.body)
                break
 
            default:
                print("message.name \\(message.name) not handled.")
        }
    }
}
```

### Android

```Text Java
public class AndroidBridge {
    private final Context context;
    private final Handler handler = new Handler();

    public AndroidBridge(Context context) {
        this.context = context;
    }

    // 클립 입장 시
    @JavascriptInterface
    public void sauceclipEnter() {
        handler.post(new Runnable() {
            @Override
            public void run() {
                 // 처리 코드를 여기에 추가
            }
        });
    }

    // 클립 종료 버튼 클릭 시
    @JavascriptInterface
    public void sauceclipMoveExit() {
        handler.post(new Runnable() {
            @Override
            public void run() {
                 // 처리 코드를 여기에 추가
            }
        });
    }

    // 로그인 버튼 클릭 시
    @JavascriptInterface
    public void sauceclipMoveLogin() {
        handler.post(new Runnable() {
            @Override
            public void run() {
                 // 처리 코드를 여기에 추가
            }
        });
    }

    // 상품 클릭 시
    @JavascriptInterface
    public void sauceclipMoveProduct(String message) {
        final String finalMessage = message;
        handler.post(new Runnable() {
            @Override
            public void run() {
                 // 처리 코드를 여기에 추가
            }
        });
    }

    // 공유 버튼 클릭 시
    @JavascriptInterface
    public void sauceclipOnShare(String message) {
        final String finalMessage = message;
        handler.post(new Runnable() {
            @Override
            public void run() {
                 // 처리 코드를 여기에 추가
            }
        });
    }

    
    // 장바구니 클릭 시
    @JavascriptInterface
    public void sauceclipMoveCart(String message) {
        final String finalMessage = message;
        handler.post(new Runnable() {
            @Override
            public void run() {
                 // 처리 코드를 여기에 추가
            }
        });
    }
}
```

```Text Kotlin
class AndroidBridge(private val context: Context) {
    private val handler = Handler()
  
    @JavascriptInterface   // 클립 입장 시
    fun sauceclipEnter() {
        handler.post {
             // 처리 코드를 여기에 추가
        }
    }
  
    @JavascriptInterface   // 클립 종료 버튼 클릭 시
    fun sauceclipMoveExit() {
        handler.post {
             // 처리 코드를 여기에 추가
        }
    }
  
    @JavascriptInterface   // 로그인 버튼 클릭 시
    fun sauceclipMoveLogin() {
        handler.post {
             // 처리 코드를 여기에 추가
        }
    }
  
    @JavascriptInterface   // 상품 클릭 시
    fun sauceclipMoveProduct(message: String) {
        handler.post {
             // 처리 코드를 여기에 추가
        }
    }
  
    @JavascriptInterface   // 공유 버튼 클릭 시
    fun sauceclipOnShare(message: String) {
        handler.post {
             // 처리 코드를 여기에 추가
        }
    }
  
   @JavascriptInterface   // 장바구니 클릭 시
   fun sauceclipMoveCart (message: String) {
       handler.post {
            // 처리 코드를 여기에 추가
       }
    }
}
```
