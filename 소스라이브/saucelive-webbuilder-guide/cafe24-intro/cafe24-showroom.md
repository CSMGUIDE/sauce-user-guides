---
title: 쇼룸 연동
excerpt: 카페24에 쇼룸을 설치해 라이브·VOD·클립 콘텐츠를 큐레이션별로 한 곳에 전시하는 방법을 안내합니다.
deprecated: false
hidden: true
link:
  new_tab: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: V1.0
---
**쇼룸**은 라이브, VOD, 클립 등의 콘텐츠를 큐레이션 별로 운영하고 한 곳에서 전시할 수 있는 기능을 제공합니다.

이 가이드를 통해 카페24로 구축된 파트너사 홈페이지에 **쇼룸**을 설치해 연동할 수 있습니다.

<Callout icon="📘" theme="info">
  ### 쇼룸 설치를 성공적으로 진행하기 위해서는,

  1. **소스라이브**나 **소스클립** 파트너 계약을 완료하고 [모비두 담당자](mailto:csm@mobidoo.co.kr)에게 파트너 계정을 발급 받아야 합니다.
  2. 계정 발급 후, 회원 연동과 스크립트 삽입을 통해 플레이어를 설치한 후 사용할 수 있습니다.
</Callout>

<br />

# 쇼룸 설치

## PC Web 연동

