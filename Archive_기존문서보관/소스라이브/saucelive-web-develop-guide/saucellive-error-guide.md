---
title: 에러 가이드
excerpt: ''
deprecated: false
hidden: false
link:
  url: https://docs.sauce.im/docs/saucelive-player-web-advanced-errors
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
## iOS > 채팅 시 UI 잘림 이슈

```javascript
// IOS 에서 위의 이슈가 발생하는 이유는 meta 태그의 세팅을 하지 않아서 생기는 이슈입니다.
// 핀치 줌 기능을 비활성화하여 현재 UI 그대로 볼수 있도록 하며 현재 뷰포트의 너비를 디바이스의 화면 너비와 동일하게 설정하여 세팅을 추천드립니다.
<meta name="viewport" content="width=device-width, initial-scale=1.0, minimum-scale=1.0, user-scalable=no">

```

## JWT 토큰 세팅 이후에도 게스트로그인 되는 이슈

<Image align="center" src="https://files.readme.io/b846ab4671852c73f02903da722034d389cd1ccb0fef73120052bd6585bebacc-_2025-02-07__5.21.00.png" />

 [소스라이브 플레이어 인증 사용법](https://docs.sauce.im/docs/saucelive-library-verification) 을 [jwt 토큰 생성](https://docs.sauce.im/reference/jwt-token-%EC%83%9D%EC%84%B1) 을 통해서 

```
window.SauceLiveLib.setInit({ broadcastId: liveId });
window.SauceLiveLib.setMemberToken(jwt);
window.SauceLiveLib.load('sauce_live')
```

세팅하였는데도 비회원으로 로그인 되는 경우 아래와 같은 부분을 한번더 확인해주세요.

1. 정확하게  JWT Header 에    "typ": "JWT","alg": "RS256" 을 추가하였습니까?
2. 전달받은 pem 키를 세팅하여 JWT 토큰을 생성하였습니까?
3. 만들어진 토큰을 base64로 인코딩 후 추가하였습니까?
4. 아래의 payload 중에 필수값이 누락된 부분이 없는지 확인하였습니까?

<Table align={["left","left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Parameter
      </th>

      <th>
        Type
      </th>

      <th>
        Required
      </th>

      <th>
        Default
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        partnerId
      </td>

      <td>
        string
      </td>

      <td>
        true
      </td>

      <td>
        None
      </td>

      <td>
        발급 받은 파트너사 아이
      </td>
    </tr>

    <tr>
      <td>
        memberId
      </td>

      <td>
        string
      </td>

      <td>
        true
      </td>

      <td>
        None
      </td>

      <td>
        파트너사 회원의 고유 아이디
      </td>
    </tr>

    <tr>
      <td>
        nickName
      </td>

      <td>
        string
      </td>

      <td>
        true
      </td>

      <td>
        None
      </td>

      <td>
        채팅 시 표시되는 닉네임\
        (주의 : 닉네임은 그대로 노출되기 때문에 실명 등을 사용 시에는 마스킹 처리 필요)
      </td>
    </tr>

    <tr>
      <td>
        memberType
      </td>

      <td>
        string
      </td>

      <td>
        true
      </td>

      <td>
        None
      </td>

      <td>
        시청자 타입 (회원 : 1, 비회원 : 0)
      </td>
    </tr>

    <tr>
      <td>
        age
      </td>

      <td>
        string
      </td>

      <td>
        false
      </td>

      <td>
        etc
      </td>

      <td>
        통계 데이터 수집용 연령대\
        (10대 : 10, 20대 : 20, 30대 : 30, 40대:40, 50대: 50, 60대: 60, 기타: etc)
      </td>
    </tr>

    <tr>
      <td>
        gender
      </td>

      <td>
        string
      </td>

      <td>
         false
      </td>

      <td>
        e
      </td>

      <td>
        통계 데이터 수집용 성별\
        (남성 : m, 여성 : w, 기타 : e)
      </td>
    </tr>
  </tbody>
</Table>

<br />

## 상품 클릭이나 일부 기능이 동작하지 않는 이슈

소스라이브 브릿지를 코드로 추가하지 않으면 일부 기능에 대해서 동작하지 않을수 있습니다. 

자세한 사항은 [소스라이브 브릿지 가이드](https://docs.sauce.im/docs/saucelive-bridge-guide) 를 참고해주세요.