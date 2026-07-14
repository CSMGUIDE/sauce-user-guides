---
title: 엑셀 다운로드 비밀번호 설정
excerpt: >-
  다운로드 비밀번호 설정을 사용함으로 켜면 분석/채팅수/시청자 분석 등 개인정보 포함 엑셀 다운로드 시 비밀번호 입력이 필요해지며, 다운로드
  기록(아이디·파일명·시간·IP)도 조회할 수 있습니다.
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
      slug: mall-integration
      title: 자사몰과 연동하기
---
시청자의 개인정보가 포함된 엑셀 파일을 안전하게 관리하기 위해, 다운로드 시 비밀번호를 입력하도록 설정할 수 있습니다.

<Onlysauceadminaccess />

***

# 설정 방법

처음 **(마스터) 관리자 계정**으로 소스어드민에 로그인 시, **개인정보 보호를 위한 비밀번호 설정 안내** 팝업이 노출됩니다.

보안을 위해 설정을 권장하며, 해당 기능을 **사용안함**으로 설정하면 다음 로그인 시에도 안내 팝업이 지속 노출됩니다.

<Image align="center" border={false} src="https://files.readme.io/012dce8412ef7e88459617828ce22edf7a5a627263ac32914b2ca6af700b7692-__.png" />

**STEP 1.** 팝업을 확인 후, **설정** > **보안** 메뉴로 이동합니다. 또는 **설정하기** 버튼을 클릭합니다.

**STEP 2.** **다운로드 비밀번호 설정** > **사용함**을 선택합니다.

**STEP 3.** **저장**을 클릭합니다.

<Image align="center" border={false} src="https://files.readme.io/c112601ba46dca998f7a2e76b78abefc2a120527439fbe80c524a484384d2373-.png" />

<br />

## 비밀번호 설정 영역 - 엑셀 파일 다운로드

**다운로드 비밀번호 설정**을 **사용함**으로 설정한 후에는 파일 다운로드 시, 비밀번호를 설정해야 합니다.

<Image border={false} src="https://files.readme.io/71ce34749d13da63647d111570edea964b35739961fe7b636217406afc2dd643-image.png" />

<br />

개인정보를 포함하는 엑셀 파일의 다운로드 경로는 아래와 같습니다.

* **분석** > **라이브** > **채팅수** (회원, 비회원) , **시청자 분석** (회원)
* **분석** > **VOD** > **시청자 분석** (회원)
* **라이브콘솔** > **이벤트** > **이벤트 참여자**

**STEP 1.** 위 경로에서 파일을 받으면, 아래 화면과 같이 비밀번호 설정 화면이 노출됩니다.

<Image border={false} src="https://files.readme.io/b9a10d5b7cd0d3ee132e7f1fad8d9d6a62399fc3ea545c06b01a014ef3250adb-image.png" />

**STEP 2.** 비밀번호 설정 후, **다운로드** 버튼을 클릭하면 엑셀 파일을 다운로드할 수 있습니다.

## 다운로드 기록 조회

**설정** > **보안** 메뉴에서 파일을 다운로드 받은 기록을 조회할 수 있습니다.

**아이디**, **파일명**, **다운로드 시간**, **IP**를 확인할 수 있습니다.

<Image align="center" border={false} src="https://files.readme.io/d4410d4b403c3355a7c02c11810bf03430e0e85455f8923a501a15aa4b6d029c-.png" />