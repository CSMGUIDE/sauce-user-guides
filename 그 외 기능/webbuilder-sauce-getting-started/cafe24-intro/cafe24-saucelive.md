---
title: 플레이어와 회원 연동
excerpt: 카페24로 구축된 파트너사 홈페이지에 소스라이브 플레이어를 설치하고 회원 연동을 설정하는 방법을 안내합니다.
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: V1.1
---
이 가이드에서는 카페24로 구축된 파트너사 홈페이지에 소스라이브 플레이어와 회원 연동을 설정하는 과정에 대해 설명합니다.

이미 카페24를 이용 중이라면, 간단한 코드 삽입으로 쉽게 회원 연동과 플레이어를 설치 후 라이브를 진행할 수 있습니다.

<Webbuildercommon />

<br />

# 소스라이브 플레이어 설치와 회원 연동

## PC Web 연동

**STEP 1.** [카페24](https://www.cafe24.com/)에 **대표운영자**로 로그인합니다.


<Image src="https://files.readme.io/ebb5cc4-1_.png" align="center" width="300px" />


**STEP 2.** **디자인 (PC/모바일)** > **디자인 대시보드** > **디자인 보관함** > **PC탭**에서 소스라이브 플레이어를 적용할 디자인을 선택 후 **복사**합니다. 실제 운영 중인 페이지에 영향을 주지 않도록 복사본에 먼저 적용해봅니다.


<Image src="https://files.readme.io/32f050056f1ee7e6445eb7df89488ff9bfcd135042143bf7c03151b753ab981f-_.png" align="center" />


<br />

**STEP 3.** 복사된 디자인의 **디자인 편집** 버튼을 클릭해 **스마트 디자인 Easy** 화면으로 이동합니다.


<Image src="https://files.readme.io/782598a832702d6e524523c2a7f0d7bca57a62153edfe4002b2453926851b425-_.png" align="center" />


<br />

**STEP 4.** 하단의 **HTML 수정**을 클릭해 **스마트 디자인** 화면으로 이동합니다.


<Image src="https://files.readme.io/69af56702232bb2217bcc5e7667ca2141b4e1bc7c3fc65b4fd8c8cf420035c4c-_.png" align="center" />


<br />

**STEP 5.** 왼쪽 하단 **폴더추가** 버튼을 클릭해 노출된 팝업 화면에서 폴더명 항목에 **saucelive**를 입력 후 **저장**을 클릭합니다. 해당 폴더가 추가된 것을 확인할 수 있습니다.


<Image src="https://files.readme.io/70e8d80009fa5603d844a52aa7568906bdf4819d73991d6622aa3842de5dfe87-.png" align="center" />


<br />

**STEP 6.** 왼쪽 하단 **화면추가** 버튼을 클릭해 노출된 팝업 화면에서 앞에서 추가한 **saucelive** 폴더를 클릭합니다. **저장 경로**는 **saucelive**로 지정되고, **파일명** 항목에는 **saucelive.html**를 입력 후 **저장**을 클릭합니다.


<Image src="https://files.readme.io/22d7f8d88e34647f591d2881d109022b457ce1eea4bb7fdabf4efc0007fd80ca-24_4.png" align="center" />


<br />

**STEP 7.** 아래 코드를 복사해 앞서 추가한 **saucelive.html** 에 붙여 넣고 상단의 **저장**을 클릭 후 라이브 페이지를 직접 추가합니다.

- 코드 내 **PartnerID**를 필수로 입력하고, 항목 설정을 진행합니다.

<Callout icon="📘" theme="info">
  ### saucelive.html에 아래 코드를 추가하기 전, 상단의 자동 생성 코드를 삭제해주세요.


  <Image src="https://files.readme.io/7244118f36527e6e219d88fe344d7888a7242f1b005664450d08a0f2f7741b11-24_.png" align="center" />


  ```
  <!--@layout(/layout/basic/layout.html)-->
  <div module="Layout_Dummy"></div>
  ```
</Callout>

<br />

<Callout icon="❗️" theme="error">
  ### 성공적인 연동을 위해 꼭 확인해주세요.

  1. 모비두 담당자에게 전달 받은 파트너 ID를 확인 후 코드 내 \*\*const partnerId=" "\*\*에 넣어 적용해주세요.<br />적용했다면, **카페24 도메인 URL(파트너사가 사용 중인 URL)/saucelive/saucelive.html** 링크에서 플레이어의 적용을 확인할 수 있습니다.
  2. 라이브 URL을 사용해야 하는 경우(사전 마케팅 진행 또는 배너를 통한 라이브 랜딩 처리하는 경우 등) 또는 라이브 시 회원 로그인이 반드시 필요한 경우에는 소스어드민에서 [라이브를 편성](https://docs.sauce.im/docs/%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EB%A7%8C%EB%93%A4%EA%B8%B0)해 승인 완료 후 라이브ID를 확인해 아래 형태의 URL에 적용해 사용합니다. [👉라이브 ID 확인하기](https://docs.sauce.im/docs/live-list-edit#%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EC%86%A1%EC%B6%9C-%EC%A0%95%EB%B3%B4-%ED%99%95%EC%9D%B8)


     <Image src="https://files.readme.io/2874e43af79fb41f8ebd27657e12a03b0910c35ca5cb3edd65625bb6304cb177-24_14_URL.png" align="center" />



  3. 카페24의 기본 로그인 페이지 주소 외 별도의 페이지로 이동을 원하는 페이지가 있다면, member/login.html 부분의 수정이 필요합니다.


     <Image src="https://files.readme.io/b330a0df7a588dc12560ee6970ed5a27f08ace9f9b142fee3b21b77d765adfbc-24_14_URL_2.png" align="center" />

</Callout>

<br />

```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0, user-scalable=no">
    <script type="text/javascript"  src="https://player.sauceflex.com/static/js/SauceLiveLib.js"></script>
    <title>소스라이브</title>
</head>
<body>
    <div id="player"></div>
    <script>
        /* --------------------------------------------------------
         STEP 1: 방송 ID 자동 조회 함수
         partnerId만 입력하면 최신 방송 ID를 자동으로 가져옵니다.
        -------------------------------------------------------- */
        async function getBroadcastId() {
            const partnerId = "partner_id"; // 필수 입력값으로, 모비두에서 발급받은 파트너 ID를 partner_id 대신 입력하세요.

            if (!partnerId) {
                console.warn('파트너 ID가 설정되지 않았습니다. 방송 ID를 자동으로 확인하기 위해 파트너 ID를 입력해주세요.');
                return null;
            }

            try {
                const broadcastResponse = await fetch(`https://api.sauceflex.com/V1/front/broadcast?partnerId=` + partnerId);
                const broadcastData = await broadcastResponse.json();

                if (broadcastData?.response?.items?.length > 0) {
                    const broadcast = broadcastData.response.items[0];
                    return broadcast.broadcastId;
                } else {
                    console.warn('방송 데이터를 찾을 수 없습니다.');
                    return null;
                }
            } catch (error) {
                console.error('방송 ID 조회 중 오류가 발생했습니다:', error);
                return null;
            }
        }


        /* --------------------------------------------------------
         STEP 2: 고객 데이터 자동 조회 함수
         cafe24 고객 데이터를 자동으로 조회합니다.
        -------------------------------------------------------- */
        async function getCustomerData() {
            try {
                const response = await fetch(`/exec/front/manage/async?module=member`);
                const { member } = await response.json();

                return member.memberData;
            } catch (error) {
                console.error('고객 데이터 조회 중 오류가 발생했습니다:', error);
                return null;
            }
        }

        /* --------------------------------------------------------
         STEP 3: 고객 이름 마스킹 (선택 기능)
         필요 시 고객 이름을 가려서 표시할 수 있습니다. 예) 홍길동 → 홍길*
        -------------------------------------------------------- */
        function maskName(name) {
            if (name.length <= 2) return name;
            const firstTwo = name.substring(0, 2);
            const stars = '*'.repeat(name.length - 2);
            return firstTwo + stars;
        }

        /**
         * (선택) 커스텀 마스킹 예시도 포함되어 있으니 필요시 주석 해제하여 사용 가능
         */

        /* --------------------------------------------------------
         STEP 4: (선택) 각 기능별 커스터마이징 함수 등록
         배너, 상품, 공유, 리워드 등 클릭 시 기본 동작을 바꾸고 싶을 때 사용
         주석을 해제하고 원하는 방식으로 수정해서 사용하세요.
         해당 기능을 사용하려면 4-7번의 주석을 해제하세요.
         자세한 설명은 아래 문서 참고:
         - 연동 가이드: https://docs.sauce.im/docs/XXXXX
         - 브릿지 payload 정보: https://docs.sauce.im/docs/saucelive-payload
        -------------------------------------------------------- */
     // let config = {
         // sauceflexMoveBanner: () => {},
         // sauceflexMoveProduct: () => {},
         // sauceflexOnShare: () => {},
         // sauceflexMoveReward: () => {},
         // sauceflexMoveExit: () => {},
         // sauceflexMoveCoupon: () => {},
         // sauceflexMoveLogin: () => {},
         // sauceflexMoveSlotBanner: () => {},
     // };

        /* --------------------------------------------------------
         STEP 4: 페이지 로드 시 실행되는 메인 로직
        -------------------------------------------------------- */
        window.addEventListener('DOMContentLoaded', async () => {
            const url = new URL(location.href);

            // 4-1. 방송 ID 설정
            let broadcastId = url.searchParams.get("broadcastId") ?? await getBroadcastId();
  
            // 4-2. 고객 정보 세팅
            const customerData = await getCustomerData();
            const memberId = customerData?.id;
            const nickName = customerData?.nick;
            const name = customerData?.name;

            if (!broadcastId) {
                console.warn('broadcastId를 찾을 수 없습니다. URL 파라미터로 broadcastId를 전달하거나, partnerId를 설정해주세요.');
                return;
            }

            // 4-3. 플레이어 초기화
            window.SauceLiveLib.setInit({ broadcastId, id: 'player', platform: 'CAFE24'  });

            // 4-4. 고객 정보 연동
             if (memberId) window.SauceLiveLib.setMemberObject({ nickName: nickName || name, memberId });

            // 4-5. (선택) 닉네임/ID 마스킹 사용 시 아래 주석 해제
            // if (memberId) window.SauceLiveLib.setMemberObject({ nickName: maskName(nickName || name), memberId });
            // if (memberId) window.SauceLiveLib.setMemberObject({ nickName: maskName(memberId), memberId });

            // 4-6. 고객 정보가 없을 경우 초기화 처리
            if (!memberId) window.SauceLiveLib.setMemberToken(' ');

            // 4-7. (선택) 개별 기능 커스터마이징 활성화
            // window.SauceLiveLib.setPlatformBridge(config);

            // 4-8. (선택) 플로팅 기능 제거 예시
            /*
            let config = {
                sauceflexMoveBanner: (payload) => {
                    window.location.href = payload.linkUrl;
                },
                sauceflexMoveProduct: (payload) => {
                    window.location.href = payload.linkUrl;
                }
            };
            window.SauceLiveLib.setPlatformBridge(config);
            */

            // 4-9. 플레이어 로딩 시작
            window.SauceLiveLib.load();
        });
    </script>
