---
title: 모아보기 연동
excerpt: 샵바이에 소스라이브 모아보기를 설치해 다시보기 VOD, 최신 라이브, 라이브 예고 영역을 구성하는 방법을 안내합니다
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
모아보기란, 라이브 종료 후 VOD로 전환된 콘텐츠, 예정된 라이브 또는 진행 중인 라이브를 한 화면에서 볼 수 있도록 모아둔 공간입니다.

이 가이드에서는 샵바이로 구축된 파트너사 홈페이지에 **소스라이브 모아보기**를 설치해 라이브 다시보기나 최신 라이브 영역, 라이브 예고 영역을 설정할 수 있습니다.

> 📘 모아보기 설치를 성공적으로 진행하기 위해서는,
>
> 1. **소스라이브** 파트너 계약을 완료하고 [모비두 담당자](mailto:csm@mobidoo.co.kr)에게 파트너 계정을 발급 받아야 합니다.
> 2. 모아보기 연동은 회원 연동과 라이브 설치를 완료한 후에 사용 가능합니다.

# 모아보기 연동

## PC Web과 모바일 연동

**STEP 1.** **샵바이**에 로그인 합니다.

**STEP 2.** **내 쇼핑몰 관리** > **관리자 접속**을 클릭합니다.

<Image align="center" src="https://files.readme.io/b180899964cb5b79bc42d6d02c2c6f44575a3c4c5cf98c15fe4fc0a83c1b369d-__1.png" />

**STEP 3.** **전시 관리** > **기획전 관리** > **기획전 등록**에서 새로운 기획전 페이지를 작성 합니다.

> 📘
>
> **샵바이**에서는 **기획전 등록**을 통해 생성한 페이지를 소스 라이브 모아보기 페이지로 사용합니다.

<Image align="center" src="https://files.readme.io/7bfccbae63db9370cb49775754a75bb2f8eb29902b642d6639fc0a5c48ef6af8-__2.png" />

<br />

<Image align="center" src="https://files.readme.io/a45f003440d2b94466b1cc19112162d642346020123b1b702cd402402a3ec6f8-Untitled_Video_February_27_2025_2_12_PM.gif" />

* 기획전 등록을 위해 필수 항목은 입력을 해주세요.
* **기획전명**의 경우, 모아보기 상단의 제목으로 표시됩니다. 이를 고려해 **기획전명**을 입력해주세요.

<Image align="center" src="https://files.readme.io/de49527c24a6ad53d7d02eae801fe20f0852ed0bb584e3f95848b21d1ec5ddec-__.png" />

* 상품과 쿠폰 관련 영역은 모아보기 페이지에서 미노출 되도록 코드로 설정해두었습니다.

<br />

> ❗️ 확인해주세요.
>
> 기획전 등록을 완료하고 기획전 목록에서 확인하면, **기획전 번호**를 확인할 수 있습니다.
>
> <Image align="center" src="https://files.readme.io/14b33662da1763f68510c94c4c0b4aa29571a54562cf5d89e6b0028aba5440ac-__.png" />
>
> **샵바이도메인URL/event/\{기획전 번호}** 로 모아보기 페이지에 접근 가능하며 아래 코드에 추가가 필요합니다.

<br />

**STEP 4.** 가장 상단의 **전체 메뉴** 클릭 > **서비스관리** > **외부서비스 설정** 을 클릭합니다.

<Image align="center" src="https://files.readme.io/8a8fa262669500a28b195155879d50fe6c0b74c00c2a8966c9ca9f64558de497-__2.png" />

<br />

