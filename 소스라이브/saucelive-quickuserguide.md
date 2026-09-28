---
title: 라이브 운영 퀵가이드
excerpt: 소스라이브 신규 이용자를 위한 퀵 가이드로, 계정 발급, 상점 정보 설정, 라이브 편성 등 초기 세팅 단계를 순서대로 안내합니다.
deprecated: false
hidden: false
icon: ⚡
metadata:
  robots: index
---
소스라이브가 처음이라면, 아래 퀵 가이드를 참고해 더 쉽고 빠르게 시작해 보세요.

각 버튼을 클릭🖱️하면 상세 가이드를 확인하실 수 있습니다.

<br />

<HTMLBlock>{`
<!--
  [소스라이브 퀵 가이드 - 다크모드 대응판]
  ReadMe Custom HTML 블록에 이 코드 전체를 붙여넣으세요. (<html>, <body> 태그 불필요)

  주요 변경
  1) 전역 * / body 선택자 삭제 → 모든 규칙을 .slq-root 하위로 스코프 (페이지 배경 오염 원인 제거)
  2) 텍스트 색 하드코딩 제거 → color: inherit + opacity (테마 색을 그대로 따라감)
  3) 카드/박스 배경 #fff → 반투명 회색, 보더도 반투명
  4) 넓은 안내 블록은 반투명 배경 + 상속 텍스트 + 컬러 좌측 보더
  5) dev-link 의 인라인 style / onmouseover 제거 → 클래스로 통합
  ※ Pretendard @import 는 여러 블록에서 중복되므로, 여유 되면 프로젝트 Custom CSS 로 한 번만 옮기는 걸 권장합니다.
-->
<style>
 

  .slq-root {
    --sauce-orange: #FF5F00;
    --sauce-amber: #f59e0b;
    --sl-surface: rgba(148, 163, 184, 0.07);
    --sl-surface-strong: rgba(148, 163, 184, 0.13);
    --sl-border: rgba(148, 163, 184, 0.32);
    --sl-hover: rgba(255, 95, 0, 0.10);

    max-width: 960px;
    margin: 40px auto;
    padding: 0 16px;
    font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, sans-serif;
    color: inherit;
  }
  .slq-root *, .slq-root *::before, .slq-root *::after { box-sizing: border-box; }
  .slq-root p, .slq-root ul, .slq-root li { margin: 0; }
  .slq-root a { text-decoration: none !important; color: inherit; }

  /* ───── 헤더 ───── */
  .slq-root .guide-title {
    font-size: 1.5rem;
    font-weight: 800;
    color: inherit;
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 8px;
  }
  .slq-root .guide-desc {
    font-size: 1.0rem;
    color: inherit;
    opacity: 0.7;
    line-height: 1.6;
    margin-bottom: 36px;
  }

  /* ───── 섹션 배지 (자체 배경 + 자체 텍스트 → 양쪽 모드 모두 판독 가능) ───── */
  .slq-root .section-title {
    font-size: 0.82rem;
    font-weight: 900;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    padding: 6px 16px;
    border-radius: 20px;
    width: fit-content;
    margin-bottom: 16px;
  }
  .slq-root .section-prep { background: #dbeafe; color: #1d4ed8; }
  .slq-root .section-live { background: #fef3c7; color: #92400e; }
  .slq-root .section-post { background: #d1fae5; color: #047857; }

  /* ───── 레이아웃 ───── */
  .slq-root .prep-layout {
    display: grid;
    grid-template-columns: 1fr 250px;
    gap: 20px;
    align-items: start;
  }
  .slq-root .main-flow { display: flex; flex-direction: column; gap: 10px; }

  /* ───── 스텝 카드 ───── */
  .slq-root .step-card {
    display: flex;
    align-items: flex-start;
    gap: 18px;
    padding: 30px;
    background: var(--sl-surface);
    border: 1px solid var(--sl-border);
    border-radius: 18px;
    color: inherit;
    transition: transform 0.22s ease, border-color 0.22s ease,
                box-shadow 0.22s ease, background 0.22s ease;
  }
  .slq-root a.step-card:hover {
    transform: translateY(-3px);
    border-color: var(--sauce-orange);
    box-shadow: 0 10px 24px rgba(255, 95, 0, 0.14);
    background: var(--sl-hover);
  }

  .slq-root .step-num {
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
    background: transparent;
  }

  .slq-root .step-info { flex: 1; min-width: 0; }
  .slq-root .step-name-row {
    display: flex; align-items: center; gap: 8px;
    flex-wrap: wrap; margin-bottom: 6px;
  }
  .slq-root .step-name { font-size: 1.1rem; font-weight: 700; color: inherit; }
  .slq-root .step-desc {
    font-size: 1.0rem;
    color: inherit;
    opacity: 0.72;
    line-height: 1.6;
  }

  /* 팁 박스: 반투명 배경 + 상속 텍스트 (다크모드에서도 항상 보임) */
  .slq-root .step-tip {
    display: flex;
    align-items: flex-start;
    gap: 6px;
    margin-top: 9px;
    font-size: 0.85rem;
    color: inherit;
    opacity: 0.85;
    background: rgba(139, 92, 246, 0.12);
    border-left: 3px solid rgba(139, 92, 246, 0.55);
    border-radius: 8px;
    padding: 8px 12px;
    line-height: 1.55;
  }

  /* ───── 태그 ───── */
  .slq-root .tag-container { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 10px; }
  .slq-root .sauce-tag {
    display: inline-flex;
    font-size: 12.5px;
    background: var(--sl-surface-strong);
    padding: 6px 14px;
    border-radius: 8px;
    color: inherit;
    border: 1px solid var(--sl-border);
    font-weight: 600;
    transition: all 0.15s;
  }
  .slq-root .sauce-tag:hover {
    background: var(--sauce-orange);
    color: #fff;
    border-color: var(--sauce-orange);
  }

  /* ───── 커넥터 ───── */
  .slq-root .step-connector { display: flex; padding-left: 35px; height: 14px; }
  .slq-root .step-connector::before {
    content: '';
    display: block;
    width: 2px;
    height: 100%;
    background: var(--sl-border);
  }

  /* ───── 자사몰 연동 사이드 박스 ───── */
  .slq-root .dev-side-box {
    position: sticky;
    top: 24px;
    background: var(--sl-surface);
    border: 1.5px solid var(--sl-border);
    border-radius: 20px;
    padding: 22px 20px;
  }
  .slq-root .dev-box-header {
    display: flex; align-items: center; gap: 8px; margin-bottom: 14px;
  }
  .slq-root .dev-box-icon {
    width: 36px; height: 36px;
    background: var(--sl-surface-strong);
    border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    font-size: 16px; line-height: 1;
    flex-shrink: 0;
  }
  .slq-root .dev-box-title {
    font-size: 0.95rem; font-weight: 800; color: inherit; line-height: 1.3;
  }
  .slq-root .dev-box-subtitle {
    font-size: 0.78rem; color: inherit; opacity: 0.6; font-weight: 600;
  }
  .slq-root .dev-box-desc {
    font-size: 0.95rem;
    color: inherit;
    opacity: 0.75;
    line-height: 1.6;
    margin-bottom: 14px;
    padding-bottom: 14px;
    border-bottom: 1px solid var(--sl-border);
  }
  .slq-root .dev-link-list { display: flex; flex-direction: column; gap: 6px; }
  .slq-root .dev-link {
    display: flex; align-items: center; gap: 8px;
    padding: 9px 12px;
    background: var(--sl-surface-strong);
    border: 1px solid var(--sl-border);
    border-radius: 10px;
    font-size: 0.85rem;
    font-weight: 700;
    color: inherit;
    transition: all 0.15s;
    white-space: nowrap;
  }
  .slq-root .dev-link.is-primary { padding: 11px 14px; font-size: 0.88rem; border-width: 1.5px; }
  .slq-root .dev-link:hover {
    background: var(--sauce-orange);
    color: #fff;
    border-color: var(--sauce-orange);
    transform: translateX(3px);
  }
  .slq-root .dev-link-arrow { margin-left: auto; font-size: 12px; opacity: 0.6; }
  .slq-root .dev-group-label {
    font-size: 0.78rem;
    color: inherit;
    opacity: 0.55;
    font-weight: 600;
    margin: 10px 0 6px 2px;
    letter-spacing: 0.04em;
  }

  /* ───── 합류 배너 ───── */
  .slq-root .merge-banner {
    margin: 24px 0;
    background: rgba(255, 95, 0, 0.10);
    border: 1.5px solid rgba(255, 95, 0, 0.30);
    border-radius: 16px;
    padding: 16px 22px;
    display: flex;
    align-items: center;
    gap: 12px;
    color: var(--sauce-orange);
  }
  .slq-root .merge-icon { font-size: 22px; flex-shrink: 0; line-height: 1; }
  .slq-root .merge-text-main { font-size: 0.95rem; font-weight: 800; }

  /* ───── TIP 섹션 ───── */
  .slq-root .tip-section {
    background: var(--sl-surface);
    border: 2px dashed var(--sl-border);
    border-radius: 22px;
    padding: 26px 28px;
    margin-top: 40px;
  }
  .slq-root .tip-title {
    font-size: 0.95rem;
    font-weight: 800;
    color: var(--sauce-amber);
    display: flex;
    align-items: center;
    gap: 8px;
    margin-bottom: 14px;
  }
  .slq-root .tip-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
    gap: 10px;
  }
  .slq-root .tip-item {
    background: var(--sl-surface-strong);
    padding: 18px 16px;
    border-radius: 12px;
    border: 1px solid var(--sl-border);
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
    color: inherit;
    transition: all 0.18s;
  }
  .slq-root .tip-item:hover {
    border-color: var(--sauce-amber);
    transform: translateY(-2px);
    box-shadow: 0 4px 10px rgba(245, 158, 11, 0.18);
  }
  .slq-root .tip-item-header { display: flex; align-items: center; gap: 8px; }
  .slq-root .tip-text { font-weight: 700; color: inherit; font-size: 0.9rem; }
  .slq-root .tip-desc {
    font-size: 0.82rem; color: inherit; opacity: 0.68;
    line-height: 1.5; font-weight: 500;
  }

  @media (max-width: 700px) {
    .slq-root .prep-layout { grid-template-columns: 1fr; }
    .slq-root .dev-side-box { position: static; }
  }
</style>

<div class="slq-root">

  <div class="guide-title">
    <svg width="22" height="22" viewBox="0 0 24 24" fill="var(--sauce-orange)" aria-hidden="true"><path d="M12 2L4.5 20.29l.71.71L12 18l6.79 3 .71-.71L12 2z"></path></svg>
    소스라이브 퀵 가이드 ⚡
  </div>
  <p class="guide-desc">어드민 계정 발급 후 자사몰 라이브를 위한 설정을 진행하고 라이브를 송출할 수 있습니다.<br>또한, 자사몰에서 노출하고자 하는 방식으로 자사몰 연동을 함께 진행해 주세요.</p>

  <!-- ───── 사전 준비 ───── -->
  <div class="section-title section-prep">사전 준비</div>

  <div class="prep-layout">
    <div class="main-flow">

      <a href="https://docs.sauce.im/docs/account-setup" target="_blank" rel="noopener" class="step-card">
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
            <a href="https://docs.sauce.im/docs/live-prep-store-info" target="_blank" rel="noopener" class="sauce-tag">상점 정보</a>
            <a href="https://docs.sauce.im/docs/live-prep-category" target="_blank" rel="noopener" class="sauce-tag">카테고리</a>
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
            <a href="https://docs.sauce.im/docs/product-management#%EA%B0%9C%EB%B3%84-%EB%93%B1%EB%A1%9D" target="_blank" rel="noopener" class="sauce-tag">개별 등록</a>
            <a href="https://docs.sauce.im/docs/product-management#%EC%9D%BC%EA%B4%84-%EB%93%B1%EB%A1%9D-%EC%97%91%EC%85%80-%EC%97%85%EB%A1%9C%EB%93%9C" target="_blank" rel="noopener" class="sauce-tag">일괄 등록(엑셀)</a>
            <a href="https://docs.sauce.im/docs/product-management#%EC%83%81%ED%92%88-%ED%81%AC%EB%A1%A4%EB%A7%81" target="_blank" rel="noopener" class="sauce-tag">상품 크롤링</a>
          </div>
        </div>
      </div>

    </div>

    <div class="dev-side-box">
      <div class="dev-box-header">
        <div class="dev-box-icon">⚙️</div>
        <div>
          <div class="dev-box-title">자사몰 연동</div>
          <div class="dev-box-subtitle">자사몰 연동 필요 시, 고객사 개발팀에서 진행</div>
        </div>
      </div>
      <p class="dev-box-desc">고객사 개발팀에서 자사몰에 소스라이브 플레이어를 설치하고 노출 방식을 구성합니다. 자사몰 환경에 따라 다양한 연동 방식을 선택할 수 있습니다.</p>
      <div class="dev-link-list">
        <a href="https://docs.sauce.im/docs/mall-integration" target="_blank" rel="noopener" class="dev-link is-primary">

          🔗 자사몰 연동 가이드 <span class="dev-link-arrow">→</span>
        </a>
        <div class="dev-group-label">웹빌더 간편 연동</div>
        <a href="https://docs.sauce.im/docs/cafe24-intro" target="_blank" rel="noopener" class="dev-link">카페24 <span class="dev-link-arrow">→</span></a>
        <a href="https://docs.sauce.im/docs/godomall-intro" target="_blank" rel="noopener" class="dev-link">고도몰 <span class="dev-link-arrow">→</span></a>
        <a href="https://docs.sauce.im/docs/imweb-intro" target="_blank" rel="noopener" class="dev-link">아임웹 <span class="dev-link-arrow">→</span></a>
        <a href="https://docs.sauce.im/docs/makeshop-intro" target="_blank" rel="noopener" class="dev-link">메이크샵 <span class="dev-link-arrow">→</span></a>
        <a href="https://docs.sauce.im/docs/shopby-intro" target="_blank" rel="noopener" class="dev-link">샵바이 <span class="dev-link-arrow">→</span></a>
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

  <a href="https://docs.sauce.im/docs/live-scheduling-intro" target="_blank" rel="noopener" class="step-card">
    <div class="step-num">4</div>
    <div class="step-info">
      <div class="step-name-row"><span class="step-name">라이브 편성</span></div>
      <p class="step-desc">라이브 제목, 일정, 소개, 상품, 이벤트 등록 등 기본 정보를 작성하고 승인 완료 상태로 변경합니다.</p>
      <div class="step-tip">
        <ul style="padding-left:16px; display:flex; flex-direction:column; gap:5px;">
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
        <a href="https://docs.sauce.im/docs/live-stream-network" target="_blank" rel="noopener" class="sauce-tag">네트워크 확인</a>
        <a href="https://docs.sauce.im/docs/live-stream-mobile" target="_blank" rel="noopener" class="sauce-tag">모바일 송출</a>
        <a href="https://docs.sauce.im/docs/live-stream-pc" target="_blank" rel="noopener" class="sauce-tag">PC(OBS) 송출</a>
        <a href="https://docs.sauce.im/docs/live-stream-youtube" target="_blank" rel="noopener" class="sauce-tag">다중 송출-유튜브</a>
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
        <a href="https://docs.sauce.im/docs/liveconsole-chat" target="_blank" rel="noopener" class="sauce-tag">채팅</a>
        <a href="https://docs.sauce.im/docs/liveconsole-product" target="_blank" rel="noopener" class="sauce-tag">상품</a>
        <a href="https://docs.sauce.im/docs/liveconsole-insert" target="_blank" rel="noopener" class="sauce-tag">인서트</a>
        <a href="https://docs.sauce.im/docs/liveconsole-coupon" target="_blank" rel="noopener" class="sauce-tag">쿠폰</a>
        <a href="https://docs.sauce.im/docs/liveconsole-events" target="_blank" rel="noopener" class="sauce-tag">이벤트</a>
        <a href="https://docs.sauce.im/docs/liveconsole-event-reward" target="_blank" rel="noopener" class="sauce-tag">리워드</a>
        <a href="https://docs.sauce.im/docs/liveconsole-analytics-widget" target="_blank" rel="noopener" class="sauce-tag">실시간 통계</a>
        <a href="https://docs.sauce.im/docs/liveconsole-prompter" target="_blank" rel="noopener" class="sauce-tag">프롬프터</a>
      </div>
    </div>
  </div>

  <div class="step-connector"></div>

  <a href="https://docs.sauce.im/docs/live-end" target="_blank" rel="noopener" class="step-card">
    <div class="step-num">7</div>
    <div class="step-info">
      <div class="step-name-row"><span class="step-name">라이브 종료</span></div>
      <p class="step-desc">라이브를 종료하면 자동으로 VOD 콘텐츠로 전환됩니다.</p>
    </div>
  </a>

  <!-- ───── 라이브 후 ───── -->
  <div class="section-title section-post" style="margin-top:28px;">라이브 후</div>

  <a href="https://docs.sauce.im/docs/vod-relive" target="_blank" rel="noopener" class="step-card">
    <div class="step-num">8</div>
    <div class="step-info">
      <div class="step-name-row"><span class="step-name">VOD 관리와 ReLive 편성</span></div>
      <p class="step-desc">종료된 라이브의 VOD를 관리하거나, ReLive(재방송)로 편성해 콘텐츠를 재활용할 수 있습니다.</p>
      <div class="step-tip">💡 VOD 직접 업로드도 지원하며, 시간 태그와 하이라이트 구간을 설정해 원하는 장면만 골라 활용할 수 있습니다.</div>
    </div>
  </a>

  <div class="step-connector"></div>

  <a href="https://docs.sauce.im/docs/live-analysis-intro" target="_blank" rel="noopener" class="step-card">
    <div class="step-num">9</div>
    <div class="step-info">
      <div class="step-name-row"><span class="step-name">분석하기</span></div>
      <p class="step-desc">시청자 수, 유입 경로(FC), 상품 클릭률 등 라이브 성과 지표를 대시보드에서 확인합니다.</p>
      <div class="step-tip">💡 라이브 전·중·후 VOD까지 전 구간 분석 데이터를 제공합니다.</div>
    </div>
  </a>

  <!-- TIP -->
  <div class="tip-section">
    <div class="tip-title">💡 소스라이브 활용 TIP</div>
    <div class="tip-grid">
      <a href="https://docs.sauce.im/docs/live-tips" target="_blank" rel="noopener" class="tip-item">
        <div class="tip-item-header"><span>✨</span><span class="tip-text">라이브 중 알아두기</span></div>
        <span class="tip-desc">편성표 복사, URL 변경, 송출 중 수정 등 라이브 운영 중 유용한 기능을 안내합니다.</span>
      </a>
      <a href="https://docs.sauce.im/docs/ai" target="_blank" rel="noopener" class="tip-item">
        <div class="tip-item-header"><span>🤖</span><span class="tip-text">AI 활용 기능</span></div>
        <span class="tip-desc">AI 챗봇과 AI 보이스로 라이브 운영 효율을 개선합니다.</span>
      </a>
      <a href="https://docs.sauce.im/docs/showroom" target="_blank" rel="noopener" class="tip-item">
        <div class="tip-item-header"><span>🖥️</span><span class="tip-text">쇼룸</span></div>
        <span class="tip-desc">라이브·VOD·클립 콘텐츠를 큐레이션해 자사몰 내 전용 전시 페이지를 구성합니다.</span>
      </a>
      <a href="https://docs.sauce.im/docs/live-operation-intro" target="_blank" rel="noopener" class="tip-item">
        <div class="tip-item-header"><span>👥</span><span class="tip-text">방송 운영 정보 (스탭)</span></div>
        <span class="tip-desc">제작사, 판매사 등 협력사 담당자를 스탭으로 초대해 라이브를 함께 운영합니다.</span>
      </a>
    </div>
  </div>

</div>
`}</HTMLBlock>

