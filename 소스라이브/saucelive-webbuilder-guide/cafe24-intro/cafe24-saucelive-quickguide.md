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

  .sauce-wrapper {
    max-width: 850px;
    margin: 0 auto;
    font-family: 'Pretendard', sans-serif;
    color: #1e293b;
    line-height: 1.5;
  }

  .sauce-wrapper a,
  .sauce-wrapper a:hover,
  .sauce-wrapper a:visited,
  .sauce-wrapper a:focus { text-decoration: none !important; }

  /* 섹션 타이틀 및 배지 */
  .section-container { margin-top: 40px; margin-bottom: 20px; }
  .section-title { font-size: 22px; font-weight: 800; display: inline-block; vertical-align: middle; }
  .status-badge {
    display: inline-block;
    padding: 4px 10px;
    border-radius: 12px;
    font-size: 12px;
    font-weight: 600;
    margin-left: 8px;
    vertical-align: middle;
  }
  .required { background-color: #e6f9f3; color: #00c183; }
  .optional { background-color: #f1f5f9; color: #64748b; }

  /* 카드 레이아웃 */
  .card-container { width: 100%; display: flex; flex-wrap: wrap; }

  .guide-card {
    display: flex;
    flex-direction: column;
    width: 48%;
    margin: 1%;
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 12px;
    padding: 20px;
    box-sizing: border-box;
    text-decoration: none !important;
    vertical-align: top;
    font-size: 14px;
    position: relative;
    transition: all 0.18s ease;
  }
  .guide-card:hover {
    border-color: #ff5f00;
    box-shadow: 0 6px 18px rgba(255, 95, 0, 0.08);
    transform: translateY(-2px);
  }

  /* 카드 헤더 */
  .card-header {
    margin-bottom: 12px;
    display: table;
    width: 100%;
  }

  /* 아이콘 영역 */
  .icon-bg {
    display: table-cell;
    width: 48px;
    height: 48px;
    min-width: 48px;
    background-color: #fff1e9;
    border-radius: 10px;
    text-align: center;
    vertical-align: middle;
  }
  .icon-bg svg {
    width: 22px;
    height: 22px;
    fill: #ff5f00;
    vertical-align: middle;
  }

  /* 배지 및 타이틀 영역 */
  .title-area {
    display: table-cell;
    vertical-align: middle;
    padding-left: 12px;
  }

  /* 스텝 배지 */
  .step-label {
    background-color: #fff1e9;
    color: #ff5f00;
    font-size: 10px;
    font-weight: 800;
    padding: 1px 6px;
    border-radius: 4px;
    display: inline-block;
    margin-bottom: 4px;
    margin-top: -6px;
  }

  .title-text { font-size: 16px; font-weight: 700; color: #1e293b; display: block; }
  .title-sub { font-size: 12px; font-weight: 500; color: #64748b; display: block; margin-top: 2px; }
  .desc-text { font-size: 14px; color: #64748b; margin: 10px 0; display: block; height: 40px; overflow: hidden; }
  .link-arrow { color: #ff5f00; font-weight: 700; font-size: 13px; text-decoration: none; display: block; margin-top: auto; }

  @media (max-width: 600px) {
    .guide-card { width: 98%; }
  }
</style>

<div class="sauce-wrapper">

  <!-- 필수 설정 -->
  <div class="section-container">
    <div class="section-title">필수 설정</div>
    <div class="status-badge required">라이브 시작 전 완료</div>
  </div>

  <div class="card-container">
    <a href="https://docs.sauce.im/docs/cafe24-saucelive-web-sdk" target="_blank" class="guide-card">
      <div class="card-header">
        <div class="icon-bg">
          <svg viewBox="0 0 512 512"><path d="M0 256a256 256 0 1 1 512 0A256 256 0 1 1 0 256zM188.3 147.1c-7.6 4.2-12.3 12.3-12.3 20.9V344c0 8.7 4.7 16.7 12.3 20.9s16.8 4.1 24.3-.5l144-88c7.1-4.4 11.5-12.1 11.5-20.5s-4.4-16.1-11.5-20.5l-144-88c-7.4-4.5-16.7-4.7-24.3-.5z"></path></svg>
        </div>
        <div class="title-area">
          <div class="step-label">STEP 1</div>
          <span class="title-text">플레이어와 쇼룸 설치</span>
          <span class="title-sub">웹 SDK · 쇼룸 모달</span>
        </div>
      </div>
      <span class="desc-text">설치 코드로 몰 전체에 라이브 플레이어를 띄우고, 쇼룸 페이지에서 방송을 모달로 엽니다.</span>
      <div class="link-arrow">가이드 보기 →</div>
    </a>

    <a href="https://docs.sauce.im/docs/cafe24-product" target="_blank" class="guide-card">
      <div class="card-header">
        <div class="icon-bg">
          <svg viewBox="0 0 448 512"><path d="M160 112c0-35.3 28.7-64 64-64s64 28.7 64 64v48H160v-48zm-48 48H48c-26.5 0-48 21.5-48 48V416c0 53 43 96 96 96H352c53 0 96-43 96-96V208c0-26.5-21.5-48-48-48H336V112C336 50.1 285.9 0 224 0S112 50.1 112 112v48zm24 48a24 24 0 1 1 0 48 24 24 0 1 1 0-48zm152 24a24 24 0 1 1 48 0 24 24 0 1 1-48 0z"></path></svg>
        </div>
        <div class="title-area">
          <div class="step-label">STEP 2</div>
          <span class="title-text">상품 연동</span>
        </div>
      </div>
      <span class="desc-text">관리자에서 소스 앱을 설치하고, 판매할 상품을 연동합니다.</span>
      <div class="link-arrow">가이드 보기 →</div>
    </a>
  </div>

  <!-- 선택 기능 -->
  <div class="section-container">
    <div class="section-title">선택 기능</div>
    <div class="status-badge optional">필요에 따라 추가</div>
  </div>

  <div class="card-container">
    <a href="https://docs.sauce.im/docs/cafe24-order" target="_blank" class="guide-card">
      <div class="card-header">
        <div class="icon-bg">
          <svg viewBox="0 0 576 512"><path d="M0 24C0 10.7 10.7 0 24 0H69.5c22 0 41.5 12.8 50.6 32h411c26.3 0 45.5 25 38.6 50.4l-41 152.3c-8.5 31.4-37 53.3-69.5 53.3H170.7l5.4 28.5c2.2 11.3 12.1 19.5 23.6 19.5H488c13.3 0 24 10.7 24 24s-10.7 24-24 24H199.7c-34.6 0-64.3-24.6-70.7-58.5L77.4 54.5c-.7-3.8-4-6.5-7.9-6.5H24C10.7 48 0 37.3 0 24zM128 464a48 48 0 1 1 96 0 48 48 0 1 1-96 0zm336-48a48 48 0 1 1 0 96 48 48 0 1 1 0-96z"></path></svg>
        </div>
        <div class="title-area">
          <span class="title-text">주문 연동</span>
        </div>
      </div>
      <span class="desc-text">라이브 방송 중 발생한 주문 성과를 소스 대시보드에서 확인하고 관리합니다.</span>
      <div class="link-arrow">가이드 보기 →</div>
    </a>

    <a href="https://docs.sauce.im/docs/cafe24-coupon" target="_blank" class="guide-card">
      <div class="card-header">
        <div class="icon-bg">
          <svg viewBox="0 0 576 512"><path d="M0 128C0 92.7 28.7 64 64 64H512c35.3 0 64 28.7 64 64V384c0 35.3-28.7 64-64 64H64c-35.3 0-64-28.7-64-64V128zm384 64c-17.7 0-32 14.3-32 32s14.3 32 32 32H448c17.7 0 32-14.3 32-32s-14.3-32-32-32H384zm0 96c-17.7 0-32 14.3-32 32s14.3 32 32 32H448c17.7 0 32-14.3 32-32s-14.3-32-32-32H384zM160 304a64 64 0 1 0 0-128 64 64 0 1 0 0 128z"></path></svg>
        </div>
        <div class="title-area">
          <span class="title-text">쿠폰 설정</span>
        </div>
      </div>
      <span class="desc-text">카페24 할인 쿠폰을 라이브 내에서 즉시 발급받게 설정합니다.</span>
      <div class="link-arrow">가이드 보기 →</div>
    </a>

    <a href="https://docs.sauce.im/docs/showroom-quick-setup" target="_blank" class="guide-card">
      <div class="card-header">
        <div class="icon-bg">
          <svg viewBox="0 0 576 512"><path d="M528 32H48C21.5 32 0 53.5 0 80v352c0 26.5 21.5 48 48 48h480c26.5 0 48-21.5 48-48V80c0-26.5-21.5-48-48-48zm-352 96h224v64H176v-64zm224 256H176v-64h224v64zm0-96H176v-64h224v64z"></path></svg>
        </div>
        <div class="title-area">
          <span class="title-text">쇼룸 간단 설정</span>
        </div>
      </div>
      <span class="desc-text">라이브 배너 · 예정된 라이브 · 라이브 캘린더로 쇼룸을 빠르게 구성합니다.</span>
      <div class="link-arrow">가이드 보기 →</div>
    </a>
  </div>

</div>
`}</HTMLBlock>
