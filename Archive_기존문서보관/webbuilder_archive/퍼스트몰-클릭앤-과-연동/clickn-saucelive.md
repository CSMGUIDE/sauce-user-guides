---
title: 회원 연동과 라이브 설치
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
이 가이드에서는 퍼스트몰 (클릭앤) 으로 구축된 파트너사 홈페이지에 소스라이브 플레이어를 설치하고, 회원 연동을 하는 과정에 대해 설명합니다. 

이미  퍼스트몰 (클릭앤) 이용 중이라면, 간단한 코드 삽입으로 쉽게 회원 연동과 소스라이브 플레이어를 설치하고 라이브를 진행할 수 있습니다.

<br />

> 📘 연동을 성공적으로 진행하기 위해서는,
>
> 먼저 소스라이브 파트너 계약을 완료하고 [모비두 담당자](mailto:csm@mobidoo.co.kr)에게 파트너 계정을 발급받아야 합니다.

<br />

# 회원 연동과 소스라이브 플레이어 설치

## PC Web과 모바일 연동

**STEP 1.** **퍼스트몰 (클릭앤)** 에 로그인 합니다.

<Image align="center" width="1500px" src="https://files.readme.io/a7fd0130b3baaa56ea5766e020acd228c3f29a3da26d4dc66cc6736eaca6dac5-_2025-04-11__4.05.57.png" />

<br />

**STEP 2.** 사이트 관리  >  **페이지** 를 클릭합니다.

**STEP 3.** 가장 상단의 **새 페이지 추가** 클릭하여 아래처럼 페이지를 추가합니다.

<Image align="center" src="https://files.readme.io/2dc0a5db7257c4a8dbc320865e41235da39550c2816d9ba9258fea35fd444f06-_2025-04-09__11.00.52.png" />

<br />

**STEP 4.**  **설정** 영역의 **검색엔진 최적화 설정** **HTML 태그 직접 입력** 에 코드를 추가 후 **저장**을 클릭합니다.

<Image align="center" src="https://files.readme.io/c30e210d61ead980537889b688d14396b43b809d8c03e58ff90a9bb1c1827f3b-_2025-04-11__4.10.32.png" />

```html
<!-- head 태그에 추가 -->
<script type="text/javascript" src="https://player.sauceflex.com/static/js/SauceLiveLib.js"></script>
<script>
  const waitForElement = (sel, i = 100, t = 5000) =>
    new Promise((res, rej) => {
      const s = Date.now();
      const f = () => {
        const e = document.querySelector(sel);
        if (e) return res(e);
        if (Date.now() - s > t) return rej(`Element "${sel}" not found`);
        setTimeout(f, i);
      };
      f();
    });

  function copyToClipboard(message: string) {
    const textarea = document.createElement('textarea');
    textarea.value = message;
    document.body.appendChild(textarea);
    textarea.select();
    textarea.setSelectionRange(0, 9999);
    document.execCommand('copy');
    document.body.removeChild(textarea);
  }
</script>

<!-- footer 태그에 추가 -->
<script>
  const url = new URL(window.location.href);
  const broadcastId = url.searchParams.get('broadcastId');

  window.addEventListener('DOMContentLoaded', async () => {
    if (url.pathname === '/pages/saucelive' && broadcastId) {
      await waitForElement('#skinLayoutWrap');

      if (USER) {
        const nickName = USER.slice(0, 2) + '*'.repeat(USER.length - 2);
        window.SauceLiveLib.setInit({ broadcastId, id: 'skinLayoutWrap' });
        window.SauceLiveLib.setMemberObject({ memberId: USER, nickName });
        window.SauceLiveLib.load();
      } else {
        window.SauceLiveLib.setInit({ broadcastId, id: 'skinLayoutWrap' });
        window.SauceLiveLib.setMemberToken(' ');
        window.SauceLiveLib.load();
      }

      window.addEventListener('message', function (e) {
        if (typeof e.data === 'string') {
          const jsonData = JSON.parse(e.data);
          switch (jsonData.key) {
            case 'sauceflexMoveLogin':
              // 별도 지정된 로그인 페이지가 존재할 경우 아래 링크(/members/login)를 변경해주세요
              window.location.href = '/members/login';
              break;
            case 'sauceflexMoveExit':
              window.history.back();
              break;
            case 'sauceflexMoveBanner':
              window.location.href = jsonData.params.linkUrl;
              break;
            case 'sauceflexMoveReward':
              window.location.href = jsonData.params.linkUrl;
              break;
            case 'sauceflexMoveProduct':
              window.location.href = jsonData.params.linkUrl;
              break;
            case 'sauceflexOnShare':
              copyToClipboard(window.location.href);
              const wapper = document.querySelector('#skinLayoutWrap');
              const sauceLivePlayer = wapper.querySelector('#sauce_iframe');
              if (!sauceLivePlayer?.contentWindow) return;
              sauceLivePlayer.contentWindow.postMessage(
                `{
                  "params": "URL이 복사되었습니다.",
                  "type": "sauceflexOpenCustomModal"
                }`,
                '*'
              );
              break;
            case 'sauceflexMoveCoupon':
              if (!jsonData.params.linkUrl) return;
              window.location.href = jsonData.params.linkUrl;
              break;
          }
        }
      });
    }
  });
</script>


```

**STEP 4.**  코드 설정이 완료되면 라이브 등록이후 확인되는 broadcastId 를 query param 으로 추가시 라이브 방송이 랜딩됩니다.

```text
https://XXXX.clickn.co.kr/pages/saucelive?broadcastId={broadcastId}
```

> 📘
>
> 성공적으로 회원 연동과 플레이어 설치를 완료 했다면 [라이브 준비하기](https://docs.sauce.im/docs/%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EC%A4%80%EB%B9%84%ED%95%98%EA%B8%B0-1) 에서 라이브를 준비하는 과정을 확인하고 실제 [라이브 편성하기](https://docs.sauce.im/docs/%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EB%A7%8C%EB%93%A4%EA%B8%B0)를 해볼 수 있습니다. 
>
> 라이브ID 는 라이브 편성, 준비 단계에서 확인할 수 있습니다.
