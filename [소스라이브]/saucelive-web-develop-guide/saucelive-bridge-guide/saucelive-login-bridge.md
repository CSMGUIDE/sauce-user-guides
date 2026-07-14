---
title: 로그인 필요 기능 접근 제어
excerpt: ''
deprecated: false
hidden: false
link:
  url: https://docs.sauce.im/docs/saucelive-player-web-bridge-login
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
소스라이브 플레이어에서 쿠폰, 채팅 기능에 참가하기 위해서는 비회원이 아닌 회원일 경우에만 사용이 가능합니다.

 소스라이브 플레이어에서 채팅 혹은 쿠폰 클릭시 비회원은 아래와 같은 UI 가 표기됩니다.

<Image align="center" src="https://files.readme.io/4e7e803190aea91f08aafbceeb5b39dc0980485c5d3b953897d00bbbb02cc92e-_2025-02-12__10.54.00.png" />

위의 UI 에서 로그인 클릭시 아래와 같은 브릿지와 값을 전달받을수 있습니다.

<br />

## 리다이렉트 방식 ( 사용 예시 )

내부 코드에서 로그인 버튼버튼 클릭시 **sauceflexMoveLogin** 라는 부분을 추가시에 브릿지를 전달받을수 있습니다

```javascript
    case "sauceflexMoveLogin":
      const returnUrl =window.location.href
     // 로그인 링크를 기입해주세요. 이후 returnUrl 을 통해서 라이브 플레이어로 리다이렉트 시킬수 있습니다. 
       window.location.href =`/signin?returnUrl=${returnUrl}`
     break;
```