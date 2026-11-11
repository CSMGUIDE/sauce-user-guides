---
title: 플레이어와 회원 연동
excerpt: 아임웹로 구축된 파트너사 홈페이지에 소스라이브 플레이어를 설치하고 회원 연동을 설정하는 방법을 안내합니다.
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: V1.0
---
이 가이드에서는 아임웹으로 구축된 파트너사 홈페이지에 소스라이브 플레이어와 회원 연동을 설정하는 과정에 대해 설명합니다.

이미 아임웹을 이용 중이라면, 간단한 코드 삽입으로 회원 연동과 플레이어 설치 후 라이브를 진행할 수 있습니다.

<Webbuildercommon />

<br />

# 소스라이브 플레이어 설치와 회원 연동

**STEP 1.** **아임웹**에 로그인 합니다.

**STEP 2.** **관리**(어드민) > **디자인 모드** > **메뉴관리**를 클릭합니다.


<Image src="https://files.readme.io/da2e5adcbcdfeb0625df8f1b86cd44b176b1cc83c131ce28a199ab6de510c887-_.png" align="center" />


<br />

**STEP 3.** **상단 메뉴**에서 하위 메뉴를 추가할 위치를 선택한 뒤, + 아이콘을 클릭해 추가할 메뉴를 설정해주세요.

<Callout icon="💭" theme="default">
  ### 현재 예시에서는 EVENT 하단에 LIVE 로 추가했습니다.

  ![](https://files.readme.io/9f488f24e7c4c745e2ddb42f163d1b5b58f27a4b7574cd1af1a94f276009e09e-image.png)
</Callout>

<br />

**STEP 4.** 추가한 **하위 메뉴**의 **설정**을 클릭 후, 고객 사이트에 적합한 내용을 입력해 메뉴 설정을 완료합니다.


<Image src="https://files.readme.io/3f2e65233571f5ecda764a87db965ca15bdf2e6ac9b69263e3fe9a7b0c6763bc-__.png" align="center" width="300px" />


- 아래처럼 **옵션** 항목에서 **메뉴 숨김**, **상단 숨김**, **하단 숨김**, **반복 섹션 숨김** 옵션을 체크하지 않을 경우, UI가 정상적으로 표시되지 않거나 화면이 잘리는 현상이 발생할 수 있습니다.
- **URL** 항목은 **saucelive**로 설정해주세요.
- 그 외 **페이지 제목**, **설명**등은 고객사에 맞게 추가합니다.


<Image src="https://files.readme.io/168811b25d15c6518ee65ddd38d80028640bff6b73507a4c6047abfddb5be2d9-__.png" align="center" width="500px" />


**STEP 5.** 설정이 완료되면 **위젯추가** > **코드**를 선택합니다.


<Image src="https://files.readme.io/f42b4d5832e0e21b711c02b82d4823508c214dce3f21751d69cc27fdbde2ce7f-___.png" align="center" />


<br />

**STEP 6.** 추가된 코드 영역에서 우클릭 후 **가로 영역 확장** 버튼을 선택해 가로 영역을 확보합니다.


<Image src="https://files.readme.io/ce36892ef416cb8a110b60bdb73a0abdb3bb6e480e55c8b7f34bf473493c14f9-_.png" align="center" />


**STEP 7.** **코드 설정** 버튼을 클릭 후 아래 코드를 복사해 추가해주세요.


<Image src="https://files.readme.io/4257f72e0849de7ca7b0b47f16307881fb340392ed2379d78cfce6a03e72e92d-__.png" align="center" />


```
<div id="sauce_live"></div>
<script type="text/javascript" defer id="sauce-live-lib" src="https://player.sauceflex.com/static/js/SauceLiveLib.js"></script>
<script>
    /* --------------------------------------------------------
       STEP 1: 방송 ID 자동 조회 함수
       partnerId만 입력하면 최신 방송 ID를 자동으로 가져옵니다.
    -------------------------------------------------------- */
    async function getBroadcastId() {
        const partnerId = ""; // 필수 입력값으로, 모비두에서 발급받은 파트너 ID를 partner_id 대신 입력하세요.
        if (!partnerId) {
            console.warn('파트너 ID가 설정되지 않았습니다. 방송 ID를 자동으로 확인하기 위해 파트너 ID를 입력해주세요.');
            return null;
        }
        try {
            const broadcastResponse = await fetch(`https://api.sauceflex.com/V1/front/broadcast?partnerId=` + partnerId);
            const broadcastData = await broadcastResponse.json();
            if (broadcastData?.response?.items?.length > 0) {
                const broadcast = broadcastData.response.items[0];
                return broadcast.broadcastId;
            } else {
                console.warn('방송 데이터를 찾을 수 없습니다.');
                return null;
            }
        } catch (error) {
            console.error('방송 ID 조회 중 오류가 발생했습니다:', error);
            return null;
        }
    }

    /* --------------------------------------------------------
       STEP 2: 고객 데이터 자동 조회 함수
       아임웹 고객 데이터를 자동으로 조회하여 값으로 저장해둡니다.
    -------------------------------------------------------- */
    let memberId = null;
    let memberName = null; 
   if ($('.profile-info .sm-padding') && MEMBER_UID ) {
        memberId = MEMBER_UID;
        memberName = $('.profile-info .sm-padding').text().trim();;
    }

    /* --------------------------------------------------------
       STEP 3: 고객 이름 마스킹 (선택 기능)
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
       STEP 4: (선택) 각 기능별 커스터마이징 함수 등록
       배너, 상품, 공유, 리워드 등 클릭 시 기본 동작을 바꾸고 싶을 때 사용
       주석을 해제하고 원하는 방식으로 수정해서 사용하세요.
       해당 기능을 사용하려면 4-7번의 주석을 해제하세요.
       자세한 설명은 아래 문서 참고:
       - 연동 가이드: https://docs.sauce.im/docs/XXXXX
       - 브릿지 payload 정보: https://docs.sauce.im/docs/saucelive-payload
    -------------------------------------------------------- */
    // let config = {
    //     sauceflexMoveBanner: () => {},
    //     sauceflexMoveProduct: () => {},
    //     sauceflexOnShare: () => {},
    //     sauceflexMoveReward: () => {},
    //     sauceflexMoveExit: () => {},
    //     sauceflexMoveCoupon: () => {},
    //     sauceflexMoveLogin: () => {},
    //     sauceflexMoveSlotBanner: () => {},
    // };

    const init = (broadcastId) => {
        if (!broadcastId || broadcastId === 'undefined') return;
        // 4-2. 플레이어 기본 세팅
        window.SauceLiveLib.setInit({ broadcastId, platform: 'IMWEB' });

        // 4-3. 고객 정보 연동
        if (memberId && memberName) window.SauceLiveLib.setMemberObject({ nickName: memberName, memberId });

        // 4-5. (선택) 닉네임/ID 마스킹 사용 시 아래 주석 해제
        // if (memberId) window.SauceLiveLib.setMemberObject({ nickName: maskName(nickName || name), memberId });
        // if (memberId) window.SauceLiveLib.setMemberObject({ nickName: maskName(memberId), memberId });

        // 4-6. 고객 정보가 없을 경우 초기화 처리
        if (!memberId) window.SauceLiveLib.setMemberToken(' ');

        window.SauceLiveLib.load();
    };

    const loadScript = () => {
        return new Promise((resolve, reject) => {
            const script = document.getElementById('sauce-live-lib');
            script.onload = () => resolve(script);
            script.onerror = () => reject(new Error('Failed to load script'));
        });
    };

    loadScript().then(async () => {
        const url = new URL(location.href);
        const broadcastIdParam = url.searchParams.get("broadcastId") ?? await getBroadcastId()
        // 4-1. 방송 ID 설정
        init(broadcastIdParam);
    });
