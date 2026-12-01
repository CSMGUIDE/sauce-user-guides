---
title: ReLive 편성과 관리
excerpt: >-
  다시보기 VOD를 다시 라이브처럼 편성하는 ReLive의 사전 편성, VOD를 활용한 편성, ReLive의 추가 편성 방법과 설정 항목을
  안내합니다.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  pages:
    - slug: live-analysis-intro
      title: 분석하기
      type: basic
---
**ReLive**는 기존 라이브의 **다시보기 VOD** 또는 **업로드 VOD**를 실시간 라이브처럼 다시 송출하는 기능입니다. 상황에 따라 아래 세 가지 방법으로 편성할 수 있습니다.

| 편성 방법                                                                                                                                                 | 사용 상황                                                                |
| :---------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------- |
| [ReLive 사전 편성](https://docs.sauce.im/docs/vod-to-live#relive-%EC%82%AC%EC%A0%84-%ED%8E%B8%EC%84%B1)                                                   | 예정된 라이브 편성표를 기반으로 재방송을 미리 등록할 때                                      |
| [VOD로 편성](https://docs.sauce.im/docs/vod-to-live#vod%EB%A1%9C-%ED%8E%B8%EC%84%B1)                                                                     | 다시보기 VOD 또는 업로드 VOD를 선택해 재방송을 등록할 때                                  |
| [편성표 복사로 추가 편성](https://docs.sauce.im/docs/vod-to-live#%ED%8E%B8%EC%84%B1%ED%91%9C-%EB%B3%B5%EC%82%AC%EB%A1%9C-%EC%B6%94%EA%B0%80-%ED%8E%B8%EC%84%B1) | 이미 등록한 ReLive를 다른 날짜에도 반복해서 송출할 때 (등록한 ReLive의 편성표를 복사해 최대 10회까지 추가) |

ReLive로 편성된 방송도 채팅 관리자가 있을 경우 실시간 채팅 운영이 가능합니다.

***

# ReLive 정책

편성 전에 아래 정책을 확인합니다.

## 편성할 수 있는 영상

- 정상 종료된 라이브의 다시보기 VOD와 업로드 VOD만 편성할 수 있습니다.
- 재생 시간이 5분 이상인 VOD만 편성할 수 있습니다.
- 테스트 라이브는 ReLive로 편성할 수 없습니다.

## 사전 편성

- 승인 완료된 예정된 라이브에서만 사전 편성을 할 수 있습니다.
- ReLive 시작 시간은 원본 라이브의 종료 예정 시간보다 70분 이후로 자동 설정됩니다. 예를 들어, 원본 라이브가 10:00 \~ 11:00 진행 예정이라면 ReLive는 12:10 시작으로 편성됩니다. 다른 시간으로 편성이 필요한 경우 반드시 시작 시간을 변경하세요.
- 원본 라이브가 종료된 후에는 상세 화면에서 원하는 송출 시간으로 변경할 수 있습니다.

<Callout icon="❗️" theme="error">
  ### 아래 경우에는 사전 편성한 ReLive가 자동으로 취소됩니다.

  - 선택한 예정된 라이브가 삭제되거나 승인 상태가 변경된 경우
  - ReLive 시작 5분 전까지 원본 라이브가 종료되지 않은 경우
</Callout>

## 추가 편성

- 1회차 ReLive를 생성한 이후에 편성표 복사 기능으로 추가 편성할 수 있습니다. 본방송 종료 후 1회차 ReLive가 생성되기 전까지는 추가 편성을 할 수 없습니다.
- 최대 10회까지 추가 편성할 수 있습니다.

<Relive_approval />

<br />

# ReLive 편성하기

## ReLive 사전 편성

예정된 라이브 편성표를 선택해 ReLive를 미리 등록합니다.

**STEP 1.** 퀵버튼  **라이브 편성하기** > 편성 화면에서 상단 **VOD 라이브**를 선택합니다.

**STEP 2.** **영상선택** 항목에서 **예정된 라이브**를 선택합니다.


<Image src="https://files.readme.io/3b3f23ad7954344575cfd510586deaca271d50c47fd271de8600d7d353b360e8-__.png" align="center" />

**STEP 3.** **추가**를 클릭하면 모달 화면에서 **승인 완료**된 예정된 라이브 목록을 확인할 수 있습니다.

**STEP 4.** ReLive로 편성할 항목을 선택 후 **저장**을 클릭합니다.

<Image src="https://files.readme.io/02f6e464d651f70659e533460693ae05c1eea8037a68e2aa1bd0c1515289652c-__.png" align="center" />


**STEP 5.** 선택한 라이브 정보가 자동으로 입력됩니다.


<Image src="https://files.readme.io/77d1cf8466dd3426fa61187846f96965f0be874cd4e2a10dd0ff1c7f97e8c419-_.png" align="center" />

<br />

① 편성한 ReLive의 기본 정보 영역

② **수정** : 해당 편성표가 **승인 대기**인 경우, **수정** 버튼이 활성화되어 영상 변경이 가능합니다.

③ 라이브 예고 이미지

④ **라이브 구간** : 라이브 진행 상태를 표시합니다.

⑤ **상세 정보 보기** : 예정된 라이브의 상세 페이지로 이동

⑥ **구간 수정** : 라이브 종료 이후 활성화됩니다. ReLive로 송출할 재생 구간을 선택합니다.

**STEP 6.** 아래 [상세 정보 입력](https://docs.sauce.im/docs/vod-to-live#%EC%83%81%EC%84%B8-%EC%A0%95%EB%B3%B4-%EC%9E%85%EB%A0%A5)을 참고해 항목을 확인하고 변경할 부분은 수정합니다. **라이브일**은 예정된 라이브 일정 기준으로 자동 설정됩니다.

**STEP 7.** **등록**을 클릭합니다.

**STEP 8.** 등록된 ReLive는 **LIVE** > **예정된 라이브**에서 확인할 수 있습니다. **승인 완료** 상태여야 지정한 일시에 송출됩니다.

<br />

## VOD로 편성

VOD 목록에서 바로 편성하거나, 라이브 편성하기 화면에서 VOD를 선택해 편성합니다.

### VOD 목록에서 편성

**STEP 1.** **LIVE** > **VOD** > **목록**에서 해당 콘텐츠의 **라이브 편성하기**를 클릭합니다.

**STEP 2.** 편성 화면으로 이동하면 VOD 정보가 자동 입력되며 수정 가능합니다.

![](https://files.readme.io/c9474d8235ad750f341de0f2f23b7a6bc1cc75e038f5d39019934adf40bb1b1a-image.png)

### 라이브 편성하기에서 편성

**STEP 1.** 퀵버튼  **라이브 편성하기** > 편성 화면에서 상단의 **VOD 라이브**를 선택합니다.

**STEP 2.** **영상선택**에서 **VOD**를 선택합니다.


<Image src="https://files.readme.io/fce3fd1f457bff8d3ca893d62cebb778e1ac8a1e677cacfca9deee12304bb922-VOD_.png" align="center" />

**STEP 3.** **추가**를 클릭하면 VOD로 전환된 라이브의 목록이 나오고, 그 중 ReLive로 편성하고 싶은 항목을 선택하고 **저장**을 클릭합니다.

<Image src="https://files.readme.io/eaf7734acc37918a4edf1b8cf16566852afb06439244abf0ae2d452200b4abc1-VOD_.png" align="center" />


**STEP 4.** 선택한 VOD 정보가 자동으로 입력됩니다.


<Image src="https://files.readme.io/f89c615ac9333a430565a7a630171137256f4c4955b4487d1db7f33670e6b346-_.png" align="center" />


① 선택한 VOD 기본 정보를 보여주는 영역

② **수정** 클릭 후 VOD 변경 가능

③ 라이브 예고 이미지

④ **라이브 구간**은 VOD 재생 시간 표시

⑤ **상세 정보 보기** : **LIVE** > **VOD** > **상세 정보 화면**으로 이동

⑥ **구간 수정** : ReLive로 송출하고 싶은 구간의 시점을 선택

**STEP 5.** 아래 [상세 정보 입력](https://docs.sauce.im/docs/vod-to-live#%EC%83%81%EC%84%B8-%EC%A0%95%EB%B3%B4-%EC%9E%85%EB%A0%A5)을 확인하고 필요한 항목을 수정합니다.

**STEP 6.** 모든 항목을 확인 후 **등록**을 클릭합니다.

**STEP 7.** 등록된 ReLive는 **LIVE** > **예정된 라이브** 목록에서 확인할 수 있습니다. **승인 완료** 상태여야 지정한 일시에 송출됩니다.

<br />

## 편성표 복사로 추가 편성

1회차 ReLive를 생성한 이후에는 편성표 복사 기능으로 여러 라이브일에 ReLive를 추가 편성할 수 있습니다.

**STEP 1.** **LIVE** > **예정된 라이브**를 클릭합니다.

**STEP 2.** 목록에서 **ReLive** 뱃지가 붙은 콘텐츠를 확인합니다.

**STEP 3.** **편성표 복사**를 클릭하면 **ReLive 편성표 복사** 모달이 나타납니다.

**STEP 4.** 복사할 편성표의 정보를 설정합니다.

- **라이브 타입** : **일반** 또는 **시크릿**을 선택합니다.
- **모아보기 공개** : **공개** 또는 **비공개**를 선택합니다.
- **라이브일** : 시작 일시를 설정합니다. 종료 일시는 자동으로 설정됩니다. **+**&#xB97C; 클릭해 일자를 추가하거나, **-**&#xB97C; 클릭해 삭제할 수 있습니다.
- **타이틀** : 원본 타이틀이 입력되어 있으며, 필요하면 수정합니다.

<Image src="https://files.readme.io/b16dd919f2c87ba8f872f879ecd53248a5cfe86a2d9176ab5e03ecead9f9904a-relive-copy-modal.png" align="center" />

**STEP 5.** **확인**을 클릭합니다.

**STEP 6.** 복사된 ReLive는 **승인대기** 상태로 생성됩니다. **LIVE** > **예정된 라이브** 목록에서 확인하고 **승인 완료**로 변경해야 지정한 일시에 송출됩니다.

<br />

# 상세 정보 입력

ReLive의 설정 항목은 대부분 일반 라이브 편성과 같습니다. 아래 항목은 라이브 편성하기와 같은 방법으로 설정합니다.

<Table>
  <thead>
    <tr>
      <th style={{ width: "22.8%" }}>
        항목
      </th>

      <th style={{ width: "49.7%" }}>
        내용
      </th>

      <th style={{ width: "27.4%" }}>
        관련 링크
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        **기본정보 설정**
      </td>

      <td>
        담당자, 타이틀, 카테고리, 라이브 공유, 해시태그
      </td>

      <td>
        [기본 정보 설정](https://docs.sauce.im/docs/live-scheduling-basic)
      </td>
    </tr>

    <tr>
      <td>
        **AI 챗봇**
      </td>

      <td>
        자동 채팅 응대, 모비두 담당자에게 별도 신청 필요
      </td>

      <td>
        [AI 챗봇](https://docs.sauce.im/docs/ai-chatbot)
      </td>
    </tr>

    <tr>
      <td>
        **관리자 채팅 자동 반복**
      </td>

      <td>
        자동으로 반복되는 채팅 설정, 라이브 시작 후에는 [라이브콘솔 관리자 채팅 자동 반복](https://docs.sauce.im/docs/liveconsole-chat#%EA%B4%80%EB%A6%AC%EC%9E%90-%EC%B1%84%ED%8C%85-%EC%9E%90%EB%8F%99-%EB%B0%98%EB%B3%B5)에서도 설정 가능
      </td>

      <td>
        [관리자 채팅 자동 반복](https://docs.sauce.im/docs/live-scheduling-basic#%EA%B4%80%EB%A6%AC%EC%9E%90%EC%B1%84%ED%8C%85-%EC%9E%90%EB%8F%99-%EB%B0%98%EB%B3%B5)
      </td>
    </tr>

    <tr>
      <td>
        **LIVE 다중송출**
      </td>

      <td>
        다양한 플랫폼에 동시 송출하는 기능, 방송 시작 20분 전까지 추가, 수정, 삭제할 수 있습니다.
      </td>

      <td>
        [다중송출 설정과 관리](https://docs.sauce.im/docs/live-stream-multistream), [다중송출 - 인스타그램](https://docs.sauce.im/docs/live-stream-instagram), [다중송출 - 유튜브](https://docs.sauce.im/docs/live-stream-youtube)
      </td>
    </tr>

    <tr>
      <td>
        **화면 구성 설정**
      </td>

      <td>
        라이브 예고, 라이브 소개, 로딩 이미지, 큐레이션 썸네일
      </td>

      <td>
        [화면 구성 설정](https://docs.sauce.im/docs/live-scheduling-media)
      </td>
    </tr>

    <tr>
      <td>
        **운영 설정**
      </td>

      <td>
        연결 상품, 슬롯 배너, 배너, 쿠폰 기능
      </td>

      <td>
        [운영 설정](https://docs.sauce.im/docs/live-scheduling-operations)
      </td>
    </tr>
  </tbody>
</Table>

아래에서는 ReLive에서 다르게 동작하거나 확인이 필요한 항목을 설명합니다.

## 라이브 방송 설정

### 영상 선택


<Image src="https://files.readme.io/92df8f384911d1dc40593ee11057b251ccfae2c36e8022b11b34a493c971ee71-.png" align="center" />

<br />

- **수정**을 클릭해 다른 VOD로 변경할 수 있습니다. VOD 목록에서 변환이 정상적으로 이뤄지지 않은 경우에는 **재변환** 버튼을 클릭 후 추가할 수 있습니다.
- **구간 수정**으로 특정 구간을 설정할 수 있습니다. 구간 설정 최소 시간은 5분이며, 초 단위로 설정 가능합니다.

<Image src="https://files.readme.io/2cc712d6421a168a2ced5ce6405859bc725e29175006da7a3b6721ecd7b8c731-.png" align="center" />


- **상세 정보 보기**로 원본 라이브의 상세 정보 화면으로 이동합니다.

### 라이브 기간

원하는 ReLive 시작 일시를 설정할 수 있으며, 종료 시간은 VOD 콘텐츠의 재생 시간에 따라 자동으로 설정됩니다. 사전 편성의 시작 시간 자동 설정은 [ReLive 정책](https://docs.sauce.im/docs/vod-to-live#relive-%EC%A0%95%EC%B1%85)에서 확인할 수 있습니다.

### 화면 비율

최초 방송 이후 변경 불가능합니다.

### 플레이어 템플릿

**플레이어 미리보기** > **템플릿 설정하기**를 클릭해 플레이어에 적용할 템플릿 유형을 선택하고 상세 정보를 입력합니다.&#x20;

**기본형, 확장형, 한손형** 중에서 선택할 수 있으며, 선택에 따라 플레이어의 레이아웃과 UI 구성이 달라집니다.

각 템플릿에 대한 상세 설명은 [기본 정보 설정 > 플레이어 템플릿](https://docs.sauce.im/docs/live-scheduling-player)에서 확인할 수 있습니다.

<Callout icon="⚠️" theme="warn">
  ###

  - 라이브 종료 이후 다시보기 VOD로 전환된 이후에는 플레이어 템플릿을 변경할 수 없습니다.
  - ReLive 편성표 복사 시 플레이어 템플릿 설정이 함께 복사되며, 복사 후 수정할 수 있습니다.
</Callout>


<Image src="https://files.readme.io/4df5b4a17362fe4b63344c243bd42fce227ce8d181fe68241f6f71ced1a275c4-_-.png" align="center" width="100%" />

### 실시간 채팅

ReLive에서 채팅 운영 상황에 따라 **실시간 채팅** 사용 여부를 선택할 수 있습니다.

- **사용안함** : ReLive 중 시청자의 실시간 채팅을 허용하지 않을 경우 **사용안함**으로 선택합니다.<br />VOD 라이브 진행 중 라이브콘솔에서는 [채팅 중지](https://docs.sauce.im/docs/liveconsole-chat#%EC%B1%84%ED%8C%85-%EC%A4%91%EC%A7%80) 기능이 사용됩니다.
- **사용함** : ReLive 중 시청자의 채팅을 허용할 경우 **사용함**으로 설정합니다.

<Callout icon="📘" theme="info">
  ReLive가 시작된 이후에는 [라이브콘솔에서 **채팅 중지** ](https://docs.sauce.im/docs/liveconsole-chat#%EC%B1%84%ED%8C%85-%EC%A4%91%EC%A7%80)기능의 **설정**과 **해제**로 **실시간 채팅** 설정을 변경할 수 있습니다.
</Callout>

### VOD 라이브 표시

플레이어 상단에 Replay를 표시하는 기능입니다.

<Image src="https://files.readme.io/852820f-Group_6_1.png" align="center" width="500px" />

- **사용안함** : 플레이어 상단에 기존 LIVE 뱃지만 표시됩니다. 기본은 **사용안함**으로 되어 있습니다.
- **사용함** : 플레이어 상단 LIVE 뱃지에 ReLive를 나타내는 **Replay** 뱃지를 함께 노출합니다.

## 운영 설정

ReLive의 운영 설정에서는 연결 상품, 슬롯 배너, 인서트, 배너, 쿠폰 기능, 이벤트, 이벤트 안내 기능, 라이브 공지를 설정합니다. 아래 항목은 ReLive에서 다르게 동작합니다.

### 인서트

ReLive 송출 중 내보내기 위한 이미지입니다.

<Callout icon="❗" theme="error">
  라이브 중 어드민 인서트 기능을 사용한 원본을 ReLive로 편성하면, 기존 인서트는 제거됩니다.

  - 라이브 당시 인서트 사용 여부를 확인합니다.
  - 인서트는 운영자가 원하는 시점에 내보내기를 해야 적용됩니다.
</Callout>

### 이벤트

ReLive에서도 라이브와 같은 방법으로 이벤트를 추가하고, 라이브콘솔에서 운영할 수 있습니다. 추가 방법은 [이벤트 설정](https://docs.sauce.im/docs/live-scheduling-event)에서 확인할 수 있습니다.

- ReLive를 처음 편성할 때 원본 방송에 등록된 이벤트가 그대로 복사됩니다. 원본 방송에 이벤트가 없으면 빈 목록으로 시작합니다.
- 복사된 이벤트는 원본 방송과 따로 관리됩니다. 이후 원본 방송의 이벤트를 수정하거나 ReLive 상세에서 원본 방송을 바꿔도 이벤트가 다시 복사되지 않습니다.
- 복사된 이벤트의 **방송 시작 시 이벤트 상태**값은 **대기 중**으로 복사됩니다.
- 편성표 복사로 ReLive를 추가 편성하면 복사하는 ReLive의 이벤트도 함께 복사됩니다.
- **이벤트 안내 기능**을 **사용함**으로 설정하면 ReLive 플레이어의 이벤트 목록 상단에 안내 문구가 표시됩니다.
- ReLive 방송이 종료되어 다시보기(VOD)로 전환되면, 다시보기 화면에서는 이벤트가 제공되지 않습니다.
- 참여, 당첨 데이터는 ReLive 방송 기준으로 적재되며, 원본 방송의 데이터와는 별개입니다.

### 라이브 공지

ReLive에서만 입력 가능한 항목으로 **공지**, **이벤트**, **사용 안함**을 선택할 수 있고, 라이브 중 메시지를 지속 노출할 수 있습니다.

- 최대 50자까지 입력 가능하며, 길이에 따라 메시지가 움직이며 노출될 수 있습니다.
- **공지**: 기본 설정입니다. 기본적으로 문구가 입력되어 있으며, 용도에 맞게 수정 가능합니다.
- **이벤트** : 이벤트 관련 문구 설정이 가능합니다.
- **사용 안함** : 아래 문구 영역을 사용하지 않습니다.

<Callout icon="📘" theme="info">
  라이브가 시작되면 라이브 공지는 수정할 수 없습니다. 재방송임을 시청자에게 알리려면 공지 기능을 활용할 수 있습니다.

  <Image src="https://files.readme.io/7533566-2-6._VOD____3.png" align="center" width="300px" />
</Callout>

## 쇼룸 설정

승인 완료 이후, 예정된 라이브 목록에서 쇼룸 설정을 진행할 수 있습니다. 자세한 내용은 [쇼룸 설정](https://docs.sauce.im/docs/live-showroom) 챕터에서 확인할 수 있습니다.

![](https://files.readme.io/b81d0a7042044a87c4e4ea18a7423e5b9dfef74f9c9c7c3d3f92986faf83a7ca-image.png)

<Callout icon="📘" theme="info">
  현재 모비두는 콘텐츠 전시를 위한 기능으로 **쇼룸**과 **모아보기**를 제공하지만, **쇼룸** 사용을 권장합니다. 향후 신규 기능은 쇼룸을 중심으로 확장될 예정입니다.
  만약, **모아보기**를 사용한다면, 상세 설정은 **모아보기 메뉴**에서 설정할 수 있습니다.

  모아보기에 대한 자세한 내용은 [모아보기 사용자 가이드](https://docs.sauce.im/docs/collection)에서 확인할 수 있습니다.
</Callout>

<br />

***

# 편성 후 운영

## 방송 운영 정보 불러오기

기존 라이브와 동일한 방송 운영 정보 구성이 필요한 경우, **방송 운영 정보 불러오기** 기능으로 기존 설정을 그대로 가져와 반복 설정 없이 빠르게 ReLive를 편성할 수 있습니다.

- 해당 ReLive의 방송 운영 정보 탭에 데이터가 없을 경우에만 버튼이 활성화됩니다.
- 기존 라이브에 방송 운영 정보가 있는 경우에만 사용할 수 있습니다.
- **방송 운영 정보 불러오기** 버튼을 클릭한 시점에 저장된 방송 운영 정보를 불러옵니다.
- 스탭, 장소, 이벤트 정보, 쿠폰 항목을 불러올 수 있습니다. (방송 운영 정보의 이벤트 정보이며, 운영 설정의 이벤트는 불러오지 않습니다.)
- 불러온 정보 중 스탭이 있는 경우, 해당 ReLive에 스탭으로 지정되었다는 이메일이 발송됩니다.
- 댓글 정보는 복사되지 않습니다.

<Image src="https://files.readme.io/be3e86a4ffeee0f274efb5941bd662f78f622c139143b573f2b859dbf8b8f9ec-___.png" align="center" />

## ReLive 목록

생성된 ReLive는 **LIVE** > **예정된 라이브** > 목록에서 확인 가능하며, 타이틀 아래 **ReLive** 뱃지로 구분할 수 있습니다. 이벤트가 등록된 ReLive에는 [**EVENT** 뱃지](https://docs.sauce.im/docs/live-scheduling-event#%EB%AA%A9%EB%A1%9D%EC%97%90%EC%84%9C-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%ED%8F%AC%ED%95%A8-%EB%B0%A9%EC%86%A1-%ED%99%95%EC%9D%B8)도 함께 표시됩니다.

![](https://files.readme.io/3f5f7d961ce548efa10136e3b5292aa4264f5ae5127d9cf756185805fe5863aa-event-badge-list.png)

<br />

- 타이틀 클릭 시, 해당 콘텐츠의 상세 정보 화면으로 이동하며, 필요하다면 수정을 클릭 후 변경 가능합니다.
- 승인 완료 상태가 되면 송출 정보 (**라이브 URL**과 **라이브 ID**)를 제공합니다.

## ReLive 송출 화면

- 설정된 라이브 일시에 자동 송출합니다.
- 관리자는 라이브콘솔에서 실시간 채팅과 이벤트를 운영할 수 있습니다.
- 상단 플레이어 타이틀에 Replay 뱃지(VOD 라이브 표시)를 노출할 수 있습니다.
- 재방송 안내는 라이브 공지로 노출을 권장합니다.

<Image src="https://files.readme.io/7bf3679-2-6._VOD_____1_1.png" align="center" />

## 종료하기

ReLive는 등록된 VOD의 재생 시간을 기준으로 종료 시간이 자동 설정됩니다. 별도로 종료 버튼을 클릭하지 않아도, 설정된 시간에 자동 종료됩니다.

또한, 라이브콘솔에서 라이브 종료를 클릭하면, 전체 재생 시간 이전에 라이브를 종료할 수 있습니다.

<Callout icon="⚠️" theme="warn">
  ### 인스타그램으로 다중송출하는 경우 직접 종료해야 합니다.

  인스타그램 라이브는 ReLive와 함께 종료되지 않습니다. ReLive 종료 시각 전에 Live Producer에서 **라이브 방송 종료**를 클릭합니다. 종료하지 않으면 인스타그램 라이브가 마지막 화면에서 멈춘 상태로 계속 진행됩니다.
</Callout>

## 데이터 확인하기

**분석** > **라이브**에서 해당 콘텐츠의 타이틀을 클릭하면 데이터를 확인할 수 있습니다.

[라이브 데이터](https://docs.sauce.im/docs/live-analysis)에서 상세 내용을 확인할 수 있습니다.