---
title: Airbridge 연동
excerpt: MMP사인 Airbridge와 소스링크를 연동하는 절차를 안내합니다.
deprecated: false
hidden: true
metadata:
  robots: index
---
MMP사 연동인 Airbridge 연동을 위한 가이드입니다. 아래의 절차를 따라 연동을 진행합니다.

<br />

# Airbridge 연동하기

**STEP 1.** Airbridge에 접속해서 **연동** > **광고 채널 연동** > **Sauce**를 검색합니다.

<Image align="center" border={false} width="400px" src="https://files.readme.io/8fdf53d27b393d54b0c871b4ba701d5466a8d6a495b009c2c821377fe7faca54-image.png" />

<br />

**STEP 2.** **포스트백**을 클릭 후, **포스트백 전송** 토글을 **ON**으로 설정합니다.

**STEP 3.** **전송 이벤트 설정** 버튼을 클릭 후, 전송할 이벤트를 선택하고 **다음**> **적용**버튼을 클릭합니다.

* 이 때, **전송 규칙**은  아래와 같이 설정합니다.

  | 항목       | 설정 방법        |
  | :------- | :----------- |
  | 채널 기여 여부 | 채널이 기여한 이벤트만 |
  | 첫 이벤트 여부 | 모든 이벤트       |

  <br />

<Image border={false} src="https://files.readme.io/ef5e1fe5ae55799a5e214e4e95c6211d55128aef9f73b4317252917e2db33b70-image.png" />

<br />

## 미디어 파트너 권한 부여하기

연동 이후 데이터 관리 및 최적화를 위해 권한 부여 과정을 진행합니다.

**STEP 1.** **Airbridge 설정(Setting)** > **사용자 관리(User Management)** 에 접속합니다.

**STEP 2.** **앱 접근 권한 부여** 버튼을 클릭합니다.

**STEP 3.** 팝업창에서 [mkt2@mobidoo.co.kr](mailto:mkt2@mobidoo.co.kr) 계정을 입력 후, 앱 역할을 **미디어 파트너**로 설정합니다.

<Image border={false} src="https://files.readme.io/5b565f18d4b992d71d0cdf9418fd6a39441485d7107bf0bbd2883f164f94fbe4-image.png" />

<br />

