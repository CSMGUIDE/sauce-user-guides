---
title: 플레이어와 회원 연동
excerpt: 샵바이로 구축된 파트너사 홈페이지에 소스라이브 플레이어를 설치하고 회원 연동을 설정하는 방법을 안내합니다.
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
이 가이드에서는 샵바이로 구축된 파트너사 홈페이지에 소스라이브 플레이어와 회원 연동을 설정하는 과정에 대해 설명합니다.

이미 샵바이를 이용 중이라면, 간단한 코드 삽입으로 회원 연동과 플레이어를 설치 후 라이브를 진행할 수 있습니다.

<br />

<Webbuildercommon />

<br />

# 회원 연동과 소스라이브 플레이어 설치

## PC Web과 모바일 연동

**STEP 1.** **샵바이**에 로그인 합니다.

**STEP 2.** **내 쇼핑몰 관리** > **관리자 접속**을 클릭합니다.


<Image src="https://files.readme.io/b180899964cb5b79bc42d6d02c2c6f44575a3c4c5cf98c15fe4fc0a83c1b369d-__1.png" align="center" />


<br />

**STEP 3.** 가장 상단의 **전체 메뉴** 클릭 > **서비스관리** > **외부서비스 설정** 을 클릭합니다.


<Image src="https://files.readme.io/8a8fa262669500a28b195155879d50fe6c0b74c00c2a8966c9ca9f64558de497-__2.png" align="center" />


**STEP 4.**  **외부 스크립트** 영역의 **공통 영역 스크립트**에 아래의 코드를 추가 후 **저장**을 클릭합니다.


<Image src="https://files.readme.io/82807d136e43253312727d2322d30f91bd840edb9f114d4b42b732358d83152a-__3.png" align="center" />


```html
<script type="text/javascript" src="https://player.sauceflex.com/static/js/SauceLiveLib.js"></script>
<script>
  const waitForCondition = (conditionFn, interval = 100, timeout = 2000) => {
    return new Promise((resolve, reject) => {
      const startTime = Date.now();
      const checkCondition = () => {
        if (conditionFn()) {
          resolve();
        } else if (Date.now() - startTime > timeout) {
          reject(new Error('Timeout waiting for condition'));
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
      `${defaultExpires ? `;expires=${defaultExpires.toUTCString()}` : ''};SameSite=None;Secure`;
  };

  const getSauceCookie = (name) => {
    const value = document.cookie.match('(^|;) ?' + name + '=([^;]*)(;|$)');
    return value ? unescape(value[2]) : null;
  };

  const deleteSauceCookie = (name) => {
    document.cookie = name + '=; path=/; expires=Thu, 01 Jan 1970 00:00:01 GMT;';
  };

  const copyToClipboard = (message) => {
    const textarea = document.createElement('textarea');
    textarea.value = message;
    document.body.appendChild(textarea);
    textarea.select();
    textarea.setSelectionRange(0, 9999);
    document.execCommand('copy');
    document.body.removeChild(textarea);
  };

  (async () => {
    const params = new URLSearchParams(window.location.search);
    const broadcastId = params.get('broadcastId');

    if (broadcastId) {
     // 오로라 스킨 사용시에는 아래 방식 말고 다른 방식으로 수정이 필요합니다.
      document.body.setAttribute('id', 'sauce_live');
      document.body.style.visibility = 'hidden';
    }

    await waitForCondition(() => window.SauceLiveLib);

    const pathname = window.location.pathname;
    const { memberId, memberName } = sb?.profile ?? {};
    const returnUrl = getSauceCookie('saucelogin');

    if (returnUrl && memberId) {
      deleteSauceCookie('saucelogin');
      window.location.href = returnUrl;
    }

    if (memberId && broadcastId && pathname === '/') {
      window.SauceLiveLib.setInit({ broadcastId: broadcastId });
      window.SauceLiveLib.setMemberObject({ memberId: memberId, nickName: memberId });
      window.SauceLiveLib.load();
      document.body.style.visibility = 'visible';
      deleteSauceCookie('saucelogin');
    } else if (broadcastId && pathname === '/') {
      window.SauceLiveLib.setInit({ broadcastId: broadcastId });
      window.SauceLiveLib.setMemberToken(' ');
      window.SauceLiveLib.load();
      document.body.style.visibility = 'visible';
      deleteSauceCookie('saucelogin');
    }
    
    // 소스라이브의 기본 방송 URL을 사용하지 않기 때문에 기본 기능에 대한 정의가 필요합니다.
    // 아래는 기본 기능 정의를 위한 코드입니다. 추가 기능에 대해서는 고객사의 자사몰 구축 상황에 따라 달라집니다.
    window.addEventListener("message", async (e) => {
      if (typeof e.data === "string") {
        const jsonData = JSON.parse(e.data);
        switch (jsonData.key) {
          case "sauceflexMoveLogin":
            setSauceCookie();
            // 오로라 스킨 사용시에는 별도 로그인 링크를 세팅해주세요.
            window.location.href = '/sign-in';
            break;
          case "sauceflexMoveExit":
            window.history.back();
            break;
          case "sauceflexMoveBanner":
          case "sauceflexMoveReward":
          case "sauceflexMoveProduct":
            if (!jsonData.params.linkUrl) return;
            window.location.href = jsonData.params.linkUrl;
            break;
          case "sauceflexOnShare":
            copyToClipboard(window.location.href);
            window.alert('URL이 복사되었습니다.');
            break;
        }
      }
    });
  })();
</script>

```

