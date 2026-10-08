---
title: payload 정의
excerpt: 브릿지 가이드에 기재된 이벤트 별 payload 정의는 아래와 같습니다.
deprecated: false
hidden: true
link:
  url: https://docs.sauce.im/docs/showroom-web-bridge-payload
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
## sauceShowroomMoveBanner

배너 클릭시 설정해 놓은 값을 전달합니다.

| Property              | Type                         | Description                                                                                 |
| :-------------------- | :--------------------------- | :------------------------------------------------------------------------------------------ |
| bannerId              | String                       | 배너ID                                                                                        |
| bannerTypeCode        | 'IMAGE' \| 'STRIP' \| 'LIVE' | 배너 유형<br />'IMAGE': 이미지 배너<br />'STRIP': 띠 배너<br />'LIVE': 라이브 배너                           |
| linkTypeCode          | 'URL' \| 'NONE'              | 링크 유형<br />'URL': 링크<br />'NONE': 링크 없음                                                     |
| linkUrl               | String                       | 배너에 연결된 링크                                                                                  |
| linkUrlTargetTypeCode | 'SELF' \| 'BLANK' \| null    | 링크 이동 방식<br />'SELF': 현재창 이동<br />'BLANK': 새창 이동<br />(linkTypeCode가 'NONE'이 아닌 경우에만 값이 존재) |
| partnerUniqueId       | String                       | 파트너ID                                                                                       |

## sauceShowroomMoveProduct

상품 클릭시 설정해놓은 값을 전달합니다.

| Property        | Type   | Description |
| :-------------- | :----- | :---------- |
| linkUrl         | String | 상품에 연결된 링크  |
| partnerUniqueId | String | 파트너ID       |
| productUniqueId | String | 상품ID        |

## sauceShowroomMoveSauceClipPlayer

클립 플레이어로 이동 시 필요한 값을 전달합니다.

| Property        | Type   | Description    |
| :-------------- | :----- | :------------- |
| clipCurationId  | String | 클립이 연결된 큐레이션ID |
| clipId          | String | 클립ID           |
| clipUrl         | String | 클립 플레이어 링크     |
| partnerUniqueId | String | 파트너ID          |

## sauceShowroomMoveSauceLivePlayer

라이브 플레이어로 이동 시 필요한 값을 전달합니다.

| Property        | Type                | Description                                     |
| :-------------- | :------------------ | :---------------------------------------------- |
| broadcastId     | String              | LIVE/VOD ID                                     |
| broadcastUrl    | String              | 라이브 플레이어 링크                                     |
| partnerUniqueId | String              | 파트너ID                                           |
| vodCurationId   | String \| undefined | VOD가 연결된 큐레이션ID<br />(VOD큐레이션 내에서 클릭 시에만 값이 존재) |

## sauceShowroomTurnOnNotification

라이브 알림 받기 클릭 시 관련된 값을 전달합니다.

| Property           | Type   | Description                                |
| :----------------- | :----- | :----------------------------------------- |
| broadcastId        | String | LIVE ID                                    |
| broadcastUrl       | String | 라이브 플레이어 링크                                |
| memberId           | String | 유저 식별 ID                                   |
| partnerUniqueId    | String | 파트너ID                                      |
| programmingStartDt | String | 라이브 시작 예정시간, 형식: YYYY-MM-DD hh:mm:ss (UTC) |
| programmingEndDt   | String | 라이브 종료 예정시간, 형식: YYYY-MM-DD hh:mm:ss (UTC) |

## sauceShowroomTurnOffNotification

라이브알림 해제 클릭 시 관련된 값을 전달합니다.

| Property           | Type   | Description                                |
| :----------------- | :----- | :----------------------------------------- |
| broadcastId        | String | LIVE ID                                    |
| broadcastUrl       | String | 라이브 플레이어 링크                                |
| memberId           | String | 유저 식별 ID                                   |
| partnerUniqueId    | String | 파트너ID                                      |
| programmingStartDt | String | 라이브 시작 예정시간, 형식: YYYY-MM-DD hh:mm:ss (UTC) |
| programmingEndDt   | String | 라이브 종료 예정시간, 형식: YYYY-MM-DD hh:mm:ss (UTC) |

## sauceShowroomMemberLogin

페이로드 없이 이벤트만 요청합니다.

| Property | Type | Description |
| :------- | :--- | :---------- |
| -        | -    | -           |

## sauceShowroomTurnOnNotificationCallback

알림 받기 처리 성공시 설정해 놓은 값을 전달합니다.

| Property    | Type   | Description |
| :---------- | :----- | :---------- |
| broadcastId | String | 라이브ID       |

## sauceShowroomTurnOffNotificationCallback

알림 해제 처리 성공시 설정해 놓은 값을 전달합니다.

| Property    | Type   | Description |
| :---------- | :----- | :---------- |
| broadcastId | String | 라이브ID       |
