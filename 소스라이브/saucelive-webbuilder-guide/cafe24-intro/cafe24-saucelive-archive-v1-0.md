---
title: ㄴarchive v1.0 플레이어와 회원 연동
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
이 가이드에서는 카페24로 구축된 파트너사 홈페이지에 소스라이브 플레이어와 회원 연동을 설정하는 과정에 대해 설명합니다.

이미 카페24를 이용 중이라면, 간단한 코드 삽입으로 쉽게 회원 연동과 플레이어를 설치 후 라이브를 진행할 수 있습니다.

<Webbuildercommon />

<br />

# 소스라이브 플레이어 설치와 회원 연동

## PC Web 연동

**STEP 1.** [카페24](https://www.cafe24.com/)에 **대표운영자**로 로그인합니다.

<Image align="center" width="300px" src="https://files.readme.io/ebb5cc4-1_.png" />

**STEP 2.** **디자인 (PC/모바일)** > **디자인 대시보드** > **디자인 보관함** > **PC탭**에서 소스라이브를 적용할 디자인을 선택 후 **복사**합니다. 이는 실제 운영 중인 페이지에 영향이 가지 않도록 하기 위해서입니다.

<Image align="center" src="https://files.readme.io/32f050056f1ee7e6445eb7df89488ff9bfcd135042143bf7c03151b753ab981f-_.png" />

<br />

**STEP 3.** 복사된 디자인의 **디자인 편집** 버튼을 클릭해 **스마트 디자인 Easy** 화면으로 이동합니다.

<Image align="center" src="https://files.readme.io/782598a832702d6e524523c2a7f0d7bca57a62153edfe4002b2453926851b425-_.png" />

<br />

**STEP 4.** 하단의 **HTML 수정**을 클릭해 **스마트 디자인** 화면으로 이동합니다.

<Image align="center" src="https://files.readme.io/69af56702232bb2217bcc5e7667ca2141b4e1bc7c3fc65b4fd8c8cf420035c4c-_.png" />

<br />

**STEP 5.** 왼쪽 하단 **폴더추가** 버튼을 클릭해 노출된 팝업 화면에서 폴더명 항목에 **saucelive**를 입력 후 **저장**을 클릭합니다. 해당 폴더가 추가된 것을 확인할 수 있습니다.

<Image align="center" src="https://files.readme.io/70e8d80009fa5603d844a52aa7568906bdf4819d73991d6622aa3842de5dfe87-.png" />

<br />

**STEP 6.** 왼쪽 하단 **화면추가** 버튼을 클릭해 노출된 팝업 화면에서 앞에서 추가한 **saucelive** 폴더를 클릭합니다. **저장 경로**는 **saucelive**로 지정되고, **파일명** 항목에는 **saucelive.html**를 입력 후 **저장**을 클릭합니다.

<Image align="center" src="https://files.readme.io/22d7f8d88e34647f591d2881d109022b457ce1eea4bb7fdabf4efc0007fd80ca-24_4.png" />

<br />

**STEP 7.** 아래 코드를 복사해 앞서 추가한 **saucelive.html** 에 붙여 넣고 상단의 **저장**을 클릭 후 라이브 페이지를 직접 추가합니다. 

> 📘 saucelive.html에 아래 코드를 추가하기 전, 상단의 자동 생성 코드를 삭제해주세요.
>
> <Image align="center" src="https://files.readme.io/7244118f36527e6e219d88fe344d7888a7242f1b005664450d08a0f2f7741b11-24_.png" />
>
> ```
> <!--@layout(/layout/basic/layout.html)-->
> <div module="Layout_Dummy"></div>
> ```

> ❗️ 성공적인 연동을 위해 꼭 확인해주세요.
>
> 1. 모비두 담당자에게 전달 받은 파트너 ID 를 확인 후 코드 내 const partnerId=" "에 넣어 적용해주세요.\
>    적용했다면, **카페24 도메인 URL(파트너사가 사용 중인 URL)/saucelive/saucelive.html** 링크에서 플레이어의 적용을 확인할 수 있습니다.
> 2. 라이브 URL을 사용해야 하는 경우(사전 마케팅 진행 또는 배너를 통한 라이브 랜딩 처리하는 경우 등) 또는 라이브 시 회원 로그인이 반드시 필요한 경우에는 소스어드민에서 [라이브를 편성](https://docs.sauce.im/docs/%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EB%A7%8C%EB%93%A4%EA%B8%B0)해 승인 완료 후 라이브ID를 확인해 아래 형태의 URL에 적용해 사용합니다. [👉라이브 ID 확인하기](https://docs.sauce.im/docs/live-list-edit#%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EC%86%A1%EC%B6%9C-%EC%A0%95%EB%B3%B4-%ED%99%95%EC%9D%B8)
>
>    <Image align="center" src="https://files.readme.io/2874e43af79fb41f8ebd27657e12a03b0910c35ca5cb3edd65625bb6304cb177-24_14_URL.png" />
>
>    <br />
> 3. 카페24의 기본 로그인 페이지 주소 외 별도의 페이지로 이동을 원하는 페이지가 있다면, member/login.html 부분의 수정이 필요합니다.
>
>    <Image align="center" src="https://files.readme.io/b330a0df7a588dc12560ee6970ed5a27f08ace9f9b142fee3b21b77d765adfbc-24_14_URL_2.png" />

```html
<!doctype html>
<html lang="ko">
<head>
 <meta charset="utf-8">
 <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0, user-scalable=no">
<!--@js(/saucelive/saucelive.js)-->
<script type="text/javascript" src="https://player.sauceflex.com/static/js/SauceLiveLib.js"></script>
<script>
  window.addEventListener("load",  async () => {
      await waitUntilReady()
      deleteSauceCookie('saucelogin');
      const url = new URL(location.href);
      const customBroadcastId = url.searchParams.get("broadcastId");
      const cafe24DomainUrl = url.origin;

      // 모비두에서 발급받은 파트너 ID를 입력하세요. (필수 입력값 입니다.)
      const partnerId = ""; 
      
      // 소스라이브에 등록된 방송(vod,live)이 있다면 URL에 방송ID 를 입력하지 않아도 최신 방송을 확인할수 있도록 API 연동을 추가하였습니다.
      const broadcastResponse = await fetch(
        `https://api.sauceflex.com/V1/front/broadcast?partnerId=${partnerId}`,
        options
      );
      const broadcastData = await broadcastResponse.json();
      const broadcast = broadcastData.response.items[0];
      const defaultBroadcastId = broadcast?.broadcastId;
      const isBroadcastId= defaultBroadcastId || customBroadcastId
    
      // 로그인 되어있을 경우의 코드와 로그인 되어있지 않을 경우의 코드가 다르기에 다른 페이지에서 로그인하거나 로그아웃 하면 같이 연동되도록 설정되어 있습니다.
      if (isSauceLogin && isBroadcastId ) {
        window.SauceLiveLib.setInit({
          broadcastId: customBroadcastId ? customBroadcastId : defaultBroadcastId,
          platform:'CAFE24'
        });
        window.SauceLiveLib.setMemberObject({
          memberId: sauceMemberId,
          nickName: sauceNickName ? sauceNickName : sauceName,
        });
        window.SauceLiveLib.load();
      } else if(isBroadcastId)  {
        window.SauceLiveLib.setInit({
          broadcastId: customBroadcastId ? customBroadcastId : defaultBroadcastId,
          platform:'CAFE24'
        });
        window.SauceLiveLib.setMemberToken(" ");
        window.SauceLiveLib.load();
      }
    },
    false
  );
