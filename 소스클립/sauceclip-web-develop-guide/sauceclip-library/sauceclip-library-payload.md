---
title: payload 정의
excerpt: 소스클립 사용과 관련된 payload 정의는 아래와 같습니다.
deprecated: false
hidden: true
link:
  url: https://docs.sauce.im/docs/sauceclip-player-web-library-payload
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
# setInit

| 매개변수            | type   | Require | Description             |
| :-------------- | :----- | :------ | :---------------------- |
| partnerUniqueId | String | true    | 파트너 ID                  |
| clipId          | String | true    | 클립ID                    |
| elementId       | String | false   | 기본값 "sauce_clip_player" |

<br />

# setFloatingType

| 매개변수 | type    | Require | Description                             |
| :--- | :------ | :------ | :-------------------------------------- |
| type | 'basic' | true    | 플로팅 타입에 대한 정의입니다.                       |
| size | number  | false   | 플로팅 사이즈 정의  기본값은 0.25 사이즈로 축소 됩니다. 최대 1 |

실제 사용 예시는 [플로팅 기능](https://docs.sauce.im/docs/sauceclip-library-floating-guide) 을 참고해주세요
