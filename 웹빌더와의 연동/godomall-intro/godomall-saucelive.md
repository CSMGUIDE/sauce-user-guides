---
title: 플레이어와 회원 연동
excerpt: 고도몰로 구축된 파트너사 홈페이지에 소스라이브 플레이어를 설치하고 회원 연동을 설정하는 방법을 안내합니다.
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
이 가이드에서는 고도몰로 구축된 파트너사 홈페이지에 소스라이브 플레이어와 회원 연동을 설정하는 과정에 대해 설명합니다.

이미 고도몰을 이용 중이라면, 간단한 코드 삽입으로 회원 연동과 플레이어 설치 후 라이브를 진행할 수 있습니다.

<Webbuildercommon />

<br />

플레이어 연동을 위해서는 [**고도몰** 계정](https://accounts.nhn-commerce.com/login?continue=https://www.nhn-commerce.com/etc/login/gateway.gd?requestURL=https%3A%2F%2Fwww.nhn-commerce.com%2Fgodomall)에 로그인합니다.

<br />

# PC Web

**STEP 1.** **관리자 로그인** > **내 쇼핑몰 관리** > 원하는 쇼핑몰 **관리** > **관리자 접속**으로 들어갑니다.


<Image src="https://files.readme.io/d2e23cad5d2b517b3d59789d32e29ac74d1eee35dbd6a44ed164683449879564-_.png" align="center" />


**STEP 2.** **디자인**에서 기존의 스킨에 영향이 가지 않도록 해당 스킨을 **복사**한 후, **작업 스킨으로 설정**해서 사용합니다.

<Callout icon="📘" theme="info">
  ### 작업 중인 스킨은 상점별 작업 스킨 상태에서 WORK(기준몰)로 표시됩니다.
</Callout>


<Image src="https://files.readme.io/c8c2d28bd126c0fe040262cef85d07566c4737546bb1c5ae88cc52b0dd5d73ed-1_pc.png" align="center" />


<br />

**STEP 3.** **기타 페이지**에서 마우스 왼쪽 버튼을 클릭한 뒤, **새로운 페이지 추가하기**를 선택해 작성합니다.

**파일명**은 saucelive, **파일 형식**은 .html로 저장합니다.


<Image src="https://files.readme.io/e622bcae502bb04f0fa3ef8b6e413c2aa667aa83573d2cf0ea2ee689176bda82-_2025-04-21__5.19.00.png" align="center" />


<br />


<Image src="https://files.readme.io/2ddfa74c41f0ebe26f15f9477dbbd3bba18af8784f86fb41e61f2efcdfed9006-suace_html.png" align="center" />


**STEP 4.** 아래의 코드를 html 페이지에 추가하고 **디자인 페이지 저장**을 클릭합니다.

<Callout icon="📘" theme="info">
  ### saucelive.html에 아래 코드를 추가하기 전, 상단의 자동 생성 코드를 삭제해주세요.
</Callout>

<br />

소스라이브 관련 라이브러리 설정은 별도의 개발 가이드 [링크](https://docs.sauce.im/docs/saucelive-player-web-library)를 참고해서 구현 가능합니다.


<Image src="https://files.readme.io/63a71813b0794fd4339121782b5180ef8f755b406a2fac691c8589f5151dba5b-_2025-07-22__6.20.43.png" alt="(ex :showroom.html)" align="center" caption="(ex :saucelive.html)" />


```html
{*** 소스라이브 플레이어 | proc/saucelive.php ***}
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0, user-scalable=no">
    <script type="text/javascript" src="https://player.sauceflex.com/static/js/SauceLiveLib.js"></script>
    <title>소스라이브</title>
</head>
<body>
    <div id="player"></div>
    <script>
        /* --------------------------------------------------------
         ✅ STEP 1: 방송 ID 자동 조회 함수
         partnerId만 입력하면 최신 방송 ID를 자동으로 가져옵니다.
        -------------------------------------------------------- */
        async function getBroadcastId() {
            const partnerId = "partner_id"; // 필수 입력값으로, 모비두에서 발급받은 파트너 ID를 partner_id 대신 입력하세요.

            if (!partnerId) {
                console.warn('파트너 ID가 설정되지 않았습니다. 방송 ID를 자동으로 확인하기 위해 파트너 ID를 입력해주세요.');
                return null;
            }

            try {
                const broadcastResponse = await fetch(`https://api.sauceflex.com/V1/front/broadcast?partnerId=` + partnerId );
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
         ✅ STEP 2: 고객 이름 마스킹 (선택 기능)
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
         ✅ STEP 3: (선택) 각 기능별 커스터마이징 함수 등록
         배너, 상품, 공유, 리워드 등 클릭 시 기본 동작을 바꾸고 싶을 때 사용
         주석을 해제하고 원하는 방식으로 수정해서 사용하세요.
         자세한 설명은 아래 문서 참고:
         - 고도몰 연동 가이드: https://docs.sauce.im/docs/godomall-easy-integration-guide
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
     // };

        /* --------------------------------------------------------
         ✅ STEP 4: 페이지 로드 시 실행되는 메인 로직
        -------------------------------------------------------- */
        window.addEventListener('load', async () => {
            const url = new URL(location.href);

            // 4-1. 방송 ID 설정
            const broadcastId = url.searchParams.get("broadcastId") ??  await getBroadcastId();

            // 4-2. 고객 정보 세팅 (고도몰 치환 코드)
            const memberId = '{=gSess.memId}';
            const nickName = '{=gSess.nickNm}';
            const name = '{=gSess.memNm}';
            // const memNo = '{=gSess.memNo}'; // (선택) 고객번호로도 연동 가능

            if (!broadcastId) {
                console.warn('broadcastId를 찾을 수 없습니다. URL 파라미터로 broadcastId를 전달하거나, partnerId를 설정해주세요.');
                return;
            }

            // 4-3. 플레이어 초기화
            window.SauceLiveLib.setInit({ broadcastId, id: 'player', platform: 'GODOMALL' });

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

**STEP5.** **화면 보기**를 클릭해 나타나는 실제 페이지의 주소를 복사합니다.


<Image src="https://files.readme.io/aac82b5bcc6041320d9adb2dd907536132459baa2a02272fca914fd148258792-2_.png" align="center" />


**STEP 6.** 실제 페이지의 링크를 확인하여 라이브ID 를 추가한 링크가 실제 사용할 소스라이브 링크가 됩니다.<br />broadcastId (라이브ID)는 필수로 포함되어야 합니다.

<Callout icon="❗️" theme="error">
  ### 소스어드민에서 라이브를 편성 후 라이브ID를 확인해 아래처럼 URL에 적용해 사용합니다. 👉[라이브 ID 확인하기](https://docs.sauce.im/docs/live-list-edit#%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EC%86%A1%EC%B6%9C-%EC%A0%95%EB%B3%B4-%ED%99%95%EC%9D%B8)

  \[기본 코드 구조 예시]

  > https\://\{godomalldomain\}/main/html.php?htmid=proc/saucelive.html\&broadcastId=lkasdfQA-6321fe0388ac44f3928b06498a09e543
  >
  >
  > <Image src="https://files.readme.io/043d8909b9fa7cacdd5471c1230e496c2ab392a1146237a69ef602a5d3c4f43e-_URL_1.png" align="center" />
  >
</Callout>

<br />

**STEP 7.** 확인 완료 후, 복사해둔 스킨을 **사용 스킨으로 설정**으로 변경하면 설정은 완료됩니다.

이후, 소스라이브 플레이어가 정상적으로 노출되면 연동 완료입니다.

<WebbuilderliveuserguideLink />

<br />

# Mobile Web

<br />

**STEP1.**  **관리자 로그인** 후 > **모바일샵** > **모바일샵 디자인 관리**에서 기존 스킨에 영향이 가지 않도록 해당 스킨을 **복사**한 후, **작업 스킨으로 설정**해서 사용합니다.

<Callout icon="📘" theme="info">
  ### 작업 중인 스킨은 상점별 작업 스킨 상태에서 WORK(기준몰)로 표시됩니다.
</Callout>

<br />


<Image src="https://files.readme.io/364255c781f256b824bf6150cbfa35beb981a3c1836567c2e8ed9dcbad97571e-_2025-04-21__5.59.55.png" align="center" />


**STEP 2.** **기타 페이지**에서 마우스 왼쪽 버튼을 클릭한 뒤, **새로운 페이지 추가하기**를 선택해 작성합니다.


<Image src="https://files.readme.io/af5df3745286d7e5d3766e9d8b91a8849e9d2045898b62feb306012cadad06c8-_2025-04-21__6.03.08.png" align="center" />


<br />

**STEP 3.** 원하는 페이지명을 입력해 html 파일을 작성한 후, 아래의 코드를 html 에 추가하고 **디자인 페이지 저장**을 클릭합니다.

소스라이브 관련 라이브러리 설정은 별도의 개발 가이드를 참고해서 구현 가능합니다.


<Image src="https://files.readme.io/a224eb3ea3908d1cede9c0a25405f10cb4b42c92202c0951580268dea08f15a1-_2025-07-22__6.20.43.png" align="center" />


<br />

```html
{*** 소스라이브 플레이어 | proc/saucelive.php ***}
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0, user-scalable=no">
    <script type="text/javascript" src="https://player.sauceflex.com/static/js/SauceLiveLib.js"></script>
    <title>소스라이브</title>
</head>
<body>
    <div id="player"></div>
    <script>
        /* --------------------------------------------------------
         ✅ STEP 1: 방송 ID 자동 조회 함수
         partnerId만 입력하면 최신 방송 ID를 자동으로 가져옵니다.
        -------------------------------------------------------- */
        async function getBroadcastId() {
            const partnerId = "partner_id"; // 필수 입력값으로, 모비두에서 발급받은 파트너 ID를 partner_id 대신 입력하세요.

            if (!partnerId) {
                console.warn('파트너 ID가 설정되지 않았습니다. 방송 ID를 자동으로 확인하기 위해 파트너 ID를 입력해주세요.');
                return null;
            }

            try {
                const broadcastResponse = await fetch(`https://api.sauceflex.com/V1/front/broadcast?partnerId=` + partnerId );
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
         ✅ STEP 2: 고객 이름 마스킹 (선택 기능)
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
         ✅ STEP 3: (선택) 각 기능별 커스터마이징 함수 등록
         배너, 상품, 공유, 리워드 등 클릭 시 기본 동작을 바꾸고 싶을 때 사용
         주석을 해제하고 원하는 방식으로 수정해서 사용하세요.
         자세한 설명은 아래 문서 참고:
         - 고도몰 연동 가이드: https://docs.sauce.im/docs/godomall-easy-integration-guide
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
     // };

        /* --------------------------------------------------------
         ✅ STEP 4: 페이지 로드 시 실행되는 메인 로직
        -------------------------------------------------------- */
        window.addEventListener('load', async () => {
            const url = new URL(location.href);

            // 4-1. 방송 ID 설정
            const broadcastId = url.searchParams.get("broadcastId") ??  await getBroadcastId();

            // 4-2. 고객 정보 세팅 (고도몰 치환 코드)
            const memberId = '{=gSess.memId}';
            const nickName = '{=gSess.nickNm}';
            const name = '{=gSess.memNm}';
            // const memNo = '{=gSess.memNo}'; // (선택) 고객번호로도 연동 가능

            if (!broadcastId) {
                console.warn('broadcastId를 찾을 수 없습니다. URL 파라미터로 broadcastId를 전달하거나, partnerId를 설정해주세요.');
                return;
            }

            // 4-3. 플레이어 초기화
            window.SauceLiveLib.setInit({ broadcastId, id: 'player', platform: 'GODOMALL' });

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

**STEP 4.** **화면 보기**를 클릭해 나타나는 실제 페이지의 주소를 복사합니다.


<Image src="https://files.readme.io/8c58ef890352b8bf9f3c32a0dd1f64618c93ac11c58212b9939446c357bd159b-2__.png" align="center" />


<br />

**STEP 5.** 실제 페이지의 링크를 확인하여 라이브ID 를 추가한 링크가 실제 사용할 소스라이브 링크가 됩니다.<br />broadcastId (라이브ID)는 필수로 포함되어야 합니다.

<Callout icon="❗️" theme="error">
  ### 소스어드민에서 라이브를 편성 후 라이브ID를 확인해 아래처럼 URL에 적용해 사용합니다. 👉[라이브 ID 확인하기](https://docs.sauce.im/docs/live-list-edit#%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EC%86%A1%EC%B6%9C-%EC%A0%95%EB%B3%B4-%ED%99%95%EC%9D%B8)

  \[기본 코드 구조 예시]

  > https\://\{godomalldomain\}/main/html.php?htmid=proc/saucelive.html\&broadcastId=lkasdfQA-6321fe0388ac44f3928b06498a09e543
  >
  >
  > <Image src="https://files.readme.io/043d8909b9fa7cacdd5471c1230e496c2ab392a1146237a69ef602a5d3c4f43e-_URL_1.png" align="center" />
  >
</Callout>

<br />

**STEP6.** 확인 완료 후, 복사해둔 스킨을 **사용 스킨으로 설정**으로 변경하면 설정은 완료됩니다.

이후, 소스라이브 플레이어가 정상적으로 노출되면 연동 완료입니다.

<WebbuilderliveuserguideLink />

<br />

<br />

# 더 많은 정보 보기

<Callout icon="➕" theme="default">
  ### 아래 타이틀을 클릭하고 더 많은 🔗연동 정보🔗를 확인해보세요.

  - [앱 설치와 상품 연동](https://docs.sauce.im/docs/godomall-product)
  - [주문 연동](https://docs.sauce.im/docs/godomall-order)
  - [연동 시 상세 기능](https://docs.sauce.im/docs/godomall-easy-integration-guide)
  - [소스클립 연동](https://docs.sauce.im/docs/godomall-sauceclip)
  - [쇼룸 연동]()
</Callout>
