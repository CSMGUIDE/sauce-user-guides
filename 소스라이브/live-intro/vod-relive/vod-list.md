---
title: VOD 목록과 상세보기
excerpt: VOD 목록에서 상태를 변경하고 모아보기 노출(공개 상태, 버튼, 뱃지)을 설정하는 방법을 안내합니다.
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
      slug: vod-관리하기-copy-1
      title: 업로드 VOD
---
# VOD 목록 관리

- **LIVE** > **VOD** 메뉴에서 등록된 VOD 목록을 확인할 수 있습니다.
- 직접 **업로드한 VOD**와 라이브 종료 후 자동 전환된 **다시보기 VOD**가 함께 표시됩니다. 단, 계정 권한에 따라 보이는 항목이 달라질 수 있습니다.
- 목록에서 VOD를 클릭하면 상세 화면으로 이동하여 필요한 정보를 수정할 수 있습니다.
- 목록 우측 상단의 [**VOD 업로드**](https://docs.sauce.im/docs/vod-upload) 버튼을 통해 새로운 VOD를 직접 등록할 수 있습니다.

<Vod_kinds />

<br />

## VOD 상태 변경

- **마스터 관리자**, **관리자**, **매니저**는 본인 또는 하위 계정이 생성한 VOD의 상태를 변경할 수 있습니다. 자세한 내용은 [계정 이해하기](https://docs.sauce.im/docs/%EA%B3%84%EC%A0%95-%EC%9D%B4%ED%95%B4)에서 확인할 수 있습니다.

### 상태 변경 방법

**STEP 1.** 상태 변경할 VOD를 선택합니다.<br />**STEP 2.** 목록의 **승인 완료**, **반려**, **삭제** 중 원하는 상태를 클릭합니다.

<Callout icon="❗️" theme="error">
  ### 단, **승인완료**된 VOD 콘텐츠는 다시 **승인대기**나 **반려** 상태로 변경할 수 없습니다.
</Callout>


<Image src="https://files.readme.io/21540adad580de55749626cac1eeeb039ac5043c458caae7c270ba7fc00fee3a-VOD___2.png" align="center" />


## VOD 공개 설정

**LIVE** > **VOD** 목록에서 **VOD**의 공개 여부를 설정할 수 있습니다.

VOD를 비공개로 설정하면 라이브 URL을 통해 플레이어로 진입해도 영상과 정보가 노출되지 않습니다.

<Callout icon="📘" theme="info">
  VOD 상세 화면에서도 설정할 수 있습니다.
</Callout>

![](https://files.readme.io/8978c843f7f5bdfe265e14141e665c1bd87da694dcdd0836eef44fd6ab3ffa6f-VOD___.png)

<br />

## 쇼룸 설정

**LIVE** > **VOD** 목록에서 **쇼룸** 항목의 설정을 통해 쇼룸 페이지에 공개 여부를 설정할 수 있습니다.

<Callout icon="📘" theme="info">
  설정 상태는 **쇼룸** > **쇼룸 설정** > **VOD 큐레이션** > 상세 페이지 내 [**방송 공개 상태**](https://docs.sauce.im/docs/showroom-vod#%EC%BD%98%ED%85%90%EC%B8%A0-%EA%B3%B5%EA%B0%9C-%EC%84%A4%EC%A0%95) 항목에도 동일하게 즉시  반영됩니다.
</Callout>

<br />

![](https://files.readme.io/01b4aa05ba845aa3502b6317498338f62fce5334c0e0fe90c7dca38b45ed3f61-VOD___4.png)

<br />

## 모아보기 설정

**LIVE** > **VOD** 목록에서 **모아보기** 항목의 설정을 통해 모아보기 페이지에 공개 여부와 버튼, 뱃지를 설정할 수 있습니다.

목록에서 설정 아이콘을 클릭하면 **모아보기 공개 설정** 모달창이 열립니다.

<Callout icon="📘" theme="info">
  ### 버튼/뱃지 설정은 기본적으로 **미사용** 상태입니다.
</Callout>


<Image src="https://files.readme.io/2e1c89a14e844eb3a1dad1d01d6345d2594b67e9e5ada86ac827aca617a6076c-__1.png" align="center" />


<br />

### 공개 상태

모아보기 페이지 큐레이션에 노출할 콘텐츠는 **공개 상태**를 **공개**로 변경합니다.

비공개일 경우, 모아보기 페이지 내 큐레이션에 노출되지 않습니다.


<Image src="https://files.readme.io/04e9356357671069db952a02dbd270d89e2386d80250dd39abc7b3d626a43400-_.png" align="center" />


<br />

### 버튼 설정

모달 화면에서 버튼 설정을 **사용**으로 설정하면, 모아보기 화면에서 플레이어 하단에서 확인할 수 있습니다.

- **버튼명** : 버튼에 표시할 이름을 입력합니다. (최대 10자)
- **이동 URL** : 버튼 클릭 시 이동할 URL을 입력합니다.
- **배경색, 글자색, 윤곽선 색** : 버튼 관련 색상을 설정합니다.


<Image src="https://files.readme.io/4a42300a12544c14700a27fd4ab5f3d0c32e72ead6a87a82e70814cad684c389-__3.png" align="center" />


### 뱃지 설정

모달 화면에서 뱃지 설정을 **사용**으로 설정하면, 모아보기 화면에서 플레이어 상단에서 확인할 수 있습니다.

- **뱃지명** : 뱃지에 표시할 이름을 입력합니다. (최대 10자)
- **배경색, 글자색, 윤곽선 색** : 뱃지 관련 색상을 설정합니다.

<br />


<Image src="https://files.readme.io/0441b176fca7ee95837992dd13bf13a1c34261d43b84b2843ab51f1092854a6f-__1.png" align="center" />


### 기본 값으로 설정

모달 하단의 기본값으로 설정을 선택하면, 다음 공개 설정 시 최근 기본값을 불러옵니다.

기본값은 계정별로 저장됩니다.

<br />

***

<br />

# VOD 상세보기

목록에서 VOD 타이틀을 클릭하면 상세 내용을 확인할 수 있으며, VOD의 다운로드도 가능합니다.

또한, **수정** 버튼 클릭을 통해 VOD 정보를 변경할 수 있습니다. 자세한 내용은 [VOD 정보 수정하기](https://docs.sauce.im/docs/vod-%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95)에서 확인할 수 있습니다.


<Image src="https://files.readme.io/f7aa14cefcef77ee8d0b8cd0939291b451e43ed05b8cd976e965696247f0633f-vod.png" align="center" />


① **하이라이트 보기** : 해당 VOD에 설정된 하이라이트 구간을 새 창에서 확인

<Callout icon="📘" theme="info">
  하이라이트 설정 방법은 [VOD 정보 수정하기](https://docs.sauce.im/docs/vod-%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95)를 참고하세요.
</Callout>

② **하이라이트 다운로드** : 설정된 하이라이트 구간 영상 다운로드합니다.

③ **미리보기** : VOD 초반 10초 영상 새 창에서 확인합니다.

④ **VOD다운로드** : 전체 VOD 다운로드합니다.