</script>
```

<br />

**STEP 8.** **미리보기**  버튼을 클릭했을 때, 소스라이브 플레이어가 정상적으로 노출되면 연동 완료입니다.


<Image src="https://files.readme.io/1cb53eba17fb476cfff4aee41661e734e91b7661a1866881e346ec15feda2bc9-_.png" align="center" />


**STEP 9.** 소스라이브 플레이어에서 로그인 화면으로 이동한 후, 다시 플레이어 화면으로 정상 복귀 되도록 설정해야 하는 경우 아래 코드를 사용합니다.<br />해당 코드를 **환경설정** > **SEO(검색엔진최적화)** 의 **Header 코드 영역**에 추가해주세요.

```html
<script>
const cookies = document.cookie.split('; ');
let sauceliveLink = '';
for (let cookie of cookies) {
  if (cookie.startsWith('sauceLogin=')) {
    sauceliveLink = cookie.substring(11);
    break;
  }
}
if (sauceliveLink && MEMBER_UID) {
  document.cookie = 'sauceLogin=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/';
  window.location.href = sauceliveLink;
}
</script>
```

<br />


<Image src="https://files.readme.io/3ca3a591bae5098048274aad60b5c86d77f5e581fd9fafdd01c110f8bd74049c-_2025-11-06__2.57.39.png" align="center" />


<br />

<Callout icon="❗️" theme="error">
  ### 성공적인 연동을 위해 꼭 확인해주세요.

  1. 모비두 담당자에게 전달 받은 파트너 ID를 확인 후 코드 내 \*\*const partnerId=" "\*\*에 넣어 적용해주세요.<br />적용했다면, **아임웹 도메인 URL(파트너사가 사용 중인 URL)/saucelive** 링크에서 플레이어의 적용을 확인할 수 있습니다.
  2. 라이브 URL을 사용해야 하는 경우(사전 마케팅 진행 또는 배너를 통한 라이브 랜딩 처리하는 경우 등) 또는 라이브 시 회원 로그인이 반드시 필요한 경우에는 소스어드민에서 [라이브를 편성](https://docs.sauce.im/docs/live-scheduling-intro)해 승인 완료 후 라이브ID를 확인해 아래 형태의 URL에 적용해 사용합니다. [👉라이브 ID 확인하기](https://docs.sauce.im/docs/live-list-edit#%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EC%86%A1%EC%B6%9C-%EC%A0%95%EB%B3%B4-%ED%99%95%EC%9D%B8)


     <Image src="https://files.readme.io/83aafd911ef56437e70c22cfd0100b211be7223e36c762d1cce93f0ac400a7f0-_URL.png" align="center" />



</Callout>

<br />

<WebbuilderliveuserguideLink />

<br />

# 더 많은 정보 보기

<Callout icon="➕" theme="default">
  ### 아래 타이틀을 클릭하고 더 많은 🔗연동 정보🔗를 확인해보세요.

  - [앱 설치와 상품 연동](https://docs.sauce.im/docs/imweb-product)
  - [주문 연동](https://docs.sauce.im/docs/imweb-order)
  - [플레이어 플로팅 구현](https://docs.sauce.im/docs/imweb-saucelive-custom-floating)
  - [연동 시 상세 기능](https://docs.sauce.im/docs/imweb-easy-integration-guide)
</Callout>
