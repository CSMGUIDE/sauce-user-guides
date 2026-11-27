---
title: 퀵 가이드
excerpt: 카페24와 소스라이브 연동을 시작하는 방법을 단계별로 안내합니다.
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

<HTMLBlock>{`
<style>
  @import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css');

  .sauce-hub {
    --c-brand: #ff5f00;
    --c-brand-soft: #fff1e9;
    --c-text: #1e293b;
    --c-sub: #64748b;
    --c-line: #e2e8f0;
    --c-card: #ffffff;
    --c-panel: #f8fafc;
    --c-ok: #00a874;
    --c-ok-soft: #e6f9f3;
    max-width: 850px;
    margin: 0 auto;
    font-family: 'Pretendard', -apple-system, sans-serif;
    color: var(--c-text);
    line-height: 1.5;
  }
  [data-color-mode="dark"] .sauce-hub {
    --c-text: #e2e8f0;
    --c-sub: #94a3b8;
    --c-line: #334155;
    --c-card: #1e293b;
    --c-panel: #0f172a;
    --c-brand-soft: rgba(255, 95, 0, 0.14);
    --c-ok-soft: rgba(0, 168, 116, 0.16);
  }
  @media (prefers-color-scheme: dark) {
    [data-color-mode="system"] .sauce-hub, [data-color-mode="auto"] .sauce-hub {
      --c-text: #e2e8f0;
      --c-sub: #94a3b8;
      --c-line: #334155;
      --c-card: #1e293b;
      --c-panel: #0f172a;
      --c-brand-soft: rgba(255, 95, 0, 0.14);
      --c-ok-soft: rgba(0, 168, 116, 0.16);
    }
  }

  .sauce-hub a, .sauce-hub a:hover, .sauce-hub a:visited, .sauce-hub a:focus { text-decoration: none !important; }

  /* 안내 문구 */
  .hub-intro {
    background: var(--c-panel);
    border: 1px solid var(--c-line);
    border-radius: 12px;
    padding: 16px 20px;
    font-size: 14px;
    color: var(--c-sub);
    margin-top: 8px;
  }
  .hub-intro b { color: var(--c-text); }

  /* 섹션 제목 */
  .hub-section { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; margin: 36px 0 6px; }
  .hub-section-title { font-size: 21px; font-weight: 800; color: var(--c-text); }
  .hub-badge { font-size: 12px; font-weight: 600; padding: 3px 10px; border-radius: 12px; }
  .hub-badge.required { background: var(--c-ok-soft); color: var(--c-ok); }
  .hub-badge.optional { background: var(--c-panel); color: var(--c-sub); border: 1px solid var(--c-line); }
  .hub-section-desc { font-size: 14px; color: var(--c-sub); margin: 0 0 14px; }

  /* 필수 설정: 순서 흐름 */
  .hub-steps { display: flex; align-items: stretch; gap: 0; }
  .hub-arrow {
    flex: 0 0 36px;
    display: flex; align-items: center; justify-content: center;
    color: var(--c-brand); font-size: 20px; font-weight: 800;
  }

  /* 카드 */
  .hub-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; }
  .hub-card {
    flex: 1;
    display: flex; flex-direction: column;
    background: var(--c-card);
    border: 1px solid var(--c-line);
    border-radius: 14px;
    padding: 20px;
    box-sizing: border-box;
    transition: border-color .18s ease, box-shadow .18s ease, transform .18s ease;
  }
  .hub-card:hover {
    border-color: var(--c-brand);
    box-shadow: 0 6px 18px rgba(255, 95, 0, 0.10);
    transform: translateY(-2px);
  }
  .hub-card-head { display: flex; align-items: center; gap: 12px; margin-bottom: 12px; }
  .hub-icon {
    flex: 0 0 44px; height: 44px;
    border-radius: 10px;
    background: var(--c-brand-soft);
    display: flex; align-items: center; justify-content: center;
  }
  .hub-icon svg { width: 20px; height: 20px; fill: var(--c-brand); }
  .hub-step-no {
    display: inline-block;
    font-size: 11px; font-weight: 800; letter-spacing: .3px;
    color: #fff; background: var(--c-brand);
    padding: 1px 7px; border-radius: 4px; margin-bottom: 3px;
  }
  .hub-title { display: block; font-size: 16px; font-weight: 700; color: var(--c-text); }
  .hub-sub { display: block; font-size: 12px; font-weight: 500; color: var(--c-sub); margin-top: 1px; }
  .hub-desc { font-size: 14px; color: var(--c-sub); margin: 0 0 14px; }
  .hub-when {
    align-self: flex-start;
    font-size: 12px; font-weight: 600;
    color: var(--c-brand); background: var(--c-brand-soft);
    padding: 2px 8px; border-radius: 10px; margin: -4px 0 14px;
  }
  .hub-link { margin-top: auto; font-size: 13px; font-weight: 700; color: var(--c-brand); }

  @media (max-width: 720px) {
    .hub-steps { flex-direction: column; }
    .hub-arrow { flex-basis: 28px; transform: rotate(90deg); }
    .hub-grid { grid-template-columns: 1fr; }
  }
</style>

<div class="sauce-hub">

  <div class="hub-intro">
    <b>필수 설정 두 단계를 순서대로 마치면</b> 카페24 몰에서 라이브를 시작할 수 있습니다. 선택 기능은 필요할 때 언제든 추가합니다.
  </div>

  <!-- 필수 설정 -->
  <div class="hub-section">
    <span class="hub-section-title">필수 설정</span>
    <span class="hub-badge required">라이브 시작 전 완료</span>
  </div>
  <p class="hub-section-desc">STEP 1부터 차례대로 진행합니다.</p>

  <div class="hub-steps">
    <a href="https://docs.sauce.im/docs/cafe24-saucelive-web-sdk" target="_blank" class="hub-card">
      <div class="hub-card-head">
        <div class="hub-icon">
          <svg viewBox="0 0 512 512"><path d="M0 256a256 256 0 1 1 512 0A256 256 0 1 1 0 256zM188.3 147.1c-7.6 4.2-12.3 12.3-12.3 20.9V344c0 8.7 4.7 16.7 12.3 20.9s16.8 4.1 24.3-.5l144-88c7.1-4.4 11.5-12.1 11.5-20.5s-4.4-16.1-11.5-20.5l-144-88c-7.4-4.5-16.7-4.7-24.3-.5z"></path></svg>
        </div>
        <div>
          <span class="hub-step-no">STEP 1</span>
          <span class="hub-title">플레이어와 쇼룸 설치</span>
          <span class="hub-sub">웹 SDK · 쇼룸 모달</span>
        </div>
      </div>
      <p class="hub-desc">설치 코드를 붙여 넣어 몰 전체에 라이브 플레이어를 띄우고, 방송을 모아 보여 줄 쇼룸 페이지를 만듭니다.</p>
      <span class="hub-link">가이드 보기 →</span>
    </a>

    <div class="hub-arrow" aria-hidden="true">→</div>

    <a href="https://docs.sauce.im/docs/cafe24-product" target="_blank" class="hub-card">
      <div class="hub-card-head">
        <div class="hub-icon">
          <svg viewBox="0 0 448 512"><path d="M160 112c0-35.3 28.7-64 64-64s64 28.7 64 64v48H160v-48zm-48 48H48c-26.5 0-48 21.5-48 48V416c0 53 43 96 96 96H352c53 0 96-43 96-96V208c0-26.5-21.5-48-48-48H336V112C336 50.1 285.9 0 224 0S112 50.1 112 112v48zm24 48a24 24 0 1 1 0 48 24 24 0 1 1 0-48zm152 24a24 24 0 1 1 48 0 24 24 0 1 1-48 0z"></path></svg>
        </div>
        <div>
          <span class="hub-step-no">STEP 2</span>
          <span class="hub-title">상품 연동</span>
          <span class="hub-sub">카페24 관리자 · 소스 앱</span>
        </div>
      </div>
      <p class="hub-desc">카페24 관리자에서 소스 앱을 설치하고, 라이브에서 판매할 상품을 연동합니다.</p>
      <span class="hub-link">가이드 보기 →</span>
    </a>
  </div>

  <!-- 선택 기능 -->
  <div class="hub-section">
    <span class="hub-section-title">선택 기능</span>
    <span class="hub-badge optional">필요에 따라 추가</span>
  </div>
  <p class="hub-section-desc">필수 설정을 마친 뒤, 필요한 기능만 골라 추가합니다.</p>

  <div class="hub-grid">
    <a href="https://docs.sauce.im/docs/showroom-quick-setup" target="_blank" class="hub-card">
      <div class="hub-card-head">
        <div class="hub-icon">
          <svg viewBox="0 0 576 512"><path d="M528 32H48C21.5 32 0 53.5 0 80v352c0 26.5 21.5 48 48 48h480c26.5 0 48-21.5 48-48V80c0-26.5-21.5-48-48-48zm-352 96h224v64H176v-64zm224 256H176v-64h224v64zm0-96H176v-64h224v64z"></path></svg>
        </div>
        <span class="hub-title">쇼룸 간단 설정</span>
      </div>
      <span class="hub-when">쇼룸을 쓰는 경우</span>
      <p class="hub-desc">쇼룸에 라이브 배너 · 예정된 라이브 · 라이브 캘린더를 노출합니다.</p>
      <span class="hub-link">가이드 보기 →</span>
    </a>

    <a href="https://docs.sauce.im/docs/cafe24-order" target="_blank" class="hub-card">
      <div class="hub-card-head">
        <div class="hub-icon">
          <svg viewBox="0 0 576 512"><path d="M0 24C0 10.7 10.7 0 24 0H69.5c22 0 41.5 12.8 50.6 32h411c26.3 0 45.5 25 38.6 50.4l-41 152.3c-8.5 31.4-37 53.3-69.5 53.3H170.7l5.4 28.5c2.2 11.3 12.1 19.5 23.6 19.5H488c13.3 0 24 10.7 24 24s-10.7 24-24 24H199.7c-34.6 0-64.3-24.6-70.7-58.5L77.4 54.5c-.7-3.8-4-6.5-7.9-6.5H24C10.7 48 0 37.3 0 24zM128 464a48 48 0 1 1 96 0 48 48 0 1 1-96 0zm336-48a48 48 0 1 1 0 96 48 48 0 1 1 0-96z"></path></svg>
        </div>
        <span class="hub-title">주문 연동</span>
      </div>
      <span class="hub-when">라이브 매출을 확인할 때</span>
      <p class="hub-desc">라이브 중 발생한 주문 성과를 소스 대시보드에서 확인하고 관리합니다.</p>
      <span class="hub-link">가이드 보기 →</span>
    </a>

    <a href="https://docs.sauce.im/docs/cafe24-coupon" target="_blank" class="hub-card">
      <div class="hub-card-head">
        <div class="hub-icon">
          <svg viewBox="0 0 576 512"><path d="M0 128C0 92.7 28.7 64 64 64H512c35.3 0 64 28.7 64 64V384c0 35.3-28.7 64-64 64H64c-35.3 0-64-28.7-64-64V128zm384 64c-17.7 0-32 14.3-32 32s14.3 32 32 32H448c17.7 0 32-14.3 32-32s-14.3-32-32-32H384zm0 96c-17.7 0-32 14.3-32 32s14.3 32 32 32H448c17.7 0 32-14.3 32-32s-14.3-32-32-32H384zM160 304a64 64 0 1 0 0-128 64 64 0 1 0 0 128z"></path></svg>
        </div>
        <span class="hub-title">쿠폰 설정</span>
      </div>
      <span class="hub-when">라이브 혜택을 줄 때</span>
      <p class="hub-desc">시청자가 라이브 중에 카페24 할인 쿠폰을 바로 받을 수 있게 설정합니다.</p>
      <span class="hub-link">가이드 보기 →</span>
    </a>
  </div>

</div>
`}</HTMLBlock>
