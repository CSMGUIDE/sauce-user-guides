---
title: 쿠폰 설정
excerpt: 라이브 중 시청자 참여를 위한 쿠폰 설정 방법과 정책을 안내합니다.
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
next:
  pages:
    - slug: live-showroom
      title: 쇼룸과 모아보기 설정
      type: basic
---
라이브 중 노출, 발급할 쿠폰을 설정하는 항목입니다. **라이브 편성하기**에서는 미리 쿠폰을 추가하고, **라이브콘솔**에서  **쿠폰 노출**과 **발급 마감** 을 제어합니다.

**라이브콘솔**에서의 쿠폰 기능은 [라이브콘솔로 진행하기 > 쿠폰](https://docs.sauce.im/docs/liveconsole-coupon)에서 확인할 수 있습니다.

<Requiredfield />


<Image src="https://files.readme.io/f2a721c4f9ebd0b28691cc7e1d8e1e551935adc91822c76e8ba60f7a1fdb5f41-_.png" align="center" />


<br />

<br />

## 쿠폰 정책

- 쿠폰은 최대 5개 추가 가능합니다.
- 실시간 라이브에서 **편성표 복사** 시, 본 방송 편성 정보에 추가한 쿠폰 정보가 함께 복사 됩니다.
- ReLive에서 **편성표 복사** 기능 사용 시, 쿠폰 정보가 복사 되지 않습니다. 직접 편성하는 경우에만 설정할 수 있습니다.
- 라이브 진행 상태에 따라 쿠폰 관리 정책은 다릅니다. 특히 쿠폰의 수정은 라이브 시작 전까지만 가능합니다.

<Table align={["left","left","left","left","left"]}>
  <thead>
    <tr>
      <th style={{ width: "17.7%" }}>
        라이브 상태
      </th>

      <th style={{ width: "20.4%" }}>
        쿠폰 추가
      </th>

      <th style={{ width: "22.4%" }}>
        쿠폰 수정
      </th>

      <th style={{ width: "19.6%" }}>
        쿠폰 노출 설정

        (@라이브콘솔)
      </th>

      <th style={{ width: "19.9%" }}>
        쿠폰 소진 설정

        (@라이브콘솔)
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        라이브 전
      </td>

      <td>
        ⭕(어드민, 라이브콘솔)
      </td>

      <td>
        ⭕(어드민, 라이브콘솔)
      </td>

      <td>
        ⭕
      </td>

      <td>
        ⭕
      </td>
    </tr>

    <tr>
      <td>
        라이브 중
      </td>

      <td>
        ❌
      </td>

      <td>
        ❌
      </td>

      <td>
        ⭕
      </td>

      <td>
        ⭕
      </td>
    </tr>

    <tr>
      <td>
        라이브 후
      </td>

      <td>
        ❌
      </td>

      <td>
        ❌
      </td>

      <td>
        ❌
      </td>

      <td>
        ❌
      </td>
    </tr>
  </tbody>
</Table>

<br />

## 쿠폰 설정

- 미리보기 영역에서는 쿠폰 노출 위치를 확인할 수 있습니다.

**STEP 1.** **쿠폰 기능** **사용함**으로 선택합니다.

**STEP 2.** **쿠폰** > **추가** 버튼을 클릭합니다.

**STEP 3.** 쿠폰 모달창에서 아래 항목을 입력합니다.


<Image src="https://files.readme.io/794194374f76402f759e5d80423487882d936b0176d5b62331f8b847f1b38f0f-_.png" align="center" />


#### 쿠폰명<span style={{ color: "red" }}>*</span>

운영자가 쿠폰을 구분할 수 있는 이름을 입력합니다.

#### 이미지<span style={{ color: "red" }}>*</span>

등록 시 쿠폰 목록 및 플레이어 화면에 표시됩니다. 권장 이미지 크기는 320 x 240px이며 1MB 이하의 JPG, JPEG, PNG, GIF를 지원합니다.

#### 쿠폰 내용

쿠폰 아이콘을 클릭 시 바텀 시트에 표시할 설명입니다. 쿠폰 혜택, 유의 사항 등을 입력하는 영역으로 사용할 수 있습니다.

#### 클릭 이벤트<span style={{ color: "red" }}>*</span>

시청자가 쿠폰을 클릭했을 때 실행될 동작을 설정합니다.

<Callout icon="📘" theme="info">
  ### **쿠폰 다운로드 (쿠폰 코드 / API), 사용자 정의** 설정의 경우, 아래 조건을 충족해야 합니다.

  - 고객사 쿠폰 시스템과 연동이 되어야 합니다. 개발 연동 방법은 [소스라이브 Web 개발 가이드 > 쿠폰 연동 제어](https://docs.sauce.im/docs/saucelive-player-web-bridge-coupon)에서 확인할 수 있습니다.
  - 로그인 연동이 되어야 합니다. 로그인 연동 방법은 [로그인 연동 가이드](https://docs.sauce.im/reference/%ED%9A%8C%EC%9B%90-%EC%97%B0%EB%8F%99%ED%95%98%EA%B8%B0)에서 확인할 수 있습니다.
</Callout>

- **링크 이동**

현재 창에서 입력한 링크로 이동합니다.

앱 전용 링크가 있는 경우에는 앱스킴 버튼을 클릭해 Android와 iOS 앱 전용 링크를 추가할 수 있습니다.

단, 앱스킴 링크를 클릭했을 때, 앱이 설치되지 않은 경우에는 Web URL이 실행됩니다.

<Callout icon="📘" theme="info">
  ### 네이티브 앱에서 앱스킴 정보로 이동하기 위해서는 [브릿지 연동](https://docs.sauce.im/docs/saucelive-player-web-bridge)이 필수입니다.
</Callout>


<Image src="https://files.readme.io/db14b5c72bcbf4c42b7a005ab3cf8bfa8cc755d4d2f675bebdda94d1e4227165-__.png" align="center" />


- **링크 이동(새창)**

새 창을 통해 입력한 링크로 이동합니다.

- **쿠폰 다운로드 (쿠폰 코드)**

사용할 \*\*쿠폰 코드<span style={{ color: "red" }}>*</span>\*\*를 입력하며, 고객사 시스템과의 개발 연동이 필요합니다.


<Image src="https://files.readme.io/9c84c32b0de888a28aef53ce02ef1a3c6a7ffc35696f6f02be709e654c408d66-_.png" align="center" />


<br />

<br />

- **쿠폰 다운로드 (API)**<br />**API URL**과 **쿠폰 식별값**을 모두 입력해야 하며, 고객사 시스템과의 개발 연동이 필요합니다.
- **API URL**<span style={{ color: "red" }}>*</span> : 연동할 고객사의 API URL을 입력합니다.
- **쿠폰 식별값**<span style={{ color: "red" }}>*</span> : API 호출 시 함께 전송되어 쿠폰 발급 처리에 사용되는 고유 값입니다.

<Image src="https://files.readme.io/0d46530da2f0d63a574019801f26363ee1a607ee6c31d1bc04af707124575877-_2.png" align="center" />


<br />

- **사용자 정의**

파트너사에서 원하는 설정을 할 수 있으며, **전달 데이터**<span style={{ color: "red" }}>*</span> 항목 입력과 개발 연동이 필요합니다.

<Image src="https://files.readme.io/bd0566b3c7d3e71d223b7e87754120faa78209a63164a9f55dbe4f8101b679ae-_3.png" align="center" />


<br />

<br />

#### 로그인 필요

**필요** 선택 시 로그인 창이 먼저 노출되며, 로그인 후 클릭 이벤트가 진행됩니다.

<Callout icon="📘" theme="info">
  ### 로그인 기능을 설정하려면, 파트너사 로그인 URL이 컨피그로 설정되어있어야 합니다.

  설정이나 확인을 위해서는 모비두 담당자[csm@mobidoo.co.kr](mailto:csm@mobidoo.co.kr) 또는 [카카오톡 채널](https://pf.kakao.com/_CKxeSG)로 문의해 주세요.
</Callout>

<br />

**STEP 4.** 모든 정보 입력 후 **등록**을 클릭합니다.

**STEP 5.** **플레이어 우측 상단 노출 여부**를 선택합니다.

- **노출** : 상단에 쿠폰 이미지와 하단 UI영역 쿠폰 아이콘이 모두 노출됩니다.
- **비노출** : 하단 UI영역 쿠폰 아이콘만 노출됩니다.


<Image src="https://files.readme.io/af48363e326082ec9a4016f56e35a52000dfbab37c7e5ff123a85d092af501da-___.png" align="center" />


<br />

## 쿠폰 수정과 삭제

**수정** 또는 **삭제** 버튼을 클릭해 쿠폰을 관리합니다.


<Image src="https://files.readme.io/1f430300a3f3214a5fd88e73b07e610da9e6da00824cf0292a173dd39f4fd8f7-__.png" align="center" />


<br />

## 쿠폰 운영

쿠폰 발급 이벤트의 실제 진행은 라이브콘솔에서 라이브 중 진행이 가능합니다.  [라이브콘솔로 진행하기 > 쿠폰](https://docs.sauce.im/docs/liveconsole-coupon)에서 확인할 수 있습니다.

## 플레이어에서의 쿠폰 적용

어드민에서 추가한 쿠폰은 플레이어 화면에는 다음과 같이 표시됩니다.

- 플레이어 우측 상단 노출 여부를 노출로 선택한 경우, 우측 상단에 쿠폰 이미지가 노출됩니다.
- 등록된 쿠폰 수에 따라 아이콘에 숫자가 함께 표시됩니다.
- 쿠폰 이미지 또는 쿠폰 아이콘 클릭 시 **쿠폰 목록**을 확인할 수 있습니다. 쿠폰 상태에 따라, 쿠폰 다운로드 가능, 다운로드 완료, 쿠폰 소진 상태를 확인할 수 있습니다.
- 쿠폰 상태 변경은  [라이브콘솔로 진행하기 > 쿠폰](https://docs.sauce.im/docs/liveconsole-coupon)에서 할 수 있습니다.


<Image src="https://files.readme.io/3ce20c91ca7a01c739ca6b8ec2732ff28663f1d648985f58fcb8c360c295fbcc-__.png" align="center" />


<br />

<br />