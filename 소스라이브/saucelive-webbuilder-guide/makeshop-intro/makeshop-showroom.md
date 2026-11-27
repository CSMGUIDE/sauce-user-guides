---
title: 쇼룸 연동
excerpt: 메이크샵에 쇼룸을 설치해 라이브·VOD·클립 콘텐츠를 큐레이션별로 한 곳에 전시하는 방법을 안내합니다.
deprecated: false
hidden: true
metadata:
  robots: index
next:
  description: V1.0
---
**쇼룸**은 라이브, VOD, 클립 등의 콘텐츠를 큐레이션 별로 운영하고 한 곳에서 전시할 수 있는 기능을 제공합니다.

이 가이드를 통해 메이크샵으로 구축된 파트너사 홈페이지에 **쇼룸**을 설치해 연동할 수 있습니다.

> 📘 쇼룸 설치를 성공적으로 진행하기 위해서는,
>
> 1. **소스라이브**나 **소스클립** 파트너 계약을 완료하고 [모비두 담당자](mailto:csm@mobidoo.co.kr)에게 파트너 계정을 발급 받아야 합니다.
> 2. 계정 발급 후, [메이크샵과 소스라이브 연동](https://docs.sauce.im/docs/makeshop-saucelive-web-sdk)에서 플레이어를 설치하고 로그인을 연동한 뒤 사용할 수 있습니다.

<br />

# 쇼룸 설치

## PC Web 연동

**STEP 1.** [메이크샵](https://www.makeshop.co.kr/)에 로그인합니다.

**STEP 2.** **디자인** > **디자인 스킨 관리** > 내 쇼핑몰 스킨 **PC**에서 **디자인 편집**을 클릭합니다.

<Image align="center" src="https://files.readme.io/5020a33ee2ae8592004b1781888457143ec46477eb0a84cf9adf5e6de6c9d1f6-_step1_250922.png" />

**STEP 3.** **페이지 추가**  를 클릭 후 팝업 화면에서 **화면 선택**은 **개별 페이지** 로 선택합니다.

> 📘 단, 페이지명은 쇼룸의 브라우저 탭 제목 영역에 동일한 이름으로 표시됩니다.
>
> 고객사에서 설정을 원하는 페이지명으로 설정합니다.
>
> <Image align="center" src="https://files.readme.io/499dcb584b96f51ccb3c14c90d0a6930465cee3d996bba990e3eccf1960ae2ff---.png" />

<Image align="center" src="https://files.readme.io/7865af6d7c71eb5162028f763d95048a10b3a2e250b36754a4a9e913840a475f---.png" />

**STEP 4.** 추가한 **개별페이지**의 디자인 편집 영역에 아래의 코드를 붙여 넣은 후, **저장**을 클릭합니다.

<Callout icon="📘" theme="info">
  아래 코드는 간편인증을 하여 전체 페이지를 보여주는 예시 코드입니다.

  더 구체적인 설정을 하고 싶으신 경우, [쇼룸 기본 사용법](https://docs.sauce.im/docs/showroom-library-manual) 가이드를 참고해 주세요.
</Callout>

<Image align="center" src="https://files.readme.io/b971504589edf6d0d973159a5e7f19aac7efa9139ee2f58751c22047cc39e748---.png" />

<br />

```html
<!--/script_scroll(1)/-->
<div id="wrap">
  <!--/include_header(1)/-->

  <div id="contentWrapper">
    <div id="contentWrap">
      <div id="content">
        <div id="sauce-showroom"></div>
      </div><!-- #content -->
    </div><!-- #contentWrap -->
  </div><!-- #contentWrapper -->

  <hr />
  <!--/include_footer(1)/-->
</div><!-- #wrap -->


<script type="text/javascript" charset="UTF-8"
  src="https://showroom.sauce.im/static/js/SauceShowroomLib.js"></script>

<script>
  /* --------------------------------------------------------
    쇼룸 이벤트 설정
  -------------------------------------------------------- */
  window.sauceShowroom = {
            // 라이브 플레이어 이동 시 이벤트
    sauceShowroomMoveSauceLivePlayer: (jsonStr) => {
      let broadcastInfo;

      try {
        broadcastInfo = JSON.parse(jsonStr);
      } catch (e) {
        console.warn('해당 부분에서 에러가 발생하는 경우, 모비두 담당자에게 에러 정보와 함께 문의해 주세요.', e);
        return;
      }

      try {
            // 라이브 플레이어가 임베딩된 페이지 이동
            // 메이크샵 라이브설치에서 만들어진 page 주소의 id를 정확히 기입해주세요.
           window.location.href = '/shop/page.html?id=1&broadcastId=' + broadcastInfo.broadcastId;
      } catch (e) {
        console.warn('라이브 플레이어 처리 중 에러가 발생했습니다.', e);
      }
    }
  };
</script>

<script>
        /* --------------------------------------------------------
         고객 이름 마스킹 함수 (선택 기능)
         필요 시 고객 이름을 가려서 표시할 수 있습니다. 예) 홍길동 → 홍길*
        -------------------------------------------------------- */
        function maskName(name) {
            if (name.length <= 2) return name;
            const firstTwo = name.substring(0, 2);
            const stars = '*'.repeat(name.length - 2);
            return firstTwo + stars;
        }
        /**
         * (선택) 커스텀 마스킹 예시도 포함되어 있으니 필요시 주석 해제하여 사용 가능
         */

        /* --------------------------------------------------------
         페이지 로드 시 실행되는 메인 로직
        -------------------------------------------------------- */
    window.addEventListener('DOMContentLoaded', async () => {
            // 고객 정보 세팅 (메이크샵 치환 코드)
    const memberId = "<!--/user_id/-->";
    const userName = "<!--/user_name/-->";

            // 쇼룸 초기화
            window.SauceShowroomLib.setInit({ partnerUniqueId: '파트너ID를 여기에 입력해주세요.' });

            // 테마 설정 (호출하지 않는 경우 기본 테마가 설정되므로, 커스텀 테마를 적용하고 싶으신 경우 설정해주세요.)
            // const themeId = '테마ID를 여기에 입력해주세요.';
            // window.SauceShowroomLib.setThemeUniqueId(themeId);
          
            // 고객 정보 연동하여 간편인증 (로그인시 동작)
            // 닉네임/ID 마스킹 미사용하는 경우
            // if (memberId && userName) window.SauceShowroomLib.setMemberObject({ memberId, nickname: userName });
            // 닉네임/ID 마스킹 사용하는 경우
           if (memberId && userName) {
          window.SauceShowroomLib.setMemberObject({
          memberId,nickname: maskName(userName)
      });
    }

           // 전체 페이지 보여주기
          window.SauceShowroomLib.load({ elementId: 'sauce-showroom' });
  });
</script>

<style>
  #content #sauce-showroom { width: 100%; }
  #sauce-showroom {
      padding: 8px;
  }
  #sauce-showroom button span { visibility: visible; }
</style>
```

<br />

**STEP 5.** **페이지 주소**  버튼을 클릭하여 현재 만든 페이지에서 직접 확인합니다.

<Image align="center" src="https://files.readme.io/927fd836f68a71ecaa7821d35cf185fef2deaf8182356f7376457e8d224f4c99---.png" />

이후, 쇼룸이 정상적으로 노출되면 연동 완료입니다.

<br />

## 모바일 연동

**STEP 1.** [메이크샵](https://www.makeshop.co.kr/)에 로그인합니다.

**STEP 2.** **디자인** > **디자인 스킨 관리** > 내 쇼핑몰 스킨 **모바일**에서 **디자인 편집**을 클릭합니다.

<Image align="center" src="https://files.readme.io/a40f778c8ef670cdfec43a565b1bb6fb60d94f0e26c48e17479e0945e68f9a49-__step1_250922_1.png" />

<br />

> ❗️ 이지팩 스킨을 사용 시, 코드 삽입이 불가능합니다. 반드시 아래의 모바일 4.0 디자인으로 연동을 진행해주세요.
>
> **디자인 스킨 추가** 메뉴 또는 **디자인 스킨 관리**에서 + 스킨 추가 버튼 눌러서 추가할 수 있습니다.
>
> <Image align="center" width="600px" src="https://files.readme.io/67f283fad5e1840a6b43aef24ce99cacc1e18abe23cafc551ccd0f85b6cd3b6c-step1__250922.png" />

**STEP 3.** **페이지 추가**  를 클릭 후 팝업 화면에서 **화면 선택**은 **개별 페이지** 로 선택합니다.

> 📘 단, 페이지명은 쇼룸의 브라우저 탭 제목 영역에 동일한 이름으로 표시됩니다.
>
> 고객사에서 설정을 원하는 페이지명으로 설정합니다.
>
> <Image align="center" src="https://files.readme.io/89080b3270cfffa0bfb9dcb17d5be28acaa84b1f286284961c13eab823f978fb---.png" />

<Image align="center" src="https://files.readme.io/7865af6d7c71eb5162028f763d95048a10b3a2e250b36754a4a9e913840a475f---.png" />

**STEP 4.** 추가한 **개별페이지**의 디자인 편집 영역에 아래의 코드를 붙여 넣은 후, **저장**을 클릭합니다.

<Callout icon="📘" theme="info">
  아래 코드는 간편인증을 하여 전체 페이지를 보여주는 예시 코드입니다.

  더 구체적인 설정을 하고 싶으신 경우, [쇼룸 기본 사용법](https://docs.sauce.im/docs/showroom-library-manual) 가이드를 참고해 주세요.
</Callout>

<Image align="center" src="https://files.readme.io/b971504589edf6d0d973159a5e7f19aac7efa9139ee2f58751c22047cc39e748---.png" />

```html
<!--/script_scroll(1)/-->
<div id="wrap">
  <!--/include_header(1)/-->

  <div id="contentWrapper">
    <div id="contentWrap">
      <div id="content">
        <div id="sauce-showroom"></div>
      </div><!-- #content -->
    </div><!-- #contentWrap -->
  </div><!-- #contentWrapper -->

  <hr />
  <!--/include_footer(1)/-->
</div><!-- #wrap -->


<script type="text/javascript" charset="UTF-8"
  src="https://showroom.sauce.im/static/js/SauceShowroomLib.js"></script>

<script>
  /* --------------------------------------------------------
    쇼룸 이벤트 설정
  -------------------------------------------------------- */
  window.sauceShowroom = {
            // 라이브 플레이어 이동 시 이벤트
    sauceShowroomMoveSauceLivePlayer: (jsonStr) => {
      let broadcastInfo;

      try {
        broadcastInfo = JSON.parse(jsonStr);
      } catch (e) {
        console.warn('해당 부분에서 에러가 발생하는 경우, 모비두 담당자에게 에러 정보와 함께 문의해 주세요.', e);
        return;
      }

      try {
            // 라이브 플레이어가 임베딩된 페이지 이동
            // 메이크샵 라이브설치에서 만들어진 page 주소의 id를 정확히 기입해주세요.
           window.location.href = '/shop/page.html?id=1&broadcastId=' + broadcastInfo.broadcastId;
      } catch (e) {
        console.warn('라이브 플레이어 처리 중 에러가 발생했습니다.', e);
      }
    }
  };
</script>

<script>
        /* --------------------------------------------------------
         고객 이름 마스킹 함수 (선택 기능)
         필요 시 고객 이름을 가려서 표시할 수 있습니다. 예) 홍길동 → 홍길*
        -------------------------------------------------------- */
        function maskName(name) {
            if (name.length <= 2) return name;
            const firstTwo = name.substring(0, 2);
            const stars = '*'.repeat(name.length - 2);
            return firstTwo + stars;
        }
        /**
         * (선택) 커스텀 마스킹 예시도 포함되어 있으니 필요시 주석 해제하여 사용 가능
         */

        /* --------------------------------------------------------
         페이지 로드 시 실행되는 메인 로직
        -------------------------------------------------------- */
    window.addEventListener('DOMContentLoaded', async () => {
            // 고객 정보 세팅 (메이크샵 치환 코드)
    const memberId = "<!--/user_id/-->";
    const userName = "<!--/user_name/-->";

            // 쇼룸 초기화
            window.SauceShowroomLib.setInit({ partnerUniqueId: '파트너ID를 여기에 입력해주세요.' });

            // 테마 설정 (호출하지 않는 경우 기본 테마가 설정되므로, 커스텀 테마를 적용하고 싶으신 경우 설정해주세요.)
            // const themeId = '테마ID를 여기에 입력해주세요.';
            // window.SauceShowroomLib.setThemeUniqueId(themeId);
          
            // 고객 정보 연동하여 간편인증 (로그인시 동작)
            // 닉네임/ID 마스킹 미사용하는 경우
            // if (memberId && userName) window.SauceShowroomLib.setMemberObject({ memberId, nickname: userName });
            // 닉네임/ID 마스킹 사용하는 경우
           if (memberId && userName) {
          window.SauceShowroomLib.setMemberObject({
          memberId,nickname: maskName(userName)
      });
    }

           // 전체 페이지 보여주기
          window.SauceShowroomLib.load({ elementId: 'sauce-showroom' });
  });
</script>

<style>
  #content #sauce-showroom { width: 100%; }
  #sauce-showroom {
      padding: 8px;
  }
  #sauce-showroom button span { visibility: visible; }
</style>
```

**STEP 5.** **페이지 주소**  버튼을 클릭하여 현재 만든 페이지에서 직접 확인합니다.

<Image align="center" src="https://files.readme.io/927fd836f68a71ecaa7821d35cf185fef2deaf8182356f7376457e8d224f4c99---.png" />

이후, 쇼룸이 정상적으로 노출되면 연동 완료입니다.

<br />

***

# 더 많은 정보 보기

<Callout icon="➕" theme="default">
  ### 아래 타이틀을 클릭하고 더 많은 🔗연동 정보🔗를 확인해보세요.

  * [메이크샵과 소스라이브 연동](https://docs.sauce.im/docs/makeshop-saucelive-web-sdk)
  * [상품 연동](https://docs.sauce.im/docs/makeshop-product)
</Callout>