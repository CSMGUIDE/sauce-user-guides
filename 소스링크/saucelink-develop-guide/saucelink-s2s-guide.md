---
title: S2S 연동 가이드
excerpt: 파트너사 서버에서 소스링크로 주문 데이터를 직접 전송하는 S2S 연동 방법을 안내합니다.
deprecated: false
hidden: true
metadata:
  robots: index
---
이 가이드는 파트너사 서버에서 소스링크로 주문·취소 데이터를 직접 전송하는 **S2S(Server-to-Server) 연동** 방법을 안내합니다.

<br />

<Callout icon="📘" theme="info">
  ### 연동을 시작하기 전에

  - 소스링크 파트너 계약이 완료되어 있어야 합니다.
  - [모비두 담당자](mailto:csm_sol@mobidoo.co.kr)에게 **파트너 고유 ID(partnerUniqueId)** 와 **서버 토큰(serverToken)** 을 발급받습니다.
</Callout>

<br />

<Callout icon="🚧" theme="warn">
  ### 적용 대상

  이 가이드는 **소스링크 웹 SDK를 직접 설치한 파트너사**를 대상으로 하며, 파트너사 웹사이트에 [웹 SDK](https://docs.sauce.im/docs/saucelink-web-sdk)가 이미 설치되어 있어야 합니다.

  **웹빌더 플랫폼을 사용하는 파트너사**에는 플랫폼별 전용 연동 방식이 적용됩니다. 자세한 내용은 [외부 연동 가이드](https://docs.sauce.im/docs/saucelink-integration-guide)를 참고합니다.
</Callout>

<br />

***

# 1. S2S 연동 개요

## S2S 연동이 필요한 이유

소스링크는 웹 SDK를 통해 브라우저에서 주문 데이터를 수집합니다. 하지만 브라우저 환경에서는 아래와 같은 이유로 데이터가 수집되지 않을 수 있습니다.

| 상황              | 내용                                              |
| :-------------- | :---------------------------------------------- |
| **구매 완료 후 이탈**  | 주문 완료 후 SDK가 데이터를 전송하기 전에 방문자가 페이지를 닫는 경우       |
| **광고 차단 프로그램**  | 방문자가 광고·추적 차단 확장 프로그램을 사용해 SDK 스크립트가 실행되지 않는 경우 |
| **브라우저의 추적 제한** | Safari 등 일부 브라우저가 추적 정보 저장 기간이 제한되는 경우          |
| **네트워크 오류**     | 일시적인 통신 장애로 데이터 전송이 실패하는 경우                     |
| **스크립트 실행 오류**  | 다른 스크립트와의 충돌 등으로 SDK가 정상 동작하지 않는 경우             |

<br />

S2S 연동은 **브라우저를 거치지 않고 파트너사 서버에서 소스링크 서버로 직접** 데이터를 전송합니다.

따라서, 브라우저 환경으로 인해 발생할 수 있는 주문 데이터 누락을 방지할 수 있습니다.

## 웹 SDK와 S2S를 함께 사용하는 이유

S2S 연동은 웹 SDK를 대체하는 것이 아니라, 웹 SDK와 함께 사용하는 이중 수집 방식입니다.

```
방문자 주문 완료
   ├─ ① 웹 SDK(브라우저) ──→ 소스링크
   └─ ② S2S(파트너사 서버) ─→ 소스링크
                                 │
                         동일 주문은 1건으로 집계
```

두 경로 중 하나를 통해 주문 데이터가 수신되어도 주문이 집계됩니다.

두 경로에서 동일한 주문이 수신된 경우 소스링크가 `order_id`를 기준으로 **중복 데이터를 제거하여 1건으로 집계**합니다.

<br />

<Callout icon="✅" theme="okay">
  ### 중복 전송된 주문은 자동으로 제거됩니다.

  웹 SDK와 S2S에서 동일한 주문을 전송하거나, 재시도로 같은 주문을 여러 번 전송해도 중복 집계되지 않습니다.

  주문 데이터 누락을 방지하기 위해 **웹 SDK와 S2S를 통한 주문 데이터를 모두 전송하는 것을 권장**합니다.
</Callout>

<br />

## 연동 후 달라지는 점

- 방문자의 브라우저 환경과 관계없이 주문 데이터를 안정적으로 집계할 수 있습니다.
- 주문 취소 데이터가 정확히 반영되어 정산 정확도를 높일 수 있습니다.
- 실제 결제 일시(`event_date`)를 함께 전송하여 주문 발생 시점을 정확하게 기록할 수 있습니다.

<br />

***

# 2. 전체 흐름

데이터의 전체 흐름은 다음과 같습니다.

```
① 방문자가 크리에이터 링크 클릭
        ↓
② 파트너사 쇼핑몰 랜딩
   웹 SDK가 소스링크 코드를 쿠키에 저장
   파트너사 서버도 쿠키에 저장            ← STEP 1 (권장)
        ↓
③ 방문자가 결제 완료
        ↓
④ 파트너사 서버가 쿠키에서 소스링크 코드를 읽어
   소스링크로 주문 데이터 전송            ← STEP 2 ~ 4
        ↓
⑤ 소스링크가 웹 SDK 데이터와 대조해 중복 제거
        ↓
⑥ 크리에이터 실적 집계 및 정산
```

<br />

***

# 3. 구현하기

파트너사에서 구현할 내용은 다음과 같습니다. 상세 단계 내용은 다음에서 확인하세요.

| 단계     | 내용                     | 구현 위치     | 필수 여부  |
| :----- | :--------------------- | :-------- | :----- |
| STEP 1 | 랜딩 페이지에서 클릭 정보를 쿠키로 저장 | 랜딩 페이지 서버 | 권장     |
| STEP 2 | 쿠키에서 소스링크 코드 읽기        | 주문 처리 서버  | **필수** |
| STEP 3 | 주문·취소 데이터 전송           | 주문 처리 서버  | **필수** |
| STEP 4 | 응답 처리 및 재시도            | 주문 처리 서버  | **필수** |

<br />

## STEP 1. 랜딩 페이지에서 클릭 정보를 쿠키로 저장하기

크리에이터 링크로 접속한 방문자의 랜딩 페이지에서, URL의 `sLink`·`sClickId` 파라미터를 읽어 쿠키로 저장합니다.

<Callout icon="📘" theme="info">
  ### 웹 SDK로 수집되지 않는 클릭 정보를 보완하려면 STEP1 적용을 권장합니다.

  웹 SDK가 클릭 정보를 쿠키에 저장하므로 STEP 1을 생략하고 STEP 2부터 구현해도 S2S 연동은 정상 동작합니다.

  다만 광고 차단 프로그램이나 브라우저의 추적 제한으로 **웹 SDK가 실행되지 않으면 클릭 정보 자체가 저장되지 않아, S2S로 전송할 값도 없습니다.** 이 경우는 파트너사 서버가 클릭 정보를 직접 저장해야만 회수할 수 있습니다.

  따라서, **STEP 1** 과정은 선택 사항이지만 **적용을 강력하게 권장**합니다.
</Callout>

<br />

### 이 단계가 필요한 이유

STEP 2에서 읽는 쿠키는 웹 SDK가 저장한 값입니다. 웹 SDK는 브라우저에서 실행되므로 다음 상황에서는 동작하지 않습니다.

| 유실 상황                      | 웹 SDK 쿠키만 사용<br />(기본 S2S 적용) | 클릭 정보 직접 저장 <br />(STEP 1 적용) |
| :------------------------- | :---------------------------- | :---------------------------- |
| 구매 완료 후 이탈·페이지 종료          | 회수 가능                         | 회수 가능                         |
| 네트워크 오류                    | 회수 가능                         | 회수 가능                         |
| **광고 차단 프로그램으로 웹 SDK 미실행** | 회수 불가                         | **회수 가능**                     |
| **브라우저의 추적 정보 저장 기간 제한**   | 회수 불가                         | **회수 가능**                     |

브라우저는 **JavaScript로 저장한 쿠키**와 **서버가 응답 헤더로 저장한 쿠키**를 다르게 취급합니다. 서버가 저장한 쿠키는 **브라우저의 추적 정보 저장 기간 제한과 광고 차단 프로그램의 영향을 받지 않습니다.**

<br />

<Callout icon="📘" theme="info">
  ### 브라우저의 추적 정보 저장 기간 제한이란

  Safari는 **ITP(Intelligent Tracking Prevention, 지능형 추적 방지)** 기능을 통해 JavaScript로 저장한 쿠키의 유지 기간을 **최대 7일로 제한**합니다. 다른 사이트를 거쳐 유입된 경우에는 **24시간**까지 줄어듭니다. 일부 브라우저도 유사한 제한을 적용합니다.

  웹 SDK는 JavaScript로 쿠키를 저장하므로 이 제한을 받습니다. 반면 **서버가&#x20;**`Set-Cookie`**&#x20;응답 헤더로 저장한 쿠키는 제한 대상이 아니며, 지정한&#x20;**`Max-Age`**가 그대로 적용됩니다.**

  이 제한은 브라우저가 적용하는 것으로, 파트너사에서 설정하는 `Max-Age`와는 별개입니다.
</Callout>

<br />

### 동작 방식

```
① 방문자가 크리에이터 링크 클릭
        ↓
② 소스링크가 파트너사 랜딩 페이지로 이동시킵니다
   GET /products/12345?sLink=c359...-mobidoo&sClickId=260816051956_4a193cb3f5b14249
        ↓
③ 랜딩 페이지 서버가 응답 헤더로 쿠키를 저장합니다        ← STEP 1
   HTTP/1.1 200 OK
   Set-Cookie: saucelink_srv_link=c359...-mobidoo; ... HttpOnly
   Set-Cookie: saucelink_srv_click=260816051956_...; ... HttpOnly
        ↓
④ 이후 모든 요청에 쿠키가 자동으로 포함됩니다
   Cookie: saucelink_srv_link=c359...-mobidoo; saucelink_srv_click=260816051956_...; saucelink_sLink=...
        ↓
⑤ 주문 완료 시 쿠키를 읽어 소스링크로 전송합니다          ← STEP 2 ~ 3
```

<br />

웹 SDK가 저장하는 쿠키(`saucelink_sLink`)와는 **별개로 저장되며 서로 영향을 주지 않습니다.** 웹 SDK가 실행되지 않는 환경에서도 ③에서 저장한 쿠키는 그대로 유지됩니다.

<br />

### 적용 범위

크리에이터 링크는 상품 상세 페이지뿐 아니라 기획전·카테고리·메인 등 다양한 페이지로 생성할 수 있습니다. 따라서,  `sLink` 파라미터가 포함된 요청을 **모든 페이지에서 처리**해야 합니다.

| 구분                   | 적용        |
| :------------------- | :-------- |
| 일반 페이지               | 적용합니다     |
| **결제 정보를 처리하는 페이지**  | **제외합니다** |
| **개인식별정보를 처리하는 페이지** | **제외합니다** |

전역 요청 필터나 공통 헤더 등 **모든 페이지에서 실행되는 위치**에 구현하는 것을 권장합니다.

<br />

### 저장 규격

| 항목         | 값                                            | 설명                                                                  |
| :--------- | :------------------------------------------- | :------------------------------------------------------------------ |
| 쿠키명        | `saucelink_srv_link` / `saucelink_srv_click` | 웹 SDK 쿠키(`saucelink_sLink`, `saucelink_clickId`)와 **다른 이름**을 사용합니다. |
| 값          | `sLink` / `sClickId` 파라미터 값                  | URL 인코딩하여 저장합니다.                                                    |
| `Domain`   | 메인 도메인 (예: `.example.com`)                   | 서브도메인 간 공유를 위해 지정합니다.                                               |
| `Max-Age`  | **168시간(7일)**                                | 파트너사별로 다를 수 있습니다. [모비두 담당자](mailto:csm_sol@mobidoo.co.kr)에게 확인합니다.  |
| `Path`     | `/`                                          |                                                                     |
| `HttpOnly` | 필수                                           | JavaScript가 쿠키를 덮어쓰는 것을 방지합니다.                                      |
| `Secure`   | 필수                                           | HTTPS 환경에서만 전송됩니다.                                                  |
| `SameSite` | `Lax`                                        |                                                                     |

<br />

<Callout icon="🚧" theme="warn">
  ### 쿠키 유지 기간은 소스링크 설정값과 일치해야 합니다.

  소스링크는 파트너사별로 클릭 정보 유지 기간을 설정하고 있으며, 웹 SDK는 이 값을 자동으로 적용합니다.

  파트너사에서 직접 저장하는 쿠키의 `Max-Age`가 이 설정값과 다르면 실적 집계 기준이 어긋날 수 있습니다. [모비두 담당자](mailto:csm_sol@mobidoo.co.kr)에게 확인한 값으로 설정해야 합니다.
</Callout>

<br />

### 구현 예시

```java Java (Spring)
@Component
public class SauceLinkCaptureFilter implements Filter {

    private static final String LINK_COOKIE  = "saucelink_srv_link";
    private static final String CLICK_COOKIE = "saucelink_srv_click";
    private static final String DOMAIN       = ".example.com";
    private static final int    MAX_AGE_SEC  = 168 * 60 * 60;   // 168시간

    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
            throws IOException, ServletException {
        HttpServletRequest  request  = (HttpServletRequest) req;
        HttpServletResponse response = (HttpServletResponse) res;

        String sLink    = request.getParameter("sLink");
        String sClickId = request.getParameter("sClickId");

        if (sLink != null && !sLink.isBlank()) {
            boolean isNewClick = (sClickId != null && !sClickId.isBlank());

            // 새 클릭이거나, 저장된 소스링크 코드와 다를 때만 갱신합니다
            if (isNewClick || !sLink.equals(readCookie(request, LINK_COOKIE))) {
                setCookie(response, LINK_COOKIE, sLink);
                if (isNewClick) {
                    setCookie(response, CLICK_COOKIE, sClickId);
                }
            }
        }
        chain.doFilter(req, res);
    }

    private void setCookie(HttpServletResponse response, String name, String value) {
        response.addHeader("Set-Cookie", String.format(
            "%s=%s; Max-Age=%d; Path=/; Domain=%s; Secure; HttpOnly; SameSite=Lax",
            name, URLEncoder.encode(value, StandardCharsets.UTF_8), MAX_AGE_SEC, DOMAIN));
    }

    private String readCookie(HttpServletRequest request, String name) {
        if (request.getCookies() == null) return null;
        return Arrays.stream(request.getCookies())
            .filter(c -> name.equals(c.getName()))
            .map(Cookie::getValue)
            .map(v -> URLDecoder.decode(v, StandardCharsets.UTF_8))
            .findFirst()
            .orElse(null);
    }
}
```
```php PHP
function captureSauceLink() {
    if (empty($_GET['sLink'])) {
        return;
    }

    $sLink      = $_GET['sLink'];
    $sClickId   = $_GET['sClickId'] ?? null;
    $isNewClick = !empty($sClickId);

    // 새 클릭이거나, 저장된 소스링크 코드와 다를 때만 갱신합니다
    if (!$isNewClick && ($_COOKIE['saucelink_srv_link'] ?? null) === $sLink) {
        return;
    }

    $options = [
        'expires'  => time() + 168 * 3600,   // 168시간
        'path'     => '/',
        'domain'   => '.example.com',
        'secure'   => true,
        'httponly' => true,
        'samesite' => 'Lax',
    ];

    setcookie('saucelink_srv_link', $sLink, $options);
    if ($isNewClick) {
        setcookie('saucelink_srv_click', $sClickId, $options);
    }
}

// 공통 헤더 등 모든 페이지에서 실행되는 위치에 배치합니다
captureSauceLink();
```
```javascript Node.js (Express)
// 모든 라우터보다 앞에 배치합니다
app.use((req, res, next) => {
  const sLink    = req.query.sLink;
  const sClickId = req.query.sClickId;

  if (sLink) {
    const isNewClick = Boolean(sClickId);
    const options = {
      maxAge:   168 * 60 * 60 * 1000,   // 168시간
      path:     '/',
      domain:   '.example.com',
      secure:   true,
      httpOnly: true,
      sameSite: 'lax',
    };

    // 새 클릭이거나, 저장된 소스링크 코드와 다를 때만 갱신합니다
    if (isNewClick || req.cookies['saucelink_srv_link'] !== sLink) {
      res.cookie('saucelink_srv_link', sLink, options);
      if (isNewClick) {
        res.cookie('saucelink_srv_click', sClickId, options);
      }
    }
  }
  next();
});
```
```python Python (Django)
class SauceLinkCaptureMiddleware:
    LINK_COOKIE  = 'saucelink_srv_link'
    CLICK_COOKIE = 'saucelink_srv_click'
    DOMAIN       = '.example.com'
    MAX_AGE      = 168 * 60 * 60   # 168시간

    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        response = self.get_response(request)

        s_link     = request.GET.get('sLink')
        s_click_id = request.GET.get('sClickId')

        if s_link:
            is_new_click = bool(s_click_id)

            # 새 클릭이거나, 저장된 소스링크 코드와 다를 때만 갱신합니다
            if is_new_click or request.COOKIES.get(self.LINK_COOKIE) != s_link:
                self._set_cookie(response, self.LINK_COOKIE, s_link)
                if is_new_click:
                    self._set_cookie(response, self.CLICK_COOKIE, s_click_id)

        return response

    def _set_cookie(self, response, name, value):
        response.set_cookie(
            name, value,
            max_age=self.MAX_AGE,
            path='/',
            domain=self.DOMAIN,
            secure=True,
            httponly=True,
            samesite='Lax',
        )
```

<br />

<Callout icon="🚧" theme="warn">
  ### 갱신 조건에 주의해 주세요.

  동일한 크리에이터 링크로 재방문할 때마다 쿠키를 갱신하면 만료 시점이 계속 밀려, 실적 집계 기준이 소스링크 설정값을 초과하게 됩니다.

  예시 코드와 같이 다음 두 경우에만 갱신합니다.

  - `sClickId` 파라미터가 있는 경우 — 새로운 클릭이 발생했다는 의미입니다
  - `sLink` 값이 저장된 값과 다른 경우 — 다른 크리에이터 링크로 유입되었다는 의미입니다
</Callout>

<br />

### 주의사항

<Callout icon="❗" theme="error">
  ### `sLink`·`sClickId` 파라미터가 포함된 요청은 CDN 캐시를 우회해야 합니다.

  랜딩 페이지를 CDN으로 캐시하는 경우, CDN이 `Set-Cookie` 헤더를 캐시하면 **다른 방문자에게 동일한 쿠키가 전달되어 실적이 잘못 집계됩니다.** 반대로 CDN이 `Set-Cookie` 헤더를 제거하면 쿠키가 저장되지 않습니다.

  특히 **CDN이 인식하지 못하는 파라미터를 캐시 키에서 제외하거나 원본 요청에서 제거하는 설정**을 사용하는 경우, `sClickId`가 서버까지 전달되지 않아 클릭 ID가 저장되지 않습니다.

  CDN을 사용하는 경우 다음을 먼저 확인해야 합니다.

  - `sLink`·`sClickId` 파라미터가 **원본 서버까지 그대로 전달**되는지
  - 두 파라미터가 포함된 요청은 **캐시하지 않도록 우회 설정**되어 있는지
</Callout>

<br />

- **리다이렉트 응답에도 쿠키를 저장합니다.** 랜딩 직후 `sLink` 파라미터를 제거하고 다른 URL로 리다이렉트하는 경우, 리다이렉트 응답에 `Set-Cookie` 헤더를 포함하지 않으면 파라미터가 사라져 클릭 정보를 확인할 수 없습니다.

  ```
  GET /products/12345?sLink=c359...-mobidoo
        ↓
  HTTP/1.1 302 Found
  Location: /products/12345
  Set-Cookie: saucelink_srv_link=c359...-mobidoo; ... HttpOnly    ← 반드시 포함합니다
  ```
- **쿠키명은 웹 SDK와 다르게 지정합니다.** 웹 SDK 쿠키(`saucelink_sLink`)와 같은 이름을 사용하면 동일한 이름의 쿠키가 두 개 저장되어, 서버에서 어느 값을 읽어야 하는지 판단할 수 없습니다.
- `Domain`**과&#x20;**`Path`**는 항상 같은 값으로 저장합니다.** 쿠키는 이름이 같아도 `Domain`·`Path`가 다르면 **별개의 쿠키로 함께 저장**됩니다. 이 경우 요청 헤더에 같은 이름이 두 번 포함되며, 브라우저는 어느 쪽이 어느 범위의 값인지 알려주지 않습니다.

  ```
  Cookie: saucelink_srv_link=BBB; saucelink_srv_link=AAA
                              ↑ 구분할 수 없어 잘못된 값을 읽을 수 있습니다
  ```

  값이 갱신되지 않고 계속 쌓이는 것을 막기 위해, 저장 위치가 여러 곳이더라도 `Domain`**과&#x20;**`Path`**를 동일하게 지정**합니다. 같은 이름의 쿠키가 2개 이상 읽히면 설정 오류이므로 **경고 로그를 남기는 것을 권장**합니다.
- `sClickId`**&#x20;파라미터가 없는 요청도 처리해야 합니다.** 크리에이터 링크를 통한 접속에는 `sClickId`가 포함되지만, 방문자가 주소를 복사해 공유하거나 사이트 내부를 이동하는 과정에서 `sLink`만 남는 경우가 있습니다. 이때는 `saucelink_srv_click` 쿠키를 저장하지 않고 `saucelink_srv_link` 쿠키만 유지합니다. 예시 코드는 두 경우를 모두 처리합니다.

<br />

## STEP 2. 쿠키에서 소스링크 코드 읽기

### 읽어야 할 쿠키

주문 처리 시점에 다음 쿠키를 읽습니다.

- **소스링크 코드** — 다음 순서로 확인합니다.

| 순서 | 쿠키명                  | 저장 주체   | 설명                                                                        |
| :- | :------------------- | :------ | :------------------------------------------------------------------------ |
| 1  | `saucelink_srv_link` | 파트너사 서버 | STEP 1에서 직접 저장한 값입니다. STEP 1을 적용한 경우 **이 값을 우선 사용합니다.**                   |
| 2  | `saucelink_sLink`    | 웹 SDK   | 소스링크 코드입니다. 어느 크리에이터·캠페인을 통해 유입됐는지 식별하는 값으로, **이 값이 없으면 실적으로 집계되지 않습니다.** |

<br />

- **클릭 ID** — 다음 순서로 확인합니다. 선택 항목이며, 없으면 생략합니다.

| 순서 | 쿠키명                   | 저장 주체   | 설명                    |
| :- | :-------------------- | :------ | :-------------------- |
| 1  | `saucelink_srv_click` | 파트너사 서버 | STEP 1에서 직접 저장한 값입니다. |
| 2  | `saucelink_clickId`   | 웹 SDK   | 웹 SDK가 저장한 클릭 ID입니다.  |

<br />

모든 쿠키는 파트너사 도메인에 저장되므로 **파트너사 서버로 전달되는 요청에 자동으로 포함**됩니다. 별도의 전달 처리는 필요하지 않습니다.

<br />

<Callout icon="📘" theme="info">
  ### STEP 1을 적용한 경우 파트너사 쿠키를 먼저 확인합니다.

  `saucelink_srv_link` 쿠키가 있으면 그 값을 사용하고, 없으면 웹 SDK 쿠키(`saucelink_sLink`)를 사용합니다. 클릭 ID도 `saucelink_srv_click` → `saucelink_clickId` 순으로 동일하게 확인합니다.

  웹 SDK가 실행되지 않은 방문자는 파트너사 쿠키만 남아 있을 수 있습니다. 파트너사 쿠키를 먼저 확인하면 웹 SDK에서 수집되지 않은 클릭 정보도 S2S 주문 데이터에 반영할 수 있습니다.
</Callout>

<br />

### 구현 예시

주문 처리 시점에 요청 쿠키에서 값을 읽습니다.

```java Java (Spring)
@PostMapping("/order/complete")
public void completeOrder(HttpServletRequest request, ...) {
    // STEP 1 에서 저장한 쿠키를 우선 사용하고, 없으면 웹 SDK 쿠키를 사용합니다
    String sauceLinkCode = firstNonBlank(
        getCookie(request, "saucelink_srv_link"), getCookie(request, "saucelink_sLink"));
    String clickId = firstNonBlank(
        getCookie(request, "saucelink_srv_click"), getCookie(request, "saucelink_clickId"));

    // 주문 처리 로직
    Order order = orderService.complete(...);

    // 소스링크 코드가 있는 주문만 전송
    if (sauceLinkCode != null && !sauceLinkCode.isBlank()) {
        sauceLinkClient.sendOrder(order, sauceLinkCode, clickId);
    }
}

private String getCookie(HttpServletRequest request, String name) {
    if (request.getCookies() == null) return null;
    return Arrays.stream(request.getCookies())
        .filter(c -> name.equals(c.getName()))
        .map(Cookie::getValue)
        .map(v -> URLDecoder.decode(v, StandardCharsets.UTF_8))
        .findFirst()
        .orElse(null);
}
```
```php PHP
// STEP 1 에서 저장한 쿠키를 우선 사용하고, 없으면 웹 SDK 쿠키를 사용합니다
$sauceLinkCode = $_COOKIE['saucelink_srv_link']  ?? $_COOKIE['saucelink_sLink']   ?? null;
$clickId       = $_COOKIE['saucelink_srv_click'] ?? $_COOKIE['saucelink_clickId'] ?? null;

if ($sauceLinkCode !== null) { $sauceLinkCode = urldecode($sauceLinkCode); }
if ($clickId !== null)       { $clickId       = urldecode($clickId); }
$clickId = isset($_COOKIE['saucelink_clickId'])
    ? urldecode($_COOKIE['saucelink_clickId'])
    : null;

// 주문 처리 로직
$order = completeOrder(...);

// 소스링크 코드가 있는 주문만 전송
if (!empty($sauceLinkCode)) {
    sendToSauceLink($order, $sauceLinkCode, $clickId);
}
```
```javascript Node.js (Express)
app.post('/order/complete', async (req, res) => {
  // STEP 1 에서 저장한 쿠키를 우선 사용하고, 없으면 웹 SDK 쿠키를 사용합니다
  const sauceLinkCode = req.cookies['saucelink_srv_link']  || req.cookies['saucelink_sLink'];
  const clickId       = req.cookies['saucelink_srv_click'] || req.cookies['saucelink_clickId'];

  // 주문 처리 로직
  const order = await orderService.complete(req.body);

  // 소스링크 코드가 있는 주문만 전송
  if (sauceLinkCode) {
    await sendToSauceLink(order, sauceLinkCode, clickId);
  }
});
```
```python Python (Django)
def complete_order(request):
    # STEP 1 에서 저장한 쿠키를 우선 사용하고, 없으면 웹 SDK 쿠키를 사용합니다
    sauce_link_code = request.COOKIES.get('saucelink_srv_link')  or request.COOKIES.get('saucelink_sLink')
    click_id        = request.COOKIES.get('saucelink_srv_click') or request.COOKIES.get('saucelink_clickId')

    # 주문 처리 로직
    order = order_service.complete(request)

    # 소스링크 코드가 있는 주문만 전송
    if sauce_link_code:
        send_to_saucelink(order, sauce_link_code, click_id)
```

<br />

### 주의사항

<Callout icon="🚧" theme="warn">
  ### 소스링크 코드를 주문 정보에 함께 저장해야 합니다.

  **주문 취소**가 발생한 시점에는 방문자의 쿠키를 읽을 수 없는 경우가 있습니다. 예를 들어 관리자가 주문을 취소하거나 방문자가 다른 기기에서 취소하는 경우입니다.

  주문 등록 시점에 사용한 **소스링크 코드**를 주문 데이터에 함께 저장하고, 취소 데이터 전송 시 **동일한 값을 사용합니다.**
</Callout>

<br />

- 쿠키 값은 URL 인코딩되어 저장되므로 값을 읽을 때 **디코딩**합니다.
- 소스링크 코드가 없는 주문은 크리에이터 유입 주문이 아니므로 **전송하지 않아도 됩니다.** 즉, S2S 전송 대상이 아닙니다.
- 크리에이터 링크에 포함된 `sLink` 파라미터는 **삭제하거나 변경하지 않아야 합니다.** 랜딩 후 즉시 리다이렉트하거나 URL을 가공하는 경우에도 `sLink` 파라미터가 유지되어야 웹 SDK가 정상적으로 동작합니다.

<br />

## STEP 3. 주문 데이터 전송하기

### 요청 주소

| 구분    | Method | URL                                                             |
| :---- | :----- | :-------------------------------------------------------------- |
| 주문 등록 | POST   | `https://tracking.slink.im/s2s/{partnerUniqueId}/orders`        |
| 주문 취소 | POST   | `https://tracking.slink.im/s2s/{partnerUniqueId}/orders/cancel` |

<br />

발급받은 **서버 토큰**을 `x-api-key` 헤더에 포함하여 요청합니다.

<br />

<Callout icon="🚧" theme="warn">
  ### 서버 토큰 보관 시 주의사항

  서버 토큰을 브라우저로 전달되는 코드(JavaScript, HTML)에 포함하지 않아야 합니다.

  서버 토큰이 노출되면 제3자가 파트너사 명의로 데이터를 전송할 수 있습니다.
</Callout>

<br />

### 주문 등록

결제가 완료된 시점에 주문 데이터를 전송합니다.

```curl
curl -X POST "https://tracking.slink.im/s2s/{partnerUniqueId}/orders" \
  -H "Content-Type: application/json" \
  -H "x-api-key: {발급받은 서버 토큰}" \
  -d '{
    "sauce_link_code": "c359486e97a2470ea8e31923b7ecaff0-mobidoo",
    "click_id": "4a193cb3-f5b1-4249-b23c-291974e18ed3",
    "order_id": "ORDER-12345",
    "event_date": "2026-08-16T05:19:56.000Z",
    "json": [
      {
        "product_id": "P0001",
        "product_name": "슈트브릭 IH 편수냄비 18cm",
        "price": 52800,
        "discount_price": 50000,
        "quantity": 1
      }
    ]
  }'
```

<br />

#### 요청 항목

| 항목                             | 필수     | 타입     | 설명                                                                                             |
| :----------------------------- | :----- | :----- | :--------------------------------------------------------------------------------------------- |
| `sauce_link_code`              | **필수** | String | STEP 2에서 읽은 소스링크 코드입니다.                                                                        |
| `click_id`                     | 선택     | String | STEP 2에서 읽은 클릭 ID입니다. 쿠키 값을 가공하지 않고 그대로 보냅니다.                                                  |
| `order_id`                     | **필수** | String | 파트너사 고유 주문번호입니다. 최대 50자이며, 중복 제거 기준값입니다. **동일한 주문에는 항상 같은 값**을 보내야 합니다.                        |
| `event_date`                   | **필수** | String | 이벤트가 발생한 일시입니다. 주문 등록 시에는 **결제 일시**, 주문 취소 시에는 **취소 일시**를 전송합니다. `YYYY-MM-DDTHH:mm:ss.sssZ` 형식의 UTC 시각입니다. (예: `2026-08-16T05:19:56.000Z`) |
| `json`                         | **필수** | Array  | 주문 상품 목록입니다. 최소 1개 이상의 상품 정보가 필요합니다.                                                           |
| `json[].product_id`            | **필수** | String | 상품 ID입니다. **소스 어드민에 등록된 제휴상품 코드와 일치**해야 합니다.                                                   |
| `json[].product_name`          | **필수** | String | 상품명입니다.                                                                                        |
| `json[].price`                 | **필수** | Number | 할인 전 상품 단가입니다.                                                                                 |
| `json[].discount_price`        | **필수** | Number | 실제 결제된 상품 단가입니다. 할인이 없으면 `price`와 같은 값을 보냅니다.                                                  |
| `json[].quantity`              | **필수** | Number | 결제된 상품 수량입니다.                                                                                  |
| `json[].purchase_confirmed_at` | 선택     | String | 구매 확정 일시입니다. `event_date`와 같은 형식으로 보냅니다. 확정 전이면 생략합니다.                                         |

<br />

<Callout icon="🚧" theme="warn">
  ### 일시는 반드시 UTC로 변환해 전송해야 합니다.

  한국 시간(KST)을 그대로 전송하면 9시간 차이가 발생해 **실적이 집계되는 월이 달라질 수 있습니다.**

  | 구분              | 값                                          |
  | :-------------- | :----------------------------------------- |
  | 실제 결제 시각 (KST)  | 2026년 9월 1일 05:00                          |
  | **올바른 전송 값**    | `2026-08-31T20:00:00.000Z` → **8월 실적**     |
  | KST를 그대로 전송한 경우 | `2026-09-01T05:00:00.000Z` → 9월 실적 (잘못된 값) |

  시간대 표기를 생략하거나 `+09:00` 오프셋을 사용하지 않고, `Z`**로 끝나는 UTC 시각**으로 보냅니다.
</Callout>

<br />

UTC 변환은 다음과 같이 구현합니다.

```java Java (Spring)
// 결제 일시가 LocalDateTime(KST)인 경우
String eventDate = paidAt.atZone(ZoneId.of("Asia/Seoul"))
                         .toInstant()
                         .toString();          // 2026-08-31T20:00:00Z

// 결제 일시가 현재 시각인 경우
String eventDate = Instant.now().toString();
```
```php PHP
// 결제 일시가 KST 문자열인 경우
$paidAt    = new DateTime('2026-09-01 05:00:00', new DateTimeZone('Asia/Seoul'));
$eventDate = $paidAt->setTimezone(new DateTimeZone('UTC'))
                    ->format('Y-m-d\TH:i:s.v\Z');   // 2026-08-31T20:00:00.000Z
```
```javascript Node.js (Express)
// Date 객체는 toISOString() 이 항상 UTC 로 변환합니다
const eventDate = paidAt.toISOString();     // 2026-08-31T20:00:00.000Z

// 결제 일시가 KST 문자열인 경우 시간대를 명시합니다
const eventDate = new Date('2026-09-01T05:00:00+09:00').toISOString();
```
```python Python (Django)
from datetime import datetime, timezone
from zoneinfo import ZoneInfo

# 결제 일시가 KST 인 경우
paid_at    = datetime(2026, 9, 1, 5, 0, tzinfo=ZoneInfo('Asia/Seoul'))
event_date = paid_at.astimezone(timezone.utc) \
                    .strftime('%Y-%m-%dT%H:%M:%S.') + f'{paid_at.microsecond // 1000:03d}Z'
```

<br />

<Callout icon="📘" theme="info">
  ### 전체 규격은 [주문 등록 API](https://docs.sauce.im/reference/saucelink-order-create) 문서를 확인해 주세요.
</Callout>

<br />

### 주문 취소

주문 취소·환불이 발생한 시점에 전송합니다. 요청 형식은 주문 등록과 동일하며, URL만 다릅니다.

#### 전체 취소

주문에 포함된 **모든 상품**을 `json` 배열에 포함하여 전송합니다.

```curl
curl -X POST "https://tracking.slink.im/s2s/{partnerUniqueId}/orders/cancel" \
  -H "Content-Type: application/json" \
  -H "x-api-key: {발급받은 서버 토큰}" \
  -d '{
    "sauce_link_code": "c359486e97a2470ea8e31923b7ecaff0-mobidoo",
    "order_id": "ORDER-12345",
    "event_date": "2026-08-18T02:10:00.000Z",
    "json": [
      {
        "product_id": "P0001",
        "product_name": "슈트브릭 IH 편수냄비 18cm",
        "price": 52800,
        "discount_price": 50000,
        "quantity": 1
      }
    ]
  }'
```

#### 부분 취소

**취소된 상품만** `json` 배열에 포함하고, `quantity`에는 **취소된 수량**을 전송합니다.

예를 들어 스티커 10개 중 2개만 취소한 경우 다음과 같이 전송합니다.

```json
{
  "sauce_link_code": "c359486e97a2470ea8e31923b7ecaff0-mobidoo",
  "order_id": "ORDER-12346",
  "event_date": "2026-08-18T02:10:00.000Z",
  "json": [
    {
      "product_id": "P0002",
      "product_name": "소스링크 스티커",
      "price": 5000,
      "discount_price": 5000,
      "quantity": 2
    }
  ]
}
```

<br />

<Callout icon="🚧" theme="warn">
  ### 취소 데이터 전송 시 주의사항

  - `order_id`는 **취소 대상 주문과 동일한 주문번호**를 전송합니다.
  - `event_date`에는 **취소가 발생한 일시**를 전송합니다.
  - 부분 취소인 경우 `json`에 **취소된 상품과 수량만** 포함합니다.
  - `sauce_link_code`는 주문 등록 시 저장해 둔 값을 사용합니다.
</Callout>

<br />

### 전송 시점

| 구분    | 권장 시점                      |
| :---- | :------------------------- |
| 주문 등록 | 결제 완료 처리 직후 (**5분 이내 권장**) |
| 주문 취소 | 취소·환불 처리 직후                |

<br />

- 주문 데이터 전송은 주문 처리 트랜잭션과 **분리**하여 비동기로 전송하는 것을 권장합니다. 소스링크 전송이 실패해도 파트너사 주문 처리에 영향을 주지 않아야 합니다.
- 전송이 지연되어도 데이터는 정상 집계됩니다. 다만 실시간 분석 화면의 반영이 늦어질 수 있습니다.

<br />

## STEP 4. 응답 처리와 재시도

### 응답 형식

성공 또는 실패 여부는 **HTTP 상태 코드**를 기준으로 판단합니다.

<Callout icon="🚧" theme="warn">
  ### 응답 본문에 의존하지 마세요

  응답 본문 형식은 확정 후 별도 안내드립니다. **HTTP 상태 코드만으로 분기**하도록 구현해 주세요.
</Callout>

<br />

### 응답 코드와 조치

| HTTP          | 의미                        | 조치                                                 |
| :------------ | :------------------------ | :------------------------------------------------- |
| **200**       | 정상 수신                     | —                                                  |
| **400**       | 필수 항목 누락 또는 형식 오류         | **재시도 불필요.** 요청 내용을 수정해야 합니다.                      |
| **403**       | 인증 실패 (토큰 없음·무효, 파트너 불일치) | **재시도 불필요.** `x-api-key` 와 URL 의 파트너 ID 를 확인해 주세요. |
| **429**       | 요청량 초과                    | **재시도 필요.**                                        |
| **500 / 504** | 서버 오류                     | **재시도 필요.**                                        |

<br />

### 재시도 규칙

<Callout icon="✅" theme="okay">
  ### 동일한 주문을 재전송해도 중복 집계되지 않습니다.

  중복 제거는 소스링크가 `order_id` 기준으로 처리합니다. **응답을 받지 못했거나&#x20;**`429`**,&#x20;**`5xx`**&#x20;오류가 발생하면 같은 내용을 그대로 재전송**합니다.

  실패를 걱정해 전송을 건너뛰면 실적이 누락됩니다.
</Callout>

<br />

다음과 같은 재시도 방식을 권장합니다.

- **최대 3회**, 지수 백오프(1초 → 5초 → 30초) 간격으로 재시도합니다.
- 3회 모두 실패하면 실패 큐에 적재하고, 배치로 재전송합니다.
- `400`, `403` 응답은 재시도하지 않고 로그를 남긴 뒤 담당자에게 알립니다.
- 타임아웃은 **10초 이상**으로 설정합니다.

<br />

***

# 4. 정산 반영 시점

## 정산 주기

| 구분    | 내용                                            |
| :---- | :-------------------------------------------- |
| 정산일   | **파트너사별로 지정**됩니다. 계약 시 협의한 일자를 확인해 주세요.       |
| 정산 대상 | 정산일에 **전월 1일 \~ 말일**에 발생한 주문이 정산됩니다.          |
| 기준 일시 | 전송한 `event_date`(실제 결제 일시)를 기준으로 귀속 월이 결정됩니다. |

<br />

## 취소 전송 시점에 따른 처리

| 취소 전송 시점          | 처리                                                                  |
| :---------------- | :------------------------------------------------------------------ |
| 해당 주문의 **정산일 이전** | 정산에서 자동으로 제외됩니다.                                                    |
| 해당 주문의 **정산일 이후** | 이미 정산이 완료된 건이므로 [모비두 담당자](mailto:csm_sol@mobidoo.co.kr)와 협의가 필요합니다. |
| 취소를 전송하지 않음       | 정상 주문으로 간주되어 크리에이터에게 커미션이 지급됩니다.                                    |

<br />

<Callout icon="🚧" theme="warn">
  ### 취소 데이터는 발생 즉시 전송해 주세요

  취소 데이터가 전송되지 않으면 **취소된 주문에 대해서도 커미션이 지급**됩니다.

  반품·환불이 정산일 직전에 발생하는 경우도 있으므로, 취소 처리 시점에 바로 전송되도록 구현해 주세요.
</Callout>

<br />

***

# 5. 연동 테스트

## 테스트 환경

연동 개발 중에는 테스트 환경을 사용해 주세요. 테스트 환경으로 보낸 데이터는 **실제 실적에 반영되지 않습니다.**

| 환경  | Base URL                          |
| :-- | :-------------------------------- |
| 테스트 | `https://stage.tracking.slink.im` |
| 운영  | `https://tracking.slink.im`       |

<br />

테스트 환경용 서버 토큰은 별도로 발급됩니다. [모비두 담당자](mailto:csm_sol@mobidoo.co.kr)에게 요청해 주세요.

<br />

## 검증 체크리스트

- [ ] 크리에이터 링크로 접속했을 때 `saucelink_sLink` 쿠키가 생성되는가
- [ ] (STEP 1 적용 시) `saucelink_srv_link` 쿠키가 생성되고 `HttpOnly`·`Secure` 속성이 적용되었는가
- [ ] (STEP 1 적용 시) 링크에 `sClickId` 파라미터가 있으면 `saucelink_srv_click` 쿠키도 생성되는가
- [ ] (STEP 1 적용 시) `Max-Age` 가 모비두 담당자에게 확인한 값과 일치하는가
- [ ] (STEP 1 적용 시) 상품 상세 외 다른 페이지로 접속해도 쿠키가 생성되는가
- [ ] (STEP 1 적용 시) 동일한 링크로 재접속했을 때 쿠키 만료 시점이 갱신되지 않는가
- [ ] (STEP 1 적용 시) 웹 SDK 를 차단한 브라우저에서도 주문이 정상 전송되는가
- [ ] (STEP 1 적용 시) `sLink`·`sClickId`가 포함된 요청에 CDN 캐시 우회 설정이 적용되었는가
- [ ] (STEP 1 적용 시) `sLink`·`sClickId` 파라미터가 원본 서버까지 전달되는가 (CDN·WAF에서 제거되지 않는가)
- [ ] 주문 처리 서버에서 쿠키 값을 정상적으로 읽는가 (URL 디코딩 포함)
- [ ] 주문 등록 요청이 `200` 을 반환하는가
- [ ] `event_date`가 `YYYY-MM-DDTHH:mm:ss.sssZ` 형식으로 전송되는가
- [ ] `event_date`가 KST가 아닌 **UTC**로 변환되어 전송되는가 (월말·월초 주문으로 확인)
- [ ] `product_id`가 소스 어드민의 제휴상품 코드와 일치하는가
- [ ] 주문 취소 요청이 `200` 을 반환하는가
- [ ] 부분 취소 시 취소된 수량·금액만 전송되는가
- [ ] 소스링크 코드를 주문 데이터에 저장해 취소 시 사용하는가
- [ ] 전송 실패 시 재시도 로직이 동작하는가
- [ ] 서버 토큰이 브라우저로 노출되지 않는가

<br />

## 결과 확인

전송한 데이터는 소스 어드민의 [분석](https://docs.sauce.im/docs/saucelink-analytics) 메뉴에서 확인할 수 있습니다.

연동 완료 후 [모비두 담당자](mailto:csm_sol@mobidoo.co.kr)에게 알려 주시면 데이터 정합성을 함께 확인해 드립니다.

<br />

***

# 6. 자주 묻는 질문

<Callout icon="💭" theme="default">
  #### 웹 SDK를 제거하고 S2S만 사용해도 되나요?

  **아니요.** 웹 SDK는 방문자가 크리에이터 링크로 접속했을 때 `saucelink_sLink` 쿠키를 저장하는 역할을 합니다. SDK를 제거하면 어느 크리에이터를 통한 주문인지 식별할 수 없습니다.

  또한 상품 조회·장바구니 담기 등 주문 이전 단계의 데이터도 웹 SDK로만 수집됩니다.
</Callout>

<Callout icon="💭" theme="default">
  #### 같은 주문을 웹 SDK와 S2S로 모두 보내면 중복 집계되나요?

  **아니요.** 소스링크가 `order_id` 기준으로 자동 중복 제거합니다. 오히려 두 경로 모두 전송하는 것이 권장되는 방식입니다.
</Callout>

<Callout icon="💭" theme="default">
  #### 전송에 실패했는데 재시도해도 되나요?

  **네.** 같은 내용을 그대로 재전송해 주세요. 중복 집계되지 않습니다.
</Callout>

<Callout icon="💭" theme="default">
  #### 소스링크 코드가 없는 주문은 어떻게 하나요?

  STEP 2에서 확인하는 쿠키에 값이 모두 없는 경우입니다. 크리에이터 링크를 통하지 않은 일반 주문이므로 **전송하지 않아도 됩니다.** 전송하더라도 실적으로 집계되지 않습니다.
</Callout>

<Callout icon="💭" theme="default">
  #### 여러 주문을 한 번에 묶어서 보낼 수 있나요?

  현재는 주문 1건당 1회 요청만 지원합니다. 배치 전송은 추후 제공 예정입니다.
</Callout>

<Callout icon="💭" theme="default">
  #### 과거 주문을 소급해서 보낼 수 있나요?

  가능합니다. `event_date`에 실제 결제 일시를 정확히 넣어 보내면 해당 시점의 실적으로 집계됩니다. 다만 이미 정산이 완료된 기간의 데이터는 반영되지 않을 수 있으므로, 소급 전송 전 [모비두 담당자](mailto:csm_sol@mobidoo.co.kr)와 협의해 주세요.
</Callout>

<Callout icon="💭" theme="default">
  #### 상품 조회, 장바구니 담기 이벤트도 S2S로 보낼 수 있나요?

  S2S는 **주문 등록·주문 취소**만 지원합니다. 그 외 이벤트는 [웹 SDK](https://docs.sauce.im/docs/saucelink-web-sdk)를 통해 수집됩니다.
</Callout>

<Callout icon="💭" theme="default">
  #### 취소를 전송하지 않으면 어떻게 되나요?

  정상 주문으로 간주되어 크리에이터에게 커미션이 지급됩니다. 취소가 발생하면 반드시 전송해 주세요. 자세한 내용은 [4. 정산 반영 시점](https://docs.sauce.im/docs/saucelink-s2s-guide#4-정산-반영-시점)을 참고해 주세요.
</Callout>

<br />

***

# 관련 문서

- [S2S 결제 트래킹 API 규격](https://docs.sauce.im/reference/saucelink-s2s-integration)
- [주문 등록 API](https://docs.sauce.im/reference/saucelink-order-create) / [주문 취소 API](https://docs.sauce.im/reference/saucelink-order-cancel)
- [WEB SDK 가이드](https://docs.sauce.im/docs/saucelink-web-sdk)
