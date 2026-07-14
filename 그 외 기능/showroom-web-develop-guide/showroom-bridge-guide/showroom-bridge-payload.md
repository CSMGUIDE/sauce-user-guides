---
title: payload 정의
excerpt: 브릿지 가이드에 기재된 이벤트 별 payload 정의는 아래와 같습니다.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
## sauceShowroomMoveBanner

배너 클릭시 설정해 놓은 값을 전달합니다.

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th style={{ textAlign: "left" }}>
        Property
      </th>

      <th style={{ textAlign: "left" }}>
        Type
      </th>

      <th style={{ textAlign: "left" }}>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td style={{ textAlign: "left" }}>
        bannerId
      </td>

      <td style={{ textAlign: "left" }}>
        String
      </td>

      <td style={{ textAlign: "left" }}>
        배너ID
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        bannerTypeCode
      </td>

      <td style={{ textAlign: "left" }}>
        'IMAGE' | 'STRIP' | 'LIVE'
      </td>

      <td style={{ textAlign: "left" }}>
        배너 유형  
        'IMAGE': 이미지 배너  
        'STRIP': 띠 배너
        'LIVE': 라이브 배너
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        linkTypeCode
      </td>

      <td style={{ textAlign: "left" }}>
        'URL' | 'NONE'
      </td>

      <td style={{ textAlign: "left" }}>
        링크 유형  
        'URL': 링크  
        'NONE': 링크 없음
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        linkUrl
      </td>

      <td style={{ textAlign: "left" }}>
        String
      </td>

      <td style={{ textAlign: "left" }}>
        배너에 연결된 링크
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        linkUrlTargetTypeCode
      </td>

      <td style={{ textAlign: "left" }}>
        'SELF' | 'BLANK' | null
      </td>

      <td style={{ textAlign: "left" }}>
        링크 이동 방식  
        'SELF': 현재창 이동  
        'BLANK': 새창 이동  
        (linkTypeCode가 'NONE'이 아닌 경우에만 값이 존재)
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        partnerUniqueId
      </td>

      <td style={{ textAlign: "left" }}>
        String
      </td>

      <td style={{ textAlign: "left" }}>
        파트너ID
      </td>
    </tr>
  </tbody>
</Table>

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

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Property
      </th>

      <th>
        Type
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        broadcastId
      </td>

      <td>
        String
      </td>

      <td>
        LIVE/VOD ID
      </td>
    </tr>

    <tr>
      <td>
        broadcastUrl
      </td>

      <td>
        String
      </td>

      <td>
        라이브 플레이어 링크
      </td>
    </tr>

    <tr>
      <td>
        partnerUniqueId
      </td>

      <td>
        String
      </td>

      <td>
        파트너ID
      </td>
    </tr>

    <tr>
      <td>
        vodCurationId
      </td>

      <td>
        String | undefined
      </td>

      <td>
        VOD가 연결된 큐레이션ID  
        (VOD큐레이션 내에서 클릭 시에만 값이 존재)
      </td>
    </tr>
  </tbody>
</Table>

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
