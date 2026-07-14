---
title: Google Tag Manager로 SauceLink Web SDK 설치하기
excerpt: Google Tag Manager를 사용하여 웹사이트에 SauceLink Web SDK를 설치하고 이벤트를 설정하는 방법을 안내합니다.
deprecated: false
hidden: true
link:
  new_tab: false
metadata:
  robots: index
---
# Google Tag Manager 설정하기 - SauceLink Web SDK

이 가이드는 **Google Tag Manager**(이하 GTM)를 사용하여 웹사이트에 SauceLink Web SDK를 설치하고 이벤트를 설정하는 방법을 안내합니다.

GTM을 사용하면 웹사이트의 소스 코드를 직접 수정하지 않고도 태그를 통해 SDK를 관리하고 마케팅 성과를 추적할 수 있습니다.

## 사전 준비

시작하기 전에 다음 항목들이 준비되어 있어야 합니다.

* Google Tag Manager 계정 및 컨테이너
* SauceLink로부터 발급받은 **partnerUniqueId** (파트너 고유 ID)
* SauceLink로부터 발급받은 **webToken** (웹 SDK 토큰)

## 1단계: SDK 기본 설정 (Base Code)

SauceLink Web SDK를 초기화하는 기본 코드를 설치합니다. 이 태그는 웹사이트의 모든 페이지에서 실행되어야 합니다.

1. GTM 컨테이너에서 **[태그]** > **[새로 만들기]** 를 클릭합니다.
2. 태그 구성을 클릭하고 **[맞춤 HTML]** 유형을 선택합니다.
3. [링크](https://docs.sauce.im/docs/saucelink-web-sdk#%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80%EC%97%90%EC%84%9C-%EC%A7%81%EC%A0%91-%EB%A1%9C%EB%93%9C%ED%95%98%EA%B8%B0)의 스크립트를 복사하여 HTML 입력란에 붙여 넣습니다.
4. 트리거를 클릭하고 **[All Pages]** (모든 페이지)를 선택합니다.
5. 태그 이름을 "SauceLink - Base SDK" 등으로 지정하고 저장합니다.

<Image align="center" src="https://files.readme.io/384e59b52844dc91de78fe15506df1abaffd10e6c3a22a6fd380af31786ef7a6-_2025-12-18__1.16.33.png" />

<br />

## 2단계: 이벤트 트래킹 설정

사용자의 주요 행동(상품 조회, 주문 완료 등)을 추적하기 위해 추가 태그를 설정합니다. 각 이벤트 시점에 맞춰 데이터를 전송하려면 GTM의 변수(Variables) 기능 등을 활용하여 웹사이트의 데이터를 매핑해야 합니다.

### 1. 상품 상세 페이지 조회 (PRODUCT_DETAIL)

사용자가 상품 상세 페이지에 진입했을 때 발생시키는 태그입니다.

1. **[태그] > [새로 만들기] > [맞춤 HTML]** 을 선택합니다.
2. [링크](https://docs.sauce.im/docs/saucelink-web-sdk#%EC%83%81%ED%92%88-%EC%83%81%EC%84%B8-%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%A1%B0%ED%9A%8C-product_detail)의 코드를 확인하여  입력합니다. (변수 부분은 GTM 변수 `{{ }}` 문법을 사용하여 연동하거나 기존 값을 이용해야됩니다.)
3. 트리거는 해당 상품 상세 페이지가 조회될 때 발생하는 고객사 별 트리거(예: Page View -상품 페이지 뷰)를 연결합니다.

<Image align="center" src="https://files.readme.io/1b4aab68d2b919b99650a5958bfa762eb48bcc282073f1b8b0712a9efc468e2f-_2025-12-18__1.18.44.png" />

### 2. 주문 완료 (ORDER_COMPLETE)

사용자가 결제를 완료했을 때 발생시키는 태그입니다.

1. **[태그] > [새로 만들기] > [맞춤 HTML]** 을 선택합니다.
2. [링크](https://docs.sauce.im/docs/saucelink-web-sdk#%EC%A3%BC%EB%AC%B8-%EC%99%84%EB%A3%8C-order_complete) 의 코드를 확인하여 입력합니다. `order_id,productInfo` 배열은 구매한 상품 목록을 반복문 등을 통해 동적으로 생성하거나, GTM 변수에서 완성된 배열 객체를 가져와야 합니다.
3. 트리거는 구매 완료 페이지 도달 또는 구매 완료 이벤트(Purchase) 발생 시점을 연결합니다. (고객사 상황에 맞는 이벤트를 연결해주세요.)

<Image align="center" src="https://files.readme.io/07ad246d1168c0ed5f0107d707b8cce3c24455d6d27603e8453c93e38a76eb98-_2025-12-18__1.20.47.png" />

### 3. 주문 취소 (ORDER_CANCEL)

사용자가 주문을 취소했을 때 발생 시키는 태그입니다.

1. **[태그] > [새로 만들기] > [맞춤 HTML]** 을 선택합니다.
2. [링크](https://docs.sauce.im/docs/saucelink-web-sdk#%EC%A3%BC%EB%AC%B8-%EC%B7%A8%EC%86%8C-order_cancel)의 코드를 확인하여 입력합니다. 주문 완료와 동일 혹은 다르다면 별도 동적으로 생성한 변수를 선언하여 값을 지정해주세요
3. 트리거는 주문 취소 버튼 클릭 또는 취소 완료 이벤트 발생 시점을 연결합니다.

<Image align="center" src="https://files.readme.io/8a4c9cac245748efe679188869361c04e9c3c3f4a19e8b19f1bcd544fbbd965e-_2025-12-18__1.23.00.png" />

## 3단계: 설정 확인 및 게시

1. **미리보기(Preview)** 모드를 실행하여 웹사이트에 접속합니다.
2. **Google Tag Assistant** 창에서 SauceLink - Base SDK 태그가 Initialization 또는 Page View 시점에 정상적으로 **Fired** 되는지 확인합니다.
3. 상품 페이지 이동 및 구매 테스트를 진행하며 설정한 이벤트 태그들이 적절한 시점에 실행되는지 확인합니다.
4. 테스트가 완료되면 GTM 컨테이너를 **제출(Submit)** 및 **게시(Publish)** 합니다.

<br />

<Callout icon="💬">
   

  이 가이드는 Google Tag Manager 내 **Data Layer(데이터 레이어)** 가 이미 구성되어 있다는 가정하에 작성되었습니다. 

  **Google Tag Manager** 사용 방법에 대한 자세한 내용은 아래 문서를 참고해 주세요

  1. Google Tag Manager 설치하기 : [링크](https://support.google.com/tagmanager/topic/14841964?hl=ko\&ref_topic=15191151,3441645,2789291,\&sjid=8854368169797249331-NC)
  2. Tag Manager 사용자 정의 변수 사용 방법 : [링크](https://support.google.com/tagmanager/answer/7683362?hl=ko\&ref_topic=9125128\&sjid=8854368169797249331-NC]\(https://support.google.com/tagmanager/answer/7683362?hl=ko\&ref_topic=9125128\&sjid=8854368169797249331-NC)
</Callout>

<br />

<br />
