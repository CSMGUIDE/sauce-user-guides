---
title: 소스클립 연동
excerpt: 고도몰에 소스클립 플레이어를 설치하고 회원 연동하는 방법을 안내합니다.
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
# 소스클립이란?

**소스클립**이란 모비두가 제공하는 숏폼 솔루션 이며 소스 어드민에서 클립 콘텐츠를 등록하고 상품 연결, 전시 설정 등을 관리할 수 있습니다.

> 📘 소스클립 설치를 성공적으로 진행하기 위해서는,
>
> **소스클립** 파트너 계약을 완료하고 [모비두 담당자](mailto:csm@mobidoo.co.kr)에게 파트너 계정을 발급 받아야 합니다.

<br />

이 가이드에서는 고도몰로 구축된 파트너사 홈페이지에 소스클립 플레이어를 설치하고 연동을 하는 과정에 대해 설명합니다. 

이미 고도몰을 이용 중이라면, 간단한 코드 삽입으로 쉽게 소스클립 플레이어를 설치하고 사용할 수 있습니다.

이후, 아래의 주소로 방문해 **고도몰** 계정에 로그인합니다.

## PC Web 에서의 연동 방법

**STEP 1.** **고도몰**에 로그인 합니다.

<Image alt="<https://www.nhn-commerce.com>" align="center" src="https://files.readme.io/60362bf97ee3d13b4a2b5e3ea54d0f091a0a5654c5923b69e016fc56df251c98-_2025-04-25__8.41.02.png">
  [https://www.nhn-commerce.com](https://www.nhn-commerce.com)
</Image>

<br />

**STEP 2.** **관리자 로그인** > **디자인**에서 기존의 스킨에 영향이 가지 않도록 해당 스킨을 **복사**한 후, **작업 스킨으로 설정**해서 사용합니다. 

> 📘 작업 중인 스킨은 상점별 작업 스킨 상태에서 WORK(기준몰)로 표시됩니다.

<Image align="center" src="https://files.readme.io/c8c2d28bd126c0fe040262cef85d07566c4737546bb1c5ae88cc52b0dd5d73ed-1_pc.png" />

**STEP 2.** **기타 페이지**에서 마우스 왼쪽 버튼을 클릭한 뒤, **새로운 페이지 추가하기**를 선택해 작성합니다.

<Image align="center" src="https://files.readme.io/e622bcae502bb04f0fa3ef8b6e413c2aa667aa83573d2cf0ea2ee689176bda82-_2025-04-21__5.19.00.png" />

**STEP 3.** 원하는 페이지명을 입력해 html 파일을 작성한 후, 아래의 코드를 html 에 추가하고 **디자인 페이지 저장**을 클릭합니다.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <script src="https://player.sauceclip.com/static/js/SauceClipPlayerLib.js"></script>
  <!-- 스테이지 환경은 https://stage. 로 세팅하면 됩니다. -->
  <title>소스클립</title>
</head>
<body>
  <div id="sauceclip"></div>
</body>
<script>
  window.addEventListener('load', () => {
    // 첫번째 페이지에서 가장 인기있는 혹은 메인의 클립의 ID를 기입해주세요
    const clipId = '';

    const params = new URLSearchParams(window.location.href);
    // 모비두에서 확인한 파트너ID 를 partnerUniqueId 값으로 추가해주세요 
    const paramsClipId = params.get('clipId');

    window.SauceClipPlayerLib.setInit({
      partnerUniqueId: '',
      elementId: 'sauceclip',
      clipId: paramsClipId ? paramsClipId : clipId
    });

    window.SauceClipPlayerLib.load();
  });
</script>
</html>

```

<Image align="center" src="https://files.readme.io/1491735fc0e0d71460e74716e0c66eecedbeaf1aaa0ff431f9eefb11359fcf81-_2025-04-25__10.03.30.png" />

**STEP4.** **화면 보기**를 클릭해 나타나는 실제 페이지의 주소에서 페이지가 확인되면 완료입니다.

<Image align="center" src="https://files.readme.io/aac82b5bcc6041320d9adb2dd907536132459baa2a02272fca914fd148258792-2_.png" />

<br />

# Mobile Web 에서의 연동 방법

**STEP1.**  **관리자 로그인** > **모바일샵**에서 기존의 스킨에 영향이 가지 않도록 해당 스킨을 **복사**한 후, **작업 스킨으로 설정**해서 사용합니다.

> 📘 작업 중인 스킨은 상점별 작업 스킨 상태에서 WORK(기준몰)로 표시됩니다.

<Image align="center" src="https://files.readme.io/364255c781f256b824bf6150cbfa35beb981a3c1836567c2e8ed9dcbad97571e-_2025-04-21__5.59.55.png" />

**STEP 2.** **기타 페이지**에서 마우스 왼쪽 버튼을 클릭한 뒤, **새로운 페이지 추가하기**를 선택해 작성합니다.

<Image align="center" src="https://files.readme.io/af5df3745286d7e5d3766e9d8b91a8849e9d2045898b62feb306012cadad06c8-_2025-04-21__6.03.08.png" />

**STEP 3.** 원하는 페이지명을 입력해 html 파일을 작성한 후, 아래의 코드를 html 에 추가하고 **디자인 페이지 저장**을 클릭합니다.

소스클립 관련 라이브러리 설정은 별도의 개발 가이드 [링크]()를 참고해서 구현 가능합니다.

<Image align="center" src="https://files.readme.io/c821595abdb4220c426cc23d4803633fede640d5a87a548e4dbe152fa69d82ad-_2025-04-25__10.03.30.png" />

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <script src="https://player.sauceclip.com/static/js/SauceClipPlayerLib.js"></script>
  <!-- 스테이지 환경은 https://stage. 로 세팅하면 됩니다. -->
  <title>소스클립</title>
</head>
<body>
  <div id="sauceclip"></div>
</body>
<script>
  window.addEventListener('load', () => {
    // 첫번째 페이지에서 가장 인기있는 혹은 메인의 클립의 ID를 기입해주세요
    const clipId = '';

    const params = new URLSearchParams(window.location.href);
    // 모비두에서 확인한 파트너ID 를 partnerUniqueId 값으로 추가해주세요 
    const paramsClipId = params.get('clipId');

    window.SauceClipPlayerLib.setInit({
      partnerUniqueId: 'memberQA',
      elementId: 'sauceclip',
      clipId: paramsClipId ? paramsClipId : clipId
    });

    window.SauceClipPlayerLib.load();
  });
</script>
</html>

```

**STEP 4.** **화면 보기**를 클릭해 나타나는 실제 페이지의 주소를 확인하여 실제 클립 페이지가 확인되면 완료입니다.

<Image align="center" src="https://files.readme.io/8c58ef890352b8bf9f3c32a0dd1f64618c93ac11c58212b9939446c357bd159b-2__.png" />

<br />

# 더 많은 정보 보기

<Callout icon="➕" theme="default">
  ### 아래 타이틀을 클릭하고 더 많은 🔗연동 정보🔗를 확인해보세요.

  * [플레이어 연동](https://docs.sauce.im/docs/godomall-saucelive)
  * [앱 설치와 상품 연동](https://docs.sauce.im/docs/godomall-product)
  * [주문 연동](https://docs.sauce.im/docs/godomall-order)
  * [연동 시 상세 기능](https://docs.sauce.im/docs/godomall-easy-integration-guide)
  * [쇼룸 연동](https://docs.sauce.im/docs/godomall-showroom)
</Callout>