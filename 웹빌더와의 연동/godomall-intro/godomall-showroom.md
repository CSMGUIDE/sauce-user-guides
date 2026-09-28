---
title: 쇼룸 연동
excerpt: 고도몰에 쇼룸을 설치해 라이브·VOD·클립 콘텐츠를 큐레이션별로 한 곳에 전시하는 방법을 안내합니다.
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
**쇼룸**은 라이브, VOD, 클립 등의 콘텐츠를 큐레이션별로 운영하고 한 곳에서 전시할 수 있는 기능을 제공합니다.

**쇼룸**은 소스 어드민에서 각 항목을 모듈화 형태로 구성할 수 있으며, 각 모듈과 콘텐츠의 순서 변경, 콘텐츠 불러오기를 통한 배너 및 큐레이션 등의 조합, 다양한 Config 설정 옵션과 미리보기 기능을 제공합니다.

**소스라이브** 를 사용시에는 [플레이어 연동 ](https://docs.sauce.im/docs/godomall-saucelive) 작업을 완료한 이후 코드 추가가 필요합니다.

이 가이드에서는 고도몰로 구축된 파트너사 홈페이지에 쇼룸을 연동하는 과정을 안내합니다.

> 📘 쇼룸 설치를 성공적으로 진행하기 위해서는,
>
> **소스라이브** 파트너 계약을 완료하고 [모비두 담당자](mailto:csm@mobidoo.co.kr)에게 파트너 계정을 발급 받아야 합니다.

쇼룸 연동을 위해서는 [**고도몰** 계정](https://www.nhn-commerce.com/)에 로그인합니다.

<br />

# PC Web

**STEP 1.** **관리자 로그인** > **디자인**에서 기존의 스킨에 영향이 가지 않도록 해당 스킨을 **복사**한 후, **작업 스킨으로 설정**해서 사용합니다.

> 📘 작업 중인 스킨은 상점별 작업 스킨 상태에서 WORK(기준몰)로 표시됩니다.

<Image align="center" border={false} src="https://files.readme.io/c8c2d28bd126c0fe040262cef85d07566c4737546bb1c5ae88cc52b0dd5d73ed-1_pc.png" />

<br />

**STEP 2.** **기타 페이지**에서 마우스 왼쪽 버튼을 클릭한 뒤, **새로운 페이지 추가하기**를 선택해 작성합니다.

<Image align="center" border={false} src="https://files.readme.io/e622bcae502bb04f0fa3ef8b6e413c2aa667aa83573d2cf0ea2ee689176bda82-_2025-04-21__5.19.00.png" />

**STEP 3.** 원하는 페이지명을 입력해 html 파일을 작성한 후, 아래의 코드를 html 에 추가하고 **디자인 페이지 저장**을 클릭합니다.

쇼룸 관련 라이브러리 설정은 별도의 개발 가이드 [링크](https://docs.sauce.im/docs/showroom-library-manual)를 참고해서 구현 가능합니다.

<Image align="center" alt="(ex :showroom.html)" border={false} caption="(ex :showroom.html)" src="https://files.readme.io/bcfcf6c52fbea4575c2875db15d1d64458283ef319f1d25ee8e39a3726cf542a-_2025-07-22__6.48.29.png" />

```html
{*** 쇼룸페이지 | proc/showroom.php ***}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script src="https://showroom.sauce.im/static/js/SauceShowroomLib.js"></script>
    <title>쇼룸</title>
</head>
<body>
    <div id="sauce-showroom"></div>
    <script>
        window.addEventListener('load', () => {
            window.sauceShowroom = {
                // 라이브 플레이어 이동 이벤트 정의
                // 이미 기타 페이지에 소스라이브 플레이어 세팅이 완료된 경우만 추가해주세요.
                sauceShowroomMoveSauceLivePlayer: (jsonStr) => {
                    let broadcastInfo;
                    try {
                        broadcastInfo = JSON.parse(jsonStr);
                    } catch (e) {
                        console.warn('해당 부분에서 에러가 발생하는 경우, 모비두 담당자에게 에러 정보와 함께 문의해 주세요.', e);
                        return;
                    }
                    try {
                        window.location.href = '/main/html.php?htmid=proc/saucelive.html&broadcastId=' + broadcastInfo.broadcastId;
                    } catch (e) {
                        console.warn('라이브 플레이어 처리 중 에러가 발생했습니다.', e);
                    }
                }
            };

            // 모비두에서 받은 partnerUniqueId 를 추가해주세요
            window.SauceShowroomLib.setInit({ partnerUniqueId: 'XX' });

            // 치환 코드 방식으로 고객 데이터를 확인 가능합니다.
            const memberId = '{=gSess.memId}';
            const nickName = '{=gSess.nickNm}';
            const name = '{=gSess.memNm}';
            const isSignedIn = memberId && memberId.length > 1;

            if (isSignedIn) {
                const userInfo = {
                    memberId: memberId,
                    nickname: nickName || name
                };
                window.SauceShowroomLib.setMemberObject(userInfo);
            }

            window.SauceShowroomLib.load({ elementId: 'sauce-showroom' });
        });
    </script>
</body>
</html>

```

**STEP4.** **화면 보기**를 클릭해 나타나는 실제 페이지의 주소를 복사합니다.

<Image align="center" border={false} src="https://files.readme.io/aac82b5bcc6041320d9adb2dd907536132459baa2a02272fca914fd148258792-2_.png" />

**STEP 5.** PC 상단 카테고리에 링크를 표기할 경우에는 **기타 페이지** > **[위젯] 레이어형 상단 카테고리**에 아래의 코드를 추가 후 **저장**합니다.

```
// 위에서 복사한 링크를 href 에서 추가해주세요
// 상단 카테고리에 표기될 문구를 추가해주세요
<li><a href='위에서 복사한 링크 URL'>표기할 단어</a></li>
```

<br />

<Image align="center" border={false} src="https://files.readme.io/eef73be88975b56ebb93d7b74d635e610cb7c8e64158b7eb655954de5131c2e3-_2025-04-21__5.44.19.png" />

**STEP 6.** 실제 메인 페이지에서 카테고리가 제대로 표기되는지 화면 보기를 클릭해 확인합니다.

<Image align="center" border={false} src="https://files.readme.io/d300fe6eb642810f3cc079e9b3910c32e00cd7d3ac61b2fa2823d34a5eae71f8-_2025-04-21__5.44.38.png" />

**STEP7.** 확인 완료 후, 복사해둔 스킨을 **사용** 상태로 변경하면 설정은 완료됩니다.

<br />

# Mobile Web

<br />

**STEP1.**  **관리자 로그인** > **모바일샵**에서 기존의 스킨에 영향이 가지 않도록 해당 스킨을 **복사**한 후, **작업 스킨으로 설정**해서 사용합니다.

> 📘 작업 중인 스킨은 상점별 작업 스킨 상태에서 WORK(기준몰)로 표시됩니다.

<br />

<Image align="center" border={false} src="https://files.readme.io/364255c781f256b824bf6150cbfa35beb981a3c1836567c2e8ed9dcbad97571e-_2025-04-21__5.59.55.png" />

**STEP 2.** **기타 페이지**에서 마우스 왼쪽 버튼을 클릭한 뒤, **새로운 페이지 추가하기**를 선택해 작성합니다.

<Image align="center" border={false} src="https://files.readme.io/af5df3745286d7e5d3766e9d8b91a8849e9d2045898b62feb306012cadad06c8-_2025-04-21__6.03.08.png" />

<br />

**STEP 3.** 원하는 페이지명을 입력해 html 파일을 작성한 후, 아래의 코드를 html 에 추가하고 **디자인 페이지 저장**을 클릭합니다.

쇼룸 관련 라이브러리 설정은 별도의 개발 가이드 [링크](https://docs.sauce.im/docs/showroom-library-manual)를 참고해서 구현 가능합니다.

<br />

<Image align="center" border={false} src="https://files.readme.io/582639014bb7640060e78a2f34606073f276103f117dec286418425f6e7e1e39-_2025-07-22__6.48.29.png" />

<br />

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script src="https://showroom.sauce.im/static/js/SauceShowroomLib.js"></script>
    <title>쇼룸</title>
</head>
<body>
    <div id="sauce-showroom"></div>
    <script>
        window.addEventListener('load', () => {
            window.sauceShowroom = {
                // 라이브 플레이어 이동 이벤트 정의
                // 이미 기타 페이지에 소스라이브 플레이어 세팅이 완료된 경우만 추가해주세요.
                sauceShowroomMoveSauceLivePlayer: (jsonStr) => {
                    let broadcastInfo;
                    try {
                        broadcastInfo = JSON.parse(jsonStr);
                    } catch (e) {
                        console.warn('해당 부분에서 에러가 발생하는 경우, 모비두 담당자에게 에러 정보와 함께 문의해 주세요.', e);
                        return;
                    }
                    try {
                        window.location.href = '/main/html.php?htmid=proc/saucelive.html&broadcastId=' + broadcastInfo.broadcastId;
                    } catch (e) {
                        console.warn('라이브 플레이어 처리 중 에러가 발생했습니다.', e);
                    }
                }
            };

            // 모비두에서 받은 partnerUniqueId 를 추가해주세요
            window.SauceShowroomLib.setInit({ partnerUniqueId: 'XX' });

            // 치환 코드 방식으로 고객 데이터를 확인 가능합니다.
            const memberId = '{=gSess.memId}';
            const nickName = '{=gSess.nickNm}';
            const name = '{=gSess.memNm}';
            const isSignedIn = memberId && memberId.length > 1;

            if (isSignedIn) {
                const userInfo = {
                    memberId: memberId,
                    nickname: nickName || name
                };
                window.SauceShowroomLib.setMemberObject(userInfo);
            }

            window.SauceShowroomLib.load({ elementId: 'sauce-showroom' });
        });
    </script>
</body>
</html>
```

<br />

**STEP 4.** **화면 보기**를 클릭해 나타나는 실제 페이지의 주소를 복사합니다.

<Image align="center" border={false} src="https://files.readme.io/8c58ef890352b8bf9f3c32a0dd1f64618c93ac11c58212b9939446c357bd159b-2__.png" />

<br />

**STEP 5.** 모바일 측면 카테고리에 링크를 표기할 경우에는 **기타 페이지** > **[위젯] 레이어형 상단 카테고리**에 아래의 코드를 추가 후 **저장**해주세요.

```
			<li><a href='복사된 링크 URL'>{=__('원하는 문구')}</li>
```

<br />

<Image align="center" border={false} src="https://files.readme.io/90fdebd342a22559c06b50029d763b6c1afcb3607bbc1f96cbea32d15e91939d-_2025-04-21__6.32.33.png" />

**STEP 6.** 실제 메인 페이지에서 카테고리가 제대로 표기되는지 화면 보기를 클릭해 확인합니다.

<Image align="center" border={false} src="https://files.readme.io/5774638150d2653e9e5e9cd25c9e7b1efde38e015a8b5f7a1f3f498cb57b9179-_2025-04-21__6.32.26.png" />

**STEP 7.** 확인 완료 후, 복사해둔 스킨을 **사용** 상태로 변경하면 설정은 완료됩니다.

<br />

<br />

# 더 많은 정보 보기

<Callout icon="➕" theme="default">
  ### 아래 타이틀을 클릭하고 더 많은 🔗연동 정보🔗를 확인해보세요.

  * [플레이어 연동](https://docs.sauce.im/docs/godomall-saucelive)
  * [앱 설치와 상품 연동](https://docs.sauce.im/docs/godomall-product)
  * [주문 연동](https://docs.sauce.im/docs/godomall-order)
  * [연동 시 상세 기능](https://docs.sauce.im/docs/godomall-easy-integration-guide)
  * [소스클립 연동](https://docs.sauce.im/docs/godomall-sauceclip)
</Callout>