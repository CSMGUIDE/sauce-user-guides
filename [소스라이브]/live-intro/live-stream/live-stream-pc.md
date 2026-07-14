---
title: PC로 송출
excerpt: OBS, Prism Live Studio 등 RTMP 기반 PC 송출 프로그램으로 라이브를 진행하는 설정 방법을 안내합니다.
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
모비두는 RTMP 기반의 PC용 소프트웨어와 카메라의 조합으로 라이브를 할 수 있도록 지원합니다.

<Networkcheck />

***

# 라이브 정보 확인

어드민 또는 라이브콘솔에서 **스트림 URL**과 **스트림 키**를 확인해야 라이브를 송출할 수 있습니다.

**STEP 1.** **어드민**에서 [라이브 편성하기](https://docs.sauce.im/docs/%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EB%A7%8C%EB%93%A4%EA%B8%B0)를 통해 라이브를 편성합니다.

**STEP 2.** **스트림 URL**과 **스트림키**를 복사 합니다.

- 송출 정보는 라이브가 **승인 완료** 상태이면서, 라이브 예정 시간 30분 전에 확인 가능합니다.
- **LIVE** > **예정된 라이브** > **타이틀** > **상세 정보** > **송출정보**에서 **스트림 URL**과 **스트림 키** 를 확인


<Image src="https://files.readme.io/5ef7963-__1.png" align="center" />


- **라이브콘솔** > **사이드바** > **송출정보**에서 **스트림 URL**과 **스트림 키** 를 확인


<Image src="https://files.readme.io/574eb17-.png" align="center" />


<br />

***

# OBS로 송출하기

> ⚠️
>
> OBS는 송출 시작 시 바로 시작되므로 사용 시 주의해 주세요.
>
> 라이브 예정 시각 30분 이내에 송출을 시작하지 않으면, 라이브가 자동으로 취소됩니다.

위에서 확인한 **스트림 URL**과 **스트림 키**를 송출 프로그램 설정 화면에 입력합니다.

## 스트림 정보 설정

**STEP 1.** OBS 프로그램을 실행합니다.

**STEP 2. 설정** > **방송**을 선택 합니다.

**STEP 3.** 서비스 항목에서 **사용자 지정**을 선택합니다.

**STEP 4.** **서버**에 **스트림 URL**을 입력하고, **스트림 키** 항목에는 복사해 둔 **스트림 키**를 입력합니다.


<Image src="https://files.readme.io/25e3109-3-2._____1-1_OBS.png" align="center" />


## 출력 설정

**STEP 1**. **설정**>**출력**의 설정 값을 입력합니다.

**STEP 2.** 출력 방식을 **고급**으로 선택합니다.

**STEP 3.** 아래의 추천 설정 값을 입력합니다.


<Image src="https://files.readme.io/d31b60c-3-2._____1-2_OBS.png" align="center" />


① **비디오 인코더** : x264

② **데이터율 제어** : CBR 또는 VBR

> 📘
>
> 화질이 중요한 방송이라면 VBR 설정을 권장합니다.

③ **비트레이트** : 인터넷의 업로드 속도에 따라서 설정합니다.  [인터넷 속도 확인](https://fast.com/ko/#)

> 📘 전용 스튜디오 등 안정된 네트워크 환경에서는 6,000kbps 설정을 권장합니다.
>
> 그 외 환경에서는 아래의 업로드 속도를 고려해 비트레이트 값을 설정합니다.

- 업로드 속도 20Mbps이상일 때 (고화질 또는 1080p 방송 가능) : 4,000kbps
- 업로드 속도 15Mbps이상일 때 (권장 화질 방송 가능) : 2,500kbps
- 업로드 속도 10Mbps이상일 때 (저화질 방송 가능) : 1,500kbps

④ **키프레임 간격** : 1

⑤ **저지연 설정 (Low Latency)**

- CPU 사용량 사전 설정: ultrafast
- 프로파일: main
- 조정: zerolatency

> 📘 저지연 기술을 설정하면 송출과 플레이어 간 지연 시간이 줄어듭니다.

⑥ **x264 설정 (공백으로 구분)** :업로드 속도에 따라서 아래 인코딩 설정 파라미터를 설정합니다.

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


<ReadyState />

<br />

> ❗️ 라이브 준비 완료 상태 이전에 송출을 하면, 정상적으로 연결되지 않습니다. 반드시 라이브 상태 값을 확인해야 합니다.

<br />


<Image src="https://files.readme.io/e2dbeda-3-2._____1-4_OBS.png" align="center" />


<br />

**STEP 2.** 라이브를 진행합니다.

**STEP 3.** 라이브를 종료 시 라이브콘솔에서 **라이브 종료**를 클릭합니다.

> ⚠️
>
> 라이브콘솔에서 먼저 라이브를 종료해야 송출 끊김 없이 정상적으로 종료되며 자동으로 VOD로 전환됩니다.


<Image src="https://files.readme.io/413503c-5-1.___.png" align="center" />


**STEP 4.** OBS에서 **방송 중단**을 클릭합니다.


<Image src="https://files.readme.io/4ff0158-3-2._____1-5_OBS.png" align="center" />


***

# Prism Live Studio로 송출하기

## 스트림 정보 설정

위에서 확인한 **스트림 URL**과 **스트림 키**를 복사해 송출 프로그램 설정 화면에 입력합니다.

**STEP 1.** **Prism Live Studio** 프로그램을 실행합니다.

**STEP 2.** 상단의 채널 목록에서 **Custom RTMP**를 선택합니다.

**STEP 3.** URL 항목을 **직접 입력**으로 선택합니다.

**STEP 4.** 라이브 **편성표**에서 복사한 **스트림 URL**과 **스트림 키** 입력합니다.


<Image src="https://files.readme.io/38832bec4bb2486f4d23c08952b4c1dcd28cb276422343bd3b67a057bf02494d-3-2._____2-1_Prism.png" align="center" />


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


<Image src="https://files.readme.io/cc130eb-3-2._____2-3_Prism.png" align="center" />


<br />


<Image src="https://files.readme.io/4f7a099-3-2._____2-4_Prism.png" align="center" />


① **인코더** : x264 (방송 서비스 인코더 설정 강제 적용 부분에 체크 ✔)

② **데이터율 제어** : CBR 또는 VBR

> 📘
>
> 화질이 중요한 방송이라면 VBR 설정을 권장합니다.

③ **비트레이트** : 인터넷의 업로드 속도에 따라서 설정합니다. [인터넷 속도 확인](https://fast.com/ko/#)

- 업로드 속도 20Mbps이상일 때 (고화질 또는 1080p 방송 가능) 4,000kbps
- 업로드 속도 15Mbps이상일 때 (권장 화질 방송 가능) 2,500kbps
- 업로드 속도 10Mbps이상일 때 (저화질 방송 가능) 1,500kbps

④ **키프레임 간격** : 1

⑤ **저지연 설정(Low-latency)**

- CPU 사용량: ultrafast
- 프로파일: main
- 조정: zerolatency

> 📘 저지연 기술을 설정하면 송출과 플레이어 간 지연 시간이 줄어듭니다.

⑥ **x264 설정 (공백으로 구분)** : 업로드 속도에 따라서 아래 인코딩 설정 파라미터를 설정합니다.

- **업로드 속도 20Mbps이상일 때 (고화질 또는 1080p 방송 가능)**<br />8x8dct=1 b-adapt=2 bframes=3 nal-hrd=cbr bitrate=4000 direct=auto keyint=30 me=umh profile=main deblock=1:0 colorprim=bt709 transfer=bt709 colormatrix=bt709
- **업로드 속도 15Mbps이상일 때 (권장 화질 방송 가능)**<br />8x8dct=1 b-adapt=2 bframes=3 nal-hrd=cbr bitrate=2500 direct=auto keyint=30 me=umh profile=main deblock=1:0 colorprim=bt709 transfer=bt709 colormatrix=bt709
- **업로드 속도 10Mbps이상일 때 (저화질 방송 가능)**<br />8x8dct=1 b-adapt=2 bframes=3 nal-hrd=cbr bitrate=1500 direct=auto keyint=30 me=umh profile=main rc-lookahead=60 deblock=1:0 colorprim=bt709 transfer=bt709 colormatrix=bt709

## 기타 항목 설정

- 언급되지 않은 항목은 기본값 유지 권장합니다.
- 전문가 검증 설정값을 사용하는 것도 가능합니다. 이 경우, 사전에 확인해주세요.
- 가로 방송 시, 백그라운드 색상을 Black이 아닌 grey로 설정하는 것을 권장합니다.
- 가로 방송 진행 시, 비디오의 설정값을 1280x720 으로 변경 필요합니다.

## 라이브 시작과 종료

**STEP 1.** **라이브 상태**가 **라이브 준비완료**가 되면 **Prism Live Studio**에서 **방송 시작**을 클릭합니다.


<Image src="https://files.readme.io/3006d13-3-2._____2-5_Prism.png" align="center" />


> ❗️ 라이브 준비 완료 상태 이전에 송출을 하면, 정상적으로 연결되지 않습니다. 반드시 라이브 상태 값을 확인해주세요.

**STEP 2.** 라이브를 진행합니다.

**STEP 3.** 라이브를 종료 시 라이브콘솔에서 **라이브 종료**를 클릭합니다.

> ⚠️
>
> 라이브콘솔에서 먼저 라이브를 종료해야 송출 끊김 없이 정상적으로 종료되며 자동으로 VOD로 전환됩니다.


<Image src="https://files.readme.io/413503c-5-1.___.png" align="center" />


**STEP 4.** **Prism Live Studio**에서 **방송 종료**를 클릭합니다.


<Image src="https://files.readme.io/e6fd4ca-3-2._____2-6_Prism.png" align="center" />


<br />