<br />

<br />

<br />

<HTMLBlock>{`
<!--
  [문의 블록 - 다크모드 대응 수정본]
  변경 요약
  1) @import 제거 (폰트는 프로젝트 Custom CSS에서 1회만 로드 권장)
  2) 모든 선택자를 .support-wrapper 하위로 스코프 + sup- 프리픽스로 클래스명 충돌 제거
     (기존 .tip-grid/.tip-item/.tip-text/.tip-icon 는 퀵가이드 블록과 이름이 겹쳤음)
  3) 텍스트 색상 하드코딩(#1e293b, #64748b) 제거 → color: inherit + opacity
     ReadMe 테마 텍스트 색을 그대로 따라가므로 라이트/다크 모두 안전
  4) 카드 배경/보더를 반투명 회색으로 → 다크모드에서도 자연스럽게 보임
  5) 전역 * / body 선택자 사용 안 함 (페이지 전체 오염 방지)
-->
<style>
  .support-wrapper {
    --sup-orange: #FF5F00;
    --sup-surface: rgba(148, 163, 184, 0.07);
    --sup-border: rgba(148, 163, 184, 0.32);

    max-width: 1200px;
    margin: 0 auto;
    padding-bottom: 60px;
    font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    color: inherit;
  }
  .support-wrapper * { box-sizing: border-box; }

  .support-wrapper .sup-header-container {
    text-align: center;
    margin: 60px 0 30px 0;
  }

  /* 메인 타이틀 */
  .support-wrapper .sup-header {
    display: block;
    font-size: 1.35rem;
    font-weight: 800;
    color: inherit;
    margin-bottom: 8px;
  }

  /* 부연 설명 문구 */
  .support-wrapper .sup-subtext {
    display: block;
    font-size: 0.95rem;
    font-weight: 400;
    line-height: 1.5;
    color: inherit;
    opacity: 0.65;
  }

  .support-wrapper .sup-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
    margin-top: 20px;
  }

  .support-wrapper .sup-card {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 12px;
    padding: 32px 24px;
    background: var(--sup-surface);
    border: 1px solid var(--sup-border);
    border-radius: 12px;
    text-decoration: none !important;
    color: inherit !important;
    transition: transform 0.2s ease-in-out,
                border-color 0.2s ease-in-out,
                box-shadow 0.2s ease-in-out;
  }
  .support-wrapper .sup-card:hover {
    transform: translateY(-3px);
    border-color: var(--sup-orange);
    box-shadow: 0 8px 16px rgba(255, 95, 0, 0.14);
  }

  .support-wrapper .sup-icon {
    width: 48px;
    height: 48px;
    font-size: 24px;
    line-height: 1;
    background: rgba(255, 95, 0, 0.12);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .support-wrapper .sup-text {
    font-size: 1rem;
    font-weight: 700;
    color: inherit;
  }

  @media (max-width: 600px) {
    .support-wrapper .sup-grid { grid-template-columns: 1fr; }
  }
</style>

<div class="support-wrapper">
  <div class="sup-header-container">
    <b class="sup-header">도움이 필요하신가요?</b>
    <span class="sup-subtext">

      궁금하신 내용은 모비두 담당자에게 문의해 주세요.
    </span>
  </div>
  <div class="sup-grid">
    <a href="mailto:csm_sol@mobidoo.co.kr" class="sup-card">
      <div class="sup-icon">✉️</div>
      <span class="sup-text">메일로 문의</span>
    </a>
    <a href="https://pf.kakao.com/_CKxeSG" target="_blank" rel="noopener" class="sup-card">
      <div class="sup-icon">💬</div>
      <span class="sup-text">카카오톡 채널로 문의</span>
    </a>
  </div>
</div>
`}</HTMLBlock>
