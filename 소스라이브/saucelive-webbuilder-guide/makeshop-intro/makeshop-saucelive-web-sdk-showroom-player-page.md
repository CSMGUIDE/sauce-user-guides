---
title: 메이크샵과 소스라이브 연동 (웹 SDK · 쇼룸 · 플레이어 페이지)
excerpt: '**메이크샵** 몰에 코드 한 조각과 쇼룸 · 플레이어 페이지를 더해, 쇼룸에서 고른 방송을 플레이어 페이지에서 보여 줄 수 있습니다.'
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
<Image align="center" border={false} src="https://files.readme.io/13a1fd61625629e1fa5d094f68bf2c6e763377de35d2e72bdddcddb966bca140-Group_289248.png" />

<br />

**메이크샵** 몰에 **소스라이브 플레이어 웹 SDK**와 **쇼룸**을 붙이고 플레이어 페이지를 하나 만들면, 고객이 쇼룸에서 고른 방송을 플레이어 페이지에서 크게 봅니다.

* 기본 상단에 코드 한 조각을 붙이면, 라이브 중인 방송이 몰의 모든 페이지에 작은 창(플로팅)으로 뜹니다. 상품을 눌러 다른 페이지로 옮겨도 방송이 끊기지 않습니다.
* 몰에 로그인한 고객은 회원으로 채팅에 참여합니다.
* 쇼룸 페이지 하나를 메뉴에 연결하면 진행 중인 방송 · 예정 방송 · 다시보기를 한 곳에서 보여 줍니다. 고객이 방송을 누르면 플레이어 페이지로 이동합니다.
* 방송 링크(플레이어 페이지 주소 뒤에 `&slpBid=라이브 ID`)를 알림톡 · 문자 · SNS에 넣으면, 고객이 링크 하나로 그 방송까지 바로 들어옵니다.

<Callout icon="📌" theme="warning">
  ### 연동을 시작하기 전에

  1. **소스라이브** 파트너 계약을 완료하고 [모비두 담당자](mailto:csm@mobidoo.co.kr)에게 파트너 계정을 발급받아야 합니다.
  2. **파트너 ID**는 **소스 어드민** 로그인 화면의 **파트너** 칸에 입력하는 값입니다.
  3. 구형 라이브러리(`SauceLiveLib.js`)를 쓰던 몰은 아래 **구형 코드 지우기**를 먼저 진행합니다.
</Callout>

<br />

# 1. 플레이어 설치

