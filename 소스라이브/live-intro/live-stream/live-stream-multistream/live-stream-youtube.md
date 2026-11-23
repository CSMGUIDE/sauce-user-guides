---
title: 다중송출 - 유튜브
excerpt: 소스라이브에서 편성·송출 중인 라이브를 유튜브에도 동시에 다중송출하는 설정 방법을 안내합니다.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  pages:
    - slug: liveconsole-intro
      title: 라이브콘솔 운영하기
      type: basic
---
# 유튜브로 다중송출하기

유튜브 다중송출을 사용하면 소스라이브의 라이브와 ReLive를 유튜브 채널에서도 함께 공개해, 유튜브 구독자에게도 방송을 전달할 수 있습니다.

유튜브 스튜디오에서 발급한 스트림 URL과 스트림 키를 입력 마감 전까지 소스라이브에 등록해 두면, 소스라이브 방송이 시작될 때 유튜브 라이브도 자동으로 시작됩니다. 아래 순서에 따라 **스트림 키 발급** → **소스라이브 등록** → **방송 시작** → **방송 종료** 순으로 진행합니다.

다중송출 등록·수정·삭제에 대한 내용은 [다중송출 설정과 관리](https://docs.sauce.im/docs/live-stream-multistream)에서 확인할 수 있습니다.

<Callout icon="📌" theme="default">
  유튜브 라이브 스트리밍을 처음 사용하는 채널은 채널 인증과 라이브 스트리밍 사용 설정이 필요하며, 사용 설정까지 최대 24시간이 걸릴 수 있습니다. 방송 전에 미리 준비합니다.

  자세한 조건은 유튜브 고객센터의 [라이브 스트리밍 시작하기](https://support.google.com/youtube/answer/2474026)에서 확인할 수 있습니다.
</Callout>

## 정책

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th style={{ width: "19.6%" }}>
        항목
      </th>

      <th style={{ width: "80.3%" }}>
        내용
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        스트림 키
      </td>

      <td>
        고정된 키로, 다음 방송에도 다시 사용할 수 있습니다. 유튜브 스튜디오에서 스트림 키를 재설정하면 바뀝니다.
      </td>
    </tr>

    <tr>
      <td>
        스트림 키 입력
      </td>

      <td>
        라이브는 방송 시작 60분 전까지, ReLive는 20분 전까지 입력해야 하며, 방송 중에는 변경할 수 없습니다.
      </td>
    </tr>

    <tr>
      <td>
        방송 종료
      </td>

      <td>
        유튜브 스튜디오에서 스트림 종료를 클릭해 직접 종료합니다. ReLive는 자동으로 종료되므로 종료 시각 전에 유튜브를 먼저 종료합니다.
      </td>
    </tr>
  </tbody>
</Table>

## 스트림 키 발급

유튜브 스튜디오에서 사용할 스트림 URL과 스트림 키를 확인합니다.

**STEP 1.** [유튜브 스튜디오](https://studio.youtube.com/)에 접속합니다.

**STEP 2.** **만들기** > **라이브 스트리밍 시작**을 클릭합니다.


<Image src="https://files.readme.io/efcb94e70174fd038569fcc464bde1d96f3635ed296c00abe139d21b34d3a7ee-_1.png" align="center" />

**STEP 3.** **지금**을 클릭합니다.


<Image src="https://files.readme.io/7012551c63f5acc088e92e61e0817a6c6a0e9022271e15d52b122c10547de609-1.png" align="center" width="500px" />


**STEP 4.** 시작할 스트림 유형에서 **스트리밍 소프트웨어**를 클릭합니다.


<Image src="https://files.readme.io/3f94ff8dadc340ec5c20910f3473004fb4183db627131c88fd44fbf46891d630-2.png" align="center" width="500px" />

<br />

<Callout icon="📘" theme="info">
  이전에 라이브 스트리밍을 한 채널은 STEP 3\~4 과정 없이, STEP 5 화면으로 이동할 수 있습니다. 소스라이브에 이미 등록한 스트림 키라면 다시 등록하지 않아도 됩니다.
</Callout>

**STEP 5.** 스트림 URL과 스트림 키를 복사합니다.

* **스트림 URL**: **스트림 설정** 탭의 **스트림 URL** 옆 **복사**를 클릭합니다.
* **스트림 키**: 미리보기 화면 오른쪽 위 **키**에서 **Default stream key**가 선택되어 있는지 확인한 후, 옆의 복사 아이콘을 클릭합니다.

![](https://files.readme.io/bcc6ad3c89c83e3368f46b67b89db7ca21610ecaad8656a44d8ca48b2d52e715-__4.png)

<br />

<Callout icon="❗" theme="error">
  **키** 옆의 새로 고침 아이콘을 클릭하면 스트림 키가 재설정됩니다. 재설정하면 소스라이브에 등록한 키로는 송출되지 않으므로 이미 등록한 키가 있다면 클릭하지 않습니다.
</Callout>

## 소스라이브에 등록

발급받은 스트림 키는 라이브 방송 시작 60분 전, ReLive 방송 시작 20분 전까지 등록합니다.

**STEP 1.** 라이브 편성·ReLive 편성 화면 또는 라이브 상세의 **LIVE 다중송출**에서 **추가**를 클릭합니다.

**STEP 2.** **다중송출 추가** 창의 **플랫폼**에서 **유튜브**를 선택합니다.

**STEP 3.** 유튜브에서 복사한 스트림 URL과 스트림 키를 **스트림 URL**, **스트림 키**에 각각 붙여 넣습니다.

**STEP 4.** **저장**을 클릭합니다.

![](https://files.readme.io/55ca6cacfe5f09b560ddad03ea3418d4b35626b4e20ad2dd00463040d570117a-__.png)

<br />

## 방송 시작

**STEP 1.** 소스라이브 방송을 시작합니다.

- 라이브는 송출 프로그램(OBS 등)에서 송출을 시작
- ReLive는 설정된 라이브 일시에 자동으로 시작

**STEP 2.** 송출 신호가 들어오면 자동으로 유튜브에서 라이브가 시작됩니다. 유튜브 스튜디오에서 시작되었는지 확인합니다.

## 방송 종료

유튜브 라이브는 소스라이브 방송이 끝나도 바로 종료되지 않을 수 있으므로, 소스라이브 방송보다 먼저 유튜브 스튜디오에서 종료합니다.

**STEP 1.** 유튜브에서 **스트림 종료**를 클릭합니다.

![](https://files.readme.io/9abb9dbc633d94b26df8beab7371c3eb2fddacca8f8c0117431ebd2d7fae5666-_.png)

<br />

**STEP 2.** 소스라이브 방송을 종료합니다. 라이브는 [라이브콘솔](https://docs.sauce.im/docs/live-end#%EB%9D%BC%EC%9D%B4%EB%B8%8C%EC%BD%98%EC%86%94%EC%97%90%EC%84%9C-%EC%A2%85%EB%A3%8C%ED%95%98%EA%B8%B0)에서 종료하고, ReLive는 설정된 종료 시간에 자동으로 종료됩니다.

**STEP 3.** 라이브는 송출 프로그램(OBS 등)도 종료합니다.

***

## FAQ

**Q: 소스라이브 방송을 시작했는데 유튜브 라이브가 시작되지 않습니다.**

A: 아래 항목을 확인합니다.

* 유튜브 채널에서 라이브 스트리밍을 사용할 수 있는지 확인합니다. 사용 조건은 유튜브 고객센터의 [라이브 스트리밍 시작하기](https://support.google.com/youtube/answer/2474026)에서 확인할 수 있습니다.
* 소스라이브에 등록한 후 유튜브 스튜디오에서 스트림 키를 재설정하지 않았는지 확인합니다.
* 예약한 스트림의 키를 사용했다면 라이브 관제실에서 **라이브 스트리밍 시작**을 클릭합니다.

***

## 유튜브 도움말

유튜브 채널과 라이브 스트리밍 기능에 대한 자세한 내용은 유튜브 고객센터에서 확인할 수 있습니다.

| 내용                   | 유튜브 고객센터                                                                      |
| :------------------- | :---------------------------------------------------------------------------- |
| 라이브 스트리밍 시작 조건       | [라이브 스트리밍 시작하기](https://support.google.com/youtube/answer/2474026)            |
| 채널 인증 방법             | [YouTube 계정 인증하기](https://support.google.com/youtube/answer/171664)           |
| 스트리밍 소프트웨어로 라이브 진행   | [인코더로 YouTube 라이브 스트림 만들기](https://support.google.com/youtube/answer/2907883) |
| 스트림 키·자동 시작·공개 범위 설정 | [라이브 스트림 설정 관리](https://support.google.com/youtube/answer/9854503)            |
| 스트림 지연 시간 설정         | [라이브 스트리밍 지연 시간 이해하기](https://support.google.com/youtube/answer/7444635)      |