---
title: 앱 설치와 상품 연동
excerpt: 고도몰에서 소스라이브 앱을 설치해 등록된 상품 정보를 소스라이브에서도 사용할 수 있도록 연동하는 방법을 안내합니다.
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
고도몰과 소스라이브를 연동하면, 고도몰에 등록한 상품을 소스라이브에서도 사용할 수 있습니다.

고도몰의 상품 정보를 소스라이브에 연동하기 위해서는, 먼저 소스라이브의 계정을 발급받아야 하며, 고도몰에서 소스라이브 상품 연동 앱을 설치해야 합니다.

* **소스라이브** 계정이 있다면, 고도몰의 [소스라이브 상품 연동 앱 ](https://apps.nhn-commerce.com/apps/1954)설치가 가능합니다.
* **소스라이브** 계정이 없다면, 소스라이브를 체험해 볼 수 있는 계정 신청 페이지로 이동합니다.

\[참고]

> 고도몰 상품 관련 API 가이드 👉[링크 클릭](https://devcenter.nhn-commerce.com/godomall5/openapi/spec)
>
> 고도몰 앱스토어 👉[링크 클릭](https://apps.nhn-commerce.com/apps/1954)

# 고도몰에서 소스라이브 상품 연동 앱 설치

**STEP 1.** 고도몰에 로그인 후 고도몰 앱 스토어([링크](https://apps.nhn-commerce.com/apps/1954))로 이동합니다.

**STEP 2.** **설치하기**를 클릭합니다.

<Image align="center" src="https://files.readme.io/286e9ab69dbbac9724bdf98bcf7971b8ecd79d4fa578df05ee2e1a8cd9b7a9d6-_.png" />

**STEP 3.** 소스라이브 앱 설치를 위한 **동의함**을 클릭합니다.

![](https://files.readme.io/158f8795f6b4eff52ac9759af130837c65ea694ba669f8741845a9351e17f252-image.png)

<br />

**STEP 4.** **고도몰 어드민** > **앱 서비스** > **설치 리스트**에서 설치된 **소스라이브** 앱에서 **실행**을 클릭합니다.

<Image align="center" src="https://files.readme.io/70bef756f9fb03bdf8cf9885adaf86767e1992f6d176453ca5280274688b0dcf-_.png" />

<br />

**STEP 5.** 소스라이브와 고도몰의 연동이 진행됩니다. 연동 완료 후, **소스라이브에서 고도몰 상품 연동** 버튼을 클릭합니다. 

* 소스라이브 계정이 있다면, 소스라이브 로그인 상태에서 진행해주세요.

<Image align="center" src="https://files.readme.io/4b9da7d366e1f73cb827c5b86e84906a2d4a431dfc057fa9ad58e5ec4ef9566b-_.png" />

<br />

<br />

* 소스라이브 계정이 없다면 **소스라이브 신규 계정 신청하기**를 클릭합니다. 소스라이브 계정 신청 화면으로 이동합니다. 계정 발급을 완료 후 고도몰 연동을 진행해주세요.

<Image align="center" src="https://files.readme.io/95c994bf1b044bd8dc3005a93ef3a607049cfd57a64e341cd36c37a613741b14-__.png" />

<br />

# 소스 어드민에서 상품 연동

연동이 성공적으로 이뤄졌다면, **소스 어드민**> **상품** > 목록 상단에서 **고도몰 상품 연동** 메뉴를 확인할 수 있습니다.

**고도몰 상품 연동** 메뉴에는 **고도몰**에 등록된 상품을 불러오고 등록하기 위해 3가지 메뉴를 제공합니다.

* **상품 등록**
* **등록할 상품 필드 변경** 
* **상품 최신화** 

> 📘 만약, 고도몰과 소스라이브가 연동되지 않았다면 아래와 같은 팝업 안내가 노출됩니다.
>
> <Image align="center" src="https://files.readme.io/e9babee8504eff24834bb3bf60120b096b664fd441082276f7c68c61eb8d0e71-___.png" />

<br />

## 상품 등록

<br />

**STEP 1.** **소스 어드민** > **상품** > **고도몰 상품 연동** > **상품 등록**을 클릭합니다.

<Image align="center" src="https://files.readme.io/12ee9b4e422e1753e83b97868629d9ef17195607316dfaf03a87756f713c6be0-.png" />

**STEP 2.** 고도몰 상품 모달 창에서 원하는 상품을 선택 후 **등록**합니다.

<Image align="center" src="https://files.readme.io/099cae1199af4b45c6ea6e694d8cae36f53c8e55f8269ddf6e1d225c7de9a4ac-.png" />

<br />

ⓘ **상품 검색** : 고도몰에 등록된 상품을 검색할 수 있습니다. 검색은 상품명, 브랜드명, 상품 코드로 할 수 있습니다.

② **상품리스트** : 상품 리스트는 등록 최신순으로 불러옵니다.

③ **상품 보기** : 상품 목록에서 한 페이지에 노출할 상품 수를 선택합니다. 최대 100개까지 선택할 수 있습니다.

④ **취소** : 상품 연동을 하지 않습니다.

⑤ **등록** : 불러온 고도몰 상품을 소스 어드민에 등록합니다.

상품명을 클릭하면 상품 상세 화면으로 이동합니다.

> 📘
>
> * 상품 코드는 수정 불가합니다.* 고도몰에서 상품 정보를 한 번 불러온 후 상세 정보를 수정하면, 소스 어드민 기준으로 상품 정보가 저장됩니다. 예를 들어, 상품명 글자 수 기준이 소스 어드민은 100자, 고도몰은 150자인 경우, 상품명은 소스 어드민 기준인 100자까지만 입력할 수 있습니다.

<br />

> 📘 단, 이미지를 URL 직접 입력 방식으로 등록했다면, 중복된 이미지 URL이 있으면 상품 등록이 불가능합니다.

<br />

## 등록할 상품 필드 변경

상품 불러오기 시 변경된 필드 값으로 매칭해 불러올 수 있습니다.

**STEP 1.** 상품 목록에서 **등록할 상품 필드 변경**을 클릭합니다.

**STEP 2.** 원하는 필드값을 선택합니다.

* **썸네일**은 **리스트 이미지**로 필드값을 변경할 수 있습니다.
* **판매상태**는 **모바일 판매상태**로 변경할 수 있습니다.

**STEP 3.** 모든 설정 후 **저장**을 클릭합니다.

<Image align="center" src="https://files.readme.io/521054feab5baf3a36e896dc3598d729870c50961db6696eaf1e9a715ac90c91-_.png" />

> 📘 단, 이미지를 URL 직접 입력 방식으로 등록했다면, 중복된 이미지 URL이 있으면 상품 등록이 불가능합니다.

<br />

## 상품 최신화

고도몰에서 불러온 상품의 정보가 변경된 경우, 소스 어드민에서 해당 상품을 선택해 상품 최신화 버튼을 클릭하면 정보를 업데이트할 수 있습니다.

> 📘
>
> * 고도몰에서 삭제한 상품은 최신화 할 수 없습니다.* 고도몰에서 상품 코드가 수정된 경우에는 상품을 최신화 할 수 없습니다.

**STEP 1.** 최신화를 원하는 상품을 체크합니다.

**STEP 2.** **상품 최신화** 버튼을 클릭합니다.

<Image align="center" src="https://files.readme.io/2a33abc9e760ebee701f3dc83c6a92893c4c50eca57144d924e476ac8fc193c8-.png" />

<br />

# 더 많은 정보 보기

<Callout icon="➕" theme="default">
  ### 아래 타이틀을 클릭하고 더 많은 🔗연동 정보🔗를 확인해보세요.

  * [플레이어 연동](https://docs.sauce.im/docs/godomall-saucelive)
  * [주문 연동](https://docs.sauce.im/docs/godomall-order)
  * [연동 시 상세 기능](https://docs.sauce.im/docs/godomall-easy-integration-guide)
  * [소스클립 연동](https://docs.sauce.im/docs/godomall-sauceclip)
  * [쇼룸 연동](https://docs.sauce.im/docs/godomall-showroom)
</Callout>