</body>
</html>
```

<br />

**STEP 8.** 코드를 적용한 디자인을 대표 디자인으로 설정합니다.

<br />


<Image src="https://files.readme.io/2ed32eb7a9e66f14bcb1ed66ea6496205da9860e57b2fa29994510de5138e0ed-24_2_2.png" align="center" />


<br />

이후, 소스라이브 플레이어가 정상적으로 노출되면 연동 완료입니다.

<WebbuilderliveuserguideLink />

<br />

***

## 모바일 연동

**STEP 1.** [카페24](https://www.cafe24.com/)에 대표 운영자로 로그인합니다.


<Image src="https://files.readme.io/ebb5cc4-1_.png" align="center" width="300px" />


**STEP 2.** **디자인 (PC/모바일)** > **디자인 대시보드** > **디자인 보관함** > **모바일 탭**에서 소스라이브 플레이어를 적용할 디자인을 선택 후 **복사**합니다. 실제 운영 중인 페이지에 영향을 주지 않도록 복사본에 먼저 적용해봅니다.


<Image src="https://files.readme.io/8a46ba024fd16ab9890a0ba63bcd0252dfb27b07949ed3d3d418c04407f29c7e-24_9.png" align="center" />


<br />

**STEP 3.** 복사된 디자인의 **디자인 편집** 버튼을 클릭해  **스마트 디자인** 화면으로 이동합니다.


<Image src="https://files.readme.io/30f9235e961e0e868903fa742e43fe2c27b5154613ce7560cc37b9534bb45d11-24_2.png" align="center" />


<br />

**STEP 4.** 왼쪽 하단 **폴더추가** 버튼을 클릭해 노출된 팝업 화면에서 **폴더명** 항목에 **saucelive**를 입력 후 **저장**을 클릭합니다. 해당 폴더가 추가된 것을 확인할 수 있습니다.


<Image src="https://files.readme.io/9ef5af955a06397db6b9b370ccb838efed8f35cbeb943998407fb26fffb2e56d-24_10-.png" align="center" />


**STEP 5.** 왼쪽 하단 **화면추가** 버튼을 클릭해 노출된 팝업 화면에서 앞에서 추가한 **saucelive** 폴더를 클릭합니다. **저장 경로**는 **saucelive**로 지정되고, **파일명** 항목에는 **saucelive.html**를 입력 후 **저장**을 클릭합니다.


<Image src="https://files.readme.io/7c630fc3c12cce9e493fbd7a057744bc0c3c227166115a16a3cd145ac69974c2-24_11_.png" align="center" />


<br />

**STEP 6.** 아래 코드를 복사해 앞서 추가한 **saucellive.html** 에 붙여 넣고 상단의 **저장**을 클릭 후 라이브 페이지를 직접 추가합니다.

<br />

<Callout icon="❗️" theme="error">
  ### 성공적인 연동을 위해 꼭 확인해주세요.

  1. 모비두 담당자에게 전달 받은 파트너 ID를 확인 후 코드 내 \*\*const partnerId=" "\*\*에 넣어 적용해주세요.<br />적용했다면, **카페24 도메인 URL(파트너사가 사용 중인 URL)/saucelive/saucelive.html** 링크에서 플레이어 적용을 확인할 수 있습니다.
  2. 라이브 URL을 사용해야 하는 경우(사전 마케팅 진행 또는 배너를 통한 라이브 랜딩 처리하는 경우 등) 또는 라이브 시 회원 로그인이 반드시 필요한 경우에는 소스어드민에서 [라이브를 편성](https://docs.sauce.im/docs/%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EB%A7%8C%EB%93%A4%EA%B8%B0)해 승인 완료 후 라이브ID를 확인해 아래 형태의 URL에 적용해 사용합니다. [👉라이브 ID 확인하기](https://docs.sauce.im/docs/live-list-edit#%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EC%86%A1%EC%B6%9C-%EC%A0%95%EB%B3%B4-%ED%99%95%EC%9D%B8)


     <Image src="https://files.readme.io/2874e43af79fb41f8ebd27657e12a03b0910c35ca5cb3edd65625bb6304cb177-24_14_URL.png" align="center" />



  3. 카페24의 기본 로그인 페이지 주소 외 별도의 페이지로 이동을 원하는 페이지가 있다면, member/login.html 부분의 수정이 필요합니다.


     <Image src="https://files.readme.io/b330a0df7a588dc12560ee6970ed5a27f08ace9f9b142fee3b21b77d765adfbc-24_14_URL_2.png" align="center" />

</Callout>

<br />

<br />

```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0, user-scalable=no">
    <script type="text/javascript"  src="https://player.sauceflex.com/static/js/SauceLiveLib.js"></script>
    <title>소스라이브</title>
