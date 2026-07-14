---
title: 플레이어 플로팅 구현
excerpt: 아임웹 홈페이지 내 개별 페이지에 소스라이브 플레이어 플로팅 기능을 적용하는 방법을 안내합니다.
deprecated: false
hidden: true
metadata:
  robots: index
next:
  description: V1.0
---
이 가이드에서는 아임웹으로 구축된 파트너사 홈페이지 내 개별 페이지에 플레이어 플로팅 기능을 설정하는 방법을 안내합니다.

<Webbuildercommon />

<br />

# 전역 페이지에 플로팅 구현

<br />

**STEP 1.** **아임웹**에 로그인 합니다.

**STEP 2.** **관리**(어드민) > **설정** > **SEO (검색 엔진 최적화)** 를 클릭합니다.

<Image align="center" src="https://files.readme.io/a9dfb071d476e38ea938b887daa2bd6b01f69a690972bd651a011fcfb9bce76a-_2026-02-26__12.06.00.png" />

<br />

**STEP 3.** 하단의 **고급 설정**으로 이동하여 **공통 코드 삽입 ( Header Code 상단)** Header Code 상단 위치로 이동합니다.

**STEP 4.** 아래의 코드를 삽입하는 단계입니다. 아래 코드를  **Header Code 상단 가장 아래**에 추가해주세요.

<Callout icon="📘" theme="info">
  **EXCLUDED_PATHS 에 반드시 현재 사용하는 소스라이브 페이지 주소를 추가하여 제외 처리해야합니다.**
</Callout>

```html

<script type="text/javascript" defer id="sauce-live-lib" src="https://player.sauceflex.com/static/js/SauceLiveLib.js"></script>
<script>
  // 1. 실행을 제외할 특정 경로 배열 (소스라이브 페이지를 추가해주세요)
  const EXCLUDED_PATHS = ['/saucelive'];

  /**
   * 쿠키 설정 함수
   */
  function setSauceCookie(name, value, expiresSeconds) {
    if (value === undefined || value === 'undefined' || value === null) return;
    
    const expiresDate = new Date(Date.now() + expiresSeconds * 1000).toUTCString();
    document.cookie = `${name}=${value}; expires=${expiresDate}; path=/`;
  }

  /**
   * 쿠키 가져오기 함수
   */
  function getSauceCookie(name) {
    const cookieRow = document.cookie.split('; ').find(row => row.startsWith(name + '='));
    const value = cookieRow ? cookieRow.split('=')[1] : null;
    return value === 'undefined' ? null : value;
  }

  /**
   * 플로팅 확대 버튼 클릭 시 플레이어 연동된 페이지로 이동 
   */
  function sauceflexFloatingModeFullscreen() {
    const url = new URL(location.href);
    const broadcastId = url.searchParams.get('broadcastId') || getSauceCookie('saucelive_id');
    
    if (broadcastId) {
      window.location.href = `/saucelive?broadcastId=${broadcastId}`;
    }
  }

  /**
   * 플로팅 닫기 클릭 시 링크 이동 및 새로고침되어도 플로팅 동작하지 않음
   */
  function sauceflexFloatingModeExit() {
    setSauceCookie('saucelive_id', '', -10);
    const sauceLiveElement = document.getElementById('sauce_live');
    
    if (sauceLiveElement) {
      sauceLiveElement.remove();
    }
  }

  /**
   * 소스라이브 플로팅 실행
   */
  const initSauceFloatingPlayer = (broadcastId) => {
    if (!broadcastId || broadcastId === 'undefined') return;

    setSauceCookie('saucelive_id', broadcastId, 3600);
    const player= document.createElement('div')
    player.setAttribute('id','sauce_live')
    document.body.append(player)
    window.SauceLiveLib.setInit({ broadcastId });
    
    // 플로팅 버튼, 위치, 드래그 제한 영역, 사이즈 등 커스터마이징 가능
    window.SauceLiveLib.setFloatingType({ type: 'basic' });
    window.SauceLiveLib.load();
  };

  // ---------------------------------------------------------------------------
  // 메인 실행 로직
  // ---------------------------------------------------------------------------
  
  // 2. 현재 경로가 제외할 경로에 포함되는지 확인 (`startsWith`를 사용하여 하위 경로까지 차단)
  const currentPath = window.location.pathname;
  const isExcludedPath = EXCLUDED_PATHS.some(path => currentPath.startsWith(path));

  // 제외된 경로가 아닐 경우에만 소스라이브 스크립트 로드 및 초기화 진행
  if (!isExcludedPath) {
   const loadScript = () => {
    return new Promise((resolve, reject) => {
      const script = document.getElementById('sauce-live-lib');
      if (!script) {
        reject(new Error('SauceLive script tag not found.'));
        return;
      }
      script.onload = () => resolve(script);
      script.onerror = () => reject(new Error('Failed to load SauceLive script.'));
     });
   };
    
    loadScript()
      .then(() => {
        const url = new URL(location.href);
        const broadcastId = url.searchParams.get('broadcastId') || getSauceCookie('saucelive_id');
        initSauceFloatingPlayer(broadcastId);
      })
      .catch((error) => {
        console.error('[SauceLive] Error:', error);
      });
  }
</script>
```

<br />

**STEP 5.** 상품 상세 페이지 URL 뒤에 라이브ID 쿼리 ( ?broadcastId=XXX )를 추가하여 접속했을 때, 플레이어가 플로팅 형태로 노출되면 설정 완료입니다.

<br />

<br />