</script>
</head>
   <div id='sauce_live' />
</html>   
```

<br />

**STEP 8.** 왼쪽 하단 **화면추가** 버튼을 클릭해 노출된 팝업 화면에서 앞에서 추가한 **saucelive** 폴더를 클릭합니다. **저장 경로**는 **saucelive**로 지정되고, **파일명** 항목은 **saucelive.js**를 입력 후 **저장**을 클릭합니다.

<Image align="center" src="https://files.readme.io/96e744c9963cf85796275382c4eb225fcc52c42702b5c7bd707b837f56a4cc12-.png" />

<br />

**STEP 9.** **saucelive.js** 파일에 아래 코드를 복사해 추가하고 **저장**합니다.

```javascript
let isSauceLogin
let sauceMemberId
let sauceName
let sauceNickName
let isReady=false
const options = {method: "GET",  headers: { accept: "application/json", }};

const waitUntilReady = () => new Promise(r => {
  const i = setInterval(() => isReady && (clearInterval(i), r()), 50);
});

const setSauceCookie = () =>{
    const defaultExpires = new Date()
    defaultExpires.setDate(defaultExpires.getDate() + 1)
    document.cookie = `saucelogin=${window.location.href};path=/${
    defaultExpires ? `;expires=${defaultExpires.toUTCString()}` : ''
    };SameSite=None;Secure`;
}

