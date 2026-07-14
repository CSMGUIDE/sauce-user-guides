---
title: Copy of 퀵 가이드
deprecated: false
hidden: true
metadata:
  robots: index
---
<br />

소스라이브가 처음이라면, 아래 퀵 가이드를 참고해 더 쉽고 빠르게 시작해 보세요.

각 버튼을 클릭🖱️하면 상세 가이드를 확인하실 수 있습니다.

<br />

<HTMLBlock>{`
<style>
  /* [LIBRARY] Sauce Design Common System -------------------------- */
  :root {
    --sauce-orange: #FF5F00;
    --sauce-light-orange: #fff5eb;
    --sauce-amber: #f59e0b;
    --border-gray: #e2e8f0;
    --text-main: #1e293b;
    --text-sub: #64748b;
    --bg-light: #f8fafc;
  }

  /* 공용 태그 스타일 (SauceLink, SauceLive 공통) */
  .sauce-tag {
    display: inline-flex;
    align-items: center;
    font-size: 12px;
    background: #f1f5f9;
    padding: 5px 12px;
    border-radius: 6px;
    color: var(--text-main) !important;
    text-decoration: none !important;
    border: 1px solid var(--border-gray);
    font-weight: 600;
    transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
    cursor: pointer;
  }

  .sauce-tag:hover {
    background: var(--sauce-orange);
    color: white !important;
    border-color: var(--sauce-orange);
    transform: translateY(-1px);
    box-shadow: 0 4px 8px rgba(255, 95, 0, 0.15);
  }

  .tag-container {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    margin-top: 14px;
  }

  /* [COMPONENT] Guide Map Layout ---------------------------------- */
  .guide-map-wrapper {
    max-width: 900px;
    margin: 40px auto;
    font-family: 'Pretendard', -apple-system, sans-serif;
    color: var(--text-main);
  }

  .map-header {
    font-size: 1.4rem;
    font-weight: 800;
    margin: 40px 0 20px 0;
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .step-card {
    display: flex;
    align-items: flex-start;
    gap: 20px;
    padding: 24px;
    margin-bottom: 16px;
    background: #fff;
    border: 1px solid var(--border-gray);
    border-radius: 20px;
    text-decoration: none !important;
    transition: all 0.3s ease;
    color: inherit;
  }

  /* 클릭 가능한 카드에만 호버 효과 */
  a.step-card:hover, div.step-card:hover {
    transform: translateY(-4px);
    border-color: var(--sauce-orange);
    box-shadow: 0 10px 25px rgba(255, 95, 0, 0.08);
    background-color: var(--sauce-light-orange);
  }

  .step-num-circle {
    flex-shrink: 0;
    width: 36px;
    height: 36px;
    border: 2px solid var(--sauce-orange);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 800;
    color: var(--sauce-orange);
    background: #fff;
  }

  .step-info { flex: 1; }

  .step-name {
    font-size: 1.15rem;
    font-weight: 700;
    color: var(--text-main);
    margin-bottom: 6px;
    display: block;
  }

  .step-summary {
    font-size: 0.95rem;
    color: var(--text-sub);
    line-height: 1.6;
    margin: 0;
  }

  /* Expert Tips Section */
  .tip-section {
    background-color: #fafbfc;
    border-radius: 24px;
    padding: 30px;
    margin-top: 60px;
    border: 2px dashed #cbd5e1;
  }

  .tip-header { color: var(--sauce-amber); margin-top: 0; }

  .tip-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 15px;
  }

  .tip-item {
    background: #fff;
    padding: 20px;
    border-radius: 16px;
    border: 1px solid var(--border-gray);
    text-decoration: none !important;
    transition: all 0.2s;
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .tip-item:hover {
    border-color: var(--sauce-amber);
    box-shadow: 0 4px 12px rgba(245, 158, 11, 0.1);
  }

  .tip-icon { font-size: 20px; }
  .tip-text { font-weight: 700; color: var(--text-main); font-size: 0.95rem; }

  @media (max-width: 600px) {
    .step-card { padding: 16px; gap: 12px; }
  }
</style>

<div class="guide-map-wrapper">

  <div class="map-header">
    <svg width="24" height="24" viewBox="0 0 24 24" fill="var(--sauce-orange)"><path d="M12 2L4.5 20.29l.71.71L12 18l6.79 3 .71-.71L12 2z"/></svg>
    소스라이브 퀵 가이드⚡
  </div>

  <a href="https://docs.sauce.im/docs/account-setup" target="_blank" class="step-card">
    <div class="step-num-circle">1</div>
    <div class="step-info">
      <span class="step-name">계정 발급과 설정</span>
      <p class="step-summary">모비두로부터 발급받은 마스터 계정 정보를 설정하고, 운영 목적에 맞는 하위 계정을 생성합니다.</p>
    </div>
  </a>

  <a href="https://docs.sauce.im/docs/mall-integration" target="_blank" class="step-card">
    <div class="step-num-circle">2</div>
    <div class="step-info">
      <span class="step-name">자사몰과 연동하기</span>
      <p class="step-summary">기본 플레이어 설치부터 운영 방향에 맞춰 다양한 인터랙션 기능까지 자사몰 내 라이브 시청 페이지를 구축합니다.</p>
    </div>
  </a>

  <div class="step-card">
    <div class="step-num-circle">3</div>
    <div class="step-info">
      <span class="step-name">상점 정보와 카테고리 설정</span>
      <p class="step-summary">브랜드의 정체성을 보여주는 상점 프로필 설정 및 콘텐츠 분류를 위한 카테고리를 설정합니다.</p>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/live-prep-store-info" target="_blank" class="sauce-tag">상점 정보</a>
        <a href="https://docs.sauce.im/docs/live-prep-category" target="_blank" class="sauce-tag">카테고리</a>
      </div>
    </div>
  </div>

  <div class="step-card">
    <div class="step-num-circle">4</div>
    <div class="step-info">
      <span class="step-name">상품 등록</span>
      <p class="step-summary">라이브 중 판매할 상품 정보를 미리 등록합니다. 다양한 등록 방식을 지원합니다.</p>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/product-management#%EA%B0%9C%EB%B3%84-%EB%93%B1%EB%A1%9D" target="_blank" class="sauce-tag">개별 등록</a>
        <a href="https://docs.sauce.im/docs/product-management#%EC%9D%BC%EA%B4%84-%EB%93%B1%EB%A1%9D-%EC%97%91%EC%85%80-%EC%97%85%EB%A1%9C%EB%93%9C" target="_blank" class="sauce-tag">일괄 등록(엑셀)</a>
        <a href="https://docs.sauce.im/docs/product-management#%EC%83%81%ED%92%88-%ED%81%AC%EB%A1%A4%EB%A7%81" target="_blank" class="sauce-tag">상품 크롤링</a>
      </div>
    </div>
  </div>

  <a href="https://docs.sauce.im/docs/live-scheduling-intro" target="_blank" class="step-card">
    <div class="step-num-circle">5</div>
    <div class="step-info">
      <span class="step-name">라이브 편성</span>
      <p class="step-summary">라이브를 편성하는 방법과 편성 화면의 각 설정 항목에 대해 상세히 안내합니다.</p>
    </div>
  </a>

  <div class="step-card">
    <div class="step-num-circle">6</div>
    <div class="step-info">
      <span class="step-name">라이브 송출</span>
      <p class="step-summary">모바일 앱 및 외부 장비(OBS 등)를 활용한 라이브 송출 절차를 설명합니다.</p>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/live-stream-mobile" target="_blank" class="sauce-tag">모바일 송출</a>
        <a href="https://docs.sauce.im/docs/live-stream-pc" target="_blank" class="sauce-tag">PC(OBS) 송출</a>
        <a href="https://docs.sauce.im/docs/live-stream-youtube" target="_blank" class="sauce-tag">다중 송출-유튜브</a>
      </div>
    </div>
  </div>

  <div class="step-card">
    <div class="step-num-circle">7</div>
    <div class="step-info">
      <span class="step-name">라이브콘솔로 실시간 운영</span>
      <p class="step-summary">채팅 관리, 상품 노출, 인서트 배너 및 퀴즈 등 라이브 중 운영과 관련된 기능을 제공하는 관리자 화면입니다.</p>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/liveconsole-chat" target="_blank" class="sauce-tag">채팅</a>
        <a href="https://docs.sauce.im/docs/liveconsole-product" target="_blank" class="sauce-tag">상품</a>
        <a href="https://docs.sauce.im/docs/liveconsole-insert" target="_blank" class="sauce-tag">인서트</a>
        <a href="https://docs.sauce.im/docs/liveconsole-coupon" target="_blank" class="sauce-tag">쿠폰</a>
        <a href="https://docs.sauce.im/docs/liveconsole-events" target="_blank" class="sauce-tag">구매인증, 메시지, 퀴즈, 투표</a>
        <a href="https://docs.sauce.im/docs/liveconsole-event-reward" target="_blank" class="sauce-tag">리워드</a>
        <a href="https://docs.sauce.im/docs/liveconsole-analytics-widget" target="_blank" class="sauce-tag">실시간 통계와 위젯</a>
        <a href="https://docs.sauce.im/docs/liveconsole-prompter" target="_blank" class="sauce-tag">프롬프터</a>
      </div>
    </div>
  </div>

  <a href="https://docs.sauce.im/docs/live-end" target="_blank" class="step-card">
    <div class="step-num-circle">8</div>
    <div class="step-info">
      <span class="step-name">라이브 종료</span>
      <p class="step-summary">진행 중이던 라이브를 종료합니다.</p>
    </div>
  </a>

  <a href="https://docs.sauce.im/docs/vod-relive" target="_blank" class="step-card">
    <div class="step-num-circle">9</div>
    <div class="step-info">
      <span class="step-name">VOD 관리와 ReLive 편성</span>
      <p class="step-summary">종료된 라이브의 VOD 전환을 확인하고, ReLive (재방송) 편성으로 콘텐츠를 효율적으로 사용할 수 있습니다.</p>
    </div>
  </a>

  <div class="step-card" style="cursor: default;">
    <div class="step-num-circle">10</div>
    <div class="step-info">
      <span class="step-name">분석하기</span>
      <p class="step-summary">시청자 수, 유입 경로, 전환율 등 콘텐츠 성과 지표를 대시보드에서 확인합니다.</p>
    </div>
  </div>

 <div class="tip-section">
    <div class="map-header tip-header">
      <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M15 14c.2-1 .7-1.7 1.5-2.5 1-.9 1.5-2.2 1.5-3.5A6 6 0 0 0 6 8c0 1 .2 2.2 1.5 3.5.7.7 1.3 1.5 1.5 2.5"></path><line x1="9" y1="18" x2="15" y2="18"></line><line x1="10" y1="22" x2="14" y2="22"></line></svg>
      소스라이브 Tips
    </div>
    <div class="tip-grid">
      <a href="https://docs.sauce.im/docs/live-tips" target="_blank" class="tip-item">
        <span class="tip-icon">✨</span>
        <span class="tip-text">라이브 중 알아두기</span>
      </a>
      <a href="https://docs.sauce.im/docs/ai" target="_blank" class="tip-item">
        <span class="tip-icon">🤖</span>
        <span class="tip-text">AI 활용 기능</span>
      </a>
      <a href="https://docs.sauce.im/docs/showroom" target="_blank" class="tip-item">
        <span class="tip-icon">🖥️</span>
        <span class="tip-text">쇼룸</span>
      </a>
      <a href="https://docs.sauce.im/docs/live-operation-intro" target="_blank" class="tip-item">
        <span class="tip-icon">👥</span>
        <span class="tip-text">방송 운영 정보 (스텝)</span>
      </a>
    </div>
  </div>

</div>
`}</HTMLBlock>