<br />

**STEP 5.** 개별 페이지에 소스라이브를 사용하시려면 별도 페이지를 설정([오로라 스킨](https://nhnent.dooray.com/share/pages/WoOk8q6KT1K3MZcLSuyZsw))하여 선택 페이지를 클릭해 위의 코드를 추가해주세요.

**STEP 6.** 개별 페이지를 통한 소스라이브 사용이 아닌 경우 위의 코드를 상단 공통에 추가한 뒤 저장을 클릭하여 아래의 내용을 확인하여 개별 라이브 세팅을 확인할 수 있습니다.

<Callout icon="❗️" theme="error">
  ### 성공적인 연동을 위해 꼭 확인해주세요.

  1. 라이브 URL을 사용해야 하는 경우(사전 마케팅 진행 또는 배너를 통한 라이브 랜딩 처리하는 경우 등) 또는 라이브 시 회원 로그인이 반드시 필요한 경우에는 소스 어드민에서 [라이브를 편성](https://docs.sauce.im/docs/live-scheduling-intro)해 승인 완료 후 라이브ID를 확인해 아래 형태의 URL에 적용해 사용합니다. [👉라이브 ID 확인하기](https://docs.sauce.im/docs/live-list-edit#%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EC%86%A1%EC%B6%9C-%EC%A0%95%EB%B3%B4-%ED%99%95%EC%9D%B8)

     아래의 URL 형식으로 주소창에 입력하면 라이브 편성표와 시작한 라이브를 확인할 수 있습니다.

     - **선택 페이지가 아닌 상단에 추가할 경우** :


       <Image src="https://files.readme.io/53bb375618a5af17f72bc9847f3eceb4fc8bf621bdd6b3c5a92856d98973c6ea-_URL_1.png" align="center" />

     - **선택 페이지에 추가할 경우** :


       <Image src="https://files.readme.io/e26318e27e786f71cc8b36af068d524f609cf19898f94398d90217d0fe8ddc66-_URL_2.png" align="center" />

  2. 오로라 스킨을 사용할 경우에는 개별 jsx 파일 등에서 작업을 진행하면 더욱 효율적으로 사용할 수 있습니다.
</Callout>

<br />

<WebbuilderliveuserguideLink />

<br />

# 더 많은 정보 보기

<Callout icon="➕" theme="default">
  ### 아래 타이틀을 클릭하고 더 많은 🔗연동 정보🔗를 확인해보세요.

  - [상품 연동](https://docs.sauce.im/docs/shopby-product)
  - [모아보기 연동](https://docs.sauce.im/docs/shopby-collect-guide)
</Callout>
