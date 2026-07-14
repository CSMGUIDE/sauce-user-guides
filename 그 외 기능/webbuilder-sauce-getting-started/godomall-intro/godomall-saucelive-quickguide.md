---
title: 퀵가이드
excerpt: 고도몰와 소스라이브 연동을 시작하는 방법을 단계별로 안내하는 퀵 가이드입니다.
deprecated: false
hidden: true
metadata:
  robots: index
---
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
  .card-container { width: 100%; font-size: 0; }

  .guide-card {
    display: inline-block;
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

  /* 플레이북 단독 카드 */
  .playbook-full {
    display: block;
    width: 98%;
    margin: 0 auto 30px auto;
    border: 1px solid #ff5f00;
    background-color: #fff;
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
  .desc-text { font-size: 14px; color: #64748b; margin: 10px 0; display: block; height: 40px; overflow: hidden; }
  .link-arrow { color: #ff5f00; font-weight: 700; font-size: 13px; text-decoration: none; display: block; }

  @media (max-width: 600px) {
    .guide-card { width: 98%; }
  }
</style>

<div class="sauce-wrapper">

  <!-- 플레이북 배너 비공개 상태 -->
<!--
  <a href="https://www.app.guideflo.com/workspace/3114/process/1097" target="_blank" class="guide-card playbook-full">
    <div class="step-label" style="background-color: #ff5f00; color: #ffffff;">STEP BY STEP</div>
    <div class="title-text" style="font-size: 18px;">고도몰 연동 마스터 플레이북 <span style="float:right; color:#ff5f00;">→</span></div>
    <div class="desc-text" style="height: auto;">앱 설치부터 첫 라이브 방송 송출까지 모든 과정을 단계별로 안내합니다.</div>
  </a>
 -->

  <!-- 필수 설정 -->
  <div class="section-container">
    <div class="section-title">필수 설정</div>
    <div class="status-badge required">라이브 시작 전 완료</div>
  </div>

  <div class="card-container">
    <a href="https://docs.sauce.im/docs/godomall-saucelive" target="_blank" class="guide-card">
      <div class="card-header">
        <div class="icon-bg">
          <svg viewBox="0 0 448 512"><path d="M224 256A128 128 0 1 0 224 0a128 128 0 1 0 0 256zm-45.7 48C79.8 304 0 383.8 0 482.3C0 498.7 13.3 512 29.7 512H418.3c16.4 0 29.7-13.3 29.7-29.7C448 383.8 368.2 304 269.7 304H178.3z"/></svg>
        </div>
        <div class="title-area">
          <div class="step-label">STEP 1</div>
          <span class="title-text">플레이어와 회원 연동</span>
        </div>
      </div>
      <span class="desc-text">고도몰 회원 정보를 소스라이브 플레이어와 안전하게 연동하여 원활한 시청 환경을 제공합니다.</span>
      <div class="link-arrow">가이드 보기 →</div>
    </a>

    <a href="https://docs.sauce.im/docs/godomall-product" target="_blank" class="guide-card">
      <div class="card-header">
        <div class="icon-bg">
          <svg viewBox="0 0 448 512"><path d="M160 112c0-35.3 28.7-64 64-64s64 28.7 64 64v48H160v-48zm-48 48H48c-26.5 0-48 21.5-48 48V416c0 53 43 96 96 96H352c53 0 96-43 96-96V208c0-26.5-21.5-48-48-48H336V112C336 50.1 285.9 0 224 0S112 50.1 112 112v48zm24 48a24 24 0 1 1 0 48 24 24 0 1 1 0-48zm152 24a24 24 0 1 1 48 0 24 24 0 1 1-48 0z"/></svg>
        </div>
        <div class="title-area">
          <div class="step-label">STEP 2</div>
          <span class="title-text">앱 설치와 상품 연동</span>
        </div>
      </div>
      <span class="desc-text">고도몰에서 소스 앱을 설치하고, 라이브에서 판매할 상품을 연동합니다.</span>
      <div class="link-arrow">가이드 보기 →</div>
    </a>
  </div>

  <!-- 선택 기능 -->
  <div class="section-container">
    <div class="section-title">선택 기능</div>
    <div class="status-badge optional">필요에 따라 추가</div>
  </div>

  <div class="card-container">
    <a href="https://docs.sauce.im/docs/godomall-order" target="_blank" class="guide-card">
      <div class="card-header">
        <div class="icon-bg">
          <svg viewBox="0 0 576 512"><path d="M0 24C0 10.7 10.7 0 24 0H69.5c22 0 41.5 12.8 50.6 32h411c26.3 0 45.5 25 38.6 50.4l-41 152.3c-8.5 31.4-37 53.3-69.5 53.3H170.7l5.4 28.5c2.2 11.3 12.1 19.5 23.6 19.5H488c13.3 0 24 10.7 24 24s-10.7 24-24 24H199.7c-34.6 0-64.3-24.6-70.7-58.5L77.4 54.5c-.7-3.8-4-6.5-7.9-6.5H24C10.7 48 0 37.3 0 24zM128 464a48 48 0 1 1 96 0 48 48 0 1 1-96 0zm336-48a48 48 0 1 1 0 96 48 48 0 1 1 0-96z"/></svg>
        </div>
        <div class="title-area">
          <span class="title-text">주문 연동</span>
        </div>
      </div>
      <span class="desc-text">라이브 방송 중 발생한 주문 성과를 소스 대시보드에서 간편하게 확인하고 관리합니다.</span>
      <div class="link-arrow">가이드 보기 →</div>
    </a>

    <a href="https://docs.sauce.im/docs/godomall-showroom" target="_blank" class="guide-card">
      <div class="card-header">
        <div class="icon-bg">
          <svg viewBox="0 0 576 512"><path d="M528 32H48C21.5 32 0 53.5 0 80v352c0 26.5 21.5 48 48 48h480c26.5 0 48-21.5 48-48V80c0-26.5-21.5-48-48-48zm-352 96h224v64H176v-64zm224 256H176v-64h224v64zm0-96H176v-64h224v64z"/></svg>
        </div>
        <div class="title-area">
          <span class="title-text">쇼룸 연동</span>
        </div>
      </div>
      <span class="desc-text">쇼핑몰 메인 또는 전용 페이지에 쇼룸을 삽입, 기존 콘텐츠를 전시하고 라이브 캘린더를 표시해 구매 전환을 극대화합니다.</span>
      <div class="link-arrow">가이드 보기 →</div>
    </a>

    <a href="https://docs.sauce.im/docs/godomall-sauceclip" target="_blank" class="guide-card">
      <div class="card-header">
        <div class="icon-bg">
          <svg viewBox="0 0 512 512"><path d="M448 96c0-35.3-28.7-64-64-64H64C28.7 32 0 60.7 0 96V416c0 35.3 28.7 64 64 64H448c35.3 0 64-28.7 64-64V96zM320 160H192L256 32h128L320 160zM128 32l64 128H64c-17.7 0-32-14.3-32-32V96c0-17.7 14.3-32 32-32H128zM32 416V192H480V416c0 17.7-14.3 32-32 32H64c-17.7 0-32-14.3-32-32z"/></svg>
        </div>
        <div class="title-area">
          <span class="title-text">소스클립 연동</span>
        </div>
      </div>
      <span class="desc-text">쇼핑몰 메인 또는 전용 페이지에 숏폼 콘텐츠인 소스클립을 삽입해 시청자에게 노출합니다.</span>
      <div class="link-arrow">가이드 보기 →</div>
    </a>

    <a href="https://docs.sauce.im/docs/godomall-easy-integration-guide" target="_blank" class="guide-card">
  <div class="card-header">
    <div class="icon-bg">
      <svg viewBox="0 0 640 512">
        <path d="M392.8 1.2c-17-4.9-34.7 5-39.6 22l-128 448c-4.9 17 5 34.7 22 39.6s34.7-5 39.6-22l128-448c4.9-17-5-34.7-22-39.6zm80.6 120.1c-12.5 12.5-12.5 32.8 0 45.3L562.7 256l-89.4 89.4c-12.5 12.5-12.5 32.8 0 45.3s32.8 12.5 45.3 0l112-112c12.5-12.5 12.5-32.8 0-45.3l-112-112c-12.5-12.5-32.8-12.5-45.3 0zm-306.7 0c-12.5-12.5-32.8-12.5-45.3 0l-112 112c-12.5 12.5-12.5 32.8 0 45.3l112 112c12.5 12.5 32.8 12.5 45.3 0s12.5-32.8 0-45.3L77.3 256l89.4-89.4c12.5-12.5 12.5-32.8 0-45.3z"/>
      </svg>
    </div>
    <div class="title-area">
      <span class="title-text">연동 시 상세 기능</span>
    </div>
  </div>
  <span class="desc-text">쿠폰, 로그인, 리워드 등 고도몰 연동 시 작동하는 상세 기능을 확인합니다.</span>
  <div class="link-arrow">가이드 보기 →</div>
</a>

  </div>

</div>
`}</HTMLBlock>

<br />