**STEP 1.** [카페24](https://www.cafe24.com/)에 **대표운영자**로 로그인합니다.


<Image src="https://files.readme.io/ebb5cc4-1_.png" align="center" width="300px" />


**STEP 2.** **디자인 (PC/모바일)** > **디자인 대시보드** > **디자인 보관함** > **PC탭**에서 쇼룸을 적용할 디자인을 선택 후 **복사**합니다. 이는 실제 운영 중인 페이지에 영향을 주지 않도록 하기 위함입니다.


<Image src="https://files.readme.io/32f050056f1ee7e6445eb7df89488ff9bfcd135042143bf7c03151b753ab981f-_.png" align="center" />


**STEP 3.** 복사된 디자인의 **디자인 편집** 버튼을 클릭해 **스마트 디자인 Easy** 화면으로 이동합니다.


<Image src="https://files.readme.io/782598a832702d6e524523c2a7f0d7bca57a62153edfe4002b2453926851b425-_.png" align="center" />


**STEP 4.** 하단의 **HTML 수정**을 클릭해 **스마트 디자인** 화면으로 이동합니다.


<Image src="https://files.readme.io/69af56702232bb2217bcc5e7667ca2141b4e1bc7c3fc65b4fd8c8cf420035c4c-_.png" align="center" />


**STEP 5.** 왼쪽 하단 **폴더추가** 버튼을 클릭해 노출된 팝업 화면에서 폴더명 항목에 **showroom**를 입력 후 **저장**을 클릭합니다. 해당 폴더가 추가된 것을 확인할 수 있습니다.


<Image src="https://files.readme.io/05fdbd871328419d56c30dc304c7bd8eb0995e7ed7bb6c1a0fbfe61311e8062d-showroom-folder.png" align="center" />


**STEP 6.** 왼쪽 하단 **화면추가** 버튼을 클릭해 노출된 팝업 화면에서 앞에서 추가한 **showroom** 폴더를 클릭합니다. **저장 경로**는 **showroom**로 지정되고, **파일명** 항목에는 **index.html**를 입력 후 **저장**을 클릭합니다.


<Image src="https://files.readme.io/de6cebb40413dd1b3231ee869382f92ea2b00115db6566568f718b9892140910-showroom-file.png" align="center" />


**STEP 7.** 앞서 추가한 **index.html** 에 아래 코드를 붙여 넣고 상단의 **저장**을 클릭 후 쇼룸 페이지를 직접 추가합니다.

<Callout icon="📘" theme="info">
  아래 코드는 간편인증을 하여 전체 페이지를 보여주는 예시 코드입니다.

  더 구체적인 설정을 하고 싶으신 경우, [쇼룸 기본 사용법](https://docs.sauce.im/docs/showroom-library-manual) 가이드를 참고해 주세요.
</Callout>

```html
<!--@layout(/layout/basic/layout.html)-->
<div id='sauce-showroom'></div>
<script src="https://showroom.sauce.im/static/js/SauceShowroomLib.js"></script></script>

<!-- 쇼룸 이벤트 설정 -->
<script>
    window.sauceShowroom = {
        // 라이브 플레이어 이동 시 이벤트
        sauceShowroomMoveSauceLivePlayer: (jsonStr) => {
            let broadcastInfo;
        
            try {
                broadcastInfo = JSON.parse(jsonStr);
            } catch (e) {
                console.warn('해당 부분에서 에러가 발생하는 경우, 모비두 담당자에게 에러 정보와 함께 문의해 주세요.', e);
                return;
            }
            try {
              	// 라이브 플레이어가 임베딩된 페이지 이동
                window.location.href = `/saucelive/saucelive.html?broadcastId=${broadcastInfo.broadcastId}`
            } catch (e) {
                console.warn('라이브 플레이어 처리 중 에러가 발생했습니다.', e);
            }
        },
       // 배너(라이브 / 이미지 / 스트립) 클릭 시 이벤트
        sauceShowroomMoveBanner: (jsonStr) => {
            let bannerInfo;

            try {
                bannerInfo = JSON.parse(jsonStr);
            } catch (e) {
                console.warn('해당 부분에서 에러가 발생하는 경우, 모비두 담당자에게 에러 정보와 함께 문의해 주세요.', e);
                return;
            }

            if (!bannerInfo) return;

            try {
                // 라이브 배너: linkUrl에서 broadcastId를 꺼내 라이브 플레이어 임베딩 페이지로 이동
                if (bannerInfo.bannerTypeCode === 'LIVE') {
                    const getBroadcastIdFromLinkUrl = (linkUrl) => {
        		if (!linkUrl) return '';

                        try {
                            return new URL(linkUrl).pathname.split('/').filter(Boolean).pop() || '';
                        } catch (e) {
                            console.warn('배너 linkUrl 해석 중 에러가 발생했습니다.', e);
                            return '';
                        }
                    };

                    const broadcastId = getBroadcastIdFromLinkUrl(bannerInfo.linkUrl);

	            if (!broadcastId) {
            			console.warn('broadcastId를 확인할 수 없어 라이브 플레이어로 이동하지 못했습니다.');
            			return;
        	    }

        	    window.location.href = `/saucelive/saucelive.html?broadcastId=${broadcastId}`;
                    return;
                }

                // 이미지 / 스트립 배너: 관리자에서 설정한 링크로 이동 (쇼룸 기본 동작과 동일)
                if (bannerInfo.linkTypeCode === 'NONE' || !bannerInfo.linkUrl) return;

                if (bannerInfo.linkUrlTargetTypeCode === 'BLANK') {
                    window.open(bannerInfo.linkUrl);
                    return;
                }

                window.location.href = bannerInfo.linkUrl;
            } catch (e) {
                console.warn('배너 이동 처리 중 에러가 발생했습니다.', e);
            }
        },
    }
</script>

<!-- 쇼룸 초기화 -->
<script>
    window.addEventListener("load", async () => {
        // 초기화
        window.SauceShowroomLib.setInit({ partnerUniqueId: '파트너ID를 여기에 입력해주세요.' });
        
        // 테마 설정 (호출하지 않는 경우 기본 테마가 설정되므로, 커스텀 테마를 적용하고 싶으신 경우 설정해주세요.)
        // const themeId = '테마ID를 여기에 입력해주세요.';
        // window.SauceShowroomLib.setThemeUniqueId(themeId);
        
        // 간편인증 (멤버토큰 생성 및 설정 기능, 소스라이브 플레이어 진입 시, 해당 정보로 생성한 토큰 정보가 유효한 경우 로그인됩니다.)
        try {
            // cafe24에 현재 고객이 로그인되어 있는지 확인할 수 있는 공개API를 사용합니다.      
            const cafe24UserInfoResponse = await fetch(
                `${window.location.origin}/exec/front/manage/async?module=member&path_role=ETC&EC_MOBILE=false`,
                { 
                    method: 'GET', 
                    headers: { 
                        accept: 'application/json' 
                    }
                }
            );
            const userInfo = await cafe24UserInfoResponse.json(); 
            const memberData = userInfo.member.memberData;
            const isSignedIn = memberData.id && memberData.id.length > 1;
            
            if (isSignedIn) {
                const userInfo = {
                    memberId: memberData.id,
                    nickname: memberData.nick || memberData.name
                };
                window.SauceShowroomLib.setMemberObject(userInfo);
            }
        } catch (e) {
        	console.error('간편 인증에 실패했습니다.', e)
        }

        // 전체 페이지 보여주기
        window.SauceShowroomLib.load({ elementId: 'sauce-showroom' });
    });
</script>
```

**STEP 8.** 코드를 적용한 디자인을 대표 디자인으로 설정합니다.


<Image src="https://files.readme.io/2ed32eb7a9e66f14bcb1ed66ea6496205da9860e57b2fa29994510de5138e0ed-24_2_2.png" align="center" />


PC Web 모드에서 쇼룸 연동 작업이 완료되었습니다.

<br />

## 모바일 연동

**STEP 1.** [카페24](https://www.cafe24.com/)에 **대표운영자**로 로그인합니다.


<Image src="https://files.readme.io/ebb5cc4-1_.png" align="center" width="300px" />


**STEP 2.** **디자인 (PC/모바일)** > **디자인 대시보드** > **디자인 보관함** > **모바일 탭**에서 쇼룸을 적용할 디자인을 선택 후 **복사**합니다. 이는 실제 운영 중인 페이지에 영향을 주지 않도록 하기 위함입니다.


<Image src="https://files.readme.io/32f050056f1ee7e6445eb7df89488ff9bfcd135042143bf7c03151b753ab981f-_.png" align="center" />


**STEP 3.** 복사한 디자인의 **디자인 편집** 버튼을 클릭해 **스마트 디자인** 화면으로 이동합니다.


<Image src="https://files.readme.io/dc98cc9314ddd380bd16f5acfb33827e9790ba86a3883d3afde97ae193091f58-24_2.png" align="center" />


<br />

**STEP 4.** 왼쪽 하단 **폴더추가** 버튼을 클릭해 노출된 팝업 화면에서 폴더명 항목에 **showroom**를 입력 후 **저장**을 클릭합니다. 해당 폴더가 추가된 것을 확인할 수 있습니다.


<Image src="https://files.readme.io/64991796cf60d361e26ebccc6449f959a1b64922f068875fa73cfdbfb80da500-showroom-folder-mobile.png" align="center" />


**STEP 5.** 왼쪽 하단 **화면추가** 버튼을 클릭해 노출된 팝업 화면에서 앞에서 추가한 **showroom** 폴더를 클릭합니다. **저장 경로**는 **showroom**으로 지정되고, **파일명** 항목에는 **index.html**를 입력 후 **저장**을 클릭합니다.


<Image src="https://files.readme.io/85c41e1d9cda202c7d0b0839d35151a8b86039e9e518de56cf13de04abbf1653-showroom-file-mobile.png" align="center" />


**STEP 6.** 앞서 추가한 **index.html** 에 아래 코드를 붙여 넣고 상단의 **저장**을 클릭 후 쇼룸 페이지를 직접 추가합니다.

<Callout icon="📘" theme="info">
  아래 코드는 간편인증을 하여 전체 페이지를 보여주는 예시 코드입니다.

  더 구체적인 설정을 하고 싶으신 경우, [쇼룸 기본 사용법](https://docs.sauce.im/docs/showroom-library-manual) 가이드를 참고해 주세요.
</Callout>

```html
<!--@layout(/layout/basic/layout.html)-->
<div id='sauce-showroom'></div>
<script src="https://showroom.sauce.im/static/js/SauceShowroomLib.js"></script></script>

<!-- 쇼룸 이벤트 설정 -->
<script>
    window.sauceShowroom = {
      	// 라이브 플레이어 이동 시 이벤트
        sauceShowroomMoveSauceLivePlayer: (jsonStr) => {
            let broadcastInfo;
        
            try {
                broadcastInfo = JSON.parse(jsonStr);
            } catch (e) {
                console.warn('해당 부분에서 에러가 발생하는 경우, 모비두 담당자에게 에러 정보와 함께 문의해 주세요.', e);
                return;
            }
            try {
              	// 라이브 플레이어가 임베딩된 페이지 이동
                window.location.href = `/saucelive/saucelive.html?broadcastId=${broadcastInfo.broadcastId}`
            } catch (e) {
                console.warn('라이브 플레이어 처리 중 에러가 발생했습니다.', e);
            }
        },
	// 배너(라이브 / 이미지 / 스트립) 클릭 시 이벤트
        sauceShowroomMoveBanner: (jsonStr) => {
            let bannerInfo;

            try {
                bannerInfo = JSON.parse(jsonStr);
            } catch (e) {
                console.warn('해당 부분에서 에러가 발생하는 경우, 모비두 담당자에게 에러 정보와 함께 문의해 주세요.', e);
                return;
            }

            if (!bannerInfo) return;

            try {
                // 라이브 배너: linkUrl에서 broadcastId를 꺼내 라이브 플레이어 임베딩 페이지로 이동
                if (bannerInfo.bannerTypeCode === 'LIVE') {
                    const getBroadcastIdFromLinkUrl = (linkUrl) => {
        		if (!linkUrl) return '';

                        try {
                            return new URL(linkUrl).pathname.split('/').filter(Boolean).pop() || '';
                        } catch (e) {
                            console.warn('배너 linkUrl 해석 중 에러가 발생했습니다.', e);
                            return '';
                        }
                    };

                    const broadcastId = getBroadcastIdFromLinkUrl(bannerInfo.linkUrl);

		     if (!broadcastId) {
            	         console.warn('broadcastId를 확인할 수 없어 라이브 플레이어로 이동하지 못했습니다.');
            		 return;
        	     }

        	    window.location.href = `/saucelive/saucelive.html?broadcastId=${broadcastId}`;
                    return;
                }

                // 이미지 / 스트립 배너: 관리자에서 설정한 링크로 이동 (쇼룸 기본 동작과 동일)
                if (bannerInfo.linkTypeCode === 'NONE' || !bannerInfo.linkUrl) return;

                if (bannerInfo.linkUrlTargetTypeCode === 'BLANK') {
                    window.open(bannerInfo.linkUrl);
                    return;
                }

                window.location.href = bannerInfo.linkUrl;
            } catch (e) {
                console.warn('배너 이동 처리 중 에러가 발생했습니다.', e);
            }
        },
    }
</script>

<!-- 쇼룸 초기화 -->
<script>
    window.addEventListener("load", async () => {      
        // 초기화
        window.SauceShowroomLib.setInit({ partnerUniqueId: '파트너ID를 여기에 입력해주세요.' });
        
        // 테마 설정 (호출하지 않는 경우 기본 테마가 설정되므로, 커스텀 테마를 적용하고 싶으신 경우 설정해주세요.)
        // const themeId = '테마ID를 여기에 입력해주세요.';
        // window.SauceShowroomLib.setThemeUniqueId(themeId);
        
        // 간편인증 (멤버토큰 생성 및 설정 기능, 소스라이브 플레이어 진입 시, 해당 정보로 생성한 토큰 정보가 유효한 경우 로그인됩니다.)
        try {
            // cafe24에 현재 고객이 로그인되어 있는지 확인할 수 있는 공개API를 사용합니다.      
            const cafe24UserInfoResponse = await fetch(
                `${window.location.origin}/exec/front/manage/async?module=member&path_role=ETC&EC_MOBILE=false`,
                { 
                    method: 'GET', 
                    headers: { 
                        accept: 'application/json' 
                    }
                }
            );
            const userInfo = await cafe24UserInfoResponse.json(); 
            const memberData = userInfo.member.memberData;
            const isSignedIn = memberData.id && memberData.id.length > 1;
            
            if (isSignedIn) {
                const userInfo = {
                    memberId: memberData.id,
                    nickname: memberData.nick || memberData.name
                };
                window.SauceShowroomLib.setMemberObject(userInfo);
            }
        } catch (e) {
        	console.error('간편 인증에 실패했습니다.', e)
        }

        // 전체 페이지 보여주기
        window.SauceShowroomLib.load({ elementId: 'sauce-showroom' });
    });
</script>
```

**STEP 7.** 코드를 적용한 디자인을 대표 디자인으로 설정합니다.


<Image src="https://files.readme.io/2ed32eb7a9e66f14bcb1ed66ea6496205da9860e57b2fa29994510de5138e0ed-24_2_2.png" align="center" />


모바일 모드에서의 쇼룸 연동 작업이 완료되었습니다.

<br />

***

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