</head>
<body>
    <div id="player"></div>
    <script>
        /* --------------------------------------------------------
         STEP 1: 방송 ID 자동 조회 함수
         partnerId만 입력하면 최신 방송 ID를 자동으로 가져옵니다.
        -------------------------------------------------------- */
        async function getBroadcastId() {
            const partnerId = "partner_id"; // 필수 입력값으로, 모비두에서 발급받은 파트너 ID를 partner_id 대신 입력하세요.

            if (!partnerId) {
                console.warn('파트너 ID가 설정되지 않았습니다. 방송 ID를 자동으로 확인하기 위해 파트너 ID를 입력해주세요.');
                return null;
            }

            try {
                const broadcastResponse = await fetch(`https://api.sauceflex.com/V1/front/broadcast?partnerId=` + partnerId);
                const broadcastData = await broadcastResponse.json();

                if (broadcastData?.response?.items?.length > 0) {
                    const broadcast = broadcastData.response.items[0];
                    return broadcast.broadcastId;
                } else {
                    console.warn('방송 데이터를 찾을 수 없습니다.');
                    return null;
                }
            } catch (error) {
                console.error('방송 ID 조회 중 오류가 발생했습니다:', error);
                return null;
            }
        }


        /* --------------------------------------------------------
         STEP 2: 고객 데이터 자동 조회 함수
         cafe24 고객 데이터를 자동으로 조회합니다.
        -------------------------------------------------------- */
        async function getCustomerData() {
            try {
                const response = await fetch(`/exec/front/manage/async?module=member`);
                const { member } = await response.json();

                return member.memberData;
            } catch (error) {
                console.error('고객 데이터 조회 중 오류가 발생했습니다:', error);
                return null;
            }
        }

        /* --------------------------------------------------------
         STEP 3: 고객 이름 마스킹 (선택 기능)
         필요 시 고객 이름을 가려서 표시할 수 있습니다. 예) 홍길동 → 홍길*
        -------------------------------------------------------- */
        function maskName(name) {
            if (name.length <= 2) return name;
            const firstTwo = name.substring(0, 2);
            const stars = '*'.repeat(name.length - 2);
            return firstTwo + stars;
        }

        /**
         * (선택) 커스텀 마스킹 예시도 포함되어 있으니 필요시 주석 해제하여 사용 가능
         */

        /* --------------------------------------------------------
         STEP 4: (선택) 각 기능별 커스터마이징 함수 등록
         배너, 상품, 공유, 리워드 등 클릭 시 기본 동작을 바꾸고 싶을 때 사용
         주석을 해제하고 원하는 방식으로 수정해서 사용하세요.
         자세한 설명은 아래 문서 참고:
         - 연동 가이드: https://docs.sauce.im/docs/XXXXX
         - 브릿지 payload 정보: https://docs.sauce.im/docs/saucelive-payload
        -------------------------------------------------------- */
     // let config = {
         // sauceflexMoveBanner: () => {},
         // sauceflexMoveProduct: () => {},
         // sauceflexOnShare: () => {},
         // sauceflexMoveReward: () => {},
         // sauceflexMoveExit: () => {},
         // sauceflexMoveCoupon: () => {},
         // sauceflexMoveLogin: () => {},
         // sauceflexMoveSlotBanner: () => {},
     // };

        /* --------------------------------------------------------
         STEP 4: 페이지 로드 시 실행되는 메인 로직
        -------------------------------------------------------- */
        window.addEventListener('DOMContentLoaded', async () => {
            const url = new URL(location.href);

            // 4-1. 방송 ID 설정
            let broadcastId = url.searchParams.get("broadcastId") ?? await getBroadcastId();

            // 4-2. 고객 정보 세팅
            const customerData = await getCustomerData();
            const memberId = customerData?.id;
            const nickName = customerData?.nick;
            const name = customerData?.name;

            if (!broadcastId) {
                console.warn('broadcastId를 찾을 수 없습니다. URL 파라미터로 broadcastId를 전달하거나, partnerId를 설정해주세요.');
                return;
            }

            // 4-3. 플레이어 초기화
            window.SauceLiveLib.setInit({ broadcastId, id: 'player', platform: 'CAFE24'  });

            // 4-4. 고객 정보 연동
               if (memberId) window.SauceLiveLib.setMemberObject({ nickName: nickName || name, memberId });

            // 4-5. (선택) 닉네임/ID 마스킹 사용 시 아래 주석 해제
            // if (memberId) window.SauceLiveLib.setMemberObject({ nickName: maskName(nickName || name), memberId });
            // if (memberId) window.SauceLiveLib.setMemberObject({ nickName: maskName(memberId), memberId });

            // 4-6. 고객 정보가 없을 경우 초기화 처리
            if (!memberId) window.SauceLiveLib.setMemberToken(' ');

            // 4-7. (선택) 개별 기능 커스터마이징 활성화
            // window.SauceLiveLib.setPlatformBridge(config);

            // 4-8. (선택) 플로팅 기능 제거 예시
            /*
            let config = {
                sauceflexMoveBanner: (payload) => {
                    window.location.href = payload.linkUrl;
                },
                sauceflexMoveProduct: (payload) => {
                    window.location.href = payload.linkUrl;
                }
            };
            window.SauceLiveLib.setPlatformBridge(config);
            */

            // 4-9. 플레이어 로딩 시작
            window.SauceLiveLib.load();
        });
    </script>
