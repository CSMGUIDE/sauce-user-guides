---
title: 라이브 알림 버튼 제어
deprecated: false
hidden: false
link:
  url: https://docs.sauce.im/docs/saucelive-player-web-bridge-notification
metadata:
  title: 라이브 알림 버튼 제어
  robots: index
---
## 라이브 알림 기능 사용법

라이브 알림 기능은, 라이브가 시작할 때 사용자에게 알림을 전송하여 라이브 참여를 유도할 수 있는 기능입니다.

해당 문서에서는 쇼룸에서의 라이브 알림 기능을 구현하는 방법을 안내합니다.

***

## 사전 준비

라이브 알림 기능을 사용하기 위해서는 아래 과정을 모두 완료해야 합니다.

### 고객사 측 알림 기능 준비

* 고객사 측에서 사용자에게 알림 받기/해제를 제공하는 기능을 준비합니다.

### 알림 받기/해제 브릿지 이벤트 함수 구현

* <Anchor label="브릿지 가이드" target="_blank" href="https://docs.sauce.im/docs/saucelive-bridge-guide">브릿지 가이드</Anchor>를 참고하여 <Anchor label="알림 받기/해제 브릿지 이벤트" target="_blank" href="https://docs.sauce.im/docs/saucelive-payload#sauceflexturnonnotification">알림 받기/해제 브릿지 이벤트</Anchor>를 구현해 주세요.

### 알림 받기 기능 설정

* 고객성공팀에 파트너 설정의 '**라이브 알림 기능**'을 '**사용함**'으로 설정 문의해 주세요.

***

## 라이브 알림 버튼 노출 조건

<Anchor label="라이브 편성/라이브 정보 페이지" target="_blank" href="https://admin.sauce.im/live/add">라이브 편성/라이브 정보 페이지</Anchor>에서 '라이브 알림'을 '사용함'으로 설정한 경우, **라이브 예고** 플레이어에 알림 버튼이 노출됩니다.

<Image align="center" border={true} caption="[어드민의 라이브 편성/라이브 정보 페이지 내 라이브 알림 설정 영역]" src="https://files.readme.io/fc35c310025dc2a761849abb1624d19565eaac2eaf59a22832086b444afb9f4e-_.png" />

<Image align="center" border={true} caption="[라이브 예고 플레이어에서 표시되는 알림 버튼]" src="https://files.readme.io/2c1a3231398a25ec8cb1206bbcb8a2243baa071df2f921134d30cc7a5334dc8e-_.png" />

***

## 라이브 알림 버튼 동작 순서

**STEP 1.** 라이브 알림 버튼을 클릭하면, 로그인 상태인 경우에는 알림 받기/해제 브릿지 이벤트를 전송하고, 로그인 상태가 아닌 경우, 로그인 모달을 노출합니다.

**STEP 2.** 라이브 예고 플레이어에서 알림 받기/해제 브릿지 이벤트를 전송해서, 고객사 측에서 이벤트를 받으면, 임의로 구현하신 알림 받기/해제 기능을 처리해 주셔야 합니다.

**STEP 3.** 임의로 구현하신 알림 받기/해제 기능이 성공하면, 라이브 예고 플레이어 측에 <Anchor label="콜백 브릿지 이벤트" target="_blank" href="https://docs.sauce.im/docs/saucelive-payload#sauceflexturnonnotificationcallback">콜백 브릿지 이벤트</Anchor>를 전송해 주셔야 합니다.

**STEP 4.** 라이브 예고 플레이어에서는 알림 받기/해제 브릿지 이벤트를 전송하고 난 직후부터 일정 시간 동안 콜백 브릿지 이벤트를 대기합니다.

**STEP 5.** 콜백 브릿지 이벤트가 수신되면 모비두에서 관리하는 알림 신청자 목록을 갱신하고 알림 버튼 상태를 변경하고 동작을 마칩니다.

<br />