**STEP 1.** [메이크샵](https://www.makeshop.co.kr/)에 로그인합니다.

**STEP 2.** **디자인** > **디자인 스킨 관리**의 **내 쇼핑몰 스킨** 중 **PC**에서 **디자인 편집**을 클릭합니다.

<Image src="https://files.readme.io/5020a33ee2ae8592004b1781888457143ec46477eb0a84cf9adf5e6de6c9d1f6-_step1_250922.png" align="center" />

**STEP 3.** 디자인 편집 화면에서 **상단** > **기본 상단**을 엽니다.

**STEP 4.** 기본 상단의 맨 위에 아래 코드를 붙여 넣고 **저장**을 클릭합니다. `'파트너 ID'`는 따옴표는 그대로 두고 발급받은 파트너 ID로 바꿉니다. 앞부분(`<!--/if_login/-->`부터 `<!--/end_if/-->`까지)은 로그인한 고객을 회원으로 인식하는 코드이며, 몰 화면에는 보이지 않습니다.

```html
<!-- 소스라이브 플레이어 시작 -->
<!--/if_login/-->
<div data-slp="member" style="display:none">
  <span data-slp-field="id"><!--/user_id/--></span>
  <span data-slp-field="nickname"><!--/user_nickname/--></span>
  <span data-slp-field="name"><!--/user_name/--></span>
  <span data-slp-field="grade"><!--/group_name/--></span>
</div>
<!--/end_if/-->
<script>(function(w,n){var s=w[n]=w[n]||{};s.Player=s.Player||function(){(s.Player.q=s.Player.q||[]).push(arguments)}})(window,'SauceLive');</script>
<script async src="https://player.sauceflex.com/static/web-sdk/saucelive-player.min.js"></script>
<script>SauceLive.Player('init', { partnerId: '파트너 ID', platform: 'makeshop' });</script>
<!-- 소스라이브 플레이어 끝 -->
```

<Callout icon="⚠️" theme="warning">
  ### 코드의 순서와 자리를 지킵니다

  * 회원을 인식하는 앞부분은 `<script>` 세 줄보다 위에 둡니다. 아래에 두면 로그인한 고객도 회원으로 인식되지 않습니다.
  * **디자인 환경 설정** > **HEAD 입력**에는 붙이지 않습니다. 그 자리에서는 회원 정보가 채워지지 않아 로그인한 고객도 회원으로 인식되지 않습니다.
  * 상단을 두 벌 이상 쓰는 스킨은 페이지가 불러오는 상단마다 붙입니다. 한 상단에만 붙이면 다른 상단을 쓰는 페이지에는 플레이어가 뜨지 않습니다.
</Callout>

**STEP 5.** **디자인** > **디자인 스킨 관리**의 **내 쇼핑몰 스킨** 중 **모바일**에서 **디자인 편집**을 클릭하고, PC 스킨과 같은 방법으로 모바일 스킨의 기본 상단 맨 위에도 같은 코드를 붙여 넣습니다. 빠뜨리면 PC에서만 플레이어가 뜹니다.

<Image src="https://files.readme.io/a40f778c8ef670cdfec43a565b1bb6fb60d94f0e26c48e17479e0945e68f9a49-__step1_250922_1.png" align="center" />

<Callout icon="📘" theme="info">
  디자인 편집에서 HTML을 고칠 수 있는 반응형 스킨은 PC와 모바일이 한 스킨입니다. 모든 페이지에 들어가는 공통 상단(페이지 이름 **상단**)의 맨 위에 한 번만 붙이고, 모바일 스킨에는 다시 붙이지 않습니다.
</Callout>

<Callout icon="❗" theme="error">
  모바일 스킨이 이지팩이면 이 방법으로 모바일 화면에 설치할 수 없습니다. PC 스킨에는 설치할 수 있습니다. 이지팩 모바일 화면에 설치하려면 쇼핑몰 주소와 파트너 ID를 적어 [모비두 담당자](mailto:csm@mobidoo.co.kr)에게 메일로 요청하세요.
</Callout>

<Callout icon="❗" theme="error">
  ### 구형 코드 지우기
  구형 라이브러리 코드가 남은 페이지에서는 새 플레이어가 뜨지 않습니다. 아래 세 곳의 구형 코드를 지운 뒤 새 코드를 붙여 넣습니다.
  * **디자인 환경 설정** > **HEAD 입력**: `SauceLiveLib.js`가 들어간 `<script>` 줄과 `SauceLiveLib.`으로 시작하는 코드
  * 기본 상단: `window.SAUCE_MEMBER`에 회원 정보를 넣는 `<script>`
  * 구형 라이브러리로 만든 플레이어 개별 페이지: 페이지 안의 구형 코드
</Callout>

<br />

# 2. 플레이어 페이지 만들기

**STEP 1.** PC 스킨의 디자인 편집 화면에서 **페이지 추가**를 클릭하고, 팝업 화면의 **화면 선택**에서 **개별 페이지**를 선택합니다. 페이지명은 브라우저 탭 제목에 그대로 보입니다.

<Image src="https://files.readme.io/7865af6d7c71eb5162028f763d95048a10b3a2e250b36754a4a9e913840a475f---.png" align="center" />

**STEP 2.** 추가한 개별 페이지의 디자인 편집 영역에 아래 코드를 붙여 넣고 **저장**을 클릭합니다.

```html
<!--/script_scroll(1)/-->
<div id="wrap">
  <!--/include_header(1)/-->
  <div id="contentWrapper">
    <div id="contentWrap">
      <div id="content">
        <!-- 소스라이브 플레이어 자리 시작 -->
        <style>
          .slp-wrap { container-type: inline-size; }
          #saucelive-player:empty { display: none; }
          @media (min-width: 768px) {
            #saucelive-player { aspect-ratio: 10000 / 5825; margin: 0 auto; width: min(100%, calc(max(572px, 100vh - var(--slp-space, 200px)) / 0.5825)); }
            @container (max-width: 980.98px) {
              #saucelive-player { aspect-ratio: 9 / 16; width: min(100%, calc(max(420px, 100vh - var(--slp-space, 200px)) * 9 / 16)); }
            }
          }
        </style>
        <div class="slp-wrap"><div id="saucelive-player"></div></div>
        <script>
          (function () {
            var wrap = document.querySelector('.slp-wrap');
            function fit() {
              var space = wrap.getBoundingClientRect().top + window.pageYOffset;
              var el = document.elementFromPoint(window.innerWidth / 2, window.innerHeight - 2);
              while (el && el !== document.body && el !== wrap && !wrap.contains(el)) {
                if (getComputedStyle(el).position === 'fixed') {
                  var h = el.getBoundingClientRect().height;
                  if (h < window.innerHeight / 3) space += h;
                  break;
                }
                el = el.parentElement;
              }
              wrap.style.setProperty('--slp-space', Math.round(space) + 'px');
            }
            fit();
            window.addEventListener('load', fit);
            window.addEventListener('resize', fit);
            if (window.ResizeObserver) new ResizeObserver(fit).observe(document.body);
          })();
        </script>
        <!-- 소스라이브 플레이어 자리 끝 -->
      </div>
    </div>
  </div>
  <hr />
  <!--/include_footer(1)/-->
</div>
```

`<!--/include_header(1)/-->` 줄은 지우지 않습니다. 이 줄이 기본 상단을 불러와, 1에서 붙인 설치 코드가 이 페이지에도 들어갑니다. 방송은 플레이어 자리(`saucelive-player`)에 크게 뜹니다. PC에서는 화면 높이에 맞춰 자리 크기를 정하므로, 본문이 넓고 화면이 낮은 노트북에서도 플레이어 위아래가 잘리지 않습니다. 라이브 중인 방송이 없으면 자리는 보이지 않습니다. 코드는 고치지 않고 붙여 넣습니다. 자리 줄(`<div id="saucelive-player"></div>`) 하나만 넣어 이미 만든 개별 페이지도 이 코드로 바꿉니다.

<Callout icon="⚠️" theme="warning">
  몰 스킨의 CSS가 플레이어 자리를 감싼 요소를 숨기면(`display: none`) 숨긴 동안 플레이어가 보이지 않습니다. 감싼 요소의 너비가 내용에 맞춰 정해져도(`inline-block` · `float` 등) 플레이어가 보이지 않습니다. 스킨을 직접 만들었거나 제작사가 만든 스킨을 쓰면, 개발 담당자나 제작사에게 이 가이드의 링크와 플레이어 페이지 주소를 보내 확인합니다.
</Callout>

**STEP 3.** **페이지 주소** 버튼을 클릭해 만든 페이지의 주소를 확인합니다. 주소는 `/shop/page.html?id=3`처럼 생겼고, `id` 숫자는 몰마다 다릅니다.

<Image src="https://files.readme.io/927fd836f68a71ecaa7821d35cf185fef2deaf8182356f7376457e8d224f4c99---.png" align="center" />

**STEP 4.** 모바일 스킨의 디자인 편집 화면에서도 같은 방법으로 개별 페이지를 만들고 같은 코드를 붙여 넣습니다. 페이지를 추가할 때 **디자인 번호**에 PC 페이지 주소의 `id` 숫자를 넣고 **중복 확인**을 누른 뒤 **확인**을 클릭합니다. 휴대폰으로 PC 페이지 주소를 열면 메이크샵이 같은 번호의 모바일 개별 페이지로 옮겨 줍니다.

<Callout icon="⚠️" theme="warning">
  모바일 개별 페이지가 없거나 디자인 번호가 PC 페이지와 다르면, 휴대폰에서는 「존재하지 않는 페이지 입니다.」 알림이 뜨고 모바일 첫 화면으로 이동합니다.
</Callout>

<Callout icon="📘" theme="info">
  주소에 라이브 ID 없이 이 페이지를 열면 라이브 중인 방송이 뜹니다. 정해 둔 방송을 보여 주려면 아래 **방송 링크 만들기**의 링크를 씁니다.
</Callout>

<br />

# 3. 쇼룸 페이지 만들기

**STEP 1.** PC 스킨의 디자인 편집 화면에서 **페이지 추가**를 클릭하고, 팝업 화면의 **화면 선택**에서 **개별 페이지**를 선택합니다. 페이지명은 브라우저 탭 제목에 그대로 보입니다.

<Image src="https://files.readme.io/7865af6d7c71eb5162028f763d95048a10b3a2e250b36754a4a9e913840a475f---.png" align="center" />

**STEP 2.** 추가한 개별 페이지의 디자인 편집 영역에 아래 코드를 붙여 넣고 **저장**을 클릭합니다.

```html
<!--/script_scroll(1)/-->
<div id="wrap">
  <!--/include_header(1)/-->
  <div id="contentWrapper">
    <div id="contentWrap">
      <div id="content">
        <div id="sauce-showroom"></div>
      </div>
    </div>
  </div>
  <hr />
  <!--/include_footer(1)/-->
</div>
<!-- 소스 쇼룸 시작 -->
<script>
  // 2에서 만든 플레이어 페이지 주소
  var playerPage = '/shop/page.html?id=플레이어 페이지 번호';

  function moveToPlayerPage(broadcastId, vodCurationId) {
    var url = playerPage + (playerPage.indexOf('?') > -1 ? '&' : '?') + 'slpBid=' + encodeURIComponent(broadcastId);
    if (vodCurationId) url += '&slpVcid=' + encodeURIComponent(vodCurationId);
    location.href = url;
  }

  window.sauceShowroom = window.sauceShowroom || {};

  // 방송 카드를 누르면 플레이어 페이지로 이동
  window.sauceShowroom.sauceShowroomMoveSauceLivePlayer = function (json) {
    var info = JSON.parse(json);
    moveToPlayerPage(info.broadcastId, info.vodCurationId);
  };

  // 라이브 배너는 플레이어 페이지로, 다른 배너는 배너에 설정한 링크로 이동
  window.sauceShowroom.sauceShowroomMoveBanner = function (json) {
    var info = JSON.parse(json);
    if (info.bannerTypeCode === 'LIVE') {
      moveToPlayerPage(new URL(info.linkUrl).pathname.split('/').pop());
      return;
    }
    if (info.linkUrlTargetTypeCode === 'SELF' || !info.linkUrlTargetTypeCode) location.href = info.linkUrl;
    else window.open(info.linkUrl);
  };
</script>
<script src="https://showroom.sauce.im/static/js/SauceShowroomLib.js"></script>
<script>
  SauceShowroomLib.setInit({ partnerUniqueId: '파트너 ID' });
  SauceShowroomLib.setPlatform('makeshop');
  SauceShowroomLib.load();
</script>
<!-- 소스 쇼룸 끝 -->
```

`<!--/include_header(1)/-->` 줄은 지우지 않습니다. 이 줄이 기본 상단을 불러와, 1에서 붙인 설치 코드가 이 페이지에도 들어갑니다. 쇼룸 코드는 이 줄보다 아래에 둡니다. 위에 두면 쇼룸이 로그인한 고객을 회원으로 인식하지 않습니다. 코드에서 바꿀 값은 두 가지입니다. `'파트너 ID'`는 플레이어 설치 때와 같은 값으로, `playerPage`는 2에서 **페이지 주소** 버튼으로 확인한 플레이어 페이지 주소로 바꿉니다. 고객이 쇼룸에서 방송 카드나 라이브 배너를 누르면 그 플레이어 페이지로 이동해 방송이 재생됩니다.

**STEP 3.** **페이지 주소** 버튼을 클릭해 만든 페이지의 주소를 확인합니다. 주소는 `/shop/page.html?id=3`처럼 생겼고, `id` 숫자는 몰마다 다릅니다.

<Image src="https://files.readme.io/927fd836f68a71ecaa7821d35cf185fef2deaf8182356f7376457e8d224f4c99---.png" align="center" />

**STEP 4.** 모바일 스킨의 디자인 편집 화면에서도 같은 방법으로 개별 페이지를 만들고 같은 코드를 붙여 넣습니다. 페이지를 추가할 때 **디자인 번호**에 PC 페이지 주소의 `id` 숫자를 넣고 **중복 확인**을 누른 뒤 **확인**을 클릭합니다. 휴대폰으로 PC 페이지 주소를 열면 메이크샵이 같은 번호의 모바일 개별 페이지로 옮겨 줍니다.

<Callout icon="⚠️" theme="warning">
  모바일 개별 페이지가 없거나 디자인 번호가 PC 페이지와 다르면, 휴대폰에서는 「존재하지 않는 페이지 입니다.」 알림이 뜨고 모바일 첫 화면으로 이동합니다.
</Callout>

<Callout icon="📘" theme="info">
  쇼룸에 보일 콘텐츠(진행 중인 방송 · 예정 방송 · 다시보기 · 클립)와 순서는 [**소스 어드민**의 쇼룸 설정](https://docs.sauce.im/docs/showroom)에서 정합니다. 쇼룸의 클립을 누르면 소스클립 플레이어 페이지로 이동합니다.
</Callout>

**STEP 5.** 고객이 쇼룸 페이지로 들어올 수 있게, 몰 메뉴나 배너에 **페이지 주소** 버튼으로 확인한 주소를 연결합니다.

<br />

# 4. 확인하고 적용하기

**STEP 1.** 몰 화면을 열어 확인합니다. 라이브 중인 방송이 있으면 몰 화면 구석에 작은 플레이어가 뜹니다. 쇼룸 페이지에서 방송을 누르면 플레이어 페이지로 이동해 그 방송이 재생됩니다.

<Callout icon="📘" theme="info">
  라이브 중인 방송이 없으면 플레이어는 뜨지 않습니다. 장바구니 · 주문서 · 주문 완료 · 로그인 · 회원 가입 · 마이페이지 · 이용약관 · 개인정보처리방침 · 아이디 · 비밀번호 찾기 페이지에는 라이브 중에도 뜨지 않습니다. 설치가 잘못된 것이 아닙니다.
</Callout>

<Callout icon="📘" theme="info">
  작은 창 왼쪽 위의 확대 버튼을 누르면 방송이 큰 창(모달)으로 열립니다. 휴대폰에서는 큰 창이 화면 전체를 덮습니다. 작은 창을 눌러도 방송은 멈추지 않고, 작은 창의 자리도 그대로입니다.
</Callout>

<Callout icon="📘" theme="info">
  작은 창으로 방송을 보던 고객이 플레이어 페이지에 들어오면 방송이 본문 자리로 옮겨 뜹니다. 이때 영상이 1~3초 멈추고, 방문 수 집계 도구에 플레이어 페이지가 두 번 잡힐 수 있습니다.
</Callout>

**STEP 2.** 휴대폰으로도 같은 페이지를 열어 모바일 스킨에서 플레이어가 뜨는지 확인합니다.

<br />

# 방송 링크 만들기

방송마다 링크 하나를 만들어 알림톡 · 문자 · SNS · 메인 배너에 넣습니다. 플레이어 페이지 주소 뒤에 `&slpBid=`와 라이브 ID를 붙이면 됩니다.

```text
https://몰주소/shop/page.html?id=3&slpBid=라이브 ID
```

고객이 링크로 들어오면 플레이어 페이지가 열리면서 그 방송이 바로 재생됩니다. 라이브 ID는 **소스 어드민**의 **LIVE** > **예정된 라이브**에서 승인 완료된 라이브를 선택하고, 송출 정보 항목에서 확인합니다([라이브 수정과 관리](/docs/live-list-edit#%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EC%86%A1%EC%B6%9C-%EC%A0%95%EB%B3%B4-%ED%99%95%EC%9D%B8)).

<Callout icon="⚠️" theme="warning">
  예전 소스라이브 가이드의 링크(`?broadcastId=라이브 ID`)로는 정한 방송이 뜨지 않고 라이브 중인 방송이 뜹니다. 이미 보낸 알림이나 배너에 예전 링크가 있으면 `slpBid`로 바꿉니다.
</Callout>

<Callout icon="📘" theme="info">
  끝난 라이브의 링크는 다시보기(VOD)로 열립니다. 라이브는 끝나면 VOD로 전환되고, VOD를 비공개로 설정하면 링크로 들어와도 영상과 정보가 보이지 않습니다([VOD 목록과 상세보기](/docs/vod-list)). 시작 전 라이브의 링크는 라이브 예고 화면으로 열리고, 고객은 **알림받기**를 누를 수 있습니다.
</Callout>

<br />

# 선택: 작은 창과 공유 동작 바꾸기

1에서 붙인 설치 코드의 셋째 줄(`SauceLive.Player('init', …)`)에 옵션을 더해 동작을 바꿉니다. 옵션을 더해도 줄 수는 그대로입니다. PC 스킨과 모바일 스킨의 셋째 줄을 모두 고칩니다.

| 하고 싶은 것 | 셋째 줄에 더할 옵션 | 바뀌는 동작 |
|---|---|---|
| 특정 페이지에서 작은 창을 띄우지 않기 | `noFloatingPathList: ['/shop/event.html', '/m/event.html']` | 적은 페이지에서는 작은 창이 뜨지 않습니다. 플레이어 페이지처럼 방송 자리가 있는 페이지에서는 방송이 자리에 뜹니다 |
| 작은 창을 누르면 방송 멈추기 | `floating: { isPauseOnClickEnabled: true }` | 작은 창을 누를 때마다 방송이 멈추고 다시 재생됩니다 |
| 공유한 링크를 정한 페이지로 열기 | `share: { path: '/shop/page.html?id=3', target: 'player' }` | 공유한 링크를 받은 사람은 플레이어 페이지에서 그 방송을 바로 봅니다. `path`는 2에서 **페이지 주소** 버튼으로 확인한 플레이어 페이지 주소로 바꿉니다 |

옵션 두 개를 더한 셋째 줄은 아래와 같습니다.

```html
<script>SauceLive.Player('init', { partnerId: '파트너 ID', platform: 'makeshop', noFloatingPathList: ['/shop/event.html', '/m/event.html'], share: { path: '/shop/page.html?id=3', target: 'player' } });</script>
```

* 경로는 `/`로 시작합니다. 끝에 `*`를 붙이면 그 앞으로 시작하는 모든 주소에 적용됩니다.
* 메이크샵은 PC 주소(`/shop/` · `/html/`)와 모바일 주소(`/m/`)가 달라 둘 다 적습니다.
* `share`의 경로는 하나만 적습니다. PC 경로만 적어도 휴대폰에서는 같은 쿼리로 모바일 페이지가 열립니다.
* `share`를 넣지 않으면 고객이 공유할 때 플레이어를 연 몰 페이지의 주소가 공유됩니다. 공유한 링크를 받은 사람은 그 페이지에서 그 방송을 바로 봅니다.

<br />

<HTMLBlock>{`
<style>
  /* [폰트] Pretendard 설정 */
  @import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css');

  .support-wrapper {
    max-width: 1200px;
    margin: 0 auto;
    font-family: 'Pretendard', -apple-system, sans-serif;
    padding-bottom: 60px;
  }

  .support-header-container {
    text-align: center;
    margin: 60px 0 30px 0;
  }

  /* 메인 타이틀: 도움이 필요하신가요? */
  .support-header {
    font-size: 1.35rem;
    font-weight: 800;
    color: #1e293b;
    margin-bottom: 8px;
    display: block;
  }

  /* 수정된 부분: 부연 설명 문구 스타일 */
  .support-subtext {
    font-size: 0.95rem;      /* 폰트 크기 축소 */
    font-weight: 400;       /* 글자 굵기 보통으로 변경 */
    color: #64748b;         /* 흐린 회색으로 톤다운 */
    line-height: 1.5;
    display: block;
  }

  .tip-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
    margin-top: 20px;
  }

  .tip-item {
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 12px;
    padding: 32px 24px;
    text-decoration: none !important;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    transition: all 0.2s ease-in-out;
    gap: 12px;
    box-sizing: border-box;
  }

  .tip-item:hover {
    transform: translateY(-3px);
    border-color: #FF5F00;
    box-shadow: 0 8px 16px rgba(255, 95, 0, 0.08);
  }

  .tip-icon {
    font-size: 24px;
    width: 48px;
    height: 48px;
    background: rgba(255, 95, 0, 0.08);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .tip-text {
    font-size: 1rem;
    font-weight: 700;
    color: #1e293b;
  }

  @media (max-width: 600px) {
    .tip-grid { grid-template-columns: 1fr; }
  }
</style>

<div class="support-wrapper">
  <div class="support-header-container">
    <b class="support-header">도움이 필요하신가요?</b>
    <span class="support-subtext">
      계정 신청, 연동과 관련된 자세한 내용은 모비두 담당자에게 문의해주세요.
    </span>
  </div>

  <div class="tip-grid">
    <a href="mailto:csm@mobidoo.co.kr" class="tip-item">
      <div class="tip-icon">✉️</div>
      <span class="tip-text">메일로 문의</span>
    </a>

    <a href="https://pf.kakao.com/_CKxeSG" target="_blank" class="tip-item">
      <div class="tip-icon">💬</div>
      <span class="tip-text">카카오톡 채널로 문의</span>
    </a>
  </div>
</div>
`}</HTMLBlock>