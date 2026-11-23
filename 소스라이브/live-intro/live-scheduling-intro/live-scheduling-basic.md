---
title: 기본 정보 설정
excerpt: >-
  라이브 편성 시 계정·타이틀·카테고리·라이브 타입 등 필수 정보와 함께, 선택 정보를 입력해 라이브 정보를 등록합니다. 이 정보를 바탕으로
  라이브가 편성되며 예정 시각에서 30분이 지나도록 송출되지 않으면 라이브가 자동 취소됩니다.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: scheduling-operations
      title: 운영 정보
---
라이브를 편성할 때 가장 먼저 입력해야 하는 항목입니다.<br />타이틀, 라이브 기간, 화면 비율 등 주요 정보를 설정하며, 라이브 편성의 필수 단계입니다.

<Requiredfield />

<br />

***

# 기본 정보

![](https://files.readme.io/6a724743df37843f3087e8edb6f7b27ea7949a44c6cb6a8ad8168e9694957606-image.png)

<br />

## 계정\*

라이브를 편성하는 계정을 선택합니다.

상위 계정은 하위 계정을 대신 선택하여 정보를 입력할 수 있습니다.

<Callout icon="⚠️" theme="warn">
  담당자 계정에 따라 라이브 설정 정보 및 권한이 달라집니다. 반드시 실제 라이브를 운영할 계정에서 생성하세요.
</Callout>

## 타이틀\*

라이브 타이틀 영역에 표기될 내용을 입력합니다.

## 카테고리\*

라이브 성격에 맞는 카테고리 정보를 선택합니다.

## 라이브 타입

라이브 공개 범위와 테스트 여부를 설정합니다.

- **일반** : 누구나 시청 가능한 공개 라이브입니다.
- **시크릿**: 비밀번호로 특정 시청자만 접근 가능한 비공개 라이브입니다.
- **테스트 방송** : 리허설용 비공개 방송입니다. 테스트 방송은 외부에 공개되지 않으며, 라이브 종료 버튼을 누르지 않아도 90분 후 자동으로 종료됩니다.

<Callout icon="📘" theme="info">
  모아보기와 쇼룸 공개는 **일반** **본방송**에서만 가능합니다.
</Callout>

<br />

***

# 라이브 방송 설정


<Image src="https://files.readme.io/27c996ccbeba1471312f9bf281a6d10431d104dec5ce282ea713a90a037b69ac-___2.png" align="center" />

<br />

## 승인 상태

계정의 권한에 따라 라이브의 승인 상태를 설정합니다. 승인 상태는 **승인 대기**, **승인 완료**, **반려**입니다. 계정별 승인 권한에 대한 자세한 내용은 [계정별 콘텐츠 관리 권한](https://docs.sauce.im/docs/account-overview#%EA%B3%84%EC%A0%95-%EA%B6%8C%ED%95%9C-%EB%B3%84-%EC%BD%98%ED%85%90%EC%B8%A0-%EA%B4%80%EB%A6%AC-%EA%B6%8C%ED%95%9C)에서 확인할 수 있습니다.

## 송출 모드

<Callout icon="📘" theme="info">
  이 항목은 초저지연 송출이 가능한 WebRTC 사용이 설정된 파트너에게만 표시됩니다. 해당 기능의 사용을 원하면 [모비두 담당자](mailto:csm@mobidoo.co.kr)에게 문의해주세요.
</Callout>

라이브 방송에 적용할 송출 모드를 **표준 모드**와 **초저지연 모드** 중 선택합니다. 기본값은 **표준 모드**입니다.

<Table>
  <thead>
    <tr>
      <th style={{ width: "28.2%" }}>
        항목
      </th>

      <th style={{ width: "32.4%" }}>
        표준 모드
      </th>

      <th style={{ width: "39.3%" }}>
        초저지연 모드
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        **송출 방식**
      </td>

      <td>
        HLS
      </td>

      <td>
        Web RTC
      </td>
    </tr>

    <tr>
      <td>
        **시청 지연**
      </td>

      <td>
        약 5초
      </td>

      <td>
        0.1초 이내
      </td>
    </tr>

    <tr>
      <td>
        **지난 장면 되돌려 보기**
      </td>

      <td>
        가능
      </td>

      <td>
        불가
      </td>
    </tr>

    <tr>
      <td>
        **권장 방송**
      </td>

      <td>
        일반적인 라이브 방송
      </td>

      <td>
        퀴즈, 투표, 선착순 이벤트처럼 즉각적인 반응이 중요한 방송
      </td>
    </tr>
  </tbody>
</Table>

<Callout icon="❗" theme="error">
  라이브 승인 완료 후에는 라이브 송출 모드를 수정할 수 없습니다.
</Callout>

편성 시 선택한 라이브 송출 모드는 **LIVE** > **예정된 라이브** 목록의 **송출모드** 항목에서 확인할 수 있습니다.

![](https://files.readme.io/fbbbf9e2d34e1cd161f5695e6f44549bc89369b07dcb98ddbd8867b8301a9eea-_1.png)

## 라이브 알림

<Callout icon="📘" theme="info">
  라이브 알림 기능은 사전에 [모비두 담당자](mailto:csm@mobidoo.co.kr)를 통해 기능이 활성화된 경우에만 설정할 수 있습니다.

  알림 설정 방법은 **브릿지 구현**과 **카카오톡 알림 발송**이 있습니다.

  - 브릿지 구현의 상세 내용은 [브릿지 이벤트 레퍼런스](https://docs.sauce.im/docs/saucelive-player-web-bridge-payload)와 [라이브 알림 버튼 연동](https://docs.sauce.im/docs/saucelive-player-web-bridge-notification)에서 확인할 수 있습니다.
  - 카카오톡 알림 발송은 [모비두 담당자](mailto:csm@mobidoo.co.kr)에게 문의해 주세요.
</Callout>

라이브 시작 전 시청자가 알림을 신청할 수 있도록 설정하는 기능으로, 라이브 편성 시 알림 사용 여부를 선택할 수 있습니다.

**라이브 알림**을 사용하면 예정된 라이브 플레이어에 알림받기 버튼이 노출되며, 시청자는 방송 시작 전 알림을 신청하고 방송 시작 알림을 받을 수 있습니다.

쇼룸에서 알림받기 기능을 사용하는 경우([쇼룸 라이브 알림 연동](https://docs.sauce.im/docs/showroom-web-bridge-notification)), 라이브 편성 시 설정한 **라이브 알림** 사용 여부에 따라 쇼룸에서 해당 방송의 알림받기 버튼 노출 여부가 결정됩니다.

해당 설정은 쇼룸의 **라이브 배너, 캘린더, 예정된 라이브, 방송 예고 페이지**에 적용됩니다.

<br />


<Image src="https://files.readme.io/7f6c7109e1ca9535a66ab74ce3ebac60c92027b0eafc0158dd07cb2e02750407-.png" width="550px" />


<br />

<Callout icon="📘" theme="info">
  알림받기 버튼 색상은 노출 위치에 따라 다르게 적용됩니다.

  - 라이브 플레이어 : 설정된 프라이머리 컬러가 적용됩니다.
  - 쇼룸 : **테마 설정 > 공통 > 라이브 뱃지 · 알림 · 이벤트 색상** 설정값이 적용됩니다.
</Callout>


<Image src="https://files.readme.io/70e4779440867d68b5e0e7e2c0ed1ee580b8288cad673cc62a20e38e2c2a2930-Frame_1171276230_3.png" align="center" width="600px" />

## 라이브 기간\*

라이브 송출 날짜와 시간을 설정합니다.<br />현재 시각 기준 최소 5분 이후부터 설정이 가능하며, 최대 24시간까지 진행할 수 있습니다.

<Callout icon="❗️" theme="error">
  - 라이브 예정 시각 기준 30분이 지나도 송출되지 않으면 해당 라이브는 자동 취소되며 해당 편성표로는 라이브를 진행할 수 없습니다.
  - 설정한 종료 시각에 도달해도 자동으로 종료되지 않으므로, 반드시 라이브콘솔에서 **라이브 종료** 버튼을 눌러 직접 종료해야 합니다.
</Callout>

## 화면 비율\*

라이브 송출 화면의 비율을 설정합니다. 기본값은 9:16의 세로 화면이고, 16:9 가로 화면에 대한 안내는 [별도의 문서](https://bit.ly/3YQtaEy)에서 확인할 수 있습니다.

<Callout icon="❗️" theme="error">
  ### 화면 비율은 최초 설정 후 수정할 수 없습니다.
</Callout>

<Callout icon="⚠️" theme="warn">
  외부 송출 프로그램(예: OBS 등)을 사용 시에도 동일한 화면 비율을 적용해야 합니다.
</Callout>

## AI 챗봇

AI 챗봇은 편성 시 입력한 추가 학습 내용을 바탕으로 AI가 학습해 실시간처럼 자연스럽게 고객 채팅에 응답할 수 있는 기능입니다. 자세한 내용은[ AI 챗봇](https://docs.sauce.im/docs/ai-chatbot#/) 챕터에서 확인할 수 있습니다.

## 관리자채팅 자동 반복

동일한 메시지를 설정 주기마다 자동으로 채팅창에 노출하는 기능입니다. 이 기능은 라이브 시작 후 [라이브콘솔](https://docs.sauce.im/docs/liveconsole-chat)에서도 설정이 가능합니다.

<Image src="https://files.readme.io/6b41010b22e9dc86d6938afa795093a730f05656b3e50f900a4f7d70ff94ab1f-_.png" align="center" />


- **관리자채팅 자동 반복** : 토글을 이용해 사용 여부를 선택할 수 있습니다. **사용함**을 선택하면 상세 항목이 노출됩니다.
- **자동 반복 닉네임** : 라이브 중 표시될 닉네임입니다.
- **자동 반복 메시지** : 라이브 중 표시될 채팅으로 최대 100자 설정이 가능합니다.
- **자동 반복 주기** : 1분에서 60분까지 1분 단위로 설정이 가능합니다. 라이브 시작 직후부터 노출됩니다.

<Callout icon="📘" theme="info">
  * 라이브 중에도 수정 가능하며, 라이브 종료 후에는 수정이 불가능합니다.
</Callout>

***

## 라이브 공유

시청자가 링크로 라이브를 공유할 수 있는지 여부를 설정합니다.

- **사용함** : 플레이어에 공유 아이콘이 노출됩니다.
- **사용안함** : 공유 아이콘이 노출되지 않습니다.

<br />

## 해시태그

라이브 시작 전 편성표에 노출될 해시태그를 입력합니다. Enter 키를 눌러 등록하며, 최대 10개까지 설정 가능합니다.

<Callout icon="📘" theme="info">
  한글, 영문, 숫자, 특수 문자(언더스코어\_ , 하이픈 - , 마침표. ) 포함 15자까지 입력 가능합니다.
</Callout>


<Image src="https://files.readme.io/9ac1861ef6290d3df93f158510f0f31f521462f44ca1f8a95dc8d29fd348d110-___.png" alt="송출 화면 예시" align="center" caption="편성표 화면 예시" />


## LIVE 다중송출

RTMP(Real-Time Messaging Protocol)를 활용해 소스라이브 라이브를 유튜브, 인스타그램 등 외부 플랫폼에 동시에 송출할 수 있습니다.

**LIVE 다중송출**에서 **추가**를 클릭해 플랫폼, 스트림 URL, 스트림 키를 등록합니다. 라이브는 방송 시작 60분 전까지 추가·수정·삭제할 수 있습니다.

<Image src="https://files.readme.io/930fd5c3cc02d39865cd10fa1b0c85c875453c24fe47872c672da76d793254d2-__.png" align="center" />

다중송출은 파트너사별 설정에 따라 최대 4개 플랫폼까지 등록할 수 있습니다. 등록 가능한 수를 변경하려면 [모비두 담당자](mailto:csm@mobidoo.co.kr)에게 문의합니다.

<Callout icon="❗" theme="error">
  송출 모드가 **초저지연 모드**인 라이브에서는 다중송출을 사용할 수 없습니다.
</Callout>

<Callout icon="📘" theme="info">
  등록 방법과 정책은 [다중송출 설정과 관리](https://docs.sauce.im/docs/live-stream-multistream)에서, 플랫폼별 스트림 키 발급 방법은 [다중송출 - 유튜브](https://docs.sauce.im/docs/live-stream-youtube), [다중송출 - 인스타그램](https://docs.sauce.im/docs/live-stream-instagram)에서 확인할 수 있습니다.
</Callout>