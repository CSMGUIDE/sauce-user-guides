---
title: 상품 연동
excerpt: 메이크샵에서 소스라이브 앱을 설치해 등록된 상품 정보를 소스라이브에서도 사용할 수 있도록 연동하는 방법을 안내합니다.
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
메이크샵과 소스라이브를 연동해 메이크샵에 등록한 상품을 소스라이브에서도 사용할 수 있습니다.

메이크샵의 상품을 소스라이브에 연동해 정보를 가져오기 위해서는 소스라이브의 관리자 계정을 발급 받고, 메이크샵에서 소스라이브 연동을 위한 앱을 설치해야 합니다.

[참고]

> 메이크샵 어드민 👉[링크 클릭](https://www.makeshop.co.kr/)
>
> 메이크샵 상품 관련 API 가이드 👉[링크 클릭](https://openapi.makeshop.co.kr/docs?_gl=1*1uuj7z5*_gcl_au*MTIzMDQ2MzU3Ny4xNzMwODUxNzE5*_ga*MTU4NTIwMTA0OS4xNzI4MjgwMTU2*_ga_QNLHHEZ0M4*MTczMDg1MTcxOC4yLjEuMTczMDg1MjAzMS4xOS4wLjA.#guide_52)

<br />

# 상품 연동 사전 준비

상품 연동을 하기 위해서는 미리 사용 중이신 **서비스 URL**과 **상점 키**를 모비두 담당자에게 전달해 주셔야 합니다.

## 서비스 URL 확인

메이크샵에 운영자로 로그인 후, 메인 화면 상단에 있는 주소를 복사해 [모비두 담당자](https://pf.kakao.com/_CKxeSG)에게 전달해주세요.

<Image align="center" src="https://files.readme.io/89c80bf81c5243c6870590663bbff81b4108bcac5b91df6d03b1b7ae6a273c56-__.png" />

## 상점 키 확인

**STEP 1.** 메이크샵의 **부가서비스** > **오픈 API**에서 **업체명** **mobidoo**를 검색하고 **추가**를 클릭합니다.

<Image align="center" src="https://files.readme.io/0e03173951592c38bab5a541e120448e73e64f3322fe5707985a907a3b2efa63-_1.png" />

> 📘 이미 mobidoo가 추가가 되어 있다면, 다시 검색되지 않습니다.

**STEP 2.** 상품 관련 권한인 **상점 설정**, **주문**, **상품**을 체크합니다.

<Image align="center" src="https://files.readme.io/72a5dabcf68d08bcb0050bd135d80e3d5136a9cd20c4975638b0908440fa28d8-_2.png" />

<br />

**STEP 3.** **보기**를 클릭해 **상점키**를 복사해 [모비두 담당자](https://pf.kakao.com/_CKxeSG)에게 전달해주세요.

<Image align="center" src="https://files.readme.io/550af2aaa141742aecd60646c867c9bc9a05767cb6060016c2872647d808c72b-_.png" />

<br />

상점 URL과 상점키를 모비두 담당자에게 전달했다면, 상품 연동을 위한 사전 준비가 완료되었습니다.

모비두 담당자에게 계정 설정이 완료되었다는 안내를 받은 이후, 소스 어드민으로 이동해 로그인 합니다.

# 소스 어드민에서 상품 연동

소스 어드민에 로그인 후 **메이크샵 상품 연동** 버튼을 통해 메이크샵에 있는 상품을 불러오는 과정을 진행할 수 있습니다.

## 상품 등록

**STEP 1.** **소스 어드민** > **상품** > **메이크샵 상품 연동** > **상품 등록**을 클릭합니다.

<Image align="center" src="https://files.readme.io/a28e6317d6a1edcd1834977d56106af57b0088db2b71a082bcd78c5d52ab4d7b-.png" />

**STEP 2.** 쇼핑몰 연동을 위한 팝업이 노출되면 모든 과정을 진행한 경우 **확인**을 클릭합니다.

<Image align="center" src="https://files.readme.io/10abd4fd88df33a9e21abd9c9125bbb9af015f0292a93e28492c01292aba0c3c-__.png" />

**STEP 3.** **메이크샵 상품 연동** 에서 상품 등록을 클릭하면, 메이크샵에 등록되어 있는 상품을 불러옵니다. 팝업에서 원하는 상품을 선택해 소스 어드민에 상품을 등록합니다.

* 메이크샵의 상품 항목명 일부는 모비두의 항목명으로 연결되어 표시됩니다.

  * 메이크샵의 항목에 있는 **할인판매가**의 경우, **메이크샵 어드민 > 상품 > 상품 할인 설정 > 할인 방식** 경로에서 설정 시 상품 연동하면 모비두 어드민에도 '할인 판매가' 항목이 생성되고, 해당 항목 입력됩니다.

    <br />

## 상품 최신화

메이크샵에서 불러온 상품의 정보가 변경된 경우, 소스 어드민에서 해당 상품을 선택해 상품 최신화 버튼을 클릭하면 정보를 업데이트할 수 있습니다.

<Image align="center" src="https://files.readme.io/5690362153821af4870cfb75bd2f7572ed948f36ae3689861ce21fc596e1ddc7-.png" />

<Callout icon="📘" theme="info">
  * 메이크샵에서 삭제한 상품은 최신화 할 수 없습니다.
  * 메이크샵에서 상품 코드가 수정된 경우에는 상품을 최신화 할 수 없습니다.
</Callout>

<br />

## 상품 목록

<Image align="center" src="https://files.readme.io/a565305887cef71152c625b647c127c5a767c382491dcb8896d39fb5070162e7-.png" />

ⓘ **상품 검색** : 샵바에 등록된 상품을 검색할 수 있습니다. 검색은 **상품명**, **상품 코드**로 할 수 있습니다.

② **상품리스트** : 상품 리스트는 등록 최신순으로 불러옵니다.

③ **상품 보기** : 상품 목록에서 한 페이지에 노출할 상품 수를 선택합니다. 최대 100개까지 선택할 수 있습니다.

④ **취소** : 상품 연동을 하지 않습니다.

⑤ **등록** : 불러온 메이크샵 상품을 소스 어드민에 등록합니다.

## 상품 상세

상품 상세 화면에서는 메이크샵에서 불러온 상품 필드명과 소스 어드민의 상품 상세 필드명을 매칭해 보여줍니다.

<Image align="center" src="https://files.readme.io/41a18b3082d992fc14fa198b8940df4e54d98c9ecaad4ee49caa287779c82df5-_.png" />

<br />

<Callout icon="📘" theme="info">
  * 상품 코드는 수정 불가합니다.* 메이크샵에서 상품 정보를 한 번 불러온 후 상세 정보를 수정하면, 소스 어드민 기준으로 상품 정보가 저장됩니다.  
    예를 들어, 상품명 글자 수 기준이 소스 어드민은 100자, 메이크샵은 150자인 경우, 상품명은 소스 어드민 기준인 100자까지만 입력할 수 있습니다.* 이미지의 경우, 소스 어드민에서는 필수값입니다. 따라서 메이크샵에서 등록된 상품 이미지가 없다면 모비두에서 기본 이미지 썸네일을 제공하고, 수정을 통해 상품 이미지로 교체 후 상품 등록이 가능합니다.* 메이크샵에서 입력된 브랜드명이 없으면 쇼핑몰 정보의 ID가 노출됩니다.

  <Image align="center" src="https://files.readme.io/2fa6d79729d275cd9baa668fadbd300f005d5f36beaeba5ad45dec6eb2d39c87-.png" />
</Callout>

<br />

<br />

<br />

<br />

# 더 많은 정보 보기

<Callout icon="➕" theme="default">
  ### 아래 타이틀을 클릭하고 더 많은 🔗연동 정보🔗를 확인해보세요.

  * [메이크샵과 소스라이브 연동](https://docs.sauce.im/docs/makeshop-saucelive-web-sdk)
  * [쇼룸 연동](https://docs.sauce.im/docs/makeshop-showroom)
</Callout>

<br />