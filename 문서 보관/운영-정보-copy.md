---
title: '삭제 정보 모음 '
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
<br />

<Embed typeOfEmbed="pdf" url="https://link-docs-guide.s3.eu-north-1.amazonaws.com/userchart_v1.0.pdf" html="%3Ciframe%20src%3D%22https%3A%2F%2Fdrive.google.com%2Fviewerng%2Fviewer%3Furl%3Dhttps%253A%2F%2Flink-docs-guide.s3.eu-north-1.amazonaws.com%2Fuserchart_v1.0.pdf%26embedded%3Dtrue%22%20width%3D%22600%22%20height%3D%22780%22%20style%3D%22border%3A%20none%3B%22%3E%3C%2Fiframe%3E" href="https://link-docs-guide.s3.eu-north-1.amazonaws.com/userchart_v1.0.pdf" providerUrl="https://link-docs-guide.s3.eu-north-1.amazonaws.com" providerName="Eu-north-1" />

<br />

운영 정보 입력 단계에서는 라이브에서 판매할 **상품 연결, 인서트, 배너, 쿠폰, 관리자 채팅 자동 반복** 등 라이브 운영을 위한 설정과, 시청자 소통 및 참여를 위한 **이벤트 기능(퀴즈, 구매 인증)**과 **쿠폰**을 구성할 수 있습니다.

<br />

# 로그인 연동 PEM키 발급

* 파트너사 자사몰 사이트의 로그인 세션 구간에서 채팅을 연동하기 위해서는 JWT를 통해 채팅 세션을 생성하고 참여를 위한 연동 작업이 필요합니다.
* 이를 위해 모비두 담당자가 어드민과 Stage 환경을 위한 PEM키를 발급해 전달합니다.

<br />

***

# 라이브 편성하기 > 쇼룸과 모아보기 설정

<br />

콘텐츠를 다시 노출하거나 사전에 라이브 콘텐츠를 공개하기 위한 쇼룸 및 미리보기 설정 방법을 안내합니다.

<br />

# 쇼룸 설정

> 📘 **쇼룸** 기능을 사용하는 경우, 설정하는 항목입니다.
>
> 쇼룸에 대한 자세한 내용은 [쇼룸 사용자 가이드](https://docs.sauce.im/docs/showroom)를 확인해주세요.

<Image align="center" src="https://files.readme.io/48b836b48e910f97104d820ef7b6c23b13042044a1ef7506c36cca7f0816e900-.png" />

## 쇼룸 공개 상태

본 라이브가 종료되어 VOD로 변환된 이후에 쇼룸 페이지의 VOD 큐레이션 영역에 노출 여부를 **공개**, **비공개** 중 선택합니다.

* **공개** : **VOD to 큐레이션** 항목이 활성화되며 공개 기간을 설정할 수 있습니다.
* **비공개** : 쇼룸에 해당 영상을 공개하지 않습니다.

## VOD 큐레이션 연결

모아보기의 **다시보기 큐레이션**과 동일한 기능으로, 라이브 종료 후 해당 **VOD**가 포함될 **VOD 큐레이션**을 설정합니다.

**STEP 1.** **연결**을 클릭합니다.

**STEP 2.** **VOD 큐레이션** 모달에서 **VOD**가 포함될 큐레이션을 선택하고 **확인**을 클릭합니다.

**STEP 3.** 라이브 종료 후 선택한 큐레이션에 VOD가 자동 포함됩니다.

<Callout icon="📘" theme="info">
  여러 개의 **큐레이션**을 선택해 VOD를 동시에 추가할 수 있습니다.
</Callout>

<Image align="center" src="https://files.readme.io/1572d167717f91e3e7af3f29b26c0b80dd664fa5f838abb50f3fb35aa59b915e-VOD__.png" />

## 쇼룸 예정된 라이브

쇼룸의 예정된 라이브 콘텐츠를 사용한다면, 해당 영역에서 라이브 시작 전 표시될 이미지 입니다.

**쇼룸** > **쇼룸 설정** > **테마 설정** > **기본 테마** > **라이브 예고** > **예정된 라이브 타입**에 설정된 상태를 문구로 안내합니다.

또한, 해당 타입에 적합한 이미지를 업로드 할 수 있도록 이미지 영역이 자동으로 설정됩니다.

<Image align="center" src="https://files.readme.io/ecd62922430eb9676e3555685f2b1cc84ca74dd545e7d4790d985e059d09854e-__.png" />

* 공통으로 최대 1개의 이미지를 업로드할 수 있고, 파일 용량은 최대 1MB, 파일 형식은 PNG, JPG, JPEG, GIF입니다.

| 예정된 라이브 타입 | 권장 사이즈                         |
| :--------- | :----------------------------- |
| 캐러셀형       | 9:16 이미지, 가로 1080px, 세로 1920px |
| 피드형        | 4:3 이미지, 가로 1200px, 세로 900px   |
| 이미지형       | 4:3 이미지, 가로 1200px, 세로 900px   |
| 리스트형       | 4:3 이미지, 가로 1200px, 세로 900px   |

***

# 모아보기 설정

> 📘 **모아보기** 기능을 사용하는 경우, 설정하는 항목입니다.
>
> 모아보기에 대한 자세한 내용은 [모아보기 사용자 가이드](https://docs.sauce.im/docs/collection)를 확인해주세요.

<Image align="center" src="https://files.readme.io/1bc31e9f159951720db06a6048e97f549d863a09640f8b6ccb84fec1c7e51fc6-_.png" />

## 모아보기 공개

라이브 또는 종료 후 VOD를 모아보기 페이지에 **공개**, **미공개** 여부를 선택합니다.

<Callout icon="📘" theme="info">
  큐레이션은 라이브 편성 전 미리 설정하면 편리합니다. 👉 [모아보기 > 큐레이션 설정](https://docs.sauce.im/docs/collection-curation)
</Callout>

## 라이브 큐레이션, 다시보기 큐레이션

* **라이브 큐레이션** : 라이브 시 자사몰 내 모아보기 페이지에 노출되도록 큐레이션 항목을 선택합니다.
* **다시보기 큐레이션** : 라이브 종료 후, VOD로 전환된 콘텐츠를 자사몰 내 모아보기 페이지에 노출되도록 큐레이션 항목을 선택합니다.

**STEP 1.** **추가**를 클릭합니다.

**STEP 2.** 큐레이션 관리 모달에서 포함할 큐레이션의 **+** 아이콘을 클릭하고 **저장**합니다.

**STEP 3.** 해당 큐레이션에 라이브가 포함됩니다.

<Image align="center" src="https://files.readme.io/0ed04d00dea5ee275b27d0c6a69a14ddb3500704e38adc966a796f8ef3bee326-__.png" />