</body>
</html>     
```

<br />

**STEP 7.** 코드를 적용한 디자인을 대표 디자인으로 설정합니다.


<Image src="https://files.readme.io/2ed32eb7a9e66f14bcb1ed66ea6496205da9860e57b2fa29994510de5138e0ed-24_2_2.png" align="center" />


<br />

플레이어는 최소 1회 이상 라이브를 송출한 이후 정상적으로 노출됩니다.&#x20;

최초 송출 전에는 플레이어에 빈 화면이 표시될 수 있으며, 1회 이상 송출한 후 정상 노출 여부를 확인할 수 있습니다.

<WebbuilderliveuserguideLink />

<br />

<br />

# 더 많은 정보 보기

<br />

<Callout icon="➕" theme="default">
  ### 아래 타이틀을 클릭하고 더 많은 🔗연동 정보🔗를 확인해보세요.

  - [플레이어와 회원 연동](https://docs.sauce.im/docs/cafe24-saucelive)
  - [플레이어 플로팅 구현](https://docs.sauce.im/docs/cafe24-saucelive-custom-floating)
  - [앱 설치와 상품 연동](https://docs.sauce.im/docs/cafe24-product)
  - [주문 연동](https://docs.sauce.im/docs/cafe24-order)
  - [쿠폰 설정](https://docs.sauce.im/docs/cafe24-coupon)
  - [연동 시 상세 기능](https://docs.sauce.im/docs/cafe24-easy-integration-guide)
  - [모아보기 연동](https://docs.sauce.im/docs/cafe24-collection)
  - [쇼룸 연동](https://docs.sauce.im/docs/cafe24-showroom)
</Callout>

<br />