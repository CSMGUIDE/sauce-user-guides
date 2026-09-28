---
title: 기본 사용법
excerpt: 이 페이지는 쇼룸 라이브러리를 사용하는 과정을 안내합니다.
deprecated: false
hidden: true
link:
  url: https://docs.sauce.im/docs/showroom-web-library-installation
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
쇼룸의 위치와 보여줄 콘텐츠를 직접 설정하여 웹 페이지에 설치합니다.

함수 별 페이로드의 정의는 [payload 정의](https://docs.sauce.im/docs/showroom-library-payload)를 참고해주세요.

***

## 전체 코드 예시

아래의 **\[1단계] 설정**과 **\[2단계] 콘텐츠 보여주기**가 모두 적용된 예시 코드입니다.<br />필요에 따라 주석을 제거하여 사용해 주세요.

## \[1단계] 설정

### 라이브러리 스크립트 설정

```html
<script type="text/javascript" src="https://showroom.sauce.im/static/js/SauceShowroomLib.js">
```

### 초기화

```html
<script> 
    window.SauceShowroomLib.setInit({ partnerUniqueId: '파트너ID를 여기에 입력해주세요.' });
</script>
```

### 테마 설정

호출하지 않는 경우, 기본 테마가 설정되므로, 커스텀 테마를 적용하고 싶으신 경우 설정해주세요.

```html
<script> 
    window.SauceShowroomLib.setThemeUniqueId('테마ID를 여기에 입력해주세요.');
</script>
```

### 최대 너비 설정

호출하지 않는 경우, 기본 너비가 설정되므로, 쇼룸이 보여질 최대 너비(px)를 직접 지정하고 싶으신 경우 설정해주세요.

```html
<script> 
    window.SauceShowroomLib.setMaxWidth(1024); // 쇼룸이 보여질 최대 너비(px)
</script>
```

### 멤버 토큰 설정

호출하는 경우, 플레이어로 진입 시, 설정한 JWT 토큰이 전달되고, 토큰이 유효한 경우 로그인됩니다.<br />라이브나 클립 관련 로그인 기능을 사용하고 싶으신 경우, **멤버 토큰 설정**이나 **간편 인증**을 사용해 주세요.

```html
<script> 
    window.SauceShowroomLib.setMemberToken('플레이어 진입 시 전달할 JWT 토큰을 여기에 입력해주세요.');
</script>
```

### 간편 인증

호출하는 경우 설정한 유저 정보로 JWT 토큰을 생성하고, 플레이어로 진입 시, 생성된 JWT 토큰이 전달되고, 토큰이 유효한 경우 로그인됩니다.<br />라이브나 클립 관련 로그인 기능을 사용하고 싶으신 경우, **멤버 토큰 설정**이나 **간편 인증**을 사용해 주세요.

```html
<script> 
    const userInfo = {
        age: '나이', // 나이, 10대: '10', 20대: '20', 30대: '30', ...
        gender: '성별', // 성별, 남자: 'm', 여자: 'w', 기타: 'e'
        memberId: '식별ID', // 유저 식별 ID
        nickname: '닉네임' // 닉네임
    };
    window.SauceShowroomLib.setMemberObject(userInfo);
</script>
```

## \[2단계] 콘텐츠 보여주기

### 전체 페이지 보여주기

```html
<script> 
    window.SauceShowroomLib.load({ elementId: '쇼룸을 보여줄 위치의 요소ID를 여기에 입력해주세요.' });
</script>
```

### 이미지 배너 보여주기

```html
<script> 
    window.SauceShowroomLib.loadImageBanner({ 
        bannerGroupId: '배너 그룹ID를 여기에 입력해주세요.', 
        elementId: '배너를 보여줄 위치의 요소ID를 여기에 입력해주세요.'
    });
</script>
```

### 띠 배너 보여주기

```html
<script> 
    window.SauceShowroomLib.loadStripBanner({ 
        bannerGroupId: '배너 그룹ID를 여기에 입력해주세요.', 
        elementId: '배너를 보여줄 위치의 요소ID를 여기에 입력해주세요.'
    });
</script>
```

### 라이브 배너 보여주기

```html
<script> 
    window.SauceShowroomLib.loadLiveBanner({ 
        bannerGroupId: '배너 그룹ID를 여기에 입력해주세요.', 
        elementId: '배너를 보여줄 위치의 요소ID를 여기에 입력해주세요.'
    });
</script>
```

### 최근 라이브 보여주기

```html
<script> 
    window.SauceShowroomLib.loadRecentLive({ elementId: '최근 라이브를 보여줄 위치의 요소ID를 여기에 입력해주세요.' });
</script>
```

### 예정된 라이브 보여주기

```html
<script> 
    window.SauceShowroomLib.loadScheduledLive({ elementId: '예정된 라이브를 보여줄 위치의 요소ID를 여기에 입력해주세요.' });
</script>
```

### 라이브 캘린더 보여주기

```html
<script> 
    window.SauceShowroomLib.loadLiveCalendar({ elementId: '라이브 캘린더를 보여줄 위치의 요소ID를 여기에 입력해주세요.' });
</script>
```

### VOD큐레이션 보여주기

```html
<script> 
    window.SauceShowroomLib.loadVodCuration({ 
        curationId: 'VOD큐레이션ID를 여기에 입력해주세요.', 
        elementId: 'VOD큐레이션을 보여줄 위치의 요소ID를 여기에 입력해주세요.'
    });
</script>
```

### CLIP큐레이션 보여주기

```html
<script> 
    window.SauceShowroomLib.loadClipCuration({ 
        curationId: 'CLIP큐레이션ID를 여기에 입력해주세요.', 
        elementId: 'CLIP큐레이션을 보여줄 위치의 요소ID를 여기에 입력해주세요.'
    });
</script>
```

### 검색 영역 보여주기

```html
<script> 
    window.SauceShowroomLib.loadSearchArea({ 
      elementId: '검색 영역을 보여줄 위치의 요소ID를 여기에 입력해주세요.',
      topElementId: '반응형 동작의 기준이 될 요소ID를 여기에 입력해주세요.'
    });
</script>
```
