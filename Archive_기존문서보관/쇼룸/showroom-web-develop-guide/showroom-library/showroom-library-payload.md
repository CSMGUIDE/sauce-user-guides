---
title: payload 정의
excerpt: 쇼룸 라이브러리 함수와 관련된 payload 정의는 아래와 같습니다.
deprecated: false
hidden: true
link:
  url: https://docs.sauce.im/docs/showroom-web-library-payload
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
## setInit

| Property        | Type   | Require | Description |
| :-------------- | :----- | :------ | :---------- |
| partnerUniqueId | String | true    | 파트너 ID      |

***

## setThemeUniqueId

| Property | Type   | Require | Description |
| :------- | :----- | :------ | :---------- |
| X        | String | true    | 테마 ID       |

***

## setMaxWidth

| Property | Type   | Require | Description |
| :------- | :----- | :------ | :---------- |
| X        | Number | true    | 최대 너비       |

***

## setMemberToken

| Property | Type   | Require | Description           |
| :------- | :----- | :------ | :-------------------- |
| X        | String | true    | 플레이어 진입 시 전달되는 JWT 토큰 |

***

## setMemberObject

| Property | Type              | Require | Description                                         |
| :------- | :---------------- | :------ | :-------------------------------------------------- |
| age      | String            | true    | 나이, 10대: '10', 20대: '20', 30대: '30', ..., 기타: 'etc' |
| gender   | 'e' \| 'w' \| 'm' | true    | 성별, 남성: 'm', 여성: 'w', 기타: 'e'                       |
| memberId | String            | true    | 유저 식별ID                                             |
| nickname | String            | true    | 닉네임                                                 |

***

## load

| Property  | Type   | Require | Description         |
| :-------- | :----- | :------ | :------------------ |
| elementId | String | false   | 쇼룸을 보여줄 html 요소의 ID |

***

## loadImageBanner

| Property      | Type   | Require | Description         |
| :------------ | :----- | :------ | :------------------ |
| bannerGroupId | String | true    | 배너 그룹 ID            |
| elementId     | String | false   | 배너를 보여줄 html 요소의 ID |

***

## loadStripBanner

| Property      | Type   | Require | Description         |
| :------------ | :----- | :------ | :------------------ |
| bannerGroupId | String | true    | 배너 그룹 ID            |
| elementId     | String | false   | 배너를 보여줄 html 요소의 ID |

***

## loadLiveBanner

| Property      | Type   | Require | Description         |
| :------------ | :----- | :------ | :------------------ |
| bannerGroupId | String | true    | 배너 그룹 ID            |
| elementId     | String | false   | 배너를 보여줄 html 요소의 ID |

***

## loadRecentLive

| Property  | Type   | Require | Description             |
| :-------- | :----- | :------ | :---------------------- |
| elementId | String | false   | 최근 라이브를 보여줄 html 요소의 ID |

***

## loadScheduledLive

| Property  | Type   | Require | Description              |
| :-------- | :----- | :------ | :----------------------- |
| elementId | String | false   | 예정된 라이브를 보여줄 html 요소의 ID |

***

## loadLiveCalendar

| Property  | Type   | Require | Description              |
| :-------- | :----- | :------ | :----------------------- |
| elementId | String | false   | 라이브 캘린더를 보여줄 html 요소의 ID |

***

## loadVodCuration

| Property   | Type   | Require | Description              |
| :--------- | :----- | :------ | :----------------------- |
| curationId | String | true    | VOD큐레이션 ID               |
| elementId  | String | false   | VOD큐레이션을 보여줄 html 요소의 ID |

***

## loadClipCuration

| Property   | Type   | Require | Description               |
| :--------- | :----- | :------ | :------------------------ |
| curationId | String | true    | CLIP큐레이션 ID               |
| elementId  | String | false   | CLIP큐레이션을 보여줄 html 요소의 ID |

***

## loadSearchArea

| Property     | Type   | Require | Description                                       |
| :----------- | :----- | :------ | :------------------------------------------------ |
| elementId    | String | true    | 검색 영역을 보여줄 html 요소의 ID                            |
| topElementId | String | false   | 반응형 동작의 기준이 될 요소의 ID<br />입력하지 않으면 body태그 기준으로 동작 |
