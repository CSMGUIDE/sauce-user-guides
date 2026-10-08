---
title: 클립 운영 퀵 가이드
excerpt: 소스클립 연동부터 클립 업로드까지 핵심 단계를 안내합니다.
deprecated: false
hidden: false
icon: ⚡
metadata:
  robots: index
---
소스클립이 처음이라면, 아래 퀵 가이드를 참고해 더 쉽고 빠르게 시작할 수 있습니다.

각 버튼을 클릭🖱️하면 상세 가이드를 확인할 수 있습니다.

<br />

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>소스클립 퀵 가이드</title>
<style>
  /* [폰트] Pretendard 설정 */
  @import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css');

  :root {
    --sauce-orange: #FF5F00;
    --sauce-light-orange: #fff5eb;
    --border-gray: #e2e8f0;
    --text-main: #1e293b;
    --text-sub: #64748b;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }
  a { text-decoration: none !important; color: inherit; }

  body {
    font-family: 'Pretendard', -apple-system, sans-serif;
    background: #fff;
    padding: 0 16px;
    color: var(--text-main);
  }

  .wrapper { max-width: 960px; margin: 40px auto; }

  /* 제목 */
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

  /* 섹션 뱃지 */
  .section-title {
    display: inline-block;
    font-size: 0.82rem;
    font-weight: 900;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    padding: 6px 16px;
    border-radius: 20px;
    width: fit-content;
    margin-bottom: 16px;
    margin-top: 28px;
  }
  .section-prep   { background: #e0f2fe; color: #0369a1; }
  .section-manage { background: #f3e8ff; color: #6b21a8; }
  .section-post   { background: #dcfce7; color: #166534; }

  /* 레이아웃 */
  .split-layout {
    display: grid;
    grid-template-columns: 1fr 250px;
    gap: 20px;
    align-items: start;
  }
  .main-flow { display: flex; flex-direction: column; gap: 10px; }

  /* 스텝 카드 */
  .step-card {
    display: flex;
    align-items: flex-start;
    gap: 20px;
    padding: 24px;
    background: #fff;
    border: 1px solid var(--border-gray);
    border-radius: 20px;
    transition: all 0.3s ease;
    cursor: default;
  }
  a.step-card { cursor: pointer; }
  a.step-card:hover,
  div.step-card:hover {
    transform: translateY(-4px);
    border-color: var(--sauce-orange);
    box-shadow: 0 10px 25px rgba(255,95,0,0.08);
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
    font-size: 0.85rem;
    color: var(--sauce-orange);
    background: #fff;
  }

  .step-info { flex: 1; min-width: 0; }

  .step-name {
    font-size: 1.15rem;
    font-weight: 700;
    color: var(--text-main);
    margin-bottom: 6px;
    display: block;
  }

  .step-desc {
    font-size: 0.95rem;
    color: var(--text-sub);
    line-height: 1.6;
    margin: 0;
  }

  /* 팁 박스 (보라) */
  .step-tip {
    display: flex;
    flex-direction: column;
    gap: 8px;
    margin-top: 10px;
    font-size: 0.85rem;
    color: #7c3aed;
    background: #f5f3ff;
    border-radius: 8px;
    padding: 9px 12px;
    line-height: 1.5;
  }
  .tip-detail-link {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    font-size: 0.85rem;
    font-weight: 700;
    color: #6d28d9;
    border-bottom: 1px solid rgba(109,40,217,0.35);
    padding-bottom: 1px;
    width: fit-content;
    transition: all 0.15s;
  }
  .tip-detail-link:hover { color: #5b21b6; border-bottom-color: #5b21b6; gap: 7px; }

  /* 경고 박스 (노랑) */
  .step-warn {
    display: flex;
    align-items: flex-start;
    gap: 6px;
    margin-top: 10px;
    font-size: 0.85rem;
    color: #b45309;
    background: #fffbeb;
    border-radius: 8px;
    padding: 8px 12px;
    line-height: 1.5;
  }

  /* 스펙 박스 */
  .spec-box {
    margin-top: 10px;
    background: #f8fafc;
    border: 1px solid var(--border-gray);
    border-radius: 10px;
    padding: 10px 14px;
    display: flex;
    flex-direction: column;
    gap: 6px;
  }
  .spec-row {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 0.9rem;
    color: var(--text-sub);
  }
  .spec-label {
    font-size: 0.78rem;
    font-weight: 700;
    color: #64748b;
    background: #fff;
    border: 1px solid var(--border-gray);
    border-radius: 6px;
    padding: 3px 0;
    white-space: nowrap;
    min-width: 60px;
    text-align: center;
    flex-shrink: 0;
  }

  /* 태그 버튼 */
  .tag-container { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 10px; }
  .sauce-tag {
    display: inline-flex;
    font-size: 12px;
    background: #f1f5f9;
    padding: 5px 12px;
    border-radius: 6px;
    color: var(--text-main) !important;
    border: 1px solid var(--border-gray);
    font-weight: 600;
    transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
    cursor: pointer;
  }
  .sauce-tag:hover { background: var(--sauce-orange); color: white !important; border-color: var(--sauce-orange); transform: translateY(-1px); box-shadow: 0 4px 8px rgba(255, 95, 0, 0.15); }

  /* 연결선 */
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

  /* 자사몰 연동 사이드 박스 */
  .dev-side-box {
    position: sticky;
    top: 24px;
    background: #f6f7f9;
    border: 1.5px solid var(--border-gray);
    border-radius: 20px;
    padding: 22px 20px;
  }
  .dev-box-header {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-bottom: 10px;
  }
  .dev-box-icon {
    width: 36px;
    height: 36px;
    background: #e2e8f0;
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
  }
  .dev-box-subtitle {
    font-size: 0.78rem;
    color: #64748b;
    font-weight: 600;
  }
  .dev-box-desc {
    font-size: 0.9rem;
    color: #475569;
    line-height: 1.6;
    margin-bottom: 14px;
    padding-bottom: 14px;
    border-bottom: 1px solid #cbd5e1;
  }
  .dev-link {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 9px 12px;
    background: #fff;
    border: 1px solid #cbd5e1;
    border-radius: 10px;
    font-size: 0.85rem;
    font-weight: 700;
    color: #475569;
    transition: all 0.15s;
  }
  .dev-link:hover {
    background: var(--sauce-orange);
    color: #fff;
    border-color: var(--sauce-orange);
    transform: translateX(3px);
  }
  .dev-link-arrow { margin-left: auto; font-size: 12px; opacity: 0.6; }

  /* 완료 배너 */
  .merge-banner {
    margin: 24px 0 4px;
    background: rgba(255,95,0,0.08);
    border: 1.5px solid rgba(255,95,0,0.25);
    border-radius: 16px;
    padding: 16px 22px;
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 0.95rem;
    font-weight: 700;
    color: var(--sauce-orange);
  }

  /* TIP 섹션 */
  .tip-section {
    background: #fafbfc;
    border-radius: 22px;
    padding: 26px 28px;
    margin-top: 40px;
    border: 2px dashed #cbd5e1;
  }
  .tip-section-title {
    font-size: 0.95rem;
    font-weight: 800;
    color: #f59e0b;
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
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
    transition: all 0.18s;
  }
  .tip-item:hover { border-color: var(--sauce-orange); transform: translateY(-2px); box-shadow: 0 4px 10px rgba(255,95,0,0.1); }
  .tip-item-header { display: flex; align-items: center; gap: 8px; }
  .tip-item-head { font-size: 1.1rem; font-weight: 700; color: var(--text-main); }
  .tip-item-desc { font-size: 0.82rem; color: var(--text-sub); line-height: 1.5; font-weight: 500; }

  @media (max-width: 680px) {
    .split-layout { grid-template-columns: 1fr; }
    .dev-side-box { position: static; }
  }
</style>
</head>
<body>
<div class="wrapper">

  <div class="guide-title">
    <svg width="22" height="22" viewBox="0 0 24 24" fill="#FF5F00"><path d="M12 2L4.5 20.29l.71.71L12 18l6.79 3 .71-.71L12 2z"></path></svg>
    소스클립 퀵 가이드 ⚡
  </div>
  <p class="guide-desc">어드민 계정 발급 후 클립 채널 정보를 생성하고 콘텐츠를 업로드할 수 있습니다.<br>상품 연결과 리워드 설정으로 구매 전환을 높이고, 대시보드에서 성과를 분석할 수 있습니다.</p>

  <!-- 사전 준비 -->
  <div class="section-title section-prep" style="margin-top:0;">사전 준비</div>

  <div class="split-layout">
    <div class="main-flow">

      <a href="clip-channel" class="step-card">
        <div class="step-num">1</div>
        <div class="step-info">
          <span class="step-name">클립 채널 설정</span>
          <p class="step-desc">숏폼 콘텐츠를 담을 채널을 생성하고 브랜드 성격에 맞는 프로필과 기본 정보를 설정합니다.</p>
          <div class="step-tip">💡 채널명 노출 선택 시, 채널명, 로고는 클립 플레이어에 노출됩니다.</div>
        </div>
      </a>

      <div class="step-connector"></div>

      <div class="step-card">
        <div class="step-num">2</div>
        <div class="step-info">
          <span class="step-name">상품 등록</span>
          <p class="step-desc">클립에 연결할 판매 상품을 미리 등록합니다. 연결한 상품의 노출 순서도 지정할 수 있습니다.</p>
          <div class="tag-container">
            <a href="clip-product-management" class="sauce-tag">상품 등록/관리</a>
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
      <p class="dev-box-desc">고객사 개발팀에서 자사몰에 소스클립 플레이어를 설치하고 노출 방식을 구성합니다.</p>
      <a href="https://docs.sauce.im/v1.9/docs/sauceclip-web-develop-guide" target="_blank" class="dev-link">

        🔗 클립 플레이어 가이드 <span class="dev-link-arrow">→</span>
      </a>
    </div>
  </div>

  <div class="merge-banner">

    ✅ 채널 설정과 자사몰 연동(선택)이 완료되면 클립을 업로드할 수 있습니다
  </div>

  <!-- 클립 운영 -->
  <div class="section-title section-manage">클립 운영</div>

  <div class="main-flow">

    <a href="clip-upload" class="step-card">
      <div class="step-num">3</div>
      <div class="step-info">
        <span class="step-name">클립 업로드</span>
        <p class="step-desc">준비된 숏폼 영상을 업로드합니다. 제목, 설명 및 노출 옵션을 설정해 콘텐츠를 공개합니다.</p>
        <div class="spec-box">
          <div class="spec-row"><span class="spec-label">파일 형식</span>.mp4</div>
          <div class="spec-row"><span class="spec-label">최대 용량</span>2GB 이하</div>
          <div class="spec-row"><span class="spec-label">해상도</span>720p 이상 권장 (9:16)</div>
          <div class="spec-row"><span class="spec-label">영상 길이</span>3분 이하</div>
        </div>
      </div>
    </a>

    <div class="step-connector"></div>

    <div class="step-card">
      <div class="step-num">4</div>
      <div class="step-info">
        <span class="step-name">클립 목록과 상세 관리</span>
        <p class="step-desc">업로드된 클립의 제목·설명을 수정하거나 노출 상태를 변경합니다. 클립별 상세 페이지에서 상품 연결 및 댓글 관리도 함께 진행합니다.</p>
        <div class="tag-container">
          <a href="clip-list-detail" class="sauce-tag">목록과 상세</a>
          <a href="clip-comment" class="sauce-tag">댓글 관리</a>
        </div>
      </div>
    </div>

    <div class="step-connector"></div>

    <div class="step-card">
      <div class="step-num">5</div>
      <div class="step-info">
        <span class="step-name">리워드 연결</span>
        <p class="step-desc">클립 시청자에게 쿠폰·포인트 등 리워드를 제공해 구매 전환율을 높입니다.</p>
        <div class="step-warn">⚠️ 리워드 연결을 사용하려면 리워드 API 연결이 필수입니다.</div>
        <div class="tag-container">
          <a href="clip-reward" class="sauce-tag">리워드 연결</a>
        </div>
      </div>
    </div>

  </div>

  <!-- 성과 분석 -->
  <div class="section-title section-post">성과 분석</div>

  <div class="main-flow">
    <div class="step-card" style="cursor:pointer;" onclick="window.open('https://docs.sauce.im/docs/clip-dashboard','_blank')">
      <div class="step-num">6</div>
      <div class="step-info">
        <span class="step-name">대시보드 분석</span>
        <p class="step-desc">기간별 조회수, 클릭률, 상품 전환 등 성과 데이터를 분석하여 콘텐츠 전략을 최적화합니다.</p>
        <div class="step-tip">
          <div>💡 클립별 상세 데이터는 각 클립의 상세 페이지에서 확인할 수 있습니다.</div>
          <a href="https://docs.sauce.im/docs/clip-list-detail#%EB%8D%B0%EC%9D%B4%ED%84%B0-%ED%99%95%EC%9D%B8" class="sauce-tag" target="_blank" onclick="event.stopPropagation()" style="width:fit-content;">상세 데이터 보기</a>
        </div>
      </div>
    </div>
  </div>

  <!-- TIP -->
  <div class="tip-section">
    <div class="tip-section-title">💡 소스클립 활용 TIP</div>
    <div class="tip-grid">
      <a href="sauceclip-player" class="tip-item">
        <div class="tip-item-header"><span>🔗</span><span class="tip-item-head">클립 플레이어</span></div>
        <span class="tip-item-desc">클립 플레이어에 대해 자세히 안내합니다.</span>
      </a>
      <a href="clipbooster-getting-started" class="tip-item">
        <div class="tip-item-header"><span>🚀</span><span class="tip-item-head">클립부스터</span></div>
        <span class="tip-item-desc">클립 노출을 확장하고 더 많은 시청자에게 도달하는 방법을 소개합니다.</span>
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

      궁금하신 내용은 모비두 담당자에게 문의하세요.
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
