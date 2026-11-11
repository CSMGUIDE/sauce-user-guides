---
title: PC로 송출
excerpt: >-
  OBS, PRISM Live Studio의 PC 송출 프로그램을 이용해 표준 모드(RTMP) 또는 초저지연 모드(WHIP·SRT)로 라이브를
  송출하는 설정 방법을 안내합니다.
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
      slug: 다중송출-유튜브
      title: 다중송출 - 유튜브
---
모비두는 PC용 소프트웨어와 카메라의 조합으로 라이브를 할 수 있도록 지원합니다. 이 챕터에서는 대표적으로 OBS와 PRISM Live Studio에 대해 설명합니다.

<Networkcheck />

***

# 라이브 정보 확인

어드민 또는 라이브콘솔에서 방송의 **송출 모드**와 **송출정보**를 확인합니다.&#x20;

**STEP 1.** **어드민**에서 [라이브 편성하기](https://docs.sauce.im/docs/live-scheduling-intro)를 통해 라이브를 편성합니다.

**STEP 2.**  [송출 모드](https://docs.sauce.im/docs/live-scheduling-basic#%EC%86%A1%EC%B6%9C-%EB%AA%A8%EB%93%9C)에 따른 송출 정보를 복사합니다.

- 송출정보는 라이브가 승인 완료 상태인 경우 라이브 예정 시각 30분 전부터 확인할 수 있습니다.
- 송출 프로그램과 송출 모드에 따라 입력해야 하는 정보가 다르므로 주의합니다.
  <Callout icon="📘" theme="info">
    초저지연 모드의 경우 별도의 신청을 통해 사용이 가능합니다.
  </Callout>
  <Table>
    <thead>
      <tr>
        <th style={{ width: "21.5%" }}>
          송출 모드
        </th>

        <th style={{ width: "40%" }}>
          OBS
        </th>

        <th style={{ width: "38.4%" }}>
          PRISM Live Studio
        </th>
      </tr>
    </thead>

    <tbody>
      <tr>
        <td>
          표준 모드
        </td>

        <td>
          스트림 URL, 스트림 키를 사용해 RTMP로 송출
        </td>

        <td>
          스트림 URL, 스트림 키를 사용해 RTMP로 송출
        </td>
      </tr>

      <tr>
        <td>
          초저지연 모드
        </td>

        <td>
          서버, Bearer Token을 사용해 WHIP으로 송출
        </td>

        <td>
          SRT URL을 사용해 송출
        </td>
      </tr>
    </tbody>
  </Table>
- **LIVE** > **예정된 라이브** > **타이틀** > **상세 정보** > **송출정보**에서 확인합니다.

<Image src="https://files.readme.io/41be09db7276f28b5718bf810810e8ae80a98f268e62e47cb1122128f4c4286c-__1_2.png" align="center" />


<br />

- **라이브콘솔** > **사이드바** > **송출정보**에서 송출 모드에 따른 정보를 확인합니다.

![](https://files.readme.io/67812e393fcf2a246f372e6595b79696d457c4e3572de0588eaa5de885503574-111_1.png)

<br />

***

# OBS로 송출하기

<Callout icon="⚠️" theme="warn">
  OBS는 송출 시작 시 바로 시작되므로 사용 시 주의합니다.

  라이브 예정 시각 30분 이내에 송출을 시작하지 않으면, 라이브가 자동으로 취소됩니다.
</Callout>

OBS에서는 RTMP 방식의 표준 모드와 WHIP 방식의 초저지연 모드로 방송을 송출할 수 있습니다.

사용할 송출 방식에 해당하는 설정 방법을 확인합니다.

## 스트림 정보 설정

### 표준 모드로 송출하기(RTMP)

라이브 편성 시 **송출 모드**를 표준 모드로 편성한 라이브는 어드민 또는 라이브콘솔에서 확인한 스트림 URL과 스트림 키를 사용합니다.

**STEP 1.** OBS 프로그램을 실행합니다.

**STEP 2. 설정** > **방송**을 선택합니다.

**STEP 3.** 서비스 항목에서 **사용자 지정**을 선택합니다.

**STEP 4.** **송출정보**에서 복사한 값을 다음 항목에 입력합니다.

| OBS 항목 | 입력할 송출정보                   |
| ------ | -------------------------- |
| 서버     | 라이브 편성표 > 송출 정보 >  스트림 URL |
| 스트림 키  | 라이브 편성표 > 송출 정보 > 스트림 키    |


<Image src="https://files.readme.io/6a4c86c7170237fab96217d90956aaad4e32b7dabb3339812bd128cfbf68faf0-____1-1_OBS_2.png" align="center" />


### 초저지연 모드로 송출하기(WHIP)

초저지연 모드로 편성한 라이브는 어드민 또는 라이브콘솔에서 확인한 서버와 Bearer Token을 사용합니다.

**STEP 1.** OBS 프로그램을 실행합니다.

**STEP 2. 설정** > **방송**을 선택합니다.

**STEP 3.** 서비스 항목에서 **WHIP**을 선택합니다.

**STEP 4.** **송출정보**에서 복사한 값을 다음 항목에 입력합니다.

| OBS 항목       | 입력할 송출정보                                   |
| ------------ | ------------------------------------------ |
| 서버           | 라이브 편성표 > 송출 정보 > OBS(WHIP) > 서버           |
| Bearer Token | 라이브 편성표 > 송출 정보 > OBS(WHIP) > Bearer Token |

![](https://files.readme.io/49ae77dbced52bfbeb21598c4087cec9843901ff03e2954a888402576b1f5efa-3-2._____1-1_OBS_2.png)

## 출력 설정

**STEP 1**. **설정&#x20;**> **출력**의 설정 값을 입력합니다.

**STEP 2.** 출력 방식을 **고급**으로 선택합니다.

**STEP 3.** 아래의 추천 설정 값을 입력합니다.


<Image src="https://files.readme.io/6e554338daeb52b088e7ee8ec56f25881c0f2ac05d7c1cdb6bf0b32e0e4dc343-_3-2._____1-2_OBS_1.png" align="center" />


① **오디오 인코더** : FFmpeg AAC

<Callout icon="📘" theme="info">
  표준 모드(RTMP)에서는 음성 인코더를 AAC만 사용할 수 있습니다.

  초저지연 모드(WHIP)에서는 음성 인코더로 Opus를 사용합니다.
</Callout>

② **비디오 인코더** : x264 (또는 하드웨어 H.264)

<Callout icon="📘" theme="info">
  ### 하드웨어 H.264(NVENC·QuickSync·AMF)를 사용하는 경우

  하드웨어 H.264도 송출할 수 있습니다. 이 경우 **⑥ 저지연 설정**(CPU 사용량 사전 설정·프로파일·조정)과 **⑦ x264 설정**은 입력하지 않습니다. ① 오디오 인코더와 ③\~⑤(데이터율 제어, 비트레이트, 키프레임 간격 1초)는 동일하게 설정하고, 프로파일·B-프레임 등 나머지 항목은 기본값을 유지합니다.
</Callout>

<Callout icon="❗️" theme="error">
  ### H.265(HEVC)·AV1 인코더는 사용할 수 없습니다.

  소스라이브의 송출 수신 서버(RTMP)는 H.264 영상과 AAC 음성만 인식합니다. H.265(HEVC)나 AV1로 송출하면 서버에 연결되어도 화면과 소리가 나오지 않습니다.
</Callout>

③ **데이터율 제어** : CBR 또는 VBR

<Callout icon="📘" theme="info">
  화질이 중요한 방송이라면 VBR 설정을 권장합니다.
</Callout>

④ **비트레이트** : 인터넷의 업로드 속도에 따라서 설정합니다.  [인터넷 속도 확인](https://fast.com/ko/#)

<Callout icon="📘" theme="info">
  ### 전용 스튜디오 등 안정된 네트워크 환경에서는 6,000kbps 설정을 권장합니다.

  그 외 환경에서는 아래의 업로드 속도를 고려해 비트레이트 값을 설정합니다.
</Callout>

- 업로드 속도 20Mbps 이상일 때 (고화질 또는 1080p 방송 가능) : 4,000kbps
- 업로드 속도 15Mbps 이상일 때 (권장 화질 방송 가능) : 2,500kbps
- 업로드 속도 10Mbps 이상일 때 (저화질 방송 가능) : 1,500kbps

⑤ **키프레임 간격** : 1초

⑥ **저지연 설정 (Low Latency)**

<Callout icon="📘" theme="info">
  비디오 인코더를 x264로 설정한 경우 입력하는 항목입니다.
</Callout>

- CPU 사용량 사전 설정: ultrafast
- 프로파일: main
- 조정: zerolatency

<Callout icon="📘" theme="info">
  저지연 기술을 설정하면 송출과 플레이어 간 지연 시간이 줄어듭니다.
</Callout>

⑦ **x264 설정 (공백으로 구분)** : 업로드 속도에 따라서 아래 인코딩 설정 파라미터를 설정합니다.

<Callout icon="📘" theme="info">
  비디오 인코더를 x264로 설정한 경우 입력하는 항목입니다.
</Callout>

- **업로드 속도 20Mbps이상일 때  (고화질 또는 1080p 방송 가능)**

8x8dct=1 b-adapt=2 bframes=3 nal-hrd=cbr bitrate=4000 direct=auto keyint=30 me=umh profile=main deblock=1:0 colorprim=bt709 transfer=bt709 colormatrix=bt709

- **업로드 속도 15Mbps이상일 때 (권장 화질 방송 가능)**

8x8dct=1 b-adapt=2 bframes=3 nal-hrd=cbr bitrate=2500 direct=auto keyint=30 me=umh profile=main deblock=1:0 colorprim=bt709 transfer=bt709 colormatrix=bt709

- **업로드 속도 10Mbps이상일 때 (저화질 방송 가능)**

8x8dct=1 b-adapt=2 bframes=3 nal-hrd=cbr bitrate=1500 direct=auto keyint=30 me=umh profile=main rc-lookahead=60 deblock=1:0 colorprim=bt709 transfer=bt709 colormatrix=bt709

## 비디오 설정

**STEP 1.** **설정**>**비디오**의 설정 값을 입력합니다.

**STEP 2.** 아래의 추천 설정 값을 입력합니다.


<Image src="https://files.readme.io/67cb077-3-2._____1-3_OBS.png" align="center" />


| 항목             | 추천 설정값   | 1080p로 송출하는 경우 설정값 |
| :------------- | :------- | :----------------- |
| 기본 해상도 (세로 모드) | 720x1280 | 1080x1920          |
| 기본 해상도 (가로 모드) | 1280x720 | 1920x1080          |
| 출력 해상도 (세로 모드) | 720x1280 | 1080x1920          |
| 출력 해상도 (가로 모드) | 1280x720 | 1920x1080          |
| FPS (표준)       | 30       | 30                 |

<StreamRatio />

## 기타 항목 설정

- 언급되지 않은 항목은 기본값 유지 권장합니다.
- 전문가 검증 설정값을 사용하는 것도 가능합니다. 이 경우, 사전에 확인이 필요합니다.
- 가로 방송 시, 백그라운드 색상을 Black이 아닌 grey로 설정하는 것을 권장합니다.

## 라이브 시작과 종료

**STEP 1.** **라이브 상태**가 **라이브 준비완료**일 때 OBS에서 방송 시작을 클릭합니다.

- **라이브 상태**는 **분석** > **라이브** > **라이브 상태** 에서 확인할 수 있습니다.

  -
    <Image src="https://files.readme.io/d0f7a63-__3.png" align="center" />


  - 또는, **라이브콘솔**의 상단 영역에서 확인 가능합니다.


    <Image src="https://files.readme.io/9f10e948810c0f59704ee0764694f074b35391f59a22d03af27bbab8d1d5e66c-__.png" align="center" />

<Callout icon="❗️" theme="error">
  ### 라이브 준비 완료 상태 이전에 송출하면, 정상적으로 연결되지 않습니다. 반드시 라이브 상태 값을 확인합니다.

  준비 완료 전에 송출했다면, 송출을 1분 정도 중단한 뒤 다시 송출합니다.
</Callout>

<br />

<Image src="https://files.readme.io/e2dbeda-3-2._____1-4_OBS.png" align="center" />


<br />

**STEP 2.** 라이브를 진행합니다.

**STEP 3.** 라이브를 종료 시 라이브콘솔에서 **라이브 종료**를 클릭합니다.

<Callout icon="⚠️" theme="warn">
  라이브콘솔에서 먼저 라이브를 종료해야 송출 끊김 없이 정상적으로 종료되며 자동으로 VOD로 전환됩니다.
</Callout>


<Image src="https://files.readme.io/413503c-5-1.___.png" align="center" />


**STEP 4.** OBS에서 **방송 중단**을 클릭합니다.


<Image src="https://files.readme.io/4ff0158-3-2._____1-5_OBS.png" align="center" />


***

# PRISM Live Studio로 송출하기

## 스트림 정보 설정

### 표준 모드로 송출하기(RTMP)

라이브 편성 시 **송출 모드**를 표준 모드로 편성한 라이브는 어드민 또는 라이브콘솔에서 확인한 스트림 URL과 스트림 키를 사용합니다.

위에서 확인한 **스트림 URL**과 **스트림 키**를 복사해 송출 프로그램 설정 화면에 입력합니다.

**STEP 1.** **PRISM Live Studio** 프로그램을 실행합니다.

**STEP 2.** 상단의 채널 목록에서 **Custom RTMP**를 선택합니다.

**STEP 3.** URL 항목을 **직접 입력**으로 선택합니다.

**STEP 4.** 송출정보에서 복사한 값을 다음 항목에 입력합니다.

| PRISM Live Studio 항목 | 입력할 송출정보                  |
| -------------------- | ------------------------- |
| URL                  | 라이브 편성표 > 송출정보 >  스트림 URL |
| 스트림 키                | 라이브 편성표 > 송출정보 > 스트림 키    |


<Image src="https://files.readme.io/5d18fd2c28cf60b321f7ce98434050522628da16e2c6e444f7f12e181a4c4e82-____2-1_Prism_1.png" align="center" />


### 초저지연 모드로 송출하기(SRT)

초저지연 모드로 편성한 라이브는 어드민 또는 라이브콘솔에서 확인한 SRT의 URL를 사용합니다.

**STEP 1.** **PRISM Live Studio**를 실행합니다.

**STEP 2.** 왼쪽 상단의 **더보기(⋮)** > **채널 추가**를 선택합니다.

**STEP 3.** **Custom 채널 추가**를 선택합니다.

**STEP 4.** **URL** 입력 방식에서 **직접 입력(SRT)**&#xC744; 선택합니다.

**STEP 5.** URL 입력란에 송출정보에서 복사한 **URL**을 입력합니다.

<Callout icon="📘" theme="info">
  SRT 송출에서는 스트림 키를 별도로 사용하지 않습니다.
</Callout>

| PRISM Live Studio 항목 | 입력할 송출정보                           |
| -------------------- | ---------------------------------- |
| URL                  | 라이브 편성표 > 송출 정보 > PRISM(SRT) > URL |
| 스트림 키                | \-                                 |

![](https://files.readme.io/47ce1389f6f1525b2836062c0a32c83842e95de176b83be16ee2d73ab9da9e4f-3-2._____2-1_Prism_srt.png)

<br />

## 출력 설정

**STEP 1.** **설정** 아이콘>**출력** 탭을 선택합니다.

**STEP 2.** 아래의 추천 설정 값을 입력합니다.


<Image src="https://files.readme.io/2845257-3-2._____2-2_Prism.png" align="center" />


| 항목                 | 추천 설정값     | 1080p로 송출하는 경우 설정값 |
| :----------------- | :--------- | :----------------- |
| 출력 해상도 (세로 모드)     | 720 x 1280 | 1080 x 1920        |
| 출력 해상도 (가로 모드)     | 1280 x 720 | 1920 x 1080        |
| FPS (공통 FPS값으로 선택) | 30 fps     | 30 fps             |

<StreamRatio />

<br />

**STEP 3.** 출력 방식을 **고급**으로 선택 후, 아래의 추천 설정 값을 입력합니다.


<Image src="https://files.readme.io/154d1d9416a6cc61a24b1111b6bd7284ad1c65e63eef5be8cc5b9a2d18001444-Prism_1.png" align="center" />

<br />


<Image src="https://files.readme.io/d7944809abb113bac224ec4e33fbdc9bc709f5ab41658b200da64633fa396808-Prism_2.png" align="center" />

① **오디오 인코더** : FFmpeg AAC

<Callout icon="📘" theme="info">
  표준 모드(RTMP)에서는 음성 인코더를 AAC만 사용할 수 있습니다.

  초저지연 모드(WHIP)에서는 음성 인코더로 Opus를 사용합니다.
</Callout>

② **비디오 인코더** : x264 (또는 하드웨어 H.264)

<Callout icon="📘" theme="info">
  ### 하드웨어 H.264(NVENC·QuickSync·AMF)를 사용하는 경우

  하드웨어 H.264도 송출할 수 있습니다. 이 경우 **⑥ 저지연 설정**(CPU 사용량 사전 설정·프로파일·조정)과 **⑦ x264 설정**은 입력하지 않습니다. ① 오디오 인코더와 ③\~⑤(데이터율 제어, 비트레이트, 키프레임 간격 1초)는 동일하게 설정하고, 프로파일·B-프레임 등 나머지 항목은 기본값을 유지합니다.
</Callout>

<Callout icon="❗️" theme="error">
  ### H.265(HEVC)·AV1 인코더는 사용할 수 없습니다.

  소스라이브의 송출 수신 서버(RTMP)는 H.264 영상과 AAC 음성만 인식합니다. H.265(HEVC)나 AV1로 송출하면 서버에 연결되어도 화면과 소리가 나오지 않습니다.
</Callout>

③ **데이터율 제어** : CBR 또는 VBR

<Callout icon="📘" theme="info">
  화질이 중요한 방송이라면 VBR 설정을 권장합니다.
</Callout>

④ **비트레이트** : 인터넷의 업로드 속도에 따라서 설정합니다. [인터넷 속도 확인](https://fast.com/ko/#)

- 업로드 속도 20Mbps이상일 때 (고화질 또는 1080p 방송 가능) 4,000kbps
- 업로드 속도 15Mbps이상일 때 (권장 화질 방송 가능) 2,500kbps
- 업로드 속도 10Mbps이상일 때 (저화질 방송 가능) 1,500kbps

⑤ **키프레임 간격** : 1초

⑥ **저지연 설정(Low Latency)**

<Callout icon="📘" theme="info">
  비디오 인코더를 x264로 설정한 경우 입력하는 항목입니다.
</Callout>

- CPU 사용량 사전 설정 : ultrafast
- 프로파일: main
- 조정: zerolatency

<Callout icon="📘" theme="info">
  저지연 기술을 설정하면 송출과 플레이어 간 지연 시간이 줄어듭니다.
</Callout>

⑦ **x264 설정 (공백으로 구분)** : 업로드 속도에 따라서 아래 인코딩 설정 파라미터를 설정합니다.

<Callout icon="📘" theme="info">
  비디오 인코더를 x264로 설정한 경우 입력하는 항목입니다.
</Callout>

- **업로드 속도 20Mbps이상일 때 (고화질 또는 1080p 방송 가능)**<br />8x8dct=1 b-adapt=2 bframes=3 nal-hrd=cbr bitrate=4000 direct=auto keyint=30 me=umh profile=main deblock=1:0 colorprim=bt709 transfer=bt709 colormatrix=bt709
- **업로드 속도 15Mbps이상일 때 (권장 화질 방송 가능)**<br />8x8dct=1 b-adapt=2 bframes=3 nal-hrd=cbr bitrate=2500 direct=auto keyint=30 me=umh profile=main deblock=1:0 colorprim=bt709 transfer=bt709 colormatrix=bt709
- **업로드 속도 10Mbps이상일 때 (저화질 방송 가능)**<br />8x8dct=1 b-adapt=2 bframes=3 nal-hrd=cbr bitrate=1500 direct=auto keyint=30 me=umh profile=main rc-lookahead=60 deblock=1:0 colorprim=bt709 transfer=bt709 colormatrix=bt709

## 기타 항목 설정

- 언급되지 않은 항목은 기본값을 유지하는 것을 권장합니다.
- 전문가 검증 설정값을 사용하는 것도 가능합니다. 이 경우, 사전에 확인합니다.
- 가로 방송 시, 백그라운드 색상을 Black이 아닌 grey로 설정하는 것을 권장합니다.
- 가로 방송 진행 시, 비디오의 설정값을 1280x720 으로 변경합니다.

## 라이브 시작과 종료

**STEP 1.** **라이브 상태**가 **라이브 준비완료**가 되면 **PRISM Live Studio**에서 **방송 시작**을 클릭합니다.


<Image src="https://files.readme.io/3006d13-3-2._____2-5_Prism.png" align="center" />

<Callout icon="❗️" theme="error">
  ### 라이브 준비 완료 상태 이전에 송출하면, 정상적으로 연결되지 않습니다. 반드시 라이브 상태 값을 확인합니다.

  준비 완료 전에 송출했다면, 송출을 1분 정도 중단한 뒤 다시 송출합니다.
</Callout>

**STEP 2.** 라이브를 진행합니다.

**STEP 3.** 라이브를 종료 시 라이브콘솔에서 **라이브 종료**를 클릭합니다.

<Callout icon="⚠️" theme="warn">
  라이브콘솔에서 먼저 라이브를 종료해야 송출 끊김 없이 정상적으로 종료되며 자동으로 VOD로 전환됩니다.
</Callout>


<Image src="https://files.readme.io/413503c-5-1.___.png" align="center" />


**STEP 4.** **PRISM Live Studio**에서 **방송 종료**를 클릭합니다.


<Image src="https://files.readme.io/e6fd4ca-3-2._____2-6_Prism.png" align="center" />