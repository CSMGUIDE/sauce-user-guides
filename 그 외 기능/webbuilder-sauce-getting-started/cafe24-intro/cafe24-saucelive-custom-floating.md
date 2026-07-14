---
title: 플레이어 플로팅 구현
excerpt: 카페24 홈페이지 내 개별 페이지에 소스라이브 플레이어 플로팅 기능을 적용하는 방법을 안내합니다.
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: V1.0
---
이 가이드에서는 카페24로 구축된 파트너사 홈페이지 내 개별 페이지에 플레이어 플로팅 기능을 설정하는 방법을 안내합니다.

<Webbuildercommon />

<br />

# 개별 페이지에 플로팅 구현

**STEP 1.** [카페24](https://www.cafe24.com/)에 **대표운영자**로 로그인합니다.

<Image align="center" width="300px" src="https://files.readme.io/ebb5cc4-1_.png" />

**STEP 2.** **디자인 (PC/모바일)** > **디자인 대시보드** > **디자인 보관함** > **PC탭**에서 플레이어 플로팅을 적용할 디자인을 선택 후 복사합니다. 실제 운영 중인 페이지에 영향을 주지 않도록 복사본에 먼저 적용해봅니다.

<Image align="center" src="https://files.readme.io/32f050056f1ee7e6445eb7df89488ff9bfcd135042143bf7c03151b753ab981f-_.png" />

<br />

**STEP 3.** 복사된 디자인의 **디자인 편집** 버튼을 클릭해 **스마트 디자인 Easy** 화면으로 이동합니다.

<Image align="center" src="https://files.readme.io/782598a832702d6e524523c2a7f0d7bca57a62153edfe4002b2453926851b425-_.png" />

<br />

**STEP 4.** 하단의 **HTML 수정**을 클릭해 **스마트 디자인** 화면으로 이동합니다.

<Image align="center" src="https://files.readme.io/69af56702232bb2217bcc5e7667ca2141b4e1bc7c3fc65b4fd8c8cf420035c4c-_.png" />

**STEP 5.** 아래의 코드를 삽입하는 단계입니다.

**STEP 5-1.** 왼쪽 하단에서 공통 레이아웃(layout.html)을 클릭해 파일을 선택합니다.

**STEP 5-2.** 내부 `@js(/js/common.js)`  하단에 아래의 코드를 추가합니다.

**STEP 5-3.** 이후 `body` 아래에 빈 div 를 추가 후 저장합니다.

> 📘 공통 레이아웃을 사용하지 않는 경우, 상품 상세 페이지에서 사용 중인 레이아웃 페이지에 추가합니다.

<Image align="center" src="https://files.readme.io/56e3a6e4762aa0754527a22cca2ac152cc95a48831548a60b8a1cf0cc3256d7b-_2025-10-20__9.03.21.png" />

<Cafe24saucelivecustomfloating />

<br />

<br />

**STEP 6.** 코드를 적용한 디자인을 대표 디자인으로 설정합니다.

<Image align="center" src="https://files.readme.io/2ed32eb7a9e66f14bcb1ed66ea6496205da9860e57b2fa29994510de5138e0ed-24_2_2.png" />

**STEP 7.** 상품 상세 페이지 URL 끝에 라이브ID를 추가해 접속했을 때, 플레이어가 플로팅 형태로 노출되면 설정 완료입니다.

<br />

# 더 많은 정보 보기

<br />

<Callout icon="➕" theme="default">
  ### 아래 타이틀을 클릭하고 더 많은 🔗연동 정보🔗를 확인해보세요.

  * [플레이어와 회원 연동](https://docs.sauce.im/docs/cafe24-saucelive)
  * [플레이어 플로팅 구현](https://docs.sauce.im/docs/cafe24-saucelive-custom-floating)
  * [앱 설치와 상품 연동](https://docs.sauce.im/docs/cafe24-product)
  * [주문 연동](https://docs.sauce.im/docs/cafe24-order)
  * [쿠폰 설정](https://docs.sauce.im/docs/cafe24-coupon)
  * [연동 시 상세 기능](https://docs.sauce.im/docs/cafe24-easy-integration-guide)
  * [모아보기 연동](https://docs.sauce.im/docs/cafe24-collection)
  * [쇼룸 연동](https://docs.sauce.im/docs/cafe24-showroom)
</Callout>