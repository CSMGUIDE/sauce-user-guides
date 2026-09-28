---
title: 연동 시 상세 기능
excerpt: 카페24 연동 시 기본 플레이어와 다르게 동작하거나 추가로 설정할 수 있는 플로팅 등의 기능을 설명합니다.
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: V1.0
---
카페24 연동을 통해 소스라이브의 기본 플레이어와는 다른 방식으로 작동하거나, 특정 플랫폼(예: 카페24)의 요구에 맞춰 추가할 수 있는 기능에 대한 설명 입니다.

```javascript
window.SauceLiveLib.setInit({broadcastId:'방송ID',platform:'CAFE24'})
```

## 플로팅 기능

모바일에서 상품 또는 배너를 클릭하면 플레이어가 플로팅 형태로 전환됩니다. 이후 확대 버튼(⤢)을 클릭하면, 플레이어는 원래 상태로 되돌아갑니다. **플로팅 상태에서의 닫기 버튼 ( 아래 UI 의 X 버튼 ) 을 클릭시에 플로팅되는 플레이어만 사라집니다.**

> ❗️ 상품 등록 시, 상품 링크는 동일 도메인의 모바일용 링크로 등록해 주세요.

<Image align="center" src="https://files.readme.io/9fd1a00d4d55cde17c58b1799b3228561f078ba4e13d3017587dc5688fd72ec4-1b5221e9-53ff-4bb4-9096-6a4f8a5c80bd.png" />

<br />

## URL 복사 기능

플레이어 오른쪽 하단의 공유하기 아이콘을 클릭하면, 카페24 자체 링크의 URL이 복사됩니다.

<Image align="center" src="https://files.readme.io/64e57bca326f769868cb97978344cbfddfb32e4c3e2b4f6815aa3dfcdeb62265-24_.png" />

<br />

## 쿠폰 기능

플레이어 상단에 쿠폰을 추가하면, 라이브 중 쿠폰을 발급하는 기능을 사용할 수 있습니다. 

