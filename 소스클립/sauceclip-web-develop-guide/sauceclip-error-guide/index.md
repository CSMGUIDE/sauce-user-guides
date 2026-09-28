---
title: 에러 가이드
excerpt: ''
deprecated: false
hidden: true
link:
  url: https://docs.sauce.im/docs/sauceclip-player-web-advanced-errors
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
현재 브릿지를 통한 에러 확인은 iframe, webview 사용시에 확인 가능합니다.

# sauceclipPlayerError

플레이어가 에러 상태일 경우 호출됩니다. 자세한 사항은 [브릿지 에러 메시지 payload](https://docs.sauce.im/docs/sauceclip-error-bridge-payload) 를 참고해주세요

| payload      | description | description |
| :----------- | :---------- | :---------- |
| errorCode    | String      | 에러코드        |
| errorDetails | String      | 에러 상세 내용    |
| errorType    | String      | 에러 타입       |
