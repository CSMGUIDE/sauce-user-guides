---
title: 모바일로 송출
excerpt: 모바일 앱(소스스튜디오, Prism Live Studio)을 이용해 라이브를 송출하는 방법과 사전 점검 사항을 안내합니다.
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
      slug: pc송출
      title: PC로 송출
---
모바일 앱을 활용해 라이브를 송출하는 방법을 안내합니다. 모바일의 경우 배터리 상태, 기기 설정을 반드시 점검해 주세요.

<Networkcheck />

***

# 모바일 송출 전 확인하기

## 배터리 확인

배터리는 발열과 처리 속도에 영향을 주는 항목으로 모바일로 라이브 진행 시 사전 확인이 필요합니다.

<Callout icon="✅" theme="okay">
  - [ ] **배터리가 완충 되어 있나요?**<br />라이브 중 배터리는 최소 50% 이상을 유지해야 합니다. 배터리가 부족할 경우 저전력 모드로 전환, 혹은 방전되어 라이브 송출 품질에 영향을 주거나 라이브가 중단될 수 있습니다.
    - [ ] **배터리 소모 속도가 느린 기기인가요?**<br />안정적인 라이브를 위해 가급적 최신 기기 및 배터리 효율이 높은 기기를 권장합니다.
    - [ ] **핸드폰 케이스를 제거했나요?**<br />발열 관리를 위해 케이스를 제거 후 사용합니다.
</Callout>

## 기기 확인

송출 전 설정 사항을 확인해주세요.

