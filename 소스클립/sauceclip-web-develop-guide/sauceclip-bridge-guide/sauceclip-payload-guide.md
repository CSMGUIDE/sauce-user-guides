---
title: payload 가이드
excerpt: ''
deprecated: false
hidden: true
link:
  url: https://docs.sauce.im/docs/sauceclip-player-web-bridge-payload
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
# 브릿지 목록

| name                 | description            |
| -------------------- | ---------------------- |
| sauceclipEnter       | 클립 진입 브릿지              |
| sauceclipMoveExit    | 클립 나가기 클릭 브릿지          |
| sauceclipMoveProduct | 상품 페이지 이동 클릭 브릿지       |
| sauceclipOnShare     | 공유하기 클릭 브릿지            |
| sauceclipPlayerError | 에러 정보 브릿지              |
| sauceclipTogglePlay  | 플로팅 상태에서의 정지/재생 토글 브릿지 |

<br />

# sauceclipEnter

클립 진입 시 호출됩니다.

| payload | description  |
| ------- | ------------ |
| void    | 빈 값으로 호출됩니다. |

# sauceclipMoveExit

클립 나가기 클릭 시 호출됩니다.

| payload | description |
| ------- | ----------- |
| void    | 빈값으로 호출됩니다. |

# [sauceclipMoveProduct](https://docs.sauce.im/docs/sauceclip-product-bridge)

상품 프리뷰, 상품 클릭 시 호출됩니다.

| payload           | TYPE    | description   |
| ----------------- | ------- | :------------ |
| clipIdx           | String  | 클립 아이디 정보     |
| externalProductId | String  | 상품 코드         |
| linkUrl           | String  | 상품 링크         |
| productId         | Integer | 상품 ID ( 고유번호) |

<br />

# sauceclipOnShare

공유하기 클릭 시 호출됩니다.

| payload      | description | description |
| ------------ | ----------- | :---------- |
| clipId       | String      | 클립 ID       |
| curationId   | String      | 큐레이션 ID     |
| linkUrl      | String      | 공유 링크       |
| partnerId    | String      | 파트너 ID      |
| tags         | String\[]   | 클립 태그 목록    |
| thumbnailUrl | String      | 클립 이미지 링크   |
| title        | String      | 클립 타이틀      |

# [sauceclipPlayerError](sauceclip-error-bridge-payload)

에러 상태일 경우 호출됩니다. 자세한 사항은 [브릿지 에러 메시지 payload](https://docs.sauce.im/docs/sauceclip-error-bridge-payload) 를 참고해주세요

| payload      | description   | description |
| :----------- | :------------ | :---------- |
| errorCode    | String        | 에러코드        |
| errorDetails | String        | 에러 상세 내용    |
| errorType    | String ('api' | 에러 타입       |

# sauceclipTogglePlay

플로팅 상태에서 정지/재생 클릭 시 호출됩니다. 일반적인 iframe 에서는 사용되지 않지만, 실제 라이브러리를 웹뷰로 사용 시에는 적용 가능합니다.

| payload | description  |
| ------- | ------------ |
| void    | 빈 값으로 호출됩니다. |
