---
title: 연동 시 상세 기능
excerpt: 아임웹 연동 시 기본 플레이어와 다르게 동작하거나 추가로 설정할 수 있는 플로팅 등의 기능을 설명합니다.
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
아임웹 연동을 통해 소스라이브 회원 연동 및 특정 플랫폼(예: IMWEB)의 요구에 맞춘 기능을 제공합니다.

```javascript
window.SauceLiveLib.setInit({broadcastId:'방송ID',platform:'IMWEB'})
```

## 플로팅 기능

모바일에서 상품 또는 배너를 클릭하면 플레이어가 플로팅 형태로 전환됩니다. 이후 확대 버튼(⤢)을 클릭하면, 플레이어는 원래 상태로 되돌아갑니다. **플로팅 상태에서의 닫기 버튼 ( 아래 UI 의 X 버튼 ) 을 클릭시에 플로팅되는 플레이어만 사라집니다.**

> ❗️ 상품 등록 시, 상품 링크는 동일 도메인의 모바일용 링크로 등록해 주세요.

<Image align="center" src="https://files.readme.io/f51a0ad006a81dbec36554d26e127a7ecf48d17d7ac637c9051d1397669c71cc-_2025-11-10__11.32.51.png" />

<br />

## URL 복사 기능

플레이어 오른쪽 하단의 공유하기 아이콘을 클릭하면, 아임웹 자체 링크의 URL이 복사됩니다.

<Image align="center" src="https://files.readme.io/64e57bca326f769868cb97978344cbfddfb32e4c3e2b4f6815aa3dfcdeb62265-24_.png" />

<br />

## 닫기 기능

방송 나가기 클릭 시 뒤로 가기 동작이 실행되며, 이전 페이지가 없을 경우 페이지가 닫힙니다.

<Image align="center" src="https://files.readme.io/469d11e4cb3b07633d6408b1f903ff60994c25069ded4960ce340c66897a7e8c-.png" />

## 로그인 기능

로그인을 클릭하면 /login 페이지로 자동 이동합니다. 로그인 링크를 다른 경로로 변경하고자 할 경우, [모비두 담당자](mailto:csm@mobidoo.co.kr)에게 별도 문의가 필요합니다.

<Image align="center" width="400px" src="https://files.readme.io/30f41e7330bd453da49cb3b3fcc291eaa89f6ea5b6afdc82b2fc295c72919da2-_2025-04-04__10.54.22.png" />

## 리워드 기능

리워드 기능 설정을 완료하면, 아래 라이브콘솔에서 지정한 연결 URL로 자동으로 이동하게 됩니다.

<Image align="center" src="https://files.readme.io/0cd56f391cc97e1270972e97b71df9790863afd9ac562411e8b26be6ce31b442-_2025-04-04__10.57.54.png" />

<br />

## 별도 커스텀 세팅 기능

브릿지에 함수를 세팅하여 위의 동작 처리를 하지 않고 아임웹 고객이 세팅하고자 하는 함수를 실행시킬 수 있습니다. 브릿지에 대한 자세한 사항은 [링크](https://docs.sauce.im/docs/saucelive-payload)를 참고해주세요.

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

  * [플레이어와 회원 연동](https://docs.sauce.im/docs/imweb-saucelive)
  * [플레이어 플로팅 구현](https://docs.sauce.im/docs/imweb-saucelive-custom-floating)
  * [앱 설치와 상품 연동](https://docs.sauce.im/docs/imweb-product)
  * [주문 연동](https://docs.sauce.im/docs/imweb-order)
</Callout>