const getSauceCookie =  (name)=> {
    var value = document.cookie.match('(^|;) ?' + name + '=([^;]*)(;|$)');
    return value ? unescape(value[2]) : null;
};

const deleteSauceCookie = (name) => {
	document.cookie = name + '=; path=/; expires=Thu, 01 Jan 1970 00:00:01 GMT;';
}

 const copyToClipboard = (message) => {
    const textarea = document.createElement('textarea')
    textarea.value = message

    document.body.appendChild(textarea)
    textarea.select()
    textarea.setSelectionRange(0, 9999)

    document.execCommand('copy')
    document.body.removeChild(textarea)
}

window.addEventListener('DOMContentLoaded', async () =>{
    const url = new URL(location.href);
    const cafe24DomainUrl = url.origin;      
     // cafe24 에서 현재 고객이 로그인되어있는지 확인할수 있는 공개 API를 사용합니다.  
    const memberResponse = await fetch(
        `${cafe24DomainUrl}/exec/front/manage/async?module=member&path_role=ETC&EC_MOBILE=false`,
        options
      );
   const { member } = await memberResponse.json()
   isSauceLogin = member.memberData.id && member.memberData.id.length >1 ;
   sauceMemberId = member.memberData.id;
   sauceName = member.memberData.name;
   sauceNickName = member.memberData.nick;
   isReady=true

   const returnUrl= getSauceCookie('saucelogin');
   if (returnUrl && isSauceLogin) {
      deleteSauceCookie('saucelogin')
      window.location.href = returnUrl
  }
});
```

<br />

**STEP 10.**&#x8;  **공통 레이아웃** (ex: layout/basic/layout.html) 내 `<!--@js(/js/common.js)-->` 행 아래 코드 

`<!-- @js(/saucelive/saucelive.js)-->`를 붙여 넣고 상단의 **저장**을 클릭합니다.

<br />

<Image align="center" src="https://files.readme.io/71bca7dcc057b214a3d6ec7c0c6efe4a37e0ac8f0b1d0f0299e13b4c456c6c09-24_8.png" />

<br />

```html
<!--@js(/saucelive/saucelive.js)-->
```

<br />

**STEP 11.** 코드를 적용한 디자인을 대표 디자인으로 설정합니다.

<Image align="center" src="https://files.readme.io/2ed32eb7a9e66f14bcb1ed66ea6496205da9860e57b2fa29994510de5138e0ed-24_2_2.png" />

PC Web 모드에서 회원 연동 작업이 완료되었습니다.

<br />

***

## 모바일 연동

**STEP 1.** [카페24](https://www.cafe24.com/)에 대표 운영자로 로그인합니다.

<Image align="center" width="300px" src="https://files.readme.io/ebb5cc4-1_.png" />

**STEP 2.** **디자인 (PC/모바일)** > **디자인 대시보드** > **디자인 보관함** > **모바일 탭**에서 소스라이브를 적용할 디자인을 선택 후 **복사**합니다. 이는 실제 운영 중인 페이지에 영향이 가지 않도록 하기 위해서입니다.

<Image align="center" src="https://files.readme.io/8a46ba024fd16ab9890a0ba63bcd0252dfb27b07949ed3d3d418c04407f29c7e-24_9.png" />

<br />

**STEP 3.** 복사된 디자인의 **디자인 편집** 버튼을 클릭해  **스마트 디자인** 화면으로 이동합니다.

<Image align="center" src="https://files.readme.io/30f9235e961e0e868903fa742e43fe2c27b5154613ce7560cc37b9534bb45d11-24_2.png" />

<br />

**STEP 4.** 왼쪽 하단 **폴더추가** 버튼을 클릭해 노출된 팝업 화면에서 **폴더명** 항목에 **saucelive**를 입력 후 **저장**을 클릭합니다. 해당 폴더가 추가된 것을 확인할 수 있습니다.

<Image align="center" src="https://files.readme.io/9ef5af955a06397db6b9b370ccb838efed8f35cbeb943998407fb26fffb2e56d-24_10-.png" />

**STEP 5.** 왼쪽 하단 **화면추가** 버튼을 클릭해 노출된 팝업 화면에서 앞에서 추가한 **saucelive** 폴더를 클릭합니다. **저장 경로**는 **saucelive**로 지정되고, **파일명** 항목에는 **saucelive.html**를 입력 후 **저장**을 클릭합니다.

<Image align="center" src="https://files.readme.io/7c630fc3c12cce9e493fbd7a057744bc0c3c227166115a16a3cd145ac69974c2-24_11_.png" />

<br />

**STEP 6.** 아래 코드를 복사해 앞서 추가한 **saucellive.html** 에 붙여 넣고 상단의 **저장**을 클릭 후 라이브 페이지를 직접 추가합니다.

<br />

> ❗️ 성공적인 연동을 위해 꼭 확인해주세요.
>
> 1. 모비두 담당자에게 전달 받은 파트너 ID 를 확인 후 코드 내 const partnerId=" "에 넣어 적용해주세요.\
>    적용했다면, **카페24 도메인 URL(파트너사가 사용 중인 URL)/saucelive/saucelive.html** 링크에서 플레이어의 적용을 확인할 수 있습니다.
> 2. 라이브 URL을 사용해야 하는 경우(사전 마케팅 진행 또는 배너를 통한 라이브 랜딩 처리하는 경우 등) 또는 라이브 시 회원 로그인이 반드시 필요한 경우에는 소스어드민에서 [라이브를 편성](https://docs.sauce.im/docs/%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EB%A7%8C%EB%93%A4%EA%B8%B0)해 승인 완료 후 라이브ID를 확인해 아래 형태의 URL에 적용해 사용합니다. [👉라이브 ID 확인하기](https://docs.sauce.im/docs/live-list-edit#%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EC%86%A1%EC%B6%9C-%EC%A0%95%EB%B3%B4-%ED%99%95%EC%9D%B8)
>
>    <Image align="center" src="https://files.readme.io/2874e43af79fb41f8ebd27657e12a03b0910c35ca5cb3edd65625bb6304cb177-24_14_URL.png" />
>
>    <br />
> 3. 카페24의 기본 로그인 페이지 주소 외 별도의 페이지로 이동을 원하는 페이지가 있다면, member/login.html 부분의 수정이 필요합니다.
>
>    <Image align="center" src="https://files.readme.io/b330a0df7a588dc12560ee6970ed5a27f08ace9f9b142fee3b21b77d765adfbc-24_14_URL_2.png" />

```html
<!doctype html>
<html lang="ko">
<head>
 <meta charset="utf-8">
 <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0, user-scalable=no">
