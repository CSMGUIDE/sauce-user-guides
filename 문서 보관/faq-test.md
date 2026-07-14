---
title: 소스라이브 web개발 가이드 test
deprecated: false
hidden: true
metadata:
  robots: index
---
<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>소스라이브 WEB 개발 가이드</title>
<style>
  @import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css');

  :root {
    --brand: #FF5F00;
    --brand-light: rgba(255, 95, 0, 0.07);
    --brand-mid: rgba(255, 95, 0, 0.15);
    --dev: #6366f1;
    --dev-light: rgba(99, 102, 241, 0.08);
    --surface: #ffffff;
    --border: #eef2f6;
    --border-hover: #d0d7e3;
    --text-dark: #1e293b;
    --text-mid: #475569;
    --text-light: #94a3b8;
    --green: #10b981;
    --green-light: rgba(16, 185, 129, 0.08);
    --amber: #f59e0b;
    --amber-light: rgba(245, 158, 11, 0.08);
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'Pretendard', -apple-system, sans-serif;
    color: var(--text-dark);
    line-height: 1.6;
    background: #fff;
    padding: 0 0 80px;
  }

  /* ── 상단 인트로 ── */
  .intro {
    padding: 40px 0 32px;
    border-bottom: 1px solid var(--border);
    margin-bottom: 40px;
  }
  .intro-label {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    font-size: 12px;
    font-weight: 700;
    color: var(--brand);
    background: var(--brand-light);
    border: 1px solid var(--brand-mid);
    border-radius: 6px;
    padding: 4px 10px;
    margin-bottom: 16px;
    letter-spacing: 0.3px;
    text-transform: uppercase;
  }
  .intro h1 {
    font-size: 1.9rem;
    font-weight: 800;
    line-height: 1.3;
    margin-bottom: 14px;
    color: var(--text-dark);
  }
  .intro p {
    font-size: 1.05rem;
    color: var(--text-mid);
    max-width: 640px;
    line-height: 1.75;
  }

  /* ── 전제 조건 배너 ── */
  .prereq-box {
    background: var(--brand-light);
    border: 1px solid var(--brand-mid);
    border-radius: 12px;
    padding: 18px 22px;
    margin-bottom: 40px;
    display: flex;
    gap: 14px;
    align-items: flex-start;
  }
  .prereq-icon {
    font-size: 18px;
    flex-shrink: 0;
    margin-top: 1px;
  }
  .prereq-box p {
    font-size: 0.95rem;
    color: var(--text-mid);
    line-height: 1.7;
  }
  .prereq-box a {
    color: var(--brand);
    font-weight: 600;
    text-decoration: none;
  }
  .prereq-box a:hover { text-decoration: underline; }

  /* ── 섹션 타이틀 ── */
  .section-title {
    font-size: 1.25rem;
    font-weight: 800;
    color: var(--text-dark);
    margin-bottom: 6px;
  }
  .section-desc {
    font-size: 0.95rem;
    color: var(--text-light);
    margin-bottom: 20px;
  }

  /* ── 연동 방식 카드 (메인 선택) ── */
  .method-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 16px;
    margin-bottom: 48px;
  }

  .method-card {
    border: 1.5px solid var(--border);
    border-radius: 16px;
    padding: 24px;
    text-decoration: none;
    display: flex;
    flex-direction: column;
    transition: all 0.2s ease;
    background: var(--surface);
    position: relative;
    overflow: hidden;
  }
  .method-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 3px;
    border-radius: 16px 16px 0 0;
    background: var(--card-accent, var(--brand));
    opacity: 0;
    transition: opacity 0.2s;
  }
  .method-card:hover {
    border-color: var(--card-accent, var(--brand));
    transform: translateY(-3px);
    box-shadow: 0 8px 24px rgba(0,0,0,0.07);
  }
  .method-card:hover::before { opacity: 1; }

  .method-card.recommended {
    border-color: var(--brand);
    background: var(--brand-light);
  }
  .method-card.recommended::before { opacity: 1; }

  .rec-badge {
    position: absolute;
    top: 14px; right: 14px;
    font-size: 10px;
    font-weight: 700;
    color: var(--brand);
    background: white;
    border: 1px solid var(--brand-mid);
    border-radius: 99px;
    padding: 2px 8px;
    letter-spacing: 0.3px;
  }

  .method-icon {
    width: 40px;
    height: 40px;
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 18px;
    margin-bottom: 16px;
    background: var(--icon-bg, var(--brand-light));
  }

  .method-card h3 {
    font-size: 1rem;
    font-weight: 700;
    color: var(--text-dark);
    margin-bottom: 8px;
  }
  .method-card p {
    font-size: 0.88rem;
    color: var(--text-mid);
    line-height: 1.65;
    flex: 1;
    margin-bottom: 18px;
  }
  .method-tag-row {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
  }
  .method-tag {
    font-size: 11px;
    font-weight: 600;
    padding: 3px 8px;
    border-radius: 6px;
    background: var(--surface);
    border: 1px solid var(--border);
    color: var(--text-mid);
  }
  .method-cta {
    margin-top: 18px;
    font-size: 0.88rem;
    font-weight: 700;
    color: var(--card-accent, var(--brand));
    display: flex;
    align-items: center;
    gap: 4px;
  }

  /* ── 기능별 빠른 링크 ── */
  .feature-section { margin-bottom: 48px; }

  .feature-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
  }

  .feature-row {
    display: flex;
    align-items: flex-start;
    gap: 14px;
    padding: 16px 18px;
    border: 1px solid var(--border);
    border-radius: 12px;
    text-decoration: none;
    transition: all 0.18s;
    background: var(--surface);
  }
  .feature-row:hover {
    border-color: var(--border-hover);
    background: #f8fafc;
    transform: translateX(3px);
  }
  .feature-row-icon {
    width: 36px;
    height: 36px;
    border-radius: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 16px;
    flex-shrink: 0;
    background: var(--icon-bg, #f1f5f9);
  }
  .feature-row-text { flex: 1; }
  .feature-row-text strong {
    display: block;
    font-size: 0.9rem;
    font-weight: 700;
    color: var(--text-dark);
    margin-bottom: 3px;
  }
  .feature-row-text span {
    font-size: 0.82rem;
    color: var(--text-light);
    line-height: 1.5;
  }
  .feature-arrow {
    font-size: 14px;
    color: var(--text-light);
    margin-top: 2px;
    flex-shrink: 0;
  }

  /* ── API 연동 안내 ── */
  .api-box {
    background: var(--dev-light);
    border: 1px solid rgba(99, 102, 241, 0.2);
    border-radius: 12px;
    padding: 20px 24px;
    display: flex;
    align-items: center;
    gap: 16px;
    text-decoration: none;
    transition: all 0.2s;
    margin-bottom: 48px;
  }
  .api-box:hover {
    border-color: var(--dev);
    box-shadow: 0 4px 16px rgba(99, 102, 241, 0.1);
  }
  .api-box-icon {
    width: 44px;
    height: 44px;
    background: white;
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 20px;
    flex-shrink: 0;
  }
  .api-box-text strong {
    display: block;
    font-size: 1rem;
    font-weight: 700;
    color: var(--dev);
    margin-bottom: 3px;
  }
  .api-box-text span {
    font-size: 0.88rem;
    color: var(--text-mid);
  }
  .api-box-arrow {
    margin-left: auto;
    font-size: 18px;
    color: var(--dev);
    flex-shrink: 0;
  }

  /* ── 다음 단계 (What's Next) ── */
  .next-section { }
  .next-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 12px;
  }
  .next-card {
    padding: 16px 18px;
    border: 1px solid var(--border);
    border-radius: 12px;
    text-decoration: none;
    display: flex;
    align-items: center;
    gap: 12px;
    transition: all 0.18s;
    background: var(--surface);
  }
  .next-card:hover {
    border-color: var(--brand);
    background: var(--brand-light);
  }
  .next-card-num {
    width: 28px;
    height: 28px;
    border-radius: 50%;
    background: var(--brand-light);
    border: 1.5px solid var(--brand-mid);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 12px;
    font-weight: 800;
    color: var(--brand);
    flex-shrink: 0;
  }
  .next-card-text strong {
    display: block;
    font-size: 0.88rem;
    font-weight: 700;
    color: var(--text-dark);
  }
  .next-card-text span {
    font-size: 0.8rem;
    color: var(--text-light);
  }

  @media (max-width: 760px) {
    .method-grid { grid-template-columns: 1fr; }
    .feature-grid { grid-template-columns: 1fr; }
    .next-grid { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<!-- ── 인트로 ── -->
<div class="intro">
  <div class="intro-label">🛠 Development Guide</div>
  <h1>소스라이브 WEB 개발 가이드</h1>
  <p>
    자사몰 웹 환경에 소스라이브 플레이어를 연동하는 방법을 안내합니다.<br>
    아래에서 <strong>연동 방식을 먼저 선택</strong>하면, 상황에 맞는 가이드로 바로 이동할 수 있습니다.
  </p>
</div>

<!-- ── 전제 조건 ── -->
<div class="prereq-box">
  <div class="prereq-icon">📋</div>
  <p>
    연동을 시작하기 전에 소스 어드민에서 <strong>계정 발급</strong>과 <strong>자사몰 연동 설정</strong>이 완료되어 있어야 합니다.<br>
    아직 설정하지 않았다면 <a href="https://docs.sauce.im/docs/mall-integration">자사몰과 연동하기</a>를 먼저 확인해 주세요.
  </p>
</div>

<!-- ── 연동 방식 선택 ── -->
<div class="section-title">연동 방식 선택</div>
<p class="section-desc">세 가지 방식 중 상황에 맞는 방법을 선택하세요.</p>

<div class="method-grid">

  <!-- 방식 1: 라이브러리 (추천) -->
  <a href="https://docs.sauce.im/docs/saucelive-library"
     class="method-card recommended"
     style="--card-accent: var(--brand);">
    <span class="rec-badge">추천</span>
    <div class="method-icon" style="--icon-bg: white;">📦</div>
    <h3>라이브러리 방식</h3>
    <p>
      소스에서 제공하는 JavaScript 라이브러리를 삽입해 플레이어를 구성합니다.
      가장 빠르게 연동할 수 있으며, 회원 인증·플로팅·모아보기 등 부가 기능도 함께 사용할 수 있습니다.
    </p>
    <div class="method-tag-row">
      <span class="method-tag">빠른 연동</span>
      <span class="method-tag">회원 인증</span>
      <span class="method-tag">플로팅</span>
      <span class="method-tag">모아보기</span>
    </div>
    <div class="method-cta">가이드 보기 →</div>
  </a>

  <!-- 방식 2: 라이브 URL 연동 -->
  <a href="https://docs.sauce.im/docs/saucelive-self-linked-use-guide"
     class="method-card"
     style="--card-accent: var(--green);">
    <div class="method-icon" style="--icon-bg: var(--green-light);">🔗</div>
    <h3>라이브 URL 연동 방식</h3>
    <p>
      별도 라이브러리 설치 없이 소스에서 발급한 라이브 URL을 자사몰에 직접 연결하는 방식입니다.
      빠른 적용이 필요하거나 JavaScript 삽입이 어려운 환경에 적합합니다.
    </p>
    <div class="method-tag-row">
      <span class="method-tag">설치 불필요</span>
      <span class="method-tag">간편 적용</span>
    </div>
    <div class="method-cta" style="color: var(--green);">가이드 보기 →</div>
  </a>

  <!-- 방식 3: 브릿지 -->
  <a href="https://docs.sauce.im/docs/saucelive-bridge-guide"
     class="method-card"
     style="--card-accent: var(--dev);">
    <div class="method-icon" style="--icon-bg: var(--dev-light);">⚡</div>
    <h3>브릿지 방식</h3>
    <p>
      라이브러리 방식으로 연동한 후, 플레이어와 자사몰 사이에서 발생하는 이벤트(상품 클릭, 쿠폰, 리워드 등)를 커스텀 제어해야 할 때 사용합니다.
    </p>
    <div class="method-tag-row">
      <span class="method-tag">이벤트 제어</span>
      <span class="method-tag">상품 클릭</span>
      <span class="method-tag">쿠폰·리워드</span>
    </div>
    <div class="method-cta" style="color: var(--dev);">가이드 보기 →</div>
  </a>

</div>

<!-- ── 기능별 빠른 링크 ── -->
<div class="feature-section">
  <div class="section-title">기능별 가이드</div>
  <p class="section-desc">연동 방식 설정 후, 필요한 기능을 추가로 구성할 수 있습니다.</p>

  <div class="feature-grid">

    <a href="https://docs.sauce.im/docs/saucelive-collect-guide" class="feature-row">
      <div class="feature-row-icon" style="--icon-bg: var(--brand-light);">📺</div>
      <div class="feature-row-text">
        <strong>모아보기</strong>
        <span>지난 라이브와 VOD를 한 페이지에서 탐색할 수 있는 모아보기 기능을 구성합니다.</span>
      </div>
      <div class="feature-arrow">›</div>
    </a>

    <a href="https://docs.sauce.im/docs/saucelive-library-verification" class="feature-row">
      <div class="feature-row-icon" style="--icon-bg: var(--green-light);">🔒</div>
      <div class="feature-row-text">
        <strong>회원 인증 연동</strong>
        <span>자사몰 로그인 상태를 플레이어에 전달해 회원 전용 기능을 활성화합니다.</span>
      </div>
      <div class="feature-arrow">›</div>
    </a>

    <a href="https://docs.sauce.im/docs/saucelive-library-floating-guide" class="feature-row">
      <div class="feature-row-icon" style="--icon-bg: var(--amber-light);">🪄</div>
      <div class="feature-row-text">
        <strong>플로팅 기능</strong>
        <span>사용자가 다른 페이지로 이동해도 플레이어가 화면에 고정되어 재생됩니다.</span>
      </div>
      <div class="feature-arrow">›</div>
    </a>

    <a href="https://docs.sauce.im/docs/saucelive-collect-bridge-main" class="feature-row">
      <div class="feature-row-icon" style="--icon-bg: var(--dev-light);">🔁</div>
      <div class="feature-row-text">
        <strong>모아보기 브릿지</strong>
        <span>모아보기에서 발생하는 이벤트(상품 클릭, 알람 등)를 자사몰에서 커스텀 제어합니다.</span>
      </div>
      <div class="feature-arrow">›</div>
    </a>

    <a href="https://docs.sauce.im/docs/saucellive-error-guide" class="feature-row">
      <div class="feature-row-icon" style="background: #fef2f2;">⚠️</div>
      <div class="feature-row-text">
        <strong>에러 가이드</strong>
        <span>연동 중 발생할 수 있는 에러 코드와 해결 방법을 확인합니다.</span>
      </div>
      <div class="feature-arrow">›</div>
    </a>

    <a href="https://docs.sauce.im/docs/saucelive-payload" class="feature-row">
      <div class="feature-row-icon" style="background: #f0fdf4;">📄</div>
      <div class="feature-row-text">
        <strong>Payload 정의</strong>
        <span>브릿지와 라이브러리에서 사용하는 공통 payload 파라미터를 확인합니다.</span>
      </div>
      <div class="feature-arrow">›</div>
    </a>

  </div>
</div>

<!-- ── API 연동 안내 ── -->
<a href="https://docs.sauce.im/reference/api-%EC%9D%B8%EC%A6%9D" class="api-box">
  <div class="api-box-icon">⚙️</div>
  <div class="api-box-text">
    <strong>서버 간 API 연동이 필요하신가요?</strong>
    <span>회원 연동, 상품 등록, 결제 트래킹, 통계 조회 등 서버사이드 API는 API Guide에서 확인하세요.</span>
  </div>
  <div class="api-box-arrow">→</div>
</a>

<!-- ── 권장 연동 순서 ── -->
<div class="next-section">
  <div class="section-title">권장 연동 순서</div>
  <p class="section-desc">처음 연동하는 경우 아래 순서를 따라 진행하세요.</p>

  <div class="next-grid">
    <a href="https://docs.sauce.im/docs/saucelive-library-manual" class="next-card">
      <div class="next-card-num">1</div>
      <div class="next-card-text">
        <strong>라이브러리 기본 연동</strong>
        <span>스크립트 삽입 및 게스트 플레이어 확인</span>
      </div>
    </a>
    <a href="https://docs.sauce.im/docs/saucelive-library-verification" class="next-card">
      <div class="next-card-num">2</div>
      <div class="next-card-text">
        <strong>회원 인증 연동</strong>
        <span>자사몰 로그인 상태 전달</span>
      </div>
    </a>
    <a href="https://docs.sauce.im/docs/saucelive-bridge-guide" class="next-card">
      <div class="next-card-num">3</div>
      <div class="next-card-text">
        <strong>브릿지 이벤트 제어</strong>
        <span>상품 클릭·쿠폰·리워드 커스텀 처리</span>
      </div>
    </a>
    <a href="https://docs.sauce.im/docs/saucelive-library-floating-guide" class="next-card">
      <div class="next-card-num">4</div>
      <div class="next-card-text">
        <strong>플로팅 기능 추가</strong>
        <span>페이지 이동 시에도 재생 유지</span>
      </div>
    </a>
    <a href="https://docs.sauce.im/docs/saucelive-collect-guide" class="next-card">
      <div class="next-card-num">5</div>
      <div class="next-card-text">
        <strong>모아보기 페이지 구성</strong>
        <span>라이브·VOD 목록 전시 페이지 연동</span>
      </div>
    </a>
    <a href="https://docs.sauce.im/docs/saucellive-error-guide" class="next-card">
      <div class="next-card-num">6</div>
      <div class="next-card-text">
        <strong>에러 확인 및 검수</strong>
        <span>연동 완료 후 에러 코드 점검</span>
      </div>
    </a>
  </div>
</div>

</body>
</html>
`}</HTMLBlock>

<br />

***

<br />

소스라이브 WEB 개발 가이드는 소스라이브에서 가능한 여러 기능의 구현 방식을 안내합니다.

Web 환경의 소스라이브 플레이어는 아래와 같은 방식을 통해 구현할 수 있습니다.
연동 방식에 따라 구현 범위와 커스텀 수준이 다르므로, **방식을 먼저 확인한 후 가이드를 진행하세요.**

***

## 📘 소스라이브 플레이어

### 라이브 URL 연동 방식

별도 라이브러리 설치 없이 소스에서 발급한 라이브 URL을 자사몰에 직접 연결하는 방식입니다.
JavaScript 삽입이 어렵거나, 빠른 적용이 필요한 경우에 적합합니다.

🔗 [라이브 URL 연동 방식 가이드 보기](https://docs.sauce.im/docs/saucelive-self-linked-use-guide)

***

### 라이브러리 연동 방식

소스에서 제공하는 JavaScript 라이브러리를 삽입해 플레이어를 구성하는 방식입니다.
회원 인증, 플로팅, 모아보기 등 부가 기능을 함께 사용하려면 이 방식을 선택하세요.

<Callout icon="💡" theme="default">
  ### **처음 연동하는 경우 이 방식을 권장합니다.**
</Callout>

🔗 [소스라이브 플레이어 라이브러리 가이드 보기](https://docs.sauce.im/docs/saucelive-library)

***

### 소스라이브 플레이어 브릿지 가이드

라이브러리 방식으로 연동한 후, 플레이어와 자사몰 사이의 이벤트를 커스텀 제어할 때 사용합니다.
상품 클릭 동작, 쿠폰 발급, 리워드 처리 등을 자사몰 로직에 맞게 처리해야 하는 경우에 적합합니다.

> ⚠️ 브릿지는 라이브러리 연동이 완료된 이후에 적용합니다.

🔗 [소스라이브 플레이어 브릿지 가이드 보기](https://docs.sauce.im/docs/saucelive-bridge-guide)

***

## 📘 소스라이브 모아보기

지난 라이브와 VOD를 한 페이지에서 탐색할 수 있는 모아보기 기능입니다.
플레이어 연동과 별개로 구성할 수 있으며, 라이브러리 방식과 브릿지를 각각 지원합니다.

### 모아보기 가이드

모아보기 페이지 기본 구성 및 라이브러리 연동 방법을 안내합니다.

🔗 [소스라이브 모아보기 가이드 보기](https://docs.sauce.im/docs/saucelive-collect-guide)

***

### 모아보기 브릿지 가이드

모아보기에서 발생하는 이벤트(상품 클릭, 알람 등)를 자사몰에서 커스텀 제어합니다.

> ⚠️ 모아보기 라이브러리 연동이 완료된 이후에 적용합니다.

🔗 [소스라이브 모아보기 브릿지 가이드 보기](https://docs.sauce.im/docs/saucelive-collect-bridge-main)

***

## 📘 개발을 위한 추가 가이드

| 가이드                                                                               | 설명                                      |
| --------------------------------------------------------------------------------- | --------------------------------------- |
| 🔗 [플레이어 플로팅 기능 가이드](https://docs.sauce.im/docs/saucelive-library-floating-guide) | 사용자가 다른 페이지로 이동해도 플레이어가 화면에 고정되어 재생됩니다. |
| 🔗 [소스라이브 에러, 이슈 가이드](https://docs.sauce.im/docs/saucellive-error-guide)          | 연동 중 발생할 수 있는 에러 코드와 해결 방법을 확인합니다.      |

***

<Callout icon="📌" theme="default">
  ### **카페24, 고도몰 등 호스팅사를 이용 중인 경우**에는 간편 연동을 지원하고 있습니다.

  자세한 내용은 [모비두 담당자](mailto:csm@mobidoo.co.kr) 또는 [카카오 채널](https://pf.kakao.com/_CKxeSG)로 문의해주세요.
</Callout>
