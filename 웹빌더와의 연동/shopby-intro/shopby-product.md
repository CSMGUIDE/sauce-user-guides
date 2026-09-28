---
title: 앱 설치와 상품 연동
excerpt: 샵바이에서 소스라이브 앱을 설치해 등록된 상품 정보를 소스라이브에서도 사용할 수 있도록 연동하는 방법을 안내합니다.
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
샵바이와 소스라이브를 연동해 샵바이에 등록한 상품을 소스라이브에서도 사용할 수 있습니다.

샵바이의 상품을 소스라이브에 연동해 정보를 가져오기 위해서는 소스라이브의 관리자 계정을 발급받고, 샵바이에서 소스라이브 상품 연동 앱을 설치해야 합니다.

* **소스라이브** 계정이 있다면, 샵바이의 [소스라이브 상품 연동 앱 ](https://apps.nhn-commerce.com/apps/1093)설치가 가능합니다.
* **소스라이브** 계정이 없다면, 소스라이브를 체험해 볼 수 있는 계정 신청 페이지로 이동합니다.

[참고]

> 샵바이 상품 관련 API 가이드 👉[링크 클릭](https://docs.shopby.co.kr/?url.primaryName=product/#/Product/get-products-search-by-nos)
>
> 샵바이 앱스토어 👉[링크 클릭](https://apps.nhn-commerce.com/apps/1093)

# 샵바이에서 소스라이브 상품 연동 앱 설치

**STEP 1.** 샵바이에 로그인 후 샵바이 앱 스토어([링크](https://apps.nhn-commerce.com/apps/1093))로 이동합니다.

**STEP 2.** **설치하기**를 클릭합니다.

<Image align="center" border={false} src="https://files.readme.io/b79a0bd4da8fbafb3e3da3e86b1b588cb4b209064b21457c64e937099f4a35c9-__.png" />

**STEP 3.** **소스 어드민**에 로그인합니다.

* 이미 발급받은 계정이 있다면 **소스라이브 기존 계정 로그인하기**를 클릭합니다.
* 소스라이브가 처음이라면 **소스라이브 신규 계정 신청하기**를 클릭합니다.

<Image align="center" border={false} src="https://files.readme.io/36c7d79070bebdf79d6d78df336acf63257cd306c02b420ed057e27f0d1a9971-_.png" />

**STEP 4.** 상품 연동을 진행할 쇼핑몰을 선택 후 **설치** 클릭 > **전체 동의** > **설치**를 클릭하면 소스라이브와 샵바이의 연동을 시작합니다.

<Image align="center" border={false} src="https://files.readme.io/bf1a17548c2ee461a8bb6fd8835537726c2d8d2302986e147de9237052434aa0-__4.png" />

<br />

<br />

**STEP 5.** 소스라이브와 샵바이의 연동 완료 후, **소스라이브에서 샵바이 상품 연동** 버튼을 클릭하세요. 샵바이의 상품을 소스 어드민에 불러옵니다.

<Image align="center" border={false} src="https://files.readme.io/1aac49f5c30c3b8377fdb906a0a863e3d7baa4f69a2764aae8a7e8eb04b8e964-_.png" />

# 소스 어드민에서 상품 연동

연동이 성공적으로 이뤄졌다면, 소스 어드민에 로그인 후 상품 목록 상단에서 **샵바이 상품 연동** 버튼을 확인할 수 있습니다.

## 상품 등록

**STEP 1.** **소스 어드민** > **상품** > **샵바이 상품 연동** > **상품 등록**을 클릭합니다.

<Image align="center" border={false} src="https://files.readme.io/f7f2da62c424693bcce4ea3472b8a1ffd8dbf279d2afebbd8a3950bb96e3fd0e-.png" />

**STEP 2.** 쇼핑몰 연동을 위한 팝업이 노출되고, **확인**을 클릭하면 샵바이 화면으로 이동 후 로그인을 합니다.

<Image align="center" border={false} src="https://files.readme.io/fcb3e544f0558b4ed27e5e607578baddd813182dc32135949b5b82be0a78edfb-_.png" />

**STEP 3.** 샵바이에 로그인하면 앱 **설치 리스트**로 이동하고, **[소스라이브] 숏폼 솔루션 상품 연동** 앱이 설치된 것을 확인할 수 있습니다.

**STEP 4.** **실행**을 클릭하면, 상품 연동 설정이 완료됩니다.

<Image align="center" border={false} src="https://files.readme.io/b3c4329e26ddd4b708291bdd6dac7bcfc749760f6601694402f53a75c659a6f2-_.png" />

**STEP 5.** **소스 어드민** > **상품**으로 돌아가면, 샵바이의 상품 목록을 확인하고 등록할 수 있습니다.

<Image align="center" border={false} src="https://files.readme.io/a565305887cef71152c625b647c127c5a767c382491dcb8896d39fb5070162e7-.png" />

ⓘ **상품 검색** :  샵바이에 등록된 상품을 검색할 수 있습니다. 검색은 상품명, 상품 코드로 할 수 있습니다.

② **상품리스트** : 상품 리스트는 등록 최신순으로 불러옵니다.

③ **상품 보기** : 상품 목록에서 한 페이지에 노출할 상품 수를 선택합니다. 최대 100개까지 선택할 수 있습니다.

④ **취소** : 상품 연동을 하지 않습니다.

⑤ **등록** : 불러온 샵바이 상품을 소스 어드민에 등록합니다.

상품명을 클릭하면 상품 상세 화면으로 이동합니다.

<Callout icon="📘" theme="info">
  * 상품 코드는 수정 불가합니다.
  * 샵바이에서 상품 정보를 한 번 불러온 후 상세 정보를 수정하면, 소스 어드민 기준으로 상품 정보가 저장됩니다.  
    예를 들어, 상품명 글자 수 기준이 소스 어드민은 100자, 샵바이는 150자인 경우, 상품명은 소스 어드민 기준인 100자까지만 입력할 수 있습니다.
</Callout>

<br />

## 상품 최신화

샵바이에서 불러온 상품의 정보가 변경된 경우, 소스 어드민에서 해당 상품을 선택해 **상품 최신화** 버튼을 클릭하면 정보를 업데이트할 수 있습니다.

<Image align="center" border={false} src="https://files.readme.io/c495a16ffcbbdc73911f2a308147f7298021705017cf648f3c05aa621412e850-_.png" />

<Callout icon="📘" theme="info">
  * 샵바이에서 삭제한 상품은 최신화 할 수 없습니다.
  * 샵바이에서 상품 코드가 수정된 경우에는 상품을 최신화 할 수 없습니다.
</Callout>

<br />

# 더 많은 정보 보기

<Callout icon="➕" theme="default">
  ### 아래 타이틀을 클릭하고 더 많은 🔗연동 정보🔗를 확인해보세요.

  * [플레이어와 회원 연동](https://docs.sauce.im/docs/shopby-saucelive)
  * [모아보기 연동](https://docs.sauce.im/docs/shopby-collect-guide)
</Callout>