<!--@js(/saucelive/saucelive.js)-->
<script type="text/javascript" src="https://player.sauceflex.com/static/js/SauceLiveLib.js"></script>
<script>
  window.addEventListener("load",  async () => {
      await waitUntilReady()
      deleteSauceCookie('saucelogin');
      const url = new URL(location.href);
      const customBroadcastId = url.searchParams.get("broadcastId");
      const cafe24DomainUrl = url.origin;

      // 모비두에서 발급받은 파트너 ID를 입력하세요. (필수 입력값 입니다.)
      const partnerId = ""; 
      
      // 소스라이브에 등록된 방송(vod,live)이 있다면 URL에 방송ID 를 입력하지 않아도 최신 방송을 확인할수 있도록 API 연동을 추가하였습니다.
      const broadcastResponse = await fetch(
        `https://api.sauceflex.com/V1/front/broadcast?partnerId=${partnerId}`,
        options
      );
      const broadcastData = await broadcastResponse.json();
      const broadcast = broadcastData.response.items[0];
      const defaultBroadcastId = broadcast?.broadcastId;
      const isBroadcastId= defaultBroadcastId || customBroadcastId
    
      // 로그인 되어있을 경우의 코드와 로그인 되어있지 않을 경우의 코드가 다르기에 다른 페이지에서 로그인하거나 로그아웃 하면 같이 연동되도록 설정되어 있습니다.
      if (isSauceLogin && isBroadcastId ) {
        window.SauceLiveLib.setInit({
          broadcastId: customBroadcastId ? customBroadcastId : defaultBroadcastId,
          platform:'CAFE24'
        });
        window.SauceLiveLib.setMemberObject({
          memberId: sauceMemberId,
          nickName: sauceNickName ? sauceNickName : sauceName,
        });
        window.SauceLiveLib.load();
      } else if(isBroadcastId)  {
        window.SauceLiveLib.setInit({
          broadcastId: customBroadcastId ? customBroadcastId : defaultBroadcastId,
          platform:'CAFE24'
        });
        window.SauceLiveLib.setMemberToken(" ");
        window.SauceLiveLib.load();
      }
    },
    false
  );
