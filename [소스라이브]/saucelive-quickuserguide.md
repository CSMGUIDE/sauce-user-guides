---
title: 라이브 운영 퀵가이드
excerpt: 소스라이브 신규 이용자를 위한 퀵 가이드로, 계정 발급, 상점 정보 설정, 라이브 편성 등 초기 세팅 단계를 순서대로 안내합니다.
deprecated: false
hidden: false
icon: ⚡
metadata:
  robots: index
---
<br />

소스라이브가 처음이라면, 아래 퀵 가이드를 참고해 더 쉽고 빠르게 시작해 보세요.

각 버튼을 클릭🖱️하면 상세 가이드를 확인하실 수 있습니다.

<br />

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>소스라이브 퀵가이드 - 옵션 B</title>
<style>
  @import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css');

  :root {
    --sauce-orange: #FF5F00;
    --sauce-light-orange: #fff5eb;
    --sauce-amber: #f59e0b;
    --border-gray: #e2e8f0;
    --text-main: #1e293b;
    --text-sub: #64748b;
    --dev-bg: #f6f7f9;
    --dev-border: #cbd5e1;
    --dev-text: #475569;
    --dev-accent: #64748b;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, sans-serif;
    color: var(--text-main);
    background: #fff;
    padding: 0 16px;
  }

  .wrapper { max-width: 960px; margin: 40px auto; }

  .guide-title {
    font-size: 1.5rem;
    font-weight: 800;
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 8px;
  }
  .guide-desc {
    font-size: 1.0rem;
    color: var(--text-sub);
    line-height: 1.6;
    margin-bottom: 36px;
  }

  .section-title {
    font-size: 0.82rem;
    font-weight: 900;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    padding: 6px 16px;
    border-radius: 20px;
    width: fit-content;
    margin-bottom: 16px;
  }
  .section-prep  { background: #e0f2fe; color: #0369a1; }
  .section-live  { background: #fef9c3; color: #854d0e; }
  .section-post  { background: #dcfce7; color: #166534; }

  .prep-layout {
    display: grid;
    grid-template-columns: 1fr 250px;
    gap: 20px;
    align-items: start;
    margin-bottom: 0;
  }

  .main-flow { display: flex; flex-direction: column; gap: 10px; }

  .step-card {
    display: flex;
    align-items: flex-start;
    gap: 18px;
    padding: 30px;
    background: #fff;
    border: 1px solid var(--border-gray);
    border-radius: 18px;
    text-decoration: none !important;
    transition: all 0.22s ease;
    color: inherit;
  }

  a.step-card:hover {
    transform: translateY(-3px);
    border-color: var(--sauce-orange);
    box-shadow: 0 10px 24px rgba(255, 95, 0, 0.08);
    background: var(--sauce-light-orange);
  }

  .step-num {
    flex-shrink: 0;
    width: 34px;
    height: 34px;
    border: 2px solid var(--sauce-orange);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 800;
    color: var(--sauce-orange);
    font-size: 0.85rem;
    background: #fff;
  }

  .step-info { flex: 1; }
  .step-name-row { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; margin-bottom: 6px; }
  .step-name { font-size: 1.1rem; font-weight: 700; }

  .step-desc {
    font-size: 1.0rem;
    color: var(--text-sub);
    line-height: 1.6;
  }

  .step-tip {
    display: flex;
    align-items: flex-start;
    gap: 6px;
    margin-top: 9px;
    font-size: 0.85rem;
    color: #7c3aed;
    background: #f5f3ff;
    border-radius: 8px;
    padding: 7px 11px;
    line-height: 1.5;
  }

  .tag-container { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 10px; }
  .sauce-tag {
    display: inline-flex;
    font-size: 12.5px;
    background: #f8fafc;
    padding: 6px 14px;
    border-radius: 8px;
    color: var(--text-main) !important;
    text-decoration: none !important;
    border: 1px solid var(--border-gray);
    font-weight: 600;
    transition: all 0.15s;
  }
  .sauce-tag:hover { background: var(--sauce-orange); color: #fff !important; border-color: var(--sauce-orange); }

  .step-connector {
    display: flex;
    padding-left: 35px;
    height: 14px;
  }
  .step-connector::before {
    content: '';
    display: block;
    width: 2px;
    height: 100%;
    background: var(--border-gray);
  }

  .dev-side-box {
    position: sticky;
    top: 24px;
    background: var(--dev-bg);
    border: 1.5px solid var(--border-gray);
    border-radius: 20px;
    padding: 22px 20px;
  }

  .dev-box-header {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-bottom: 14px;
  }

  .dev-box-icon {
    width: 36px;
    height: 36px;
    background: var(--dev-accent);
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 18px;
    flex-shrink: 0;
  }

  .dev-box-title {
    font-size: 0.95rem;
    font-weight: 800;
    color: #334155;
    line-height: 1.3;
  }

  .dev-box-subtitle {
    font-size: 0.78rem;
    color: #64748b;
    font-weight: 600;
  }

  .dev-box-desc {
    font-size: 1.0rem;
    color: #475569;
    line-height: 1.6;
    margin-bottom: 14px;
    padding-bottom: 14px;
    border-bottom: 1px solid var(--dev-border);
  }

  .dev-link-list { display: flex; flex-direction: column; gap: 6px; }

  .dev-link {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 9px 12px;
    background: #fff;
    border: 1px solid var(--dev-border);
    border-radius: 10px;
    text-decoration: none !important;
    font-size: 0.85rem;
    font-weight: 700;
    color: #475569 !important;
    transition: all 0.15s;
    white-space: nowrap;
  }
  .dev-link:hover {
    background: var(--sauce-orange);
    color: #fff !important;
    border-color: var(--sauce-orange);
    transform: translateX(3px);
  }

  .dev-link-arrow { margin-left: auto; font-size: 12px; opacity: 0.6; }

  .merge-banner {
    margin: 24px 0;
    background: rgba(255, 95, 0, 0.08);
    border: 1.5px solid rgba(255, 95, 0, 0.25);
    border-radius: 16px;
    padding: 16px 22px;
    display: flex;
    align-items: center;
    gap: 12px;
    color: var(--sauce-orange);
  }

  .merge-icon { font-size: 22px; flex-shrink: 0; }

  .merge-text-main {
    font-size: 0.95rem;
    font-weight: 800;
  }

  /* Tips */
  .tip-section {
    background: #fafbfc;
    border-radius: 22px;
    padding: 26px 28px;
    margin-top: 40px;
    border: 2px dashed #cbd5e1;
  }
  .tip-title {
    font-size: 0.95rem;
    font-weight: 800;
    color: var(--sauce-amber);
    display: flex;
    align-items: center;
    gap: 8px;
    margin-bottom: 14px;
  }
  .tip-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 10px; }
  .tip-item {
    background: #fff;
    padding: 18px 16px;
    border-radius: 12px;
    border: 1px solid var(--border-gray);
    text-decoration: none !important;
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
    transition: all 0.18s;
  }
  .tip-item:hover { border-color: var(--sauce-amber); transform: translateY(-2px); box-shadow: 0 4px 10px rgba(245,158,11,0.1); }
  .tip-item-header { display: flex; align-items: center; gap: 8px; }
  .tip-text { font-weight: 700; color: var(--text-main); font-size: 0.9rem; }
  .tip-desc { font-size: 0.82rem; color: var(--text-sub); line-height: 1.5; font-weight: 500; }

  @media (max-width: 700px) {
    .prep-layout { grid-template-columns: 1fr; }
    .dev-side-box { position: static; }
  }
</style>
</head>
<body>
<div class="wrapper">

  <div class="guide-title">
    <svg width="22" height="22" viewBox="0 0 24 24" fill="var(--sauce-orange)"><path d="M12 2L4.5 20.29l.71.71L12 18l6.79 3 .71-.71L12 2z"></path></svg>
    소스라이브 퀵 가이드 ⚡
  </div>
  <p class="guide-desc">어드민 계정 발급 후 자사몰 라이브를 위한 설정을 진행하고 라이브를 송출할 수 있습니다.<br>또한, 자사몰에서 노출하고자 하는 방식으로 자사몰 연동을 함께 진행해 주세요.</p>

  <!-- ───── 사전 준비 ───── -->
  <div class="section-title section-prep">사전 준비</div>

  <div class="prep-layout">
    <div class="main-flow">

      <a href="https://docs.sauce.im/docs/account-setup" target="_blank" class="step-card">
        <div class="step-num">1</div>
        <div class="step-info">
          <div class="step-name-row"><span class="step-name">계정 발급과 설정</span></div>
          <p class="step-desc">모비두 담당자로부터 마스터 계정을 발급받습니다. 운영 역할에 따라 하위 계정을 추가 발급할 수 있습니다.</p>
        </div>
      </a>

      <div class="step-connector"></div>

      <div class="step-card" style="cursor:default;">
        <div class="step-num">2</div>
        <div class="step-info">
          <div class="step-name-row"><span class="step-name">상점 정보와 카테고리 설정</span></div>
          <p class="step-desc">라이브 플레이어에 표시될 브랜드 프로필과 라이브 콘텐츠의 분류를 위한 카테고리를 설정합니다.</p>
          <div class="tag-container">
            <a href="https://docs.sauce.im/docs/live-prep-store-info" target="_blank" class="sauce-tag">상점 정보</a>
            <a href="https://docs.sauce.im/docs/live-prep-category" target="_blank" class="sauce-tag">카테고리</a>
          </div>
        </div>
      </div>

      <div class="step-connector"></div>

      <div class="step-card" style="cursor:default;">
        <div class="step-num">3</div>
        <div class="step-info">
          <div class="step-name-row"><span class="step-name">상품 등록</span></div>
          <p class="step-desc">라이브 중 소개할 상품을 미리 등록합니다. 개별 등록, 일괄 등록(엑셀 업로드), URL 크롤링 방식을 제공합니다.</p>
          <div class="tag-container">
            <a href="https://docs.sauce.im/docs/product-management#%EA%B0%9C%EB%B3%84-%EB%93%B1%EB%A1%9D" target="_blank" class="sauce-tag">개별 등록</a>
            <a href="https://docs.sauce.im/docs/product-management#%EC%9D%BC%EA%B4%84-%EB%93%B1%EB%A1%9D-%EC%97%91%EC%85%80-%EC%97%85%EB%A1%9C%EB%93%9C" target="_blank" class="sauce-tag">일괄 등록(엑셀)</a>
            <a href="https://docs.sauce.im/docs/product-management#%EC%83%81%ED%92%88-%ED%81%AC%EB%A1%A4%EB%A7%81" target="_blank" class="sauce-tag">상품 크롤링</a>
          </div>
        </div>
      </div>

    </div>

    <div class="dev-side-box">
      <div class="dev-box-header">
        <div class="dev-box-icon" style="background:#e2e8f0; font-size:16px;">⚙️</div>
        <div>
          <div class="dev-box-title">자사몰 연동</div>
          <div class="dev-box-subtitle">자사몰 연동 필요 시, 고객사 개발팀에서 진행</div>
        </div>
      </div>
      <p class="dev-box-desc">고객사 개발팀에서 자사몰에 소스라이브 플레이어를 설치하고 노출 방식을 구성합니다. 자사몰 환경에 따라 다양한 연동 방식을 선택할 수 있습니다.</p>
      <div class="dev-link-list">
        <a href="https://docs.sauce.im/docs/mall-integration" target="_blank" class="dev-link" style="background:#f8fafc; font-size:0.88rem; padding:11px 14px; border-radius:10px; border-width:1.5px; white-space:nowrap;" onmouseover="this.style.background='#FF5F00'; this.style.color='#fff'; this.style.borderColor='#FF5F00';" onmouseout="this.style.background='#f8fafc'; this.style.color='#475569'; this.style.borderColor='#cbd5e1';">
          🔗 자사몰 연동 가이드 <span class="dev-link-arrow">→</span>
        </a>
        <div style="font-size:0.78rem; color:#94a3b8; font-weight:600; margin:10px 0 6px 2px; letter-spacing:0.04em;">웹빌더 간편 연동</div>
        <a href="https://docs.sauce.im/docs/cafe24-intro" target="_blank" class="dev-link">카페24 <span class="dev-link-arrow">→</span></a>
        <a href="https://docs.sauce.im/docs/godomall-intro" target="_blank" class="dev-link">고도몰 <span class="dev-link-arrow">→</span></a>
        <a href="https://docs.sauce.im/docs/imweb-intro" target="_blank" class="dev-link">아임웹 <span class="dev-link-arrow">→</span></a>
        <a href="https://docs.sauce.im/docs/makeshop-intro" target="_blank" class="dev-link">메이크샵 <span class="dev-link-arrow">→</span></a>
        <a href="https://docs.sauce.im/docs/shopby-intro" target="_blank" class="dev-link">샵바이 <span class="dev-link-arrow">→</span></a>
      </div>
    </div>
  </div>

  <!-- 합류 배너 -->
  <div class="merge-banner">
    <div class="merge-icon">✅</div>
    <div>
      <div class="merge-text-main">어드민 설정과 자사몰 연동(선택)이 모두 완료되면 라이브를 시작할 수 있습니다</div>
    </div>
  </div>

  <!-- ───── 라이브 운영 ───── -->
  <div class="section-title section-live">라이브 운영</div>

  <a href="https://docs.sauce.im/docs/live-scheduling-intro" target="_blank" class="step-card">
    <div class="step-num">4</div>
    <div class="step-info">
      <div class="step-name-row"><span class="step-name">라이브 편성</span></div>
      <p class="step-desc">라이브 제목, 일정, 소개, 상품, 이벤트 등록 등 기본 정보를 작성하고 승인 완료 상태로 변경합니다.</p>
      <div class="step-tip">
        <ul style="margin:0; padding-left:16px; display:flex; flex-direction:column; gap:5px;">
          <li>리허설은 편성한 라이브를 복사해 테스트 라이브로 활용하세요.</li>
          <li>예정된 라이브의 ReLive(재방송)도 미리 설정할 수 있습니다.</li>
        </ul>
      </div>
    </div>
  </a>

  <div class="step-connector"></div>

  <div class="step-card" style="cursor:default;">
    <div class="step-num">5</div>
    <div class="step-info">
      <div class="step-name-row"><span class="step-name">라이브 송출</span></div>
      <p class="step-desc">모비두 제공 모바일 앱인 '소스 스튜디오' 또는 OBS와 외부 장비로 영상을 송출합니다. 유튜브 동시 송출도 지원합니다.</p>
      <div class="step-tip">⚠️ 송출 전 네트워크 환경을 반드시 확인하세요.</div>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/live-stream-network" target="_blank" class="sauce-tag">네트워크 확인</a>
        <a href="https://docs.sauce.im/docs/live-stream-mobile" target="_blank" class="sauce-tag">모바일 송출</a>
        <a href="https://docs.sauce.im/docs/live-stream-pc" target="_blank" class="sauce-tag">PC(OBS) 송출</a>
        <a href="https://docs.sauce.im/docs/live-stream-youtube" target="_blank" class="sauce-tag">다중 송출-유튜브</a>
      </div>
    </div>
  </div>

  <div class="step-connector"></div>

  <div class="step-card" style="cursor:default;">
    <div class="step-num">6</div>
    <div class="step-info">
      <div class="step-name-row"><span class="step-name">라이브 진행</span></div>
      <p class="step-desc">라이브콘솔에서 채팅, 상품 노출, 이벤트 진행 등 실시간으로 시청자와 소통하며 라이브를 운영합니다.</p>
      <div class="step-tip">💡 라이브콘솔에서는 실시간 분석 위젯과 프롬프터 기능도 제공합니다.</div>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/liveconsole-chat" target="_blank" class="sauce-tag">채팅</a>
        <a href="https://docs.sauce.im/docs/liveconsole-product" target="_blank" class="sauce-tag">상품</a>
        <a href="https://docs.sauce.im/docs/liveconsole-insert" target="_blank" class="sauce-tag">인서트</a>
        <a href="https://docs.sauce.im/docs/liveconsole-coupon" target="_blank" class="sauce-tag">쿠폰</a>
        <a href="https://docs.sauce.im/docs/liveconsole-events" target="_blank" class="sauce-tag">이벤트</a>
        <a href="https://docs.sauce.im/docs/liveconsole-event-reward" target="_blank" class="sauce-tag">리워드</a>
        <a href="https://docs.sauce.im/docs/liveconsole-analytics-widget" target="_blank" class="sauce-tag">실시간 통계</a>
        <a href="https://docs.sauce.im/docs/liveconsole-prompter" target="_blank" class="sauce-tag">프롬프터</a>
      </div>
    </div>
  </div>

  <div class="step-connector"></div>

  <a href="https://docs.sauce.im/docs/live-end" target="_blank" class="step-card">
    <div class="step-num">7</div>
    <div class="step-info">
      <div class="step-name-row"><span class="step-name">라이브 종료</span></div>
      <p class="step-desc">라이브를 종료하면 자동으로 VOD 콘텐츠로 전환됩니다.</p>
    </div>
  </a>

  <!-- ───── 라이브 후 ───── -->
  <div class="section-title section-post" style="margin-top:28px;">라이브 후</div>

  <a href="https://docs.sauce.im/docs/vod-relive" target="_blank" class="step-card">
    <div class="step-num">8</div>
    <div class="step-info">
      <div class="step-name-row"><span class="step-name">VOD 관리와 ReLive 편성</span></div>
      <p class="step-desc">종료된 라이브의 VOD를 관리하거나, ReLive(재방송)로 편성해 콘텐츠를 재활용할 수 있습니다.</p>
      <div class="step-tip">💡 VOD 직접 업로드도 지원하며, 시간 태그와 하이라이트 구간을 설정해 원하는 장면만 골라 활용할 수 있습니다.</div>
    </div>
  </a>

  <div class="step-connector"></div>

  <a href="https://docs.sauce.im/docs/live-analysis-intro" target="_blank" class="step-card">
    <div class="step-num">9</div>
    <div class="step-info">
      <div class="step-name-row"><span class="step-name">분석하기</span></div>
      <p class="step-desc">시청자 수, 유입 경로(FC), 상품 클릭률 등 라이브 성과 지표를 대시보드에서 확인합니다.</p>
      <div class="step-tip">💡 라이브 전·중·후 VOD까지 전 구간 분석 데이터를 제공합니다.</div>
    </div>
  </a>

  <!-- Tips -->
  <div class="tip-section">
    <div class="tip-title">💡 소스라이브 활용 TIP</div>
    <div class="tip-grid">
      <a href="https://docs.sauce.im/docs/live-tips" target="_blank" class="tip-item">
        <div class="tip-item-header"><span>✨</span><span class="tip-text">라이브 중 알아두기</span></div>
        <span class="tip-desc">편성표 복사, URL 변경, 송출 중 수정 등 라이브 운영 중 유용한 기능을 안내합니다.</span>
      </a>
      <a href="https://docs.sauce.im/docs/ai" target="_blank" class="tip-item">
        <div class="tip-item-header"><span>🤖</span><span class="tip-text">AI 활용 기능</span></div>
        <span class="tip-desc">AI 챗봇과 AI 보이스로 라이브 운영 효율을 개선합니다.</span>
      </a>
      <a href="https://docs.sauce.im/docs/showroom" target="_blank" class="tip-item">
        <div class="tip-item-header"><span>🖥️</span><span class="tip-text">쇼룸</span></div>
        <span class="tip-desc">라이브·VOD·클립 콘텐츠를 큐레이션해 자사몰 내 전용 전시 페이지를 구성합니다.</span>
      </a>
      <a href="https://docs.sauce.im/docs/live-operation-intro" target="_blank" class="tip-item">
        <div class="tip-item-header"><span>👥</span><span class="tip-text">방송 운영 정보 (스탭)</span></div>
        <span class="tip-desc">제작사, 판매사 등 협력사 담당자를 스탭으로 초대해 라이브를 함께 운영합니다.</span>
      </a>
    </div>
  </div>

</div>
</body>
</html>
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

<br />