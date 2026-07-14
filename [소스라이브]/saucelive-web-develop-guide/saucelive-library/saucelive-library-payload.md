---
title: payload 정의
excerpt: 소스라이브 사용과 관련된 payload 정의는 아래와 같습니다.
deprecated: false
hidden: false
link:
  url: https://docs.sauce.im/docs/saucelive-player-web-library-payload
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
## setInit

| 매개변수        | type   | Require | Description                         |
| :---------- | :----- | :------ | :---------------------------------- |
| broadcastId | String | true    | 방송 ID                               |
| env         | String | false   | 미사용시 운영으로 처리됩니다. `example('stage')` |
| platform    | String | false   | 'CAFE24'                            |

실제 사용 예시는 [라이브러리 기본 사용법 페이지](https://docs.sauce.im/docs/saucelive-library-manual) 를 참고해주세요

## setFloatingType

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        매개변수
      </th>

      <th>
        type
      </th>

      <th>
        Require
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        type
      </td>

      <td>
        'scroll' | 'basic'
      </td>

      <td>
        true
      </td>

      <td>
        플로팅 타입에 대한 정의입니다.
      </td>
    </tr>

    <tr>
      <td>
        size
      </td>

      <td>
        width: String; height?: String
      </td>

      <td>
        false
      </td>

      <td>
        플로팅 사이즈 정의 , 값은 css 의 값입니다.
      </td>
    </tr>

    <tr>
      <td>
        restrictionArea
      </td>

      <td>
        element?: Element;  
        elementId?: String;
      </td>

      <td>
        false
      </td>

      <td>
        Object 로 세팅이 필요하며 드래그 가능 영역의 HTML 요소를 지정할수 있습니다. 두개의 값중 하나만 가집니다.
      </td>
    </tr>

    <tr>
      <td>
        position
      </td>

      <td>
        position:String;  
        offsetX?:number;  
        offsetY?:number;
      </td>

      <td>
        false
      </td>

      <td>
        Object 로 세팅이 필요하며 position 값은  
        'top left' ,'top right' ,'bottom left' ,bottom right'  4가지로 지정할수 있습니다. 적혀진 위치로 플로팅이 랜딩되머 20 px 떨어진 위치로 지정됩니다.   offsetX, offsetY 는 지정된 위치에서 미세조정이 필요시 추가하면 됩니다.
      </td>
    </tr>

    <tr>
      <td>
        buttonList
      </td>

      <td>
        string[]
      </td>

      <td>
        false
      </td>

      <td>
        buttonList 추가시 Array 로 매계변수 선언이 필요하며 닫기 버튼은 'exit',  음소거 버튼은 'mute' 확대버튼은  fullscreen 을 Array 에 세팅후 선언가능합니다. buttonList 선언하지 않으면 기본 3개의 버튼이 노출됩니다.
        // ex buttonList :['exit' ]
      </td>
    </tr>
  </tbody>
</Table>

실제 사용 예시는 [플로팅 기능](https://docs.sauce.im/docs/saucelive-library-floating-guide) 을 참고해주세요

## setMemberObject

| 매개변수       | type   | Require | Description       |                       |
| :--------- | :----- | :------ | :---------------- | :-------------------- |
| nickName   | String | true    | 채팅창에 표기되는 닉네임입니다. |                       |
| memberId   | String | true    | 고객사 고유의 고객ID 입니다. |                       |
| gender     | String | false   | 성별 데이             |                       |
| memberType | "0" \  | "1"     | false             | 1은 회원 0은 비회원으로 인식됩니다. |
| age        | String | false   | 나이 데이터            |                       |

실제 사용 예시는 [라이브러리 인증 기능](https://docs.sauce.im/docs/saucelive-library-verification) 을 참고해주세요.

## setMemberToken

| 매개변수 | type   | Require | Description |
| :--- | :----- | :------ | :---------- |
| X    | String | true   | JWT 토큰     |

실제 사용 예시는 [라이브러리 인증 기능](https://docs.sauce.im/docs/saucelive-library-verification) 을 참고해주세요.