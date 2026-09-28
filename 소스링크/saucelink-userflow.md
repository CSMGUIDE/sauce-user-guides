---
title: 링크 운영 퀵 가이드
excerpt: >-
  소스링크를 처음 사용하는 고객사를 기준으로 계정 생성부터 연동, 캠페인 운영, 성과 분석 및 정산까지의 전체 흐름을 한눈에 확인할 수 있어,
  소스링크 이용 과정을 빠르게 이해할 수 있도록 안내합니다.
deprecated: false
hidden: false
icon: ⚡
metadata:
  robots: index
---
<br />

<br />


<Image src="https://files.readme.io/2ecca16c41c26e84bd14242ebe1146f5fadee05e2fb26eb8fee4983b561b4990-260701____LI___1.png" align="center" />


<br />

아래 퀵 가이드를 참고해 더 쉽고 빠르게 시작해 보세요. 각 버튼을 클릭🖱️하면 상세 가이드를 확인하실 수 있습니다.

<br />

<br />

<HTMLBlock>{`
<style>
  @import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css');

  :root {
    --sauce-orange: #FF5F00;
    --sauce-light-orange: #fff5eb;
    --border-gray: #e2e8f0;
    --text-main: #1e293b;
    --text-sub: #64748b;
    --bg-light: #f8fafc;
    --sauce-blue: #50C1E9;
  }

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
    color: var(--text-main);
  }

  /* --- 그룹 컨테이너 (선 제거 → 배경색 구분) --- */
  .group-container {
    position: relative;
    background-color: var(--bg-light);
    border: 1px solid var(--border-gray);
    border-radius: 24px;
    padding: 48px 24px 20px 24px;
    margin-bottom: 16px;
  }

  .group-container.customer-only {
    background-color: #fff8f5;
    border-color: #ffd4b8;
  }

  /* --- 역할 뱃지 (아이콘 포함 pill 스타일) --- */
  .group-label-wrapper {
    position: absolute;
    top: 14px; left: 20px;
    display: flex; gap: 6px;
    align-items: center;
  }

  .role-badge {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    font-size: 11px;
    font-weight: 700;
    padding: 3px 10px 3px 7px;
    border-radius: 100px;
  }

  .role-badge svg {
    width: 13px; height: 13px;
    flex-shrink: 0;
  }

  .role-mobidoo {
    background: #e2e8f0;
    color: #475569;
    border: 1px solid #cbd5e1;
  }

  .role-customer {
    background: var(--sauce-orange);
    color: #ffffff;
  }

  /* --- 스텝 카드 --- */
  .step-card {
    display: flex;
    align-items: flex-start;
    gap: 20px;
    padding: 24px;
    margin-bottom: 16px;
    background: #ffffff;
    border: 1px solid var(--border-gray);
    border-radius: 20px;
    text-decoration: none !important;
    color: var(--text-main) !important;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  }

  div.step-card { cursor: default; }

  .step-card:not(.no-hover):hover {
    transform: translateY(-4px);
    border-color: var(--sauce-orange);
    box-shadow: 0 10px 25px rgba(255, 95, 0, 0.08);
    background-color: var(--sauce-light-orange);
  }

  .step-num-circle {
    flex-shrink: 0;
    width: 36px; height: 36px;
    border: 2px solid var(--sauce-orange);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-weight: 800; color: var(--sauce-orange);
    background: #ffffff;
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

  /* --- 하위 버튼 --- */
  .sub-button-container { display: flex; gap: 10px; margin-top: 15px; }
  .sub-button {
    flex: 1; padding: 10px; text-align: center;
    background: #ffffff; border: 1px solid var(--sauce-orange);
    border-radius: 8px; color: var(--sauce-orange);
    font-size: 13px; font-weight: 700; text-decoration: none;
    transition: all 0.2s;
  }
  .sub-button:hover { background: var(--sauce-orange); color: #ffffff; }

  .step-badge {
    display: inline-block; font-size: 10px; font-weight: 800;
    color: var(--sauce-orange); background: var(--sauce-light-orange);
    padding: 2px 8px; border-radius: 4px; margin-bottom: 6px;
    border: 1px solid var(--sauce-orange);
  }

  .flow-divider { border-top: 2px solid var(--border-gray); margin: 40px 0 20px 0; }
  .common-desc { font-size: 1.05rem; font-weight: 700; color: var(--text-main); padding: 0 10px 20px 10px; line-height: 1.5; }

  .link-tag-container { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 12px; }
  .link-tag {
    text-decoration: none; font-size: 12px; color: var(--sauce-orange);
    background: #ffffff; padding: 5px 12px; border-radius: 6px;
    border: 1px solid var(--sauce-orange); font-weight: 600; transition: all 0.2s;
  }
  .link-tag:hover { background: var(--sauce-orange); color: #ffffff; }

  /* --- 캠페인 유형 카드 그리드 (6번) --- */
  .campaign-type-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-top: 16px;
  }

  .campaign-type-card {
    background: #fff8f5;
    border: 1px solid #ffd4b8;
    border-radius: 12px;
    padding: 14px 16px;
    text-decoration: none !important;
    color: var(--text-main) !important;
    transition: all 0.2s;
    display: block;
  }

  .campaign-type-card:hover {
    border-color: var(--sauce-orange);
    box-shadow: 0 4px 12px rgba(255, 95, 0, 0.1);
    background-color: var(--sauce-light-orange);
  }

  .campaign-type-label {
    font-size: 12px;
    font-weight: 800;
    color: var(--sauce-orange);
    background: #ffffff;
    border: 1px solid var(--sauce-orange);
    border-radius: 4px;
    padding: 2px 8px;
    display: inline-block;
    margin-bottom: 8px;
  }

  .campaign-type-name {
    font-size: 1rem;
    font-weight: 700;
    color: var(--text-main);
    display: block;
    margin-bottom: 6px;
  }

  .campaign-type-desc {
    font-size: 0.88rem;
    color: var(--text-sub);
    line-height: 1.6;
  }

  /* --- 팁 섹션 --- */
  .tip-section { background-color: #fafbfc; border-radius: 24px; padding: 30px; margin-top: 60px; border: 2px dashed #cbd5e1; }
  .tip-header { color: #f59e0b; margin-top: 0; }
  .guide-tip-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 15px; }

  .guide-tip-item {
    background: #ffffff; padding: 20px; border-radius: 16px;
    border: 1px solid var(--border-gray); text-decoration: none !important;
    color: var(--text-main) !important;
    transition: all 0.2s; display: flex; align-items: center; justify-content: center; gap: 12px;
  }
  .guide-tip-item:hover { border-color: #f59e0b; box-shadow: 0 4px 12px rgba(245, 158, 11, 0.1); }
  .guide-tip-item.has-desc { flex-direction: column; text-align: center; }

  .tip-icon { font-size: 20px; color: #f59e0b; }
  .tip-text { font-weight: 700; font-size: 0.95rem; color: var(--text-main); }
  .tip-desc { display: block; font-size: 13px; color: var(--text-sub); font-weight: 500; margin-top: 4px; }

  @media (max-width: 768px) {
    .campaign-type-grid { grid-template-columns: 1fr; }
    .step-card { padding: 16px; }
    .group-container { padding: 48px 16px 20px 16px; }
  }
</style>

<div class="guide-map-wrapper">

  <div class="map-header">
    <svg width="24" height="24" viewBox="0 0 24 24" fill="#FF5F00"><path d="M12 2L4.5 20.29l.71.71L12 18l6.79 3 .71-.71L12 2z"></path></svg>
    소스링크 퀵 가이드 ⚡
  </div>

  <!-- STEP 1: 모비두 + 고객사 -->
  <div class="group-container">
    <div class="group-label-wrapper">
      <span class="role-badge role-mobidoo">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="18" height="18" rx="2"></rect><path d="M3 9h18M9 21V9"></path></svg>
        모비두
      </span>
      <span class="role-badge role-customer">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"></path><circle cx="9" cy="7" r="4"></circle><path d="M23 21v-2a4 4 0 0 0-3-3.87"></path><path d="M16 3.13a4 4 0 0 1 0 7.75"></path></svg>
        고객사
      </span>
    </div>

    <div class="step-card">
      <div class="step-num-circle">1</div>
      <div class="step-info">
        <span class="step-name">계정 발급 및 설정</span>
        <p class="step-summary">계약 체결 후 어드민 계정을 설정합니다.<br> <b>도메인 ID(파트너 ID와 동일하게 설정하거나 변경 가능)</b>, <b>정산 주기</b>, <b>수수료율</b> 등 핵심 정보를 모비두 담당자에게 전달합니다.</p>
      </div>
    </div>
  </div>

  <!-- STEP 2~8: 고객사 운영 -->
  <div class="group-container customer-only">
    <div class="group-label-wrapper">
      <span class="role-badge role-customer">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"></path><circle cx="9" cy="7" r="4"></circle><path d="M23 21v-2a4 4 0 0 0-3-3.87"></path><path d="M16 3.13a4 4 0 0 1 0 7.75"></path></svg>
        고객사 운영
      </span>
    </div>

    <div class="step-card">
      <div class="step-num-circle">2</div>
      <div class="step-info">
        <span class="step-name">연동하기</span>
        <p class="step-summary">소스링크는 웹빌더, MMP, Web SDK 연동 방식을 지원하며, 고객사 직접 구현이 필요합니다. <br>
          <span style="color: #FF5F00; font-weight: 800; display: block; margin-top: 6px;">⚠️ MMP와 Web SDK 연동 방식은 정확한 정산을 위해 정산 데이터 연동(SFTP 설정)이 필수로 추가되어야 합니다. ⚠️</span>
        </p>
        <div style="margin-top: 16px; display: flex; flex-direction: column; gap: 12px;">
          <div>
            <div style="font-size: 0.85rem; font-weight: 800; color: var(--text-main); margin-bottom: 6px;">웹빌더</div>
            <div class="link-tag-container" style="margin-top: 0;">
              <a href="https://docs.sauce.im/docs/saucelink-cafe24" target="_blank" class="link-tag">🔗 카페24 설치 및 연동 가이드</a>
              <a href="https://docs.sauce.im/docs/saucelink-godomall" target="_blank" class="link-tag">🔗 고도몰 설치 및 연동 가이드</a>
            </div>
          </div>
          <div>
            <div style="font-size: 0.85rem; font-weight: 800; color: var(--text-main); margin-bottom: 6px;">MMP</div>
            <div class="link-tag-container" style="margin-top: 0;">
              <a href="https://docs.sauce.im/docs/saucelink-airbridge" target="_blank" class="link-tag">🔗 Airbridge 연동 가이드</a>
            </div>
          </div>
          <div>
            <div style="font-size: 0.85rem; font-weight: 800; color: var(--text-main); margin-bottom: 6px;">Web SDK</div>
            <div class="link-tag-container" style="margin-top: 0;">
              <a href="https://docs.sauce.im/docs/saucelink-web-sdk" target="_blank" class="link-tag">🔗 Web SDK 연동 가이드</a>
              <a href="https://docs.sauce.im/docs/saucelink-web-sdk-gtm-install-guide" target="_blank" class="link-tag">🔗 Google Tag Manager-Web SDK 연동 가이드</a>
            </div>
          </div>
          <div>
            <div style="font-size: 0.85rem; font-weight: 800; color: var(--text-main); margin-bottom: 6px;">정산 데이터 연동 가이드(SFTP 설정)</div>
            <div class="link-tag-container" style="margin-top: 0;">
              <a href="https://docs.sauce.im/docs/sauce-link-billing-guide" target="_blank" class="link-tag">🔗 소스링크 정산 연동 - SFTP 연동</a>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="flow-divider"></div>
    <p class="common-desc">💡 계정 발급과 연동 단계를 모두 완료했다면, 소스링크 어드민에서 브랜드 설정부터 크리에이터 관리, 캠페인 생성, 정산까지 모든 운영 기능을 이용할 수 있습니다.</p>

    <a href="https://docs.sauce.im/docs/saucelink-setting" target="_blank" class="step-card">
      <div class="step-num-circle">3</div>
      <div class="step-info">
        <span class="step-name">설정</span>
        <p class="step-summary">브랜드 로고와 색상 등 크리에이터에게 보여지는 소스링크 화면 기본 정보를 설정합니다.</p>
      </div>
    </a>

    <div class="step-card no-hover">
      <div class="step-num-circle">4</div>
      <div class="step-info">
        <span class="step-name">크리에이터 등록</span>
        <p class="step-summary">관리자가 직접 크리에이터를 등록하거나 초대 메일 발송을 통해 직접 가입과 등록합니다. 그 외에도 가입 상태와 활동 정보를 관리합니다.</p>
        <div class="sub-button-container">
          <a href="https://docs.sauce.im/docs/saucelink-creator#%EA%B4%80%EB%A6%AC%EC%9E%90-%EB%93%B1%EB%A1%9D" target="_blank" class="sub-button">관리자 직접 등록</a>
          <a href="https://docs.sauce.im/docs/saucelink-creator#%EC%B4%88%EB%8C%80-%EA%B0%80%EC%9E%85" target="_blank" class="sub-button">초대 가입</a>
        </div>
      </div>
    </div>

    <a href="https://docs.sauce.im/docs/saucelink-product" target="_blank" class="step-card">
      <div class="step-num-circle">5</div>
      <div class="step-info">
        <span class="step-name">제휴상품 등록</span>
        <p class="step-summary">캠페인과 링크에 활용할 상품을 등록하고 관리합니다.</p>
      </div>
    </a>

    <!-- STEP 6: 캠페인 생성 (4가지 유형 카드) -->
    <div class="step-card no-hover">
      <div class="step-num-circle">6</div>
      <div class="step-info">
        <span class="step-name">캠페인 생성</span>
        <p class="step-summary">
          ◽ <b>제휴상품별</b>로 캠페인을 생성하고 커미션과 유효 기간을 설정<br>
          ◽ <b>공개여부</b>와 <b>캠페인 기간</b>에 따라 크리에이터 화면에 노출<br>
          ◽ 크리에이터 전용 화면 <b>'전체 상품 영역'</b>에서 크리에이터가 직접 링크 생성
        </p>
        <div class="campaign-type-grid">
          <a href="https://docs.sauce.im/docs/saucelink-campaign" target="_blank" class="campaign-type-card">
            <span class="campaign-type-name">상품 캠페인</span>
            <span class="campaign-type-desc">제휴상품을 1개 이상 등록해 상품별 링크를 생성하고 성과를 추적합니다.</span>
          </a>
          <a href="https://docs.sauce.im/docs/saucelink-campaign" target="_blank" class="campaign-type-card">
            <span class="campaign-type-name">상품 시크릿 캠페인</span>
            <span class="campaign-type-desc">제휴상품을 1개 이상 등록하며, 특정 크리에이터를 지정합니다. 해당 크리에이터에게만 노출됩니다.</span>
          </a>
          <a href="https://docs.sauce.im/docs/saucelink-campaign" target="_blank" class="campaign-type-card">
            <span class="campaign-type-name">기획전 캠페인</span>
            <span class="campaign-type-desc">1개의 기획전(페이지)의 대표 URL을 등록하고 기획전에 포함된 모든 상품의 성과를 추적합니다.</span>
          </a>
          <a href="https://docs.sauce.im/docs/saucelink-campaign" target="_blank" class="campaign-type-card">
            <span class="campaign-type-name">기획전 시크릿 캠페인</span>
            <span class="campaign-type-desc">기획전 캠페인에 특정 크리에이터를 지정합니다. 해당 크리에이터에게만 노출됩니다.</span>
          </a>
        </div>
      </div>
    </div>

    <a href="https://docs.sauce.im/docs/saucelink-analytics" target="_blank" class="step-card">
      <div class="step-num-circle">7</div>
      <div class="step-info">
        <span class="step-name">분석</span>
        <p class="step-summary">오픈율, 클릭률, 주문 성과 등 캠페인 성과 지표를 확인합니다.</p>
      </div>
    </a>

    <a href="https://docs.sauce.im/docs/saucelink-adjustment" target="_blank" class="step-card" style="margin-bottom:10px;">
      <div class="step-num-circle">8</div>
      <div class="step-info">
        <span class="step-name">정산</span>
        <p class="step-summary">최종 확정된 주문 데이터를 기준으로 월별 정산과 정산 상세를 확인합니다.</p>
      </div>
    </a>
  </div>

</div>

<div class="tip-section">
  <div class="map-header tip-header">
    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M15 14c.2-1 .7-1.7 1.5-2.5 1-.9 1.5-2.2 1.5-3.5A6 6 0 0 0 6 8c0 1 .2 2.2 1.5 3.5.7.7 1.3 1.5 1.5 2.5"></path>
      <line x1="9" y1="18" x2="15" y2="18"></line>
      <line x1="10" y1="22" x2="14" y2="22"></line>
    </svg>
    소스링크 Tips
  </div>
  <div class="guide-tip-grid">
    <a href="https://docs.sauce.im/docs/saucelink-creator-userguide" target="_blank" class="guide-tip-item" style="grid-column: 1 / -1; flex-direction: column; text-align: center; padding: 25px;">
      <span class="tip-icon" style="font-size: 24px; margin-bottom: 8px;">📖</span>
      <div class="tip-info">
        <span class="tip-text" style="display: block; font-size: 1rem; margin-bottom: 4px;">크리에이터 가이드</span>
        <span class="tip-desc" style="font-size: 13px; color: var(--text-sub); font-weight: 500; line-height: 1.4; display: block;">
          크리에이터에게 전달해 가입부터 링크 생성, 성과 및 정산 확인 방법을 안내합니다.
        </span>
      </div>
    </a>
  </div>
</div>
`}</HTMLBlock>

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
    <a href="mailto:csm_sol@mobidoo.co.kr" class="tip-item">
      <div class="tip-icon">✉️</div>
      <span class="tip-text">메일로 문의</span>
    </a>

    <a href="http://pf.kakao.com/_FYRgn" target="_blank" class="tip-item">
      <div class="tip-icon">💬</div>
      <span class="tip-text">카카오톡 채널로 문의</span>
    </a>
  </div>
</div>
`}</HTMLBlock>

<br />