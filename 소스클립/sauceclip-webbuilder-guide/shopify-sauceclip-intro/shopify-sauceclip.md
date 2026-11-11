---
title: 소스클립 플레이어 연동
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
이 가이드에서는 **쇼피파이(Shopify)**&#xB85C; 구축된 파트너사 홈페이지에 **소스클립 플레이어**를 설치하고, 회원 연동 하는 과정을 안내합니다.

이미 쇼피파이를 사용 중이라면, 간단한 코드 삽입으로 **소스클립 플레이어**를 설치하고 숏폼 콘텐츠를 노출할 수 있습니다.

<br />

## PC Web과 모바일 연동 (기본 플레이어 페이지 연동 )

**STEP 1.** [쇼피파이(Shopify) 사이트](https://accounts.shopify.com/lookup)에 로그인합니다.

<Image align="center" className="border" border={true} src="https://files.readme.io/fe41ffd96f659cd337f7bb25edb872bdbdd9137f3f4f8dd04aa74b0694fa55e5-image.png" />

<br />

**STEP 2.** **온라인 스토어** > **테마**를 선택합니다. 

**STEP 3.** 현재 테마에서 **더보기** 아이콘(···)을 클릭한 뒤 **복제**를 선택합니다. 

복제된 테마에서 다시  **더보기** 아이콘(···)을 클릭하고 **코드 편집**을 클릭합니다.

<Image align="center" src="https://files.readme.io/8430769b332ff55cb3162b1d888fc53e5872e4730406078a9bdf5ff0d4f5d093-_2025-05-12__7.23.54.png" />

**STEP 4.** 코드 편집 화면이 열리면 **+ 새 템플릿 추가** 버튼을 클릭합니다. 이후, 아래와 같이 page.XXX.liquid 형태로 파일 이름을 작성하고 **완료**를 클릭합니다.

<Image align="center" src="https://files.readme.io/abaee286889ea129b0e009906f5efcb92c05cf3fe456d8ee82d3a61cc1f14667-_2025-05-12__7.27.17.png" />

**STEP 5.** 위에 만든 템플릿에 아래 코드를 입력한 뒤 **저장**합니다.

라이브러리 사용 방식에 대해서는 [소스클립 라이브러리 사용법](https://docs.sauce.im/docs/sauceclip-library)을 참고해 주세요.

```
{% layout none %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=0"
    />
    <script defer src="https://stage.player.sauceclip.com/static/js/SauceClipPlayerLib.js"></script>
</head>
<body>
     <div id="sauce"></div>
</body>
<script>
    window.addEventListener('load',()=>{
       // partnerUniqueId 는 모비두 담당자에게 받은 파트너 계정입니다.
       // clipId 는 어드민에서 클립업로드이후 확인가능합니다.
       const partnerUniqueId=''
       const clipId=''
       const elementId='sauce'
       window.SauceClipPlayerLib.setInit({
         partnerUniqueId:partnerUniqueId, 
         clipId:clipId,
         elementId:elementId
       })
       window.SauceClipPlayerLib.load()
      })
</script>
</html>
```

<br />

**STEP 6.** 온라인 스토어 메인으로 돌아가 **페이지** > 화면 우측 상단의 **페이지 추가** 버튼을 클릭한 뒤, 페이지 제목을 입력합니다. 

이후, 위에서 저장한 파일 이름과 같은 **템플릿**을 지정합니다. 이후 링크에 문제가 없다면 다시 테마 목록으로 돌아가 **게시**를 클릭합니다.

<Image align="center" src="https://files.readme.io/a5554886ea26e8951f45fc1ed2c61bdb1fa39ecfa612b9f71730137f249a5add-_.png" />

<Image align="center" src="https://files.readme.io/a81878af77c246e0fdedc01e09ff98a993e31189dd96927f4c2ecd3df104e948-_.png" />

<br />

**STEP 7.** **콘텐츠** > **main (주 메뉴)** > **메뉴 항목 추가**를 클릭해 클립 콘텐츠를 노출할 메뉴 항목의 **레이블**과 **링크**를 입력한 뒤 **저장**합니다.

<Image align="center" src="https://files.readme.io/816a7ebc3164773c9a207e7660d89d557b5c4a1ce33c6450aaa54df033d686bb-_.png" />

**STEP 8.**  테마 목록에서 설정한 테마의 **사용자 지정** 버튼을 클릭합니다. 

이후 아래와 같이 원하는 섹션(**머리글** 혹은 별도의 **섹션 추가**)을 클릭해 아래와 같은 방식으로 main (주 메뉴)에 메뉴 항목을 추가해 (클립 콘텐츠) 페이지를 표기 할 수 있습니다. 

<br />

<Image align="center" src="https://files.readme.io/3d4cf699fbe76c45abdb5537c2e3afaaf0410d8110a16af189c17bb042ffa15a-_2.png" />

<br />

**STEP 9.**&#xBAA8;든 설정이 완료되었다면 홈페이지 링크에서 클립 영상이 노출되는지 확인합니다. 만약 지정된 클립 영상이 노출되지 않는다면, **소스 어드민** > **CLIP** > **클립 상세 화면**에서 클립의 상태를 **공개**로 설정해주세요.

<br />

## 개별 커스텀 기능 사용하기

**STEP 1.**&#xBAA8;든 설정이 완료되고 별도 개별 기능에 대한 세팅 설정이 필요할 경우 아래 방식의 적용이 필요합니다.

설정시의 함수 세팅의 값 확인은 [payload 정의](https://docs.sauce.im/docs/sauceclip-payload-guide)를 확인해주세요.

**STEP 2.** 위의 페이지 작성에서 code 작성시 쓴 코드에 아래의 예시를 참고하여 함수를 선언시 기본 동작이 취소되고 아래의 함수가 실행됩니다. (sauceclipEnter 제외)

```
{% layout none %}
<!DOCTYPE html>
....
<script>
function sauceclipEnter() {
  // 클립 진입 시 호출됩니다.
  // payload: 없음 (void)
  console.log('sauceclipEnter 호출됨');
}

function sauceclipMoveExit() {
  // 클립 나가기 클릭 시 호출됩니다.
  // payload: 없음 (void)
  console.log('sauceclipMoveExit 호출됨');
}

function sauceclipMoveProduct(payload) {
  // 상품 프리뷰 또는 상품 클릭 시 호출됩니다.
  // payload:
  // - clipIdx: 클립 아이디 정보 (string)
  // - externalProductId: 외부 상품 코드 (string)
  // - linkUrl: 상품 링크 (string)
  // - productId: 상품 고유 ID (number)
  console.log('sauceclipMoveProduct 호출됨', payload);
}

function sauceclipAddCart(payload) {
  // 장바구니 담기 클릭 시 호출됩니다.
  // payload:
  // - clipIdx: 클립 아이디 정보 (string)
  // - optionCode: 상품 옵션 코드 (string)
  // - price: 상품 가격 (string)
  // - productCode: 상품 코드 (string)
  // - productId: 상품 고유 ID (number)
  // - productImg: 상품 이미지 링크 (string)
  // - productName: 상품명 (string)
  console.log('sauceclipAddCart 호출됨', payload);
}

function sauceclipMoveCart() {
  // 장바구니 페이지 이동 클릭 시 호출됩니다.
  // payload: 없음 (void)
  console.log('sauceclipMoveCart 호출됨');
}

function sauceclipOnShare(payload) {
  // 공유하기 클릭 시 호출됩니다.
  // payload:
  // - clipId: 클립 ID (string)
  // - curationId: 큐레이션 ID (string)
  // - linkUrl: 공유 링크 (string)
  // - partnerId: 파트너 ID (string)
  // - tags: 클립 태그 목록 (string[])
  // - thumbnailUrl: 클립 이미지 링크 (string)
  // - title: 클립 타이틀 (string)
  console.log('sauceclipOnShare 호출됨', payload);
}

function sauceclipPlayerError(payload) {
  // 에러 발생 시 호출됩니다.
  // payload:
  // - errorCode: 에러 코드 (string)
  // - errorDetails: 에러 상세 내용 (string)
  // - errorType: 에러 타입 ('api' 등) (string)
  console.log('sauceclipPlayerError 호출됨', payload);
}

function sauceclipTogglePlay() {
  // 플로팅 상태에서 정지/재생 클릭 시 호출됩니다.
  // 일반적인 iframe에는 사용되지 않으며, 웹뷰에서 사용됩니다.
  // payload: 없음 (void)
  console.log('sauceclipTogglePlay 호출됨');
}


 window.addEventListener('load',()=>{
    ...
</script>
</html>
```
