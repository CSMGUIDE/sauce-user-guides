---
title: 연동 시 상세 기능
excerpt: 고도몰 연동 시 기본 플레이어와 다르게 동작하거나 추가로 설정할 수 있는 플로팅 등의 기능을 설명합니다.
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
고도몰 플레이어 연동을 통해 소스라이브의 기본 플레이어와는 다른 방식으로 작동하거나, 특정 플랫폼(예: 고도몰)의 기능을 일부 포함하여 제공되는 기능에 대한 설명입니다.

```javascript
window.SauceLiveLib.setInit({broadcastId:'방송ID',platform:'GODOMALL'})
```

<br />

## URL 복사 기능

플레이어 오른쪽 하단의 공유하기 아이콘을 클릭하면, 고도몰 자체 링크의 URL이 복사됩니다.

<Image align="center" src="https://files.readme.io/64e57bca326f769868cb97978344cbfddfb32e4c3e2b4f6815aa3dfcdeb62265-24_.png" />

<br />

## 닫기 기능

방송 나가기 클릭 시 뒤로 가기 동작이 실행되며, 이전 페이지가 없을 경우 페이지가 닫힙니다.

<Image align="center" src="https://files.readme.io/469d11e4cb3b07633d6408b1f903ff60994c25069ded4960ce340c66897a7e8c-.png" />

## 로그인 기능

로그인을 클릭하면 member/login.php 페이지로 자동 이동합니다. 다른 링크로의 변경은 별도 세팅 작업이 필요합니다.

<Image align="center" width="400px" src="https://files.readme.io/30f41e7330bd453da49cb3b3fcc291eaa89f6ea5b6afdc82b2fc295c72919da2-_2025-04-04__10.54.22.png" />

## 리워드 기능

리워드 기능 설정을 완료하면, 아래 라이브콘솔에서 지정한 연결URL로 자동 이동됩니다.

<Image align="center" src="https://files.readme.io/3796aa7b2ccd177b1d797a1a5c60127ff39ade483be2aa21c70f6b819c255348-_2025-07-23__1.39.05.png" />

## 쿠폰 기능

쿠폰은 소스어드민에서 작성가능하고 라이브콘솔에서 관리 가능합니다.

<Image align="center" src="https://files.readme.io/8d2eef693557102757062c9f61662b339ba59f30925bece08a9c6b846f2b1d6e-627253d12ae3fa9a36e0b83d0e1d8ef2fe00530184f7e2f12d22848f5026b7a4-__.png" />

현재 고도몰에서는 링크이동 , 링크 새창 열기 동작에 한해서만 동작합니다. 고도몰에서 [API 연동](https://devcenter.nhn-commerce.com/)이 되어있는 고객분들은 아래의 함수 세팅으로 동작 처리가능합니다.

<br />

## 별도 커스텀 세팅 기능

브릿지에 함수를 세팅하여 위의 동작 처리를 하지 않고 고객이 세팅하고자 하는 함수를 실행시킬수 있습니다. 브릿지에 대한 자세한 사항은 [링크](https://docs.sauce.im/docs/saucelive-payload)를 참고해주세요.

```javascript
    const bridge ={ 
      sauceflexMoveLogin:()=>console.log('로그인 버튼'),
      sauceflexMoveExit:()=>console.log('닫기 버튼'),
      sauceflexMoveProduct:(params)=>console.log(params)
    }
     window.SauceLiveLib.setPlatformBridge(bridge)
```

<br />

<br />

***

<br />

# 더 많은 정보 보기

<Callout icon="➕" theme="default">
  ### 아래 타이틀을 클릭하고 더 많은 🔗연동 정보🔗를 확인해보세요.

  * [플레이어 연동](https://docs.sauce.im/docs/godomall-saucelive)
  * [앱 설치와 상품 연동](https://docs.sauce.im/docs/godomall-product)
  * [주문 연동](https://docs.sauce.im/docs/godomall-order)
  * [소스클립 연동](https://docs.sauce.im/docs/godomall-sauceclip)
  * [쇼룸 연동](https://docs.sauce.im/docs/godomall-showroom)
</Callout>