**STEP 1.** **카페24** > **프로모션** > **쿠폰 관리** > **쿠폰 만들기**에서 실제로 사용할 쿠폰을 등록하고 쿠폰 번호를 확인합니다. 상세 쿠폰을 등록하고 발급하는 과정은 [카페24 > 쿠폰 설정](https://docs.sauce.im/docs/cafe24-coupon)에서 확인할 수 있습니다.

<Image align="center" src="https://files.readme.io/c20887e3e25c7176754dc855bd38f6bb6ee3d9d7a8bd1fad716492f95735d54b-_2025-04-04__10.42.20.png" />

<br />

**STEP 2.** 아래와 같이 **발급 쿠폰 목록**에서 쿠폰 번호를 복사해둡니다.

<Image align="center" src="https://files.readme.io/4fc1ff23a244aa0671631d51a45351a1dbd30215ad04e309f2287c1f8fe1cae2-_2025-04-04__10.43.12.png" />

**STEP 3.** 라이브 시작 전에는 라이브콘솔에서 쿠폰을 등록하거나 수정할 수 있으며, 라이브 중에는 노출 여부와 발급 마감 기능을 통해 실시간 운영이 가능합니다. 쿠폰 등록에 대해서 자세한 사항은 [라이브 콘솔 \< 쿠폰](https://docs.sauce.im/docs/liveconsole-coupon)  을 참고해주세요. 

**클릭 이벤트는 반드시 쿠폰 코드로 추가해야 사용 가능합니다.**

<Image align="center" src="https://files.readme.io/8d2eef693557102757062c9f61662b339ba59f30925bece08a9c6b846f2b1d6e-627253d12ae3fa9a36e0b83d0e1d8ef2fe00530184f7e2f12d22848f5026b7a4-__.png" />

<br />

<br />

**STEP 4.** **라이브콘솔** > **사이드바** > **쿠폰**에서 노출 혹은 발급여부를 **ON**하여, 플레이어 상단에 아래와 같은 이미지로 쿠폰 노출 여부 및 상태 관리가 가능합니다.

<Image align="center" src="https://files.readme.io/cbf5bab2bc1583d8545bbe08dda253fd680c35e8b8a44bbfdcf0779aa90d4650-25bdbd3afa6485a8d525f549f5b2c108f485dbb934f42ceff37cce86a456e0d3-_.png" />

<Image align="center" width="400px" src="https://files.readme.io/23d01aa804d7acf9acaabcfea590fc15355274f6fe4da085539fcb16697e74ab-620912ba0835741e9254c0b820d2df3321c4956d925371adab2ae497201f1368-__.png" />

<br />

**STEP 5.** 쿠폰 영역을 클릭해 쿠폰이 발급되면, 아래와 같이 발급 완료 상태를 확인할 수 있으며 실제로 고객에게도 쿠폰이 발급됩니다.

<Image align="center" width="500px" src="https://files.readme.io/ba9929f2c619a52f498724c945773ce7ab8fd3b2b668d265db5a84de9f8e94b7-_2025-04-04__10.48.17.png" />

<br />

## 닫기 기능

방송 나가기 클릭 시 뒤로 가기 동작이 실행되며, 이전 페이지가 없을 경우 페이지가 닫힙니다. 

<Image align="center" src="https://files.readme.io/469d11e4cb3b07633d6408b1f903ff60994c25069ded4960ce340c66897a7e8c-.png" />

## 로그인 기능

로그인을 클릭하면 /member/login.html 페이지로 자동 이동합니다. 로그인 링크를 다른 경로로 변경하고자 할 경우, [모비두 담당자](mailto:csm@mobidoo.co.kr)에게 별도 문의가 필요합니다. 

<Image align="center" width="400px" src="https://files.readme.io/30f41e7330bd453da49cb3b3fcc291eaa89f6ea5b6afdc82b2fc295c72919da2-_2025-04-04__10.54.22.png" />

## 리워드 기능

리워드 기능 설정을 완료하면, 아래 라이브콘솔에서 지정한 연결URL로 자동 이동됩니다.

<Image align="center" src="https://files.readme.io/0cd56f391cc97e1270972e97b71df9790863afd9ac562411e8b26be6ce31b442-_2025-04-04__10.57.54.png" />

<br />

## 별도 커스텀 세팅 기능

브릿지에 함수를 세팅하여 위의 동작 처리를 하지 않고 cafe24 고객이 세팅하고자 하는 함수를 실행시킬수 있습니다. 브릿지에 대한 자세한 사항은 [링크](https://docs.sauce.im/docs/saucelive-payload)를 참고해주세요. 

```javascript
    const bridge ={ 
      sauceflexMoveLogin:()=>console.log('로그인 버튼'),
      sauceflexMoveExit:()=>console.log('닫기 버튼'),
      sauceflexMoveProduct:(params)=>console.log(params)
    }
     window.SauceLiveLib.setPlatformBridge(bridge)
```

<br />

***

# 더 많은 정보 보기

<br />

<Callout icon="➕" theme="default">
  ### 아래 타이틀을 클릭하고 더 많은 🔗연동 정보🔗를 확인해보세요.

  * [플레이어와 회원 연동](https://docs.sauce.im/docs/cafe24-saucelive)
  * [플레이어 플로팅 구현](https://docs.sauce.im/docs/cafe24-saucelive-custom-floating)
  * [앱 설치와 상품 연동](https://docs.sauce.im/docs/cafe24-product)
  * [주문 연동](https://docs.sauce.im/docs/cafe24-order)
  * [쿠폰 설정](https://docs.sauce.im/docs/cafe24-coupon)
  * [연동 시 상세 기능](https://docs.sauce.im/docs/cafe24-easy-integration-guide)
  * [모아보기 연동](https://docs.sauce.im/docs/cafe24-collection)
  * [쇼룸 연동](https://docs.sauce.im/docs/cafe24-showroom)
</Callout>