<Callout icon="✅" theme="okay">
  - [ ] **방해금지 모드를 설정합니다.**

    라이브 진행 시 전화가 오면 라이브가 중단되고 다시 시작할 수 없습니다.

    - [ ] **재난 문자를 차단합니다.** ([IOS 재난 문자 차단 방법](https://support.apple.com/ko-kr/102516) [Android 안전 안내 문자 차단 방법](https://www.samsungsvc.co.kr/solution/35909))
    - [ ] **무음모드를 설정합니다.** 라이브 진행 중 모든 소리가 송출됩니다.
    - [ ] **저전력 모드를 해제합니다.** 라이브 송출 품질 유지를 위해 충분한 배터리 잔량을 유지하세요.
    - [ ] **블루투스를 해제합니다.** 블루투스 연결 장치가 있는 경우를 제외하고, 블루투스를 해제합니다.
    - [ ] **송출 앱 이외의 앱 실행은 모두 종료합니다.**
</Callout>

<Callout icon="📘" theme="info">
  ### [라이브 송출을 위한 체크 리스트](https://docs.google.com/spreadsheets/d/1aSWOryrL4PJRYjFWar90BrkF9IxPV_0uPaZ1FvgDzjs/edit#gid=418981217)를 다운로드 후 라이브 송출 전 활용해 보세요.
</Callout>

## 라이브 중 네트워크 전환이 필요할 때 Tip

라이브 중 네트워크 이슈가 생겨 네트워크 연결 방법의 전환이 필요한 경우가 있습니다. 이 때에는 송출 중단이 되지 않도록 아래의 안내에 따라 설정을 변경합니다.

- 라이브 중 네트워크의 전환이 필요하면 라이브 종료는 하지 않은 상태에서 강제로 소스스튜디오 앱을 종료하거나 앱을 백그라운드로 보낸 상태에서 전환합니다.
- 소스스튜디오 앱을 다시 실행하면 라이브는 이어서 진행 할 수 있게 됩니다. 이같이 앱을 종료 후 네트워크 전환을 하고 앱을 다시 켜서 송출하는 경우가 가장 빠른 복구 방법 입니다.
- 네트워크는 Wi-Fi, 유선, LTE, 5G 중 하나만 선택하여 연결합니다.
- 유선 어댑터를 사용하여 네트워크 연결 시 Wi-Fi, 5G, LTE는 연결되지 않도록 OFF한 상태에서 연결합니다.

<Callout icon="❗️" theme="error">
  아래와 같은 행동을 하지 말아주세요. 송출 이상이 생길 수 있습니다.

  :x: 네트워크를 2개 이상 잡아 소스스튜디오 앱으로 송출 하지 마세요. 송출 중 네트워크가 전환되며 라이브가 중단 될 수 있습니다.

  :x: 위와 같이 송출 중 네트워크가 전환되어 라이브가 중단 되면, 송출 복구가 불가능해집니다. 이 경우는 무선에서 유선, 유선에서 무선으로 전환 모두 해당됩니다.
</Callout>

***

# 소스스튜디오로 송출하기

본격적으로 모바일 송출 앱 **소스스튜디오**를 활용해 라이브를 송출하는 방법을 설명합니다.

## 앱 다운로드

iOS는 앱스토어에서 **소스스튜디오**(v. 1.80.2)를 검색 후 다운로드합니다.

안드로이드(AOS)는 플레이 스토어에서 **소스스튜디오**(v. 1.8.1)를 검색 후 다운로드합니다.


<Image src="https://files.readme.io/857b8fb-.png" align="center" />


<Callout icon="📘" theme="info">
  iOS OS의 권장 버전은 OS 12 이상 입니다.

  안드로이드(AOS) OS의 권장 버전은 OS 21 이상입니다.
</Callout>

## 소스스튜디오 로그인

- **어드민**과 동일한 계정으로 로그인 합니다. 또한 라이브를 편성한 계정 정보로 로그인해야 라이브를 확인할 수 있습니다.
- STAGE와 동일한 역할을 하는 소스스튜디오 QA앱도 제공합니다. 각 앱의 상태 전환은 로고 부분을 3번 빠르게 터치합니다.&#x20;
- 라이브를 편성한 어드민과 동일한 소스스튜디오 앱 상태인지 확인합니다.

  | 라이브 편성 어드민                                    | 확인 가능 소스스튜디오 앱 |
  | :-------------------------------------------- | :------------- |
  | [운영 ](space.sauceflex.com/#/dashboard)        | 소스스튜디오 메인 앱    |
  | [STAGE ](https://stage.admin.sauce.im/signin) | 소스스튜디오 QA 앱    |

<br />


<Image src="https://files.readme.io/210fa1e-.png" align="center" />


## 라이브 정보 확인

**STEP 1.** **어드민**에서 [라이브 편성하기](https://docs.sauce.im/docs/live-scheduling-intro)를 통해 라이브를 편성합니다.

**STEP 2.** **소스스튜디오** 앱에 로그인합니다.

**STEP 3.** 라이브 승인이 완료되고, 해당 라이브의 RTMP 키가 생성된 상태라면, 라이브 목록에서 확인할 수 있습니다.


<Image src="https://files.readme.io/df693f6d332e8f9a79956e770ad5a196ca14ce464160c2107f4ce5156d43f691-new_.png" align="center" />


#### 라이브 상태

- **라이브 대기 중**(비활성화) : 채널 정보 생성 전으로 라이브 시작 불가
- **라이브 대기 중**(활성화) : 채널 정보 생성 완료로 라이브 시작 가능
- **라이브 중** : 라이브 진행 중
- **라이브 정지** :  진행자가 잠시 라이브를 중지한 경우나 기기 이상으로 앱 종료나 백그라운드로 보냈을 때 또는 네트워크 이상 등의 문제로 라이브가 사용자에게 송출 되지 않을 경우로 문제 해결 후 다시 소스 스튜디오 앱에 로그인 해 다시 해당 라이브를 진행 가능
- **라이브 종료**: 라이브 종료 \~ VOD 변환 후 까지 상태
- **라이브 취소**: 예정된 시작 시간 이후 30분이 지나도록 송출 없다면 자동 취소 처리

#### 파트너명

해당 라이브를 등록한 계정 명

#### 라이브 타이틀

#### 라이브 시작 시각까지 남은 시간 표시

<br />

## 라이브 시작과 종료


<Image src="https://files.readme.io/d5d7f6669e6f9995f1321d318c2e3eaa01035090470a216591584e2fa61268ed-new__.png" align="center" />


**STEP 1.** 송출할 라이브를 클릭합니다.

**STEP 2.** 편성 내용을 확인 후 업로드 속도를 기준으로 **방송 화질** > **방송 시작** 버튼을 클릭합니다.

- 편성 내용의 수정은 어드민에서 진행합니다.
- 실제 라이브 진행은 라이브 예정 시각 30분 전부터 가능합니다. (이전에는 **라이브 시작** 버튼이 비활성 상태)
- 아래의 [업로드 속도](https://fast.com/ko/#)를 참고로 라이브를 진행할 화질을 선택합니다.


<Image src="https://files.readme.io/853bca7f0c542c32b3a673c53b6127476153105ece019eeb46b30698955a9b1c-.png" align="center" />


<Callout icon="⚠️" theme="warn">
  ### 단, 가급적 일반 화질 송출을 권장합니다.

  고화질로 라이브를 진행하면 배터리 소모가 빠르고 발열이 발생할 수 있으므로, 배터리 잔량에 대한 준비 후 시작해 주세요.
</Callout>

<br />

**STEP 3.** **라이브 시작** 버튼을 클릭하면 라이브가 시작됩니다. 송출 화면의 구성은 아래와 같습니다.

- 라이브 중 [라이브콘솔](https://docs.sauce.im/docs/%EB%9D%BC%EC%9D%B4%EB%B8%8C%EC%BD%98%EC%86%94)에서 라이브 진행 중 상품과 채팅 관리를 할 수 있습니다.


<Image src="https://files.readme.io/833281c659d479af841fd2fee0d17f41235c034594cc38e3f7b26d8babeab268-new_.png" align="center" width="900px" />


<br />


<Image src="https://files.readme.io/f77cb213ac0055101f62be15db942b4a6e0c10107cc6ced47812a164bae0a5fc-final_new___.png" align="center" />


<br />

<Callout icon="📘" theme="info">
  라이브 중 화면 전환 아이콘을 클릭해 전면 카메라(셀카 모드)를 사용한다면, 화면 반전(거울 모드, Mirroring View)이 필요한지 확인합니다.
</Callout>


<Image src="https://files.readme.io/2e81d358055d55776acbb1018391d584340979f9997127587d0c306fcbd26977-final_new_.png" align="center" />


<br />

**STEP 4.** 라이브 종료 시 상단 우측 **종료** > **라이브 종료** 버튼을 클릭해 종료합니다.

<Callout icon="⚠️" theme="warn">
  실제 송출 화면과 약간의 지연이 있으므로, 마무리 인사 후 약 10초 뒤 종료 버튼을 클릭합니다.
</Callout>


<Image src="https://files.readme.io/69d95a48b9e4423a087f6262c15ca6ae59a2345b54eb29c7604574c006cfbb2e-final_new_.png" align="center" />


***

# Prism Live Studio로 송출하기

<Callout icon="📘" theme="info">
  ### Prism Live Studio에 대한 최신 내용은 [공식 사이트](https://prismlive.com/ko_kr/faq/faq.html)에서 확인할 수 있습니다.
</Callout>

**Prism Live Studio** 앱(App)으로 라이브를 송출할 수 있습니다.

## 앱 다운로드

iOS는 앱스토어, 안드로이드(AOS)는 구글 플레이 스토어에서 **Prism**을 검색 후 다운로드합니다.

## 라이브 정보 확인

**STEP 1.** **어드민**에서 [라이브 편성하기](https://docs.sauce.im/docs/live-scheduling-intro) 를 통해 라이브를 편성합니다.

**STEP 2.** **스트림 URL**과 **스트림 키**를 복사 합니다.

- 송출 정보는 라이브가 **승인 완료** 상태이면서, 라이브 예정 시간 30분 전에 확인 가능합니다.
- **LIVE** > **예정된 라이브** > **타이틀** > 상세 정보 > **송출정보**에서 **스트림 URL**과 **스트림 키** 를 확인


<Image src="https://files.readme.io/4de9107-__.png" align="center" />


- **라이브콘솔** > **사이드바** > **송출정보**에서 **스트림 URL**과 **스트림 키** 를 확인


  <Image src="https://files.readme.io/05fc39b-.png" align="center" />


- **라이브상태**가 **라이브 준비 완료**일 때 라이브 송출이 가능합니다.

  - **라이브 상태**는 **분석** > **라이브** > **라이브 상태** 에서 확인할 수 있습니다.


    <Image src="https://files.readme.io/1e2c42a-__3.png" align="center" />


  - 또는, **라이브콘솔**의 상단에서 확인 가능합니다.


    <Image src="https://files.readme.io/5e687e96fb64e0bd2fdcd95f389518b14850025a193fc08aaa9dbd997e2c7fe0-__.png" align="center" />


<ReadyState />

## 라이브 시작과 종료

**STEP 1.** **Prism** 앱을 실행 후 로그인합니다.


<Image src="https://files.readme.io/371289adb5e5df61dbad410feb57414b9705a29f99d1a67cf23f71b1385d5c4e-_.png" align="center" />


**STEP 2.** **Ready**를 클릭하여 **Custom RTMP**를 클릭합니다.


<Image src="https://files.readme.io/e26569a1b6120999bab97df317f37f42bd1a4caf7eeb1301b75d4d7f5901e883-_.png" align="center" />


**STEP 3.** RTMP 설정 창에 **어드민**에서 확인한 **스크림 URL**과 **스트림 키**를 입력 후 **저장**을 클릭합니다.


<Image src="https://files.readme.io/8c1d5851167f4e0320da692eb967d4a2cad80e882b791f712153fd9d8e80fe1d-__1.png" align="center" />


**STEP 4. Go Live**를 클릭해 라이브 송출을 시작합니다.

- **화질 옵션** : 해상도, 화질 조정, 비트레이트, 프레임 속도, 키프레임 간격을 설정
  <Callout icon="📘" theme="info">
    ### 안정적인 송출을 위해 해상도는 720p 설정을 권장합니다.
  </Callout>

<br />


<Image src="https://files.readme.io/c245bb08385d79b0cb7fef450469d6083b5518e94d65bfe5ac6bbe9319b11edf-_2.png" align="center" />


**STEP 5.** 라이브를 종료하려면 라이브콘솔에서 **라이브 종료**를 클릭합니다.


<Image src="https://files.readme.io/413503c-5-1.___.png" align="center" />


**STEP 6.** **Prism** 앱에서도 라이브 종료를 위해 **End**를 클릭합니다.


<Image src="https://files.readme.io/deb0e2df615dd17151fab8177a4ee562a4780292b5fd5ea524b83c25a73c33d5-_.png" align="center" />