</script>
</head>
   <div id='sauce_live' />
</html>     
```

<br />

<br />

**STEP 7.** 왼쪽 하단 **화면추가** 버튼을 클릭해 노출된 팝업 화면에서 앞에서 추가한 **saucelive** 폴더를 클릭합니다. **저장 경로**는 **saucelive**로 지정되고, **파일명** 항목은 **saucelive.js**를 입력 후 **저장**을 클릭합니다.

<Image align="center" src="https://files.readme.io/145873dc93a299c24d50f56f3b610d0a22acd0d83be330b494a42d34a54f294c-24_12_.png" />

**STEP 8.** **saucelive.js** 파일에 아래 코드를 복사해 추가하고 **저장**합니다.

```javascript
let isSauceLogin
let sauceMemberId
let sauceName
let sauceNickName
let isReady=false
const options = {method: "GET",  headers: { accept: "application/json", }};

const waitUntilReady = () => new Promise(r => {
  const i = setInterval(() => isReady && (clearInterval(i), r()), 50);
});

const setSauceCookie = () =>{
    const defaultExpires = new Date()
    defaultExpires.setDate(defaultExpires.getDate() + 1)
    document.cookie = `saucelogin=${window.location.href};path=/${
    defaultExpires ? `;expires=${defaultExpires.toUTCString()}` : ''
    };SameSite=None;Secure`;
}

const getSauceCookie =  (name)=> {
    var value = document.cookie.match('(^|;) ?' + name + '=([^;]*)(;|$)');
    return value ? unescape(value[2]) : null;
};

const deleteSauceCookie = (name) => {
	document.cookie = name + '=; path=/; expires=Thu, 01 Jan 1970 00:00:01 GMT;';
}

 const copyToClipboard = (message) => {
    const textarea = document.createElement('textarea')
    textarea.value = message

    document.body.appendChild(textarea)
    textarea.select()
    textarea.setSelectionRange(0, 9999)

    document.execCommand('copy')
    document.body.removeChild(textarea)
}