<br />

<br />

<br />

<HTMLBlock>{`
<style>
  /* [폰트] Pretendard 설정 */
  @import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css');

  .support-wrapper {
    max-width: 1200px;
    margin: 0 auto;
    font-family: 'Pretendard', -apple-system, sans-serif;
    padding-bottom: 60px;
  }

  .support-header-container {
    text-align: center;
    margin: 60px 0 30px 0;
  }

  /* 메인 타이틀: 도움이 필요하신가요? */
  .support-header {
    font-size: 1.35rem;
    font-weight: 800;
    color: #1e293b;
    margin-bottom: 8px;
    display: block;
  }

  /* 수정된 부분: 부연 설명 문구 스타일 */
  .support-subtext {
    font-size: 0.95rem;      /* 폰트 크기 축소 */
    font-weight: 400;       /* 글자 굵기 보통으로 변경 */
    color: #64748b;         /* 흐린 회색으로 톤다운 */
    line-height: 1.5;
    display: block;
  }

  .tip-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
    margin-top: 20px;
  }

  .tip-item {
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 12px;
    padding: 32px 24px;
    text-decoration: none !important;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    transition: all 0.2s ease-in-out;
    gap: 12px;
    box-sizing: border-box;
  }

  .tip-item:hover {
    transform: translateY(-3px);
    border-color: #FF5F00;
    box-shadow: 0 8px 16px rgba(255, 95, 0, 0.08);
  }

  .tip-icon {
    font-size: 24px;
    width: 48px;
    height: 48px;
    background: rgba(255, 95, 0, 0.08);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .tip-text {
    font-size: 1rem;
    font-weight: 700;
    color: #1e293b;
  }

  @media (max-width: 600px) {
    .tip-grid { grid-template-columns: 1fr; }
  }
</style>

<div class="support-wrapper">
  <div class="support-header-container">
    <b class="support-header">도움이 필요하신가요?</b>
    <span class="support-subtext">
      궁금하신 내용은 모비두 담당자에게 문의해주세요.
    </span>
  </div>

  <div class="tip-grid">
    <a href="mailto:csm@mobidoo.co.kr" class="tip-item">
      <div class="tip-icon">✉️</div>
      <span class="tip-text">메일로 문의</span>
    </a>

    <a href="https://pf.kakao.com/_CKxeSG" target="_blank" class="tip-item">
      <div class="tip-icon">💬</div>
      <span class="tip-text">카카오톡 채널로 문의</span>
    </a>
  </div>
</div>
`}</HTMLBlock>