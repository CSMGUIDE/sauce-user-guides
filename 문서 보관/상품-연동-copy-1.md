---
title: 상품 연동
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
메이크샵과 소스라이브를 연동해 메이크샵에 등록한 상품을 소스라이브에서도 사용할 수 있습니다.

메이크샵의 상품을 소스라이브에 연동해 정보를 가져오기 위해서는 소스라이브의 관리자 계정을 발급받고, 메이크샵에서 소스라이브 연동을 위한 앱을 설치해야 합니다.

\[참고]

> 메이크샵 어드민 👉[링크 클릭](https://www.makeshop.co.kr/)
>
> 메이크샵 상품 관련 API 가이드 👉[링크 클릭](https://openapi.makeshop.co.kr/docs?_gl=1*1uuj7z5*_gcl_au*MTIzMDQ2MzU3Ny4xNzMwODUxNzE5*_ga*MTU4NTIwMTA0OS4xNzI4MjgwMTU2*_ga_QNLHHEZ0M4*MTczMDg1MTcxOC4yLjEuMTczMDg1MjAzMS4xOS4wLjA.#guide_52)
>
> 메이크샵 앱스토어 👉[링크 클릭](https://www.makeshop.co.kr/newmakeshop/home/store_view.html?service_type=saucelive_user)

# 메이크샵에서 소스라이브 상품 연동을 위한 준비

**STEP 1.** **메이크샵 어드민**에 로그인 합니다.

**STEP 2.** **부가서비스** > **오픈 API**에서 **업체명** **mobidoo**를 검색하고 **추가**를 클릭합니다.

<Image align="center" src="https://files.readme.io/0e03173951592c38bab5a541e120448e73e64f3322fe5707985a907a3b2efa63-_1.png" />

**STEP 3.** 상품 관련 권한인 **상점 설정**, **주문**, **상품**을 체크합니다.

<Image align="center" src="https://files.readme.io/72a5dabcf68d08bcb0050bd135d80e3d5136a9cd20c4975638b0908440fa28d8-_2.png" />

# 메이크샵에서 소스라이브 상품 연동 앱 설치 (Case2)

**STEP 1.** 메이크샵에 로그인 후 메이크샵 앱 스토어([링크](https://www.makeshop.co.kr/newmakeshop/home/store_view.html?service_type=saucelive_user))로 이동합니다.

**STEP 2.** **사용하기**를 클릭합니다.

<Image align="center" src="https://files.readme.io/cfec52660643cf03e014e42c47571ed8ab1e861d3ccfb9c0500ab87c2b088b71-__.png" />

**STEP 3-1.** 소스라이브 연동을 위한 앱이 이미 설치되어 있다면, 자동으로 상품 등록하기 단계로 이동합니다.\
👉 이후 **STEP 5.**&#xB85C; 이동합니다.

**STEP 3-2.** 소스라이브 연동을 위한 앱이 설치되지 않았다면, 아래와 같이 계정 발급 여부에 따라 아래 중 선택합니다. 👉 이후 **STEP 4.**&#xB85C; 이동합니다.

* 이미 발급받은 계정이 있다면 **소스라이브 기존 계정 로그인하기**를 클릭합니다.
* 소스라이브가 처음이고, 계정이 없다면 **소스라이브 신규 계정 신청하기**를 클릭합니다.

<Image align="center" src="https://files.readme.io/32bd9f7ea393cfcfdb8b2e37826e822555860766cb3dccb891f9bd2b1452b878-.png" />

**STEP 4.** 상품 연동을 진행할 쇼핑몰을 선택 후 **설치** 클릭 > **전체 동의** > **설치**를 클릭하면 소스라이브와 메이크샵의 연동을 시작합니다.

<Image align="center" src="https://files.readme.io/bf1a17548c2ee461a8bb6fd8835537726c2d8d2302986e147de9237052434aa0-__4.png" />

**STEP 5.** 소스라이브와 메이크샵의 연동 완료 후, **소스라이브에서 메이크샵 상품 연동** 버튼을 클릭하세요. 메이크샵의 상품을 소스 어드민에 불러옵니다.

<Image align="center" src="https://files.readme.io/33e6c14057a5a0dd62b95b0ee7fa690de5cb48730e847c8818f4c21284304513-.png" />

# 소스 어드민에서 상품 연동

메이크샵에서 앱을 설치 후 연동이 성공적으로 이뤄졌다면, 소스 어드민에 로그인 후 상품 목록 상단에서 **메이크샵 상품 연동** 버튼을 확인할 수 있습니다.

**STEP 1.** **소스 어드민** > **상품** > **메이크샵 상품 연동** > **상품 등록**을 클릭합니다.

<Image align="center" src="https://files.readme.io/50564d9f3f633c325727b67ae96b04ea2338c3f2fdf529b6b8363545383d0796-.png" />

**STEP 2.** 쇼핑몰 연동을 위한 팝업이 노출되고, **확인**을 클릭하면 메이크샵 화면으로 이동 후 로그인을 합니다.

<Image align="center" src="https://files.readme.io/10abd4fd88df33a9e21abd9c9125bbb9af015f0292a93e28492c01292aba0c3c-__.png" />

**STEP 3.** 메이크샵에 로그인하면 앱 **설치 리스트**로 이동하고, **소스라이브 - 라이브커머스 연동** 앱이 설치된 것을 확인할 수 있습니다.

**STEP 4.** **실행**을 클릭하면, 상품 연동 설정이 완료됩니다.

<Image align="center" src="https://files.readme.io/b3c4329e26ddd4b708291bdd6dac7bcfc749760f6601694402f53a75c659a6f2-_.png" />

**STEP 5.** **소스 어드민** > **상품**으로 돌아가면, 상품 목록을 확인할 수 있고 상품을 등록하거나 최신화 할 수 있습니다.

**메이크샵 상품 연동** 메뉴에는 **메이크샵**에 등록된 상품을 불러오고 2가지 메뉴를 제공합니다.

* **상품 등록** : 메이크샵에 등록 되어 있는 상품을 불러오기 위한 메뉴입니다. 선택하면 상품 불러오기 팝업 화면이 노출되고, 원하는 상품을 선택해 소스 어드민에도 상품을 등록합니다.
* **등록된 상품 최신화** : 이미 메이크샵에서 불러온 이력이 있는 상품 정보를 메이크샵와 동일하게 최신화하기 위한 메뉴입니다. 삭제된 상품은 최신화 대상에서 제외됩니다.

<Image align="center" src="https://files.readme.io/d914fcf44a51fc1f98787aedd852fc79781324f99b07973a20fd20feb2382e63-_.png" />

## 상품 등록

<Image align="center" src="https://files.readme.io/a565305887cef71152c625b647c127c5a767c382491dcb8896d39fb5070162e7-.png" />

ⓘ **상품 검색** : 샵바에 등록된 상품을 검색할 수 있습니다. 검색은 **상품명**, **상품 코드**로 할 수 있습니다.

② **상품리스트** : 상품 리스트는 등록 최신순으로 불러옵니다.

③ **상품 보기** : 상품 목록에서 한 페이지에 노출할 상품 수를 선택합니다. 최대 100개까지 선택할 수 있습니다.

④ **취소** : 상품 연동을 하지 않습니다.

⑤ **등록** : 불러온 메이크샵 상품을 소스 어드민에 등록합니다.

> 📘
>
> 상품 상세 화면에서 상품 코드는 수정이 불가능합니다.

## 상품 상세

상품 상세 화면에서는 메이크샵에서 불러온 상품 필드명과 소스 어드민의 상품 상세 필드명을 매칭해 보여줍니다.

<Image align="center" src="https://files.readme.io/41a18b3082d992fc14fa198b8940df4e54d98c9ecaad4ee49caa287779c82df5-_.png" />

<br />

<br />

| 소스 어드민 상품 필드명 | 메이크샵 상품 필드명                     |
| :------------ | :------------------------------ |
| 등록일시          | - (불러온 날짜로 표시)                  |
| 등록자           | - (불러온 계정 이름으로 표시)              |
| 브랜드명          | 브랜드 (Default)                   |
| 상품명           | 상품명명                            |
| 판매상태          | '판매중'으로 등록                      |
| 썸네일           | 등록된 이미지를 모두 가져옴                 |
| 화폐 단위         | KWR                             |
| 가격정보          | 가격                              |
| 판매가           | 소비자가                            |
| 할인 판매가        | 판매가                             |
| 상품 코드         | 상품 번호, 단 쇼핑몰에서 불러온 상품 코드는 수정 불가 |

## 등록된 상품 최신화

이미 메이크샵에서 소스 어드민으로 상품을 불러온 이력이 있고, 메이크샵에서 해당 상품 정보가 변경되었다면 **등록된 상품 최신화** 버튼을 클릭해 소스 어드민에 등록된 상품 정보를 일괄 최신화 할 수 있습니다.

> 📘
>
> 메이크샵에서 삭제된 상품은 최신화 할 수 없습니다.
