---
title: 자사몰 연동 퀵가이드
excerpt: >-
  계정 발급이 완료된 파트너사가 자사몰과 소스라이브 플레이어를 연동하는 방법(어드민/Stage 사이트 활용)과 연동 후 커스텀 설정을 진행하는
  흐름을 안내합니다. 커스텀 항목은 모비두 담당자가 온보딩 후 설문으로 안내합니다.
deprecated: false
hidden: false
icon: ⚡
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: live-prep
      title: 라이브 준비하기
---
모비두 관리자가 계정 발급 진행을 완료했다면, 파트너의 자사몰 사이트와 소스라이브 연동을 시작할 수 있습니다.

<br />

<Cards>
  <Card title="어드민 사이트" href="https://admin.sauce.im/signin" icon="fa-rocket">
    실제 운영 사이트로 고객 운영 시스템과 연동을 위한 환경을 제공합니다.
  </Card>

  <Card title="Stage 사이트" href="https://stage.admin.sauce.im/signin#/" icon="fa-code">
    테스트 등을 해볼 수 있는 사이트로 고객 개발 환경 테스트와 연동을 위한 환경을 제공합니다.
  </Card>
</Cards>

<br />

***

# 자사몰 연동

자사몰 연동 퀵 가이드를 통해 소스라이브 플레이어를 더 쉽고 빠르게 연동해 보세요. 각 버튼을 클릭🖱️하면 상세 가이드를 확인하실 수 있습니다.

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>자사몰 연동 퀵가이드 - v2 개편안</title>
<style>
  @import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css');

  /*
    [개편안 v2 - Custom HTML]
    - 역할: 연동 범위·기간 스코핑 맵 (상세 구현은 WEB 개발 가이드로 위임)
    - 기간 표기: ⏱ + 일수만 표기 ('공수' 표현 제거)
    - 라운드 스케일: 8px(태그·노트) / 12px(카드) / 16px(배너)
    - 신규 URL(saucelive-player-web-*) 적용. 앱·쇼룸 가이드는 신규 URL 확정 전이라 기존 슬러그 유지 → 확인 필요 표시
  */

  :root {
    --sauce-orange: #FF5F00;
    --sauce-light-orange: #fff5eb;
    --border-gray: #e2e8f0;
    --text-main: #1e293b;
    --text-sub: #64748b;
    --mint: #00c183;
    --mint-bg: #e6f9f3;
    --r-sm: 8px;
    --r-md: 12px;
    --r-lg: 16px;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, sans-serif;
    color: var(--text-main);
    background: #fff;
    padding: 0 16px;
  }

  .wrapper { max-width: 900px; margin: 40px auto; }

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
    line-height: 1.65;
    margin-bottom: 20px;
  }

  .info-banner {
    background: #f8fafc;
    border: 1px solid var(--border-gray);
    border-radius: var(--r-lg);
    padding: 14px 20px;
    font-size: 0.9rem;
    color: var(--text-sub);
    line-height: 1.6;
    margin-bottom: 36px;
  }
  .info-banner a { color: var(--sauce-orange); font-weight: 700; text-decoration: none; }
  .info-banner a:hover { text-decoration: underline; }

  .section-container { margin: 40px 0 14px 0; display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
  .section-num {
    width: 28px; height: 28px;
    border: 2px solid var(--sauce-orange);
    border-radius: 50%;
    display: inline-flex; align-items: center; justify-content: center;
    font-weight: 800; font-size: 0.8rem; color: var(--sauce-orange);
    flex-shrink: 0;
  }
  .section-title { font-size: 1.2rem; font-weight: 800; }
  .status-badge {
    display: inline-block;
    padding: 4px 10px;
    border-radius: var(--r-md);
    font-size: 12px;
    font-weight: 700;
  }
  .required { background: var(--mint-bg); color: var(--mint); }
  .optional { background: #f1f5f9; color: var(--text-sub); }

  .section-desc { font-size: 0.92rem; color: var(--text-sub); margin: 0 0 16px 0; line-height: 1.6; }
  .section-desc a { color: var(--sauce-orange); font-weight: 700; text-decoration: none; }
  .section-desc a:hover { text-decoration: underline; }

  .subgroup-label {
    font-size: 0.78rem;
    color: #94a3b8;
    font-weight: 700;
    letter-spacing: 0.05em;
    margin: 20px 0 10px 2px;
  }
  .subgroup-label:first-of-type { margin-top: 0; }

  .card-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(270px, 1fr)); gap: 12px; }

  .guide-card {
    background: #fff;
    border: 1px solid var(--border-gray);
    border-radius: var(--r-md);
    padding: 20px;
    text-decoration: none !important;
    color: inherit;
    display: flex;
    flex-direction: column;
    gap: 9px;
    transition: all 0.18s ease;
  }
  a.guide-card:hover {
    border-color: var(--sauce-orange);
    box-shadow: 0 6px 18px rgba(255, 95, 0, 0.08);
    transform: translateY(-2px);
  }

  .card-title-row { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
  .card-title { font-size: 1.0rem; font-weight: 700; }
  .rec-badge {
    background: var(--sauce-orange);
    color: #fff;
    font-size: 10px;
    font-weight: 800;
    padding: 2px 7px;
    border-radius: var(--r-sm);
  }
  .card-desc { font-size: 0.88rem; color: var(--text-sub); line-height: 1.55; flex: 1; }
  .card-note { font-size: 12.5px; color: #94a3b8; line-height: 1.5; font-weight: 500; }

  .card-meta { display: flex; align-items: center; justify-content: space-between; gap: 8px; margin-top: 2px; }
  .effort-badge {
    display: inline-flex;
    align-items: center;
    gap: 4px;
    background: var(--sauce-light-orange);
    color: #c2410c;
    font-size: 12px;
    font-weight: 700;
    padding: 4px 10px;
    border-radius: var(--r-sm);
    white-space: nowrap;
  }
  .link-arrow { color: var(--sauce-orange); font-weight: 700; font-size: 13px; white-space: nowrap; }

  .tag-container { display: flex; flex-wrap: wrap; gap: 6px; }
  .sauce-tag {
    display: inline-flex;
    font-size: 12.5px;
    background: #f8fafc;
    padding: 5px 12px;
    border-radius: var(--r-sm);
    color: var(--text-main) !important;
    text-decoration: none !important;
    border: 1px solid var(--border-gray);
    font-weight: 600;
    transition: all 0.15s;
  }
  .sauce-tag:hover { background: var(--sauce-orange); color: #fff !important; border-color: var(--sauce-orange); }

  .section-note {
    margin-top: 12px;
    background: #fffbeb;
    color: #b45309;
    border-radius: var(--r-sm);
    padding: 10px 14px;
    font-size: 0.85rem;
    line-height: 1.55;
  }
  .section-note.note-info { background: #f5f3ff; color: #7c3aed; }
  .section-note a { color: inherit; font-weight: 700; text-decoration: underline; }

  .help-section {
    margin-top: 44px;
    background: #fafbfc;
    border: 2px dashed #cbd5e1;
    border-radius: var(--r-lg);
    padding: 22px 24px;
  }
  .help-title { font-size: 0.95rem; font-weight: 800; margin-bottom: 12px; }
  .help-links { display: flex; gap: 10px; flex-wrap: wrap; }
  .help-link {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: #fff;
    border: 1px solid var(--border-gray);
    border-radius: var(--r-sm);
    padding: 8px 14px;
    font-size: 0.85rem;
    font-weight: 700;
    color: var(--text-main) !important;
    text-decoration: none !important;
    transition: all 0.15s;
  }
  .help-link:hover { border-color: var(--sauce-orange); color: var(--sauce-orange) !important; }

  .cta-banner {
    margin-top: 20px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    background: rgba(255, 95, 0, 0.08);
    border: 1.5px solid rgba(255, 95, 0, 0.25);
    border-radius: var(--r-lg);
    padding: 18px 22px;
    text-decoration: none !important;
    transition: all 0.18s;
  }
  .cta-banner:hover { background: rgba(255, 95, 0, 0.14); }
  .cta-text { font-size: 0.95rem; font-weight: 800; color: var(--sauce-orange); }
  .cta-sub { font-size: 0.82rem; color: #c2410c; font-weight: 500; margin-top: 3px; }
  .cta-arrow { color: var(--sauce-orange); font-size: 20px; font-weight: 800; flex-shrink: 0; }

  @media (max-width: 600px) {
    .card-grid { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>
<div class="wrapper">

  <div class="guide-title">
    <svg width="22" height="22" viewBox="0 0 24 24" fill="var(--sauce-orange)"><path d="M12 2L4.5 20.29l.71.71L12 18l6.79 3 .71-.71L12 2z"></path></svg>
    자사몰 연동 퀵 가이드
  </div>
  <p class="guide-desc">자사몰에 소스라이브를 연동하기 위해 필요한 작업의 전체 범위와 예상 기간을 안내합니다.<br><b>필수</b> 항목 2가지를 완료하면 자사몰에서 라이브를 노출할 수 있고, <b>선택</b> 항목은 운영 목적에 따라 추가합니다.</p>

  <div class="info-banner">
    📘 카페24, 고도몰, 아임웹, 메이크샵, 샵바이를 이용 중이라면 별도 개발 없이 <a href="https://docs.sauce.im/docs/cafe24-intro" target="_blank">웹빌더 간편 연동</a>을 이용할 수 있습니다.
  </div>

  <!-- ───── 1. 플레이어 설치 (필수) ───── -->
  <div class="section-container">
    <span class="section-num">1</span>
    <span class="section-title">플레이어 설치</span>
    <span class="status-badge required">필수</span>
  </div>
  <p class="section-desc">자사몰 환경에 맞는 설치 방식을 하나 선택합니다. 방식별 상세 비교는 <a href="https://docs.sauce.im/docs/saucelive-player-web" target="_blank">WEB 개발 가이드</a>에서 확인할 수 있습니다.</p>

  <div class="card-grid">
    <a href="https://docs.sauce.im/docs/saucelive-player-web-url" target="_blank" class="guide-card">
      <div class="card-title-row"><span class="card-title">라이브 URL 연동</span></div>
      <span class="card-desc">라이브마다 자동 생성되는 URL을 자사몰 버튼·배너에 연결합니다. 빠른 적용이 필요하거나 스크립트 삽입이 어려운 환경에 적합합니다.</span>
      <span class="card-note">💡 로그인·회원 연동 방식을 먼저 확인하세요.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 1일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
    <a href="https://docs.sauce.im/docs/saucelive-player-web-library" target="_blank" class="guide-card">
      <div class="card-title-row"><span class="card-title">라이브러리 연동</span><span class="rec-badge">권장</span></div>
      <span class="card-desc">JavaScript 라이브러리를 페이지에 삽입해 플레이어를 구성합니다. 회원 인증·플로팅 등 부가 기능을 함께 사용할 수 있어 가장 많이 사용하는 방식입니다.</span>
      <span class="card-note">💡 로그인·회원 연동 방식을 먼저 확인하세요.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 3일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
    <div class="guide-card">
      <div class="card-title-row"><span class="card-title">앱(WebView) 연동</span></div>
      <span class="card-desc">모바일 앱의 WebView 환경에서 라이브 페이지를 로드해 네이티브 앱 경험을 제공합니다.</span>
      <span class="card-note">💡 앱 플랫폼별 권한·정책 확인이 필요합니다.</span>
      <div class="tag-container">
        <!-- ⟦확인⟧ 앱 가이드 신규 URL 확정 시 교체 -->
        <a href="https://docs.sauce.im/docs/saucelive-app-aos-guide" target="_blank" class="sauce-tag">AOS 웹뷰 가이드</a>
        <a href="https://docs.sauce.im/docs/saucelive-app-ios-guide" target="_blank" class="sauce-tag">iOS 웹뷰 가이드</a>
      </div>
      <div class="card-meta">
        <span class="effort-badge">⏱ iOS·AOS 각 3~5일</span>
      </div>
    </div>
  </div>

  <div class="section-note">⚠️ iframe으로 플레이어를 삽입하는 경우, <a href="https://docs.sauce.im/docs/saucelive-player-web-advanced-iframe" target="_blank">iframe 연동 시 주의 사항</a>을 반드시 확인하세요.</div>

  <!-- ───── 2. 로그인·회원 연동 (필수) ───── -->
  <div class="section-container">
    <span class="section-num">2</span>
    <span class="section-title">로그인·회원 연동</span>
    <span class="status-badge required">필수</span>
  </div>
  <p class="section-desc">소스라이브 플레이어에 자사몰 회원의 로그인 상태를 연동합니다. 시청자의 채팅·쿠폰 참여를 위해 필요합니다.</p>

  <div class="card-grid">
    <a href="https://docs.sauce.im/docs/saucelive-player-web-library-authentication" target="_blank" class="guide-card">
      <div class="card-title-row"><span class="card-title">게스트 접속 (비회원)</span></div>
      <span class="card-desc">로그인 없이 누구나 라이브 참여를 허용하며, 필요 시 게스트 정보 입력 필드를 선택할 수 있습니다.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 1일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
    <a href="https://docs.sauce.im/docs/saucelive-player-web-library-authentication" target="_blank" class="guide-card">
      <div class="card-title-row"><span class="card-title">간편 인증</span></div>
      <span class="card-desc">사용자 닉네임, ID 등을 코드에 추가해 빠르고 간편하게 회원 정보를 연동합니다.</span>
      <span class="card-note">💡 로그인 이후 리다이렉트 처리는 고객사 대응이 필요합니다.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 1일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
    <a href="https://docs.sauce.im/reference/jwt-token-%EC%83%9D%EC%84%B1" target="_blank" class="guide-card">
      <div class="card-title-row"><span class="card-title">JWT 인증</span><span class="rec-badge">권장</span></div>
      <span class="card-desc">토큰 기반으로 회원 로그인 상태를 안전하게 검증해 연동합니다. 보안 강화와 회원 정보의 부정 사용 방지에 적합합니다.</span>
      <span class="card-note">💡 고객사 백엔드 개발이 필요합니다. (개발 상황에 따라 단축 가능)</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 5~7일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
  </div>

  <div class="section-note note-info">💡 비로그인 사용자가 로그인 필요 기능에 접근할 때의 동작은 <a href="https://docs.sauce.im/docs/saucelive-player-web-bridge-login" target="_blank">로그인 필요 기능 접근 제어</a>에서 정의합니다.</div>

  <!-- ───── 3. 인터랙션 기능 (선택) ───── -->
  <div class="section-container">
    <span class="section-num">3</span>
    <span class="section-title">인터랙션 기능</span>
    <span class="status-badge optional">선택</span>
  </div>
  <p class="section-desc">시청자 참여를 유도하는 기능을 선택해 구현합니다. 플레이어를 라이브러리·iframe·앱 WebView로 임베드한 경우, 상품·쿠폰·리워드 클릭 등 플레이어 내부 동작을 자사몰 페이지와 연결하기 위해 <a href="https://docs.sauce.im/docs/saucelive-player-web-bridge" target="_blank">브릿지</a> 구현이 필요합니다.<br>구매인증, 메시지, 퀴즈, 투표 등 기본 인게이지먼트 킷은 별도 연동 없이 사용할 수 있습니다.</p>

  <div class="card-grid">
    <div class="guide-card">
      <div class="card-title-row"><span class="card-title">PIP (플로팅 화면)</span></div>
      <span class="card-desc">페이지 이탈 시에도 작은 창에서 시청을 지속하거나, 영역 접속 시 자동 재생을 구현합니다.</span>
      <span class="card-note">💡 iframe 삽입 시 확대 버튼 링크 이동은 별도 작업이 필요합니다. WEB/APP 샘플 코드를 제공합니다.</span>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/saucelive-player-web-library-floating" target="_blank" class="sauce-tag">웹 플로팅 가이드</a>
        <!-- ⟦확인⟧ 앱 가이드 신규 URL 확정 시 교체 -->
        <a href="https://docs.sauce.im/docs/saucelive-app-aos-guide" target="_blank" class="sauce-tag">AOS PIP</a>
        <a href="https://docs.sauce.im/docs/saucelive-app-ios-guide" target="_blank" class="sauce-tag">iOS PIP</a>
      </div>
      <div class="card-meta">
        <span class="effort-badge">⏱ 웹 1~2일 · 앱 각 3~5일</span>
      </div>
    </div>
    <div class="guide-card">
      <div class="card-title-row"><span class="card-title">홈플로팅 연동</span></div>
      <span class="card-desc">홈 영역 접속 시 On-Air 상태의 라이브가 자동으로 노출되도록 구현합니다.</span>
      <span class="card-note">💡 Library·iframe 삽입 시 확대 버튼 링크 이동은 별도 작업이 필요합니다. WEB/APP 샘플 코드를 제공합니다.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 2일</span>
      </div>
    </div>
    <a href="https://docs.sauce.im/docs/saucelive-player-web-bridge-coupon" target="_blank" class="guide-card">
      <div class="card-title-row"><span class="card-title">쿠폰 시스템 연동</span></div>
      <span class="card-desc">라이브 혜택을 노출하고, 클릭 시 쿠폰 번호 연결 또는 링크 이동을 지원합니다.</span>
      <span class="card-note">💡 고객사 쿠폰 API 연동 선택 시 별도 테스트가 필요합니다.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 1~5일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
    <div class="guide-card">
      <div class="card-title-row"><span class="card-title">리워드 시스템 연동</span></div>
      <span class="card-desc">시청 시간과 몰입도를 높이는 보상 시스템을 자사 쿠폰·포인트와 연동합니다.</span>
      <span class="card-note">💡 플레이어 설치 방식에 따라 브릿지 연동 작업이 필요합니다.</span>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/saucelive-player-web-bridge-payload" target="_blank" class="sauce-tag">Payload 정의</a>
        <a href="https://docs.sauce.im/docs/saucelive-player-web-bridge-reward" target="_blank" class="sauce-tag">리워드 브릿지 가이드</a>
      </div>
      <div class="card-meta">
        <span class="effort-badge">⏱ 1일</span>
      </div>
    </div>
  </div>

  <!-- ───── 4. 전시·운영 (선택) ───── -->
  <div class="section-container">
    <span class="section-num">4</span>
    <span class="section-title">전시·운영 기능 확장</span>
    <span class="status-badge optional">선택</span>
  </div>
  <p class="section-desc">고객사 웹/앱 영역에 라이브·VOD 전시와 데이터 연동을 지원합니다.</p>

  <div class="subgroup-label">🖥 전시 — 라이브·VOD 콘텐츠를 자사몰에 노출</div>
  <div class="card-grid">
    <a href="https://docs.sauce.im/docs/showroom-library-manual" target="_blank" class="guide-card">
      <div class="card-title-row"><span class="card-title">쇼룸</span></div>
      <span class="card-desc">기본 템플릿과 라이브러리로 간단한 코드 삽입만으로 전시 페이지를 구현합니다. 전체 페이지 또는 모듈 단위로 삽입할 수 있습니다.</span>
      <span class="card-note">💡 플레이어를 Library·iframe으로 삽입한 경우 브릿지 설정이 필수이며, 플레이어와 동일한 로그인 연동 방식이 필요합니다.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 2일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
    <a href="https://docs.sauce.im/docs/showroom-bridge-guide" target="_blank" class="guide-card">
      <div class="card-title-row"><span class="card-title">쇼룸 확장 (브릿지)</span></div>
      <span class="card-desc">플레이어 이동, 배너, 상품, 라이브 알림 등 특정 이벤트 동작을 직접 구현해 기능을 확장합니다.</span>
      <span class="card-note">💡 사용하는 쇼룸 기능에 맞는 브릿지 체크와 웹/앱별 처리가 필요합니다.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 1일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
    <div class="guide-card">
      <div class="card-title-row"><span class="card-title">커스텀 전시 (API)</span></div>
      <span class="card-desc">라이브 정보 API로 라이브 전·중·후 정보를 받아 고객사 UI/UX에 특화된 자체 전시 지면을 제작합니다.</span>
      <span class="card-note">💡 자체 기획·QA 등 플랫폼별 처리에 따라 기간이 늘어날 수 있습니다.</span>
      <div class="tag-container">
        <a href="https://docs.sauce.im/reference/%EC%B5%9C%EC%8B%A0-%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EB%B0%8F-vod-%EC%A1%B0%ED%9A%8C" target="_blank" class="sauce-tag">최신 라이브 조회</a>
        <a href="https://docs.sauce.im/reference/%EC%98%88%EC%A0%95%EB%9D%BC%EC%9D%B4%EB%B8%8C%EC%A1%B0%ED%9A%8C" target="_blank" class="sauce-tag">예정 라이브 조회</a>
        <a href="https://docs.sauce.im/reference/%ED%8A%B9%EC%A0%95%EB%9D%BC%EC%9D%B4%EB%B8%8C%EC%A1%B0%ED%9A%8C" target="_blank" class="sauce-tag">특정 라이브 조회</a>
      </div>
      <div class="card-meta">
        <span class="effort-badge">⏱ 5일 이상</span>
      </div>
    </div>
  </div>

  <div class="subgroup-label">🔄 데이터 연동 — 자사 시스템과 정보 동기화</div>
  <div class="card-grid">
    <div class="guide-card">
      <div class="card-title-row"><span class="card-title">상품 정보 연동 (API)</span></div>
      <span class="card-desc">상품 API로 고객사 시스템과 상품 정보를 실시간 동기화해 운영 효율을 높입니다.</span>
      <span class="card-note">💡 상품 페이지 크롤링을 통한 등록도 가능합니다. (별도 문의) 카페24·고도몰 등 일부 웹빌더는 즉시 사용 가능합니다.</span>
      <div class="tag-container">
        <a href="https://docs.sauce.im/reference/%EC%83%81%ED%92%88-%EC%9D%BC%EA%B4%84-%EB%93%B1%EB%A1%9D" target="_blank" class="sauce-tag">일괄 등록</a>
        <a href="https://docs.sauce.im/reference/%EC%83%81%ED%92%88-%EC%9D%BC%EA%B4%84-%EC%88%98%EC%A0%95" target="_blank" class="sauce-tag">일괄 수정</a>
        <a href="https://docs.sauce.im/reference/%EC%83%81%ED%92%88-%EC%9D%BC%EA%B4%84-%EC%82%AD%EC%A0%9C" target="_blank" class="sauce-tag">일괄 삭제</a>
      </div>
      <div class="card-meta">
        <span class="effort-badge">⏱ 2~3일</span>
      </div>
    </div>
    <a href="https://docs.sauce.im/reference/%EA%B2%B0%EC%A0%9C%ED%8A%B8%EB%9E%98%ED%82%B9%EC%97%B0%EB%8F%99%ED%95%98%EA%B8%B0" target="_blank" class="guide-card">
      <div class="card-title-row"><span class="card-title">결제 트래킹 연동</span></div>
      <span class="card-desc">라이브 매출 트래킹을 위해 QueryString 기반의 결제 데이터를 연동합니다.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 별도 협의</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
  </div>

  <!-- ───── 문제 해결 + CTA ───── -->
  <div class="help-section">
    <div class="help-title">🛠 연동 중 문제가 발생했다면</div>
    <div class="help-links">
      <a href="https://docs.sauce.im/docs/saucelive-player-web-advanced-errors" target="_blank" class="help-link">에러 가이드 →</a>
      <a href="https://docs.sauce.im/docs/saucelive-player-web-advanced-release-notes" target="_blank" class="help-link">업데이트 히스토리 →</a>
    </div>
  </div>

  <a href="https://docs.sauce.im/docs/saucelive-player-web" target="_blank" class="cta-banner">
    <div>
      <div class="cta-text">연동 방식을 선택했다면, WEB 개발 가이드에서 시작하세요</div>
      <div class="cta-sub">설치 → 인증 → 브릿지 → 플로팅 순서로 전체 구현 과정을 안내합니다.</div>
    </div>
    <span class="cta-arrow">→</span>
  </a>

</div>
</body>
</html>
`}</HTMLBlock>

<br />

<br />

***

# 자사몰 연동 이후 커스텀 설정

파트너의 자사몰 사이트와 연동 후, 플레이어와 모아보기 페이지에서 일부 항목을 커스텀하여 파트너사만의 플레이어를 사용할 수 있습니다.

커스텀 항목은 초기 연동과 온보딩 진행 이후 모비두 담당자가 설문 형태로 안내합니다.

<br />

<br />