**STEP 5.**  **공통 영역 스크립트**에 아래의 코드를 추가해주세요.\
 (소스 라이브 설치가 이미 완료되었다면 **STEP 6.**&#xBC88;을 참고해주세요.)

> ❗️ 확인해주세요.
>
> 모비두 담당자에게 전달 받은 **파트너 ID** 를 확인 후  **const partnerId = " "**&#xC5D0; 해당 **파트너ID**로 변수명을 수정해야 합니다.

```html
<div id="sauce_collect"></div>
<script type="text/javascript" src="https://collection.sauceflex.com/static/js/SauceWebLib.js"></script>
<script>

  function flexCollectMoveBroadcast(params) {
    const regex = /\/broadcast\/([^?]+)/;
    const match = params.broadcastUrl.match(regex);
    if (!match) return;
    const broadcastId = match[1];

    // 오로라스킨 사용시에 사용하는 경우는 별도 링크 처리가 필요합니다.
    window.location.href = "?broadcastId=" + broadcastId;
  }

  (async () => {
    const path = window.location.pathname;
    const searchParams = new URLSearchParams(window.location.search)
   
    // 위에서 등록한 기획전 번호를 추가해주세요
    if (path === "/event/기획전번호"||searchParams.get('event')==='기획전번호') {
      await waitForCondition(() => window.SauceWebLib);
      const main = document.querySelector("main");
      main.setAttribute("id", "sauce_collect");
      main.style = "position: relative; z-index: 1;";

      // 모비두에서 확인 받은 파트너 ID 를 정확히 입력해주세요
      const partnerId = "";
      window.SauceWebLib.setInit({ partnerId: partnerId, searchBar: false });
      window.SauceWebLib.load();
    }
  })();
</script>

```

<br />

**STEP 6** **\[라이브와 모아보기를 모두 사용하는 경우]** 기획전 페이지에 접속 시 라이브 모아보기 페이지를 확인할 수 있습니다. 라이브 페이지와 같이 사용할 경우 아래 코드를 참고해서 **공통 영역 스크립트** 에 추가해서 사용해 주세요.

**(예시 코드)**

```html
<script type="text/javascript" src="https://player.sauceflex.com/static/js/SauceLiveLib.js"></script>
<script type="text/javascript" src="https://collection.sauceflex.com/static/js/SauceWebLib.js"></script>
<script>
  function flexCollectMoveBroadcast(params) {
    const regex = /\/broadcast\/([^?]+)/;
    const match = params.broadcastUrl.match(regex);
    if (!match) return;
    const broadcastId = match[1];

    // 오로라스킨 사용시에 사용하는 경우는 별도 링크 처리가 필요합니다.
    window.location.href = window.location.origin + "?broadcastId=" + broadcastId;
  }

  const waitForCondition = (conditionFn, interval = 100, timeout = 2000) => {
    return new Promise((resolve, reject) => {
      const startTime = Date.now();
      const checkCondition = () => {
        if (conditionFn()) {
          resolve();
        } else if (Date.now() - startTime > timeout) {
          reject(new Error("Timeout waiting for condition"));
        } else {
          setTimeout(checkCondition, interval);
        }
      };
      checkCondition();
    });
  };

  const setSauceCookie = () => {
    const defaultExpires = new Date();
    defaultExpires.setDate(defaultExpires.getDate() + 1);
    document.cookie = `saucelogin=${window.location.href};path=/` +
      `${defaultExpires ? `;expires=${defaultExpires.toUTCString()}` : ""};SameSite=None;Secure`;
  };

  const getSauceCookie = (name) => {
    const value = document.cookie.match("(^|;) ?" + name + "=([^;]*)(;|$)");
    return value ? unescape(value[2]) : null;
  };

  const deleteSauceCookie = (name) => {
    document.cookie = name + "=; path=/; expires=Thu, 01 Jan 1970 00:00:01 GMT;";
  };

  const copyToClipboard = (message) => {
    const textarea = document.createElement("textarea");
    textarea.value = message;
    document.body.appendChild(textarea);
    textarea.select();
    textarea.setSelectionRange(0, 9999);
    document.execCommand("copy");
    document.body.removeChild(textarea);
  };

  (async () => {
    const params = new URLSearchParams(window.location.search);
    const broadcastId = params.get("broadcastId");

    if (broadcastId) {
      // 개별 빈 페이지라면 아래 setAttribute 코드는 수정될 수 있습니다.
      document.body.setAttribute("id", "sauce_live");
      document.body.style.visibility = "hidden";
    }

    await waitForCondition(() => window.SauceLiveLib);

    const pathname = window.location.pathname;
    const { memberId, memberName } = sb?.profile ?? {};
    const returnUrl = getSauceCookie("saucelogin");

    // 로그인 이후 리다이렉트를 위한 코드입니다.
    if (returnUrl && memberId) {
      deleteSauceCookie("saucelogin");
      window.location.href = returnUrl;
    }

    if (memberId && broadcastId && pathname === "/") {
      window.SauceLiveLib.setInit({ broadcastId: broadcastId });
      window.SauceLiveLib.setMemberObject({
        memberId: memberId,
        nickName: memberId,
      });
      window.SauceLiveLib.load();
      document.body.style.visibility = "visible";
      deleteSauceCookie("saucelogin");
    } else if (broadcastId && pathname === "/") {
      window.SauceLiveLib.setInit({ broadcastId: broadcastId });
      window.SauceLiveLib.setMemberToken(" ");
      window.SauceLiveLib.load();
      document.body.style.visibility = "visible";
      deleteSauceCookie("saucelogin");
    }

    // 소스라이브의 기본 방송 URL을 사용하지 않기 때문에 기본 기능에 대한 정의가 필요합니다.
    // 아래는 기본 기능 정의를 위한 코드입니다.
    window.addEventListener("message", async (e) => {
      if (typeof e.data === "string") {
        const jsonData = JSON.parse(e.data);
        switch (jsonData.key) {
          // 별도 지정된 로그인 페이지가 존재할 경우 아래의 링크(/pages/sign-in/sign-in.html)를 변경해주세요.
          case "sauceflexMoveLogin":
            setSauceCookie();
            window.location.href = "/sign-in";
            break;
          case "sauceflexMoveExit":
            // 현재 페이지에서 닫기 클릭 시 뒤로 가기로 세팅되어 있습니다.
            window.history.back();
            break;
          case "sauceflexMoveBanner":
            // 배너 링크 클릭 시 linkUrl이 없는 케이스에 대해서는 동작하지 않는 예시입니다.
            if (!jsonData.params.linkUrl) return;
            window.location.href = jsonData.params.linkUrl;
            break;
          case "sauceflexMoveReward":
            if (!jsonData.params.linkUrl) return;
            window.location.href = jsonData.params.linkUrl;
            break;
          case "sauceflexMoveProduct":
            if (!jsonData.params.linkUrl) return;
            window.location.href = jsonData.params.linkUrl;
            break;
          // 공유하기 기본 기능 정의는 현재 URL 복사 처리하여 세팅합니다.
          case "sauceflexOnShare":
            copyToClipboard(window.location.href);
            window.alert("URL이 복사되었습니다.");
            break;
        }
      }
    });
  })();

  (async () => {
    const path = window.location.pathname;
    const searchParams = new URLSearchParams(window.location.search)
   
    // 위에서 등록한 기획전 번호를 추가해주세요
    if (path === "/event/기획전번호"||searchParams.get('event')==='기획전번호') {
      await waitForCondition(() => window.SauceWebLib);
      const main = document.querySelector("main");
      main.setAttribute("id", "sauce_collect");
      main.style = "position: relative; z-index: 1;";

      // 모비두에서 확인 받은 파트너 ID를 정확히 입력해주세요
      const partnerId = "";
      window.SauceWebLib.setInit({ partnerId: partnerId, searchBar: false });
      window.SauceWebLib.load();
    }
  })();
</script>

```

<br />

> 📘 설정 중 문의 사항은 모비두 담당자 [메일](mailto:csm@mobidoo.co.kr) 또는 [카카오톡 채널](https://pf.kakao.com/_CKxeSG)로 연락해주세요.

<br />

<br />

# 더 많은 정보 보기

<Callout icon="➕" theme="default">
  ### 아래 타이틀을 클릭하고 더 많은 🔗연동 정보🔗를 확인해보세요.

  * [플레이어와 회원 연동](https://docs.sauce.im/docs/shopby-saucelive)
  * [상품 연동](https://docs.sauce.im/docs/shopby-collect-guide)
</Callout>