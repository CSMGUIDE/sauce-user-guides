---
title: 소스클립 플레이어 - ShareLink (Deprecated)
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
소스클립 플레이어는 공유하기 기능을 위해 [shortURL](https://docs.sauce.im/docs/sauceclip-%ED%94%8C%EB%A0%88%EC%9D%B4%EC%96%B4-%EB%B3%B4%EA%B8%B0)과 shareLink를 제공하고 있습니다. 본 챕터에서는 shareLink 사용 방법에 대해 설명합니다.

* shareLink를 통해 원하는 URL이나 앱으로 이동 시킬 수 있는 링크를 복사할 수 있습니다.
* shareLink를 사용하기 위해 아래 예시 URL과 같이 URL의 파라미터를 추가해야 합니다.

#### curationId가 없는 경우

```
https://stage.player.sauceclip.com/player?partnerId={파트너사ID}&clipId={클립ID}&shareLink={원하는 링크 및 스킴 ex) sauce://main}
```

#### curationId가 있는 경우

```
https://stage.player.sauceclip.com/player?partnerId={파트너사ID}&clipId={클립ID}&curationId={큐레이션ID}&shareLink={원하는 링크 및 스킴 ex) sauce://main}
```

> 📘
>
> 클립 ID의 경우, **API 조회**를 통해 확인하거나 **소스클립 어드민** > 클립 콘텐츠의 **상세 페이지** 웹 URL에서 확인 가능합니다.
>
> <Image align="center" src="https://files.readme.io/c6bd19a-ID.png" />