<Callout icon="📘" theme="info">
  더 자세한 내용은 Airbridge에서 제공하는 [앱에서 앱 접근 권한 관리하기 가이드](https://help.airbridge.io/ko/guides/app-access-management)를 참고해주세요.
</Callout>

<br />

## 대행사 권한 부여하기

아래는 대행사에 권한 부여하는 과정입니다.

**STEP 1.** **연동** > **광고 채널 연동**을 클릭 후, **소스**를 검색해 결과를 클릭합니다.

<Image border={false} src="https://files.readme.io/c0671b8db4bdbc4a60217576f55bb7861b74aeb144a4bc68e42921c1d7406fbc-image.png" />

**STEP 2.** **대행사 설정** 탭을 선택 후 **대행사 권한 설정**을 클릭합니다.

<Image border={false} src="https://files.readme.io/56d859230ae9a1e6f527d1602686529cd8bf22e8f1407436d03128ce548ff4ee-image.png" />

**STEP 3.** **앱 접근 권한 부여**를 클릭합니다.

**STEP 4.** **앱** 항목에는 접근 권한을 부여할 앱을 선택하고, **대행사**는 소스, **이메일**에는 [mkt3@mobidoo.co.kr](mailto:mkt3@mobidoo.co.kr)을 입력 후 **권한 부여**를 클릭합니다.

<Image border={false} src="https://files.readme.io/d8dcdffbc097289ffcf8c7086db3c7738d4d70bc8bfa7e6ce304cb0abfa1d094-image.png" />

**STEP 5.** 앱 접근 권한 부여가 완료되었다면, **상세 보기**를 클릭합니다.

<Image border={false} src="https://files.readme.io/3f11cfb8d68919c16ef8497fe5f9c26207738e2b0f72107511f0326c87bf709b-image.png" />

**STEP 6.**  **앱 접근 권한** 항목의 **수정**을 클릭합니다.

<Image border={false} src="https://files.readme.io/4881b25d98a5d3ee131dc191c8a0f4e387143c79e8b73bd52c5dac08e72126fa-image.png" />

**STEP 7.** **앱 접근 권한**은 **에어브릿지**, **채널 데이터**, **매출 데이터**로 구분됩니다.

**STEP 7-1.** `에어브릿지`의 경우, 기본 설정으로만 권한을 부여합니다. 기본 설정 복원 버튼이 비활성화 된 상태가 기본 설정이 적용되어 있는 것입니다.

<Image border={false} src="https://files.readme.io/5e3567acaeb1742516efb83d869e123866a620784a41ea326ba7038fc98c8b3a-image.png" />

**STEP 7-2.** `채널 데이터`의 경우, **광고 채널 추가** > **소스** 검색 > 체크 후 **적용** 버튼을 클릭합니다.

<Image border={false} src="https://files.readme.io/8b94b94789e1548edcd44febc4169b543845d89cb0a3a9d2c3451cfec7140389-image.png" />

**STEP 7-3.** `매출 데이터`의 경우, 구매 전환과 연관이 있는 6가지 이벤트를 추가해야 합니다.

* 장바구니 담기 (App), 구매 완료 (App), 구매 취소 (App), 장바구니 담기 (Web), 구매 완료 (Web), 구매 취소 (Web)

<Image border={false} src="https://files.readme.io/cb69cdf41509f4355fe7c57fcd780641e6d1680ba4096162eef97fb3b6919814-image.png" />

<br />

**STEP 8.** 에어브릿지 메뉴, 채널 ㄷ데이터, 매출 데이터 모두 설정이 완료되었다면 **저장**을 클릭합니다.

<br />

## 확장된 프라이버시 제어(EPC) 토글 비활성화하기

**STEP 1.** **설정** > **에어브릿지 앱 설정**을 클릭합니다.

**STEP 2.** **앱 정보** 클릭 후, **확장된 프라이버시 제어** **비활성화** 버튼을 클릭합니다.

<Callout icon="📘" theme="info">
  단, **오너 권한이 있는 계정**만 설정이 가능합니다. 확인 후 설정해주세요.
</Callout>

<Image border={false} src="https://files.readme.io/5bf1be6c1752f4bfff1ecd667b48a7139f9e81465f39c562e2b8dcad74e3e4b4-image.png" />

<br />

**STEP 3.** **연동** > **광고 채널 연동**을 클릭합니다.

**STEP 4.** 검색창에 **소스**를 검색 후 클릭합니다.

<Image border={false} src="https://files.readme.io/b203791f0df59012c21421dfbdfdf84dfad6d347a27fe8865f3056683c2d042a-image.png" />

**STEP 5.** **포스트백** 항목을 클릭 후, **확장된 프라이버시 제어(EPC)** 를 **비활성화** 합니다.

<Callout icon="📘" theme="info">
  iOS 유저 중 일부는 ATT를 동의하지 않기 때문에 보다 정확한 데이터 수집을 위해 필요한 단계입니다.
</Callout>

<Image border={false} src="https://files.readme.io/0b381964922b8908307ffc8fa4a603b62cefb047bda8a5d0e2c775d551d1e098-image.png" />

<br />

***

<Callout icon="❗️">
  **Airbridge 연동** 완료 후에는 반드시 **정산 데이터 연동**을 진행해야 합니다.

  정확한 정산을 위해 [소스링크 정산 연동 가이드](https://docs.sauce.im/docs/sauce-link-billing-guide)를 참고하여 SFTP 설정을 완료해 주세요.
</Callout>

<br />

<br />

<br />

<br />

<br />

<br />