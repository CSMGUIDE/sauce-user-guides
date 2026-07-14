---
title: Android
deprecated: false
hidden: true
metadata:
  robots: index
---
<HTMLBlock>{`
<style>
  /* [LIBRARY] Sauce Design System ---------------------------------- */
  :root {
    --sauce-orange: #FF5F00;
    --sauce-light-orange: #fff5eb;
    --border-gray: #e2e8f0;
    --text-main: #1e293b;
    --text-sub: #64748b;
    --bg-light: #f8fafc;
    --spec-bg: #eff6ff;
    --spec-border: #dbeafe;
    --spec-text: #1e40af;
  }

  .guide-map-wrapper { max-width: 900px; margin: 40px auto; font-family: 'Pretendard', sans-serif; color: var(--text-main); }
  .map-header { font-size: 1.4rem; font-weight: 800; margin-bottom: 24px; display: flex; align-items: center; gap: 12px; }
  
  /* SDK Selector Area (No-JS Anchor) */
  .sdk-selector { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin-bottom: 60px; }
  .sdk-option { 
    padding: 20px; border: 2px solid var(--border-gray); border-radius: 16px; 
    text-align: center; text-decoration: none !important; transition: all 0.2s; background: #fff; color: inherit;
  }
  .sdk-option:hover { border-color: var(--sauce-orange); background: var(--sauce-light-orange); transform: translateY(-2px); }
  .sdk-option-name { display: block; font-size: 1.05rem; font-weight: 900; margin-bottom: 4px; color: var(--text-main); }
  .sdk-option-desc { font-size: 0.85rem; color: var(--text-sub); font-weight: 500; line-height: 1.4; }

  /* Path Heading */
  .path-heading { 
    font-size: 1.25rem; font-weight: 900; padding: 10px 0; margin: 60px 0 20px 0;
    border-bottom: 2px solid var(--sauce-orange); display: inline-block;
  }

  /* Step Cards (Always Flex in No-JS) */
  .step-card { display: flex; align-items: flex-start; gap: 20px; padding: 24px; margin-bottom: 16px; background: #fff; border: 1px solid var(--border-gray); border-radius: 20px; }
  .step-num-circle { flex-shrink: 0; width: 36px; height: 36px; border: 2px solid var(--sauce-orange); border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: 800; color: var(--sauce-orange); }
  .step-info { flex: 1; }
  .step-name { font-size: 1.1rem; font-weight: 700; margin-bottom: 6px; display: block; }
  .step-summary { font-size: 0.9rem; color: var(--text-sub); line-height: 1.6; margin-bottom: 12px; }
  
  /* Tags & Buttons */
  .tag-container { display: flex; flex-wrap: wrap; gap: 6px; }
  .sauce-tag { display: inline-flex; align-items: center; font-size: 12px; background: #f1f5f9; padding: 5px 12px; border-radius: 6px; border: 1px solid var(--border-gray); font-weight: 600; text-decoration: none; color: inherit; transition: 0.2s; }
  .sauce-tag:hover { background: var(--sauce-orange); color: #fff; border-color: var(--sauce-orange); }
  .spec-tag { font-size: 11px; background: var(--spec-bg); padding: 4px 10px; border-radius: 6px; color: var(--spec-text); border: 1px solid var(--spec-border); font-weight: 700; margin-bottom: 4px; }

/* 하위 그룹화를 위한 추가 스타일 */
  .solution-group {
    margin-top: 15px;
    padding-top: 15px;
    border-top: 1px dashed var(--border-gray);
  }
  .solution-group:first-child { border-top: none; margin-top: 0; padding-top: 0; }
  
  .solution-title {
    display: block;
    font-size: 0.9rem;
    font-weight: 800;
    color: var(--text-main);
    margin-bottom: 8px;
  }

</style>

<div class="guide-map-wrapper">
  <div class="map-header">
    <svg width="24" height="24" viewBox="0 0 24 24" fill="var(--sauce-orange)"><path d="M12 2L4.5 20.29l.71.71L12 18l6.79 3 .71-.71L12 2z"/></svg>
    Android SDK 연동 퀵가이드 ⚡
  </div>

  <div class="sdk-selector">
    <a href="#unified-path" class="sdk-option">
      <span class="sdk-option-name">통합 SDK</span>
      <span class="sdk-option-desc">소스라이브, 소스클립, 쇼룸 기능을 하나의 SDK로 연동</span>
    </a>
    <a href="#link-path" class="sdk-option">
      <span class="sdk-option-name">소스링크 SDK</span>
      <span class="sdk-option-desc">소스링크를 사용하며 발생하는 성과를 트래킹</span>
    </a>
    <a href="#webview-path" class="sdk-option">
      <span class="sdk-option-name">웹뷰 연동</span>
      <span class="sdk-option-desc">네이티브 WebView를 활용하여 소스라이브, 소스클립, 쇼룸을 연동</span>
    </a>
  </div>

  <div id="unified-path">
    <div class="path-heading">📦 통합 SDK 연동</div>
    
    <div class="step-card">
      <div class="step-num-circle">1</div>
      <div class="step-info">
        <span class="step-name">요구 사양 확인</span>
        <p class="step-summary">선택한 연동 방식에 맞는 최소 OS 버전 및 조건을 확인합니다.</p>
        <div class="tag-container">
          <span class="spec-tag">minSdkVersion: 26 이상</span>
          <span class="spec-tag">compileSdkVersion: 34 이상 권장</span>
          <span class="spec-tag">targetSdkVersion: 고객사 정책에 따라 설정</span>
        </div>
      </div>
    </div>

    <div class="step-card">
      <div class="step-num-circle">2</div>
      <div class="step-info">
        <span class="step-name">SDK 설치</span>
        <p class="step-summary">SDK를 설치합니다.</p>
        <div class="tag-container">
          <a href="https://docs.sauce.im/docs/android-unified-sdk-install" class="sauce-tag">통합 SDK 설치 가이드</a>
        </div>
      </div>
    </div>

    <div class="step-card">
      <div class="step-num-circle">3</div>
      <div class="step-info">
        <span class="step-name">초기화</span>
        <p class="step-summary">SDK 사용을 위해 앱 시작 시점에 파트너 토큰을 설정하여 초기화합니다.</p>
        <div class="tag-container">
          <a href="https://docs.sauce.im/docs/android-unified-sdk-install#android-sdk-%EC%B4%88%EA%B8%B0%ED%99%94%ED%95%98%EA%B8%B0" class="sauce-tag">SauceClient.init()</a>
        </div>
      </div>
    </div>

    <div class="step-card">
      <div class="step-num-circle">4</div>
      <div class="step-info">
        <span class="step-name">솔루션 연동</span>
        <p class="step-summary">상세 기능을 호출하여 연동을 완료합니다.</p>
        <div class="tag-container">
          <a href="https://docs.sauce.im/docs/android-unified-sdk-saucelive" class="sauce-tag">소스라이브</a>
          <a href="https://docs.sauce.im/docs/android-unified-sdk-sauceclip" class="sauce-tag">소스클립</a>
          <a href="https://docs.sauce.im/docs/android-unified-sdk-showroom" class="sauce-tag">쇼룸</a>
        </div>
      </div>
    </div>
  </div>

  <div id="link-path">
    <div class="path-heading">🔗 소스링크 SDK 연동</div>
    
    <div class="step-card">
      <div class="step-num-circle">1</div>
      <div class="step-info">
        <span class="step-name">요구 사양 확인</span>
        <p class="step-summary">선택한 연동 방식에 맞는 최소 OS 버전 및 조건을 확인합니다.</p>
        <div class="tag-container">
          <span class="spec-tag">minSdkVersion: 21 이상</span>
          <span class="spec-tag">compileSdkVersion: 34 이상 권장</span>
          <span class="spec-tag">targetSdkVersion: 고객사 정책에 따라 설정</span>
        </div>
      </div>
    </div>

    <div class="step-card">
      <div class="step-num-circle">2</div>
      <div class="step-info">
        <span class="step-name">SDK 설치</span>
        <p class="step-summary">SDK를 설치합니다.</p>
        <div class="tag-container">
          <a href="https://docs.sauce.im/docs/android-saucelink-sdk-install" class="sauce-tag">소스링크 SDK 설치 가이드</a>
        </div>
      </div>
    </div>

    <div class="step-card">
      <div class="step-num-circle">3</div>
      <div class="step-info">
        <span class="step-name">초기화</span>
        <p class="step-summary">SDK 사용을 위해 앱 시작 시점에 파트너 ID와 SDK 토큰을 설정하여 초기화합니다.</p>
        <div class="tag-container">
          <a href="https://docs.sauce.im/docs/android-saucelink-sdk-install#android-sdk-%EC%B4%88%EA%B8%B0%ED%99%94%ED%95%98%EA%B8%B0" class="sauce-tag">SauceLinkTracking.init()</a>
        </div>
      </div>
    </div>

    <div class="step-card">
      <div class="step-num-circle">4</div>
      <div class="step-info">
        <span class="step-name">솔루션 연동</span>
        <p class="step-summary">각 서비스별 상세 기능을 호출하여 연동을 완료합니다.</p>
        <div class="tag-container">
          <a href="https://docs.sauce.im/docs/android-saucelink-sdk-datasync" class="sauce-tag">데이터 적재 가이드</a>
        </div>
      </div>
    </div>
  </div>

<div id="webview-path">
    <div class="path-heading">🌐 웹뷰 연동</div>
    
    <div class="step-card">
      <div class="step-num-circle">1</div>
      <div class="step-info">
        <span class="step-name">요구 사양 확인</span>
        <p class="step-summary">선택한 연동 방식에 맞는 최소 OS 버전 및 조건을 확인합니다.</p>
        <div class="tag-container">
          <span class="spec-tag">별도의 요구 사양 없음 (Android 네이티브 WebView 기반)</span>
        </div>
      </div>
    </div>

<div class="step-card">
    <div class="step-num-circle">2</div>
    <div class="step-info">
      <span class="step-name">솔루션별 기능 연동</span>
      <p class="step-summary">연동할 솔루션을 선택하고 기본 로드부터 주요 부가 기능까지 순차적으로 구현합니다.</p>

      <div class="solution-group">
        <span class="solution-title">소스라이브</span>
        <div class="tag-container">
          <a href="https://docs.sauce.im/docs/android-webview-sdk-saucelive#4-%EC%97%B0%EB%8F%99-%EB%B0%A9%EC%8B%9D%EB%B3%84-%EB%A1%9C%EB%93%9C-%EA%B5%AC%ED%98%84" class="sauce-tag">기본 로드</a> <a href="https://docs.sauce.im/docs/android-webview-sdk-saucelive#5-javascript-%EB%B8%8C%EB%A6%BF%EC%A7%80-%EC%97%B0%EB%8F%99-bridge-integration" class="sauce-tag">브릿지 연동</a> <a href="https://docs.sauce.im/docs/android-webview-sdk-saucelive#6-%EC%95%88%EB%93%9C%EB%A1%9C%EC%9D%B4%EB%93%9C-pippicture-in-picture-%EB%AA%A8%EB%93%9C-%EA%B5%AC%ED%98%84-%EB%B0%A9%EB%B2%95" class="sauce-tag">PIP 모드</a> <a href="https://docs.sauce.im/docs/android-webview-sdk-saucelive#7-%ED%99%88%ED%94%8C%EB%A1%9C%ED%8C%85home-floating-%EA%B5%AC%ED%98%84-%EC%95%88%EB%82%B4" class="sauce-tag">홈플로팅</a> <a href="https://docs.sauce.im/docs/android-webview-sdk-saucelive#8-%EA%B3%B5%EC%9C%A0%ED%95%98%EA%B8%B0share-%EA%B8%B0%EB%8A%A5-%EC%97%B0%EB%8F%99" class="sauce-tag">공유하기</a> </div>
      </div>

      <div class="solution-group">
        <span class="solution-title">소스클립</span>
        <div class="tag-container">
          <a href="https://docs.sauce.im/docs/android-webview-sdk-sauceclip#4-%EC%97%B0%EB%8F%99-%EB%B0%A9%EC%8B%9D%EB%B3%84-%EB%A1%9C%EB%93%9C-%EA%B5%AC%ED%98%84" class="sauce-tag">기본 로드</a> <a href="https://docs.sauce.im/docs/android-webview-sdk-sauceclip#5-javascript-%EB%B8%8C%EB%A6%BF%EC%A7%80-%EC%97%B0%EB%8F%99-bridge-integration" class="sauce-tag">브릿지 연동</a> </div>
      </div>

      <div class="solution-group">
        <span class="solution-title">쇼룸</span>
        <div class="tag-container">
          <a href="https://docs.sauce.im/docs/android-webview-sdk-showroom" class="sauce-tag">기본 로드</a>
          <a href="https://docs.sauce.im/docs/android-webview-sdk-showroom#5-javascript-%EB%B8%8C%EB%A6%BF%EC%A7%80-%EC%97%B0%EB%8F%99-bridge-integration" class="sauce-tag">브릿지 연동</a> </div>
      </div>

    </div>
  </div>
</div>
`}</HTMLBlock>

<br />