window.addEventListener('DOMContentLoaded', async () =>{
    const url = new URL(location.href);
    const cafe24DomainUrl = url.origin;      
     // cafe24 에서 현재 고객이 로그인되어있는지 확인할수 있는 공개 API를 사용합니다.  
    const memberResponse = await fetch(
        `${cafe24DomainUrl}/exec/front/manage/async?module=member&path_role=ETC&EC_MOBILE=false`,
        options
      );
   const { member } = await memberResponse.json()
   isSauceLogin = member.memberData.id && member.memberData.id.length >1 ;
   sauceMemberId = member.memberData.id;
   sauceName = member.memberData.name;
   sauceNickName = member.memberData.nick;
   isReady=true

   const returnUrl= getSauceCookie('saucelogin');
   if (returnUrl && isSauceLogin) {
      deleteSauceCookie('saucelogin')
      window.location.href = returnUrl
  }
});

```

<br />

**STEP 9.**&#x8;  **공통 레이아웃** (ex: layout/basic/layout.html)에 내 `<!--@js(/layout/basic/js/common.js)-->` 행 아래 코드 `<!-- @js(/saucelive/saucelive.js)-->`를 붙여 넣고 상단의 **저장**을 클릭합니다.

<Image align="center" src="https://files.readme.io/7777d9b6025e7a8f32a5e35aa4ff4a04eb0c25febafb6177183f982c4a4378de-24_13_.png" />

```html
<!--@js(/saucelive/saucelive.js)-->
```

**STEP 10.** 코드를 적용한 디자인을 대표 디자인으로 설정합니다.

<Image align="center" src="https://files.readme.io/2ed32eb7a9e66f14bcb1ed66ea6496205da9860e57b2fa29994510de5138e0ed-24_2_2.png" />

모바일 모드에서 회원 연동 작업이 완료되었습니다.

<br />

## 라이브시 사용되는 닉네임 표기에 대한 마스킹 처리 방법

**STEP 1.** 아래의 함수를 saucelive.js 파일 가장 상단에 추가합니다.

```javascript
function maskName(name) {
  if (name.length <= 2) return name; // 이름이 두 글자 이하라면 그대로 반환
  const firstTwo = name.substring(0, 2); // 첫 두 글자 추출
  const stars = '*'.repeat(name.length - 2); // 나머지를 별로 대체
  return firstTwo + stars;
}
```

**STEP 2.** saucelive.html 파일에서 setMemberObject 를 아래와 같이 to-be 상태로 수정합니다.

```javascript
 // as-is 
 window.SauceLiveLib.setMemberObject({ memberId: sauceMemberId, nickName: sauceNickName ? sauceNickName : sauceName });

// to-be (고객ID를 마스킹처리하여 사용할 경우)
 window.SauceLiveLib.setMemberObject({ memberId: sauceMemberId, nickName: maskName(sauceMemberId) });

// to-be (고객이름을 마스킹처리하여 사용할 경우)
 window.SauceLiveLib.setMemberObject({ memberId: sauceMemberId, nickName: maskName(sauceNickName ? sauceNickName : sauceName ) });
```

<br />

> 📘
>
> 성공적으로 회원 연동과 플레이어 설치를 완료 했다면, [ 라이브 준비하기](https://docs.sauce.im/docs/%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EC%A4%80%EB%B9%84%ED%95%98%EA%B8%B0-1) 에서 라이브를 준비하는 과정을 확인하고 실제 [라이브 편성하기](https://docs.sauce.im/docs/%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EB%A7%8C%EB%93%A4%EA%B8%B0)를 진행할 수 있습니다.

<br />

# 더 많은 정보 보기

<br />

<Callout icon="➕" theme="default">
  ### 아래 타이틀을 클릭하고 더 많은 🔗연동 정보🔗를 확인해보세요.

  * [앱 설치와 상품 연동](https://docs.sauce.im/docs/cafe24-product)
  * [주문 연동](https://docs.sauce.im/docs/cafe24-order)
  * [쿠폰 설정](https://docs.sauce.im/docs/cafe24-coupon)
  * [연동 시 상세 기능](https://docs.sauce.im/docs/cafe24-easy-integration-guide)
  * [모아보기 연동](https://docs.sauce.im/docs/cafe24-collection)
  * [쇼룸 연동](https://docs.sauce.im/docs/cafe24-showroom)
</Callout>