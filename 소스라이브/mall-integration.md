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
<!--
  [자사몰 연동 퀵 가이드 v2.4 - 다크모드 대응판]
  ReadMe Custom HTML 블록에 이 코드 전체를 붙여넣으세요. (<html>, <body> 태그 불필요)

  v2.4 변경 (링크 정비)
  1) 게스트 모드 → 사용자 인증 페이지의 #guest 섹션으로 직접 연결
  2) 간편 인증 → 간편 인증 전용 페이지(authentication-simple)로 연결
  3) PIP 태그 → AOS·iOS 웹뷰 가이드의 PIP 섹션(6번)으로 직접 연결
  4) 쇼룸 확장(브릿지) → showroom-web-bridge 로 교체 (기존 showroom-bridge-guide 404)
  5) 쇼룸 → showroom-web (WEB 개발 가이드)로 교체 (기존 showroom-library-manual 은 사이드바 비노출 문서)
  6) 카드명 "쿠폰 시스템 연동"·"리워드 시스템 연동" → "쿠폰 연동"·"리워드 연동"
  7) 리워드 카드를 다른 카드와 같은 링크 카드(가이드 →) 형식으로 통일, Payload 정의 태그 제거
  8) 커스텀 전시·상품 정보 연동 노트의 "(미검증 — 확인 필요)" 문구 삭제
  9) 카드명 "상품 클릭 제어" → "상품 클릭 연동" ("로그인 제어"는 2번 섹션과 구분하려고 유지)
  10) 홈플로팅 카드에 웹(setOnAirInit)·AOS·iOS 홈플로팅 태그 추가
  11) 문제 해결 영역 "업데이트 히스토리" → "릴리즈 노트", iframe 노트 링크 문구 → "iframe 연동 가이드"
  12) JWT 인증 카드 → API 레퍼런스 대신 WEB 개발 가이드의 JWT 인증 페이지로 연결
  13) API 레퍼런스 링크 8개를 현재 정식 주소(영문 슬러그)로 교체
  14) 웹빌더 안내 배너: 카페24 한 곳만 연결 → 5개 웹빌더를 각각 해당 가이드로 연결
  15) 노트 표기 "Library" → "라이브러리"로 통일
  16) 웹빌더 배너에 담당자 문의 안내(csm_sol@mobidoo.co.kr) 추가
  17) 2번 섹션을 문서의 인증 방식 4가지(게스트 모드·간편·JWT·플레이어 내 로그인) 카드로 재구성, 2열 배치
  18) PIP 카드 설명을 웹·앱 공통 표현으로 수정
  19) 쿠폰 카드 설명을 가이드의 쿠폰 타입(링크 이동·쿠폰 발급) 기준으로 수정, 상품 정보 노트 괄호 위치·태그명 정리
  20) 쿠폰·PIP·홈플로팅·쇼룸·쇼룸 확장 노트에서 근거가 불분명하거나 과한 안내 문구 정리
  21) 상단 기간 안내를 "개발·테스트 포함 일정 기준"으로 수정, 쇼룸 노트를 사용자 인증 안내로 수정
  22) 예상 기간 조정: 라이브러리 1일→0.5일, JWT 5~7일→1일, 쿠폰 1~5일→1일, 쇼룸 2일→1일

  v2.3 변경 (다크모드 대응)
  1) 전역 * / body 선택자 삭제 → 모든 규칙을 .mallq-root 하위로 스코프
  2) 텍스트 색 하드코딩(#1e293b, #64748b, #94a3b8) 제거 → color: inherit + opacity
  3) 카드·배너·헬프 박스 배경 #fff / #f8fafc / #fafbfc → 반투명 회색
  4) section-note / info-banner 등 넓은 블록은 반투명 배경 + 상속 텍스트 + 컬러 좌측 보더
  5) 배지(필수·선택·권장·⏱ 소요시간)는 자체 배경+자체 텍스트라 양쪽 모드 모두 판독 가능 → 색 유지
-->
<style>
 

  .mallq-root {
    --sauce-orange: #FF5F00;
    --mint: #00c183;
    --mint-bg: rgba(0, 193, 131, 0.14);
    --mq-surface: rgba(148, 163, 184, 0.07);
    --mq-surface-strong: rgba(148, 163, 184, 0.13);
    --mq-border: rgba(148, 163, 184, 0.32);
    --r-sm: 8px;
    --r-md: 12px;
    --r-lg: 16px;

    max-width: 900px;
    margin: 40px auto;
    padding: 0 16px;
    font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, sans-serif;
    color: inherit;
  }
  .mallq-root *, .mallq-root *::before, .mallq-root *::after { box-sizing: border-box; }
  .mallq-root p, .mallq-root ul, .mallq-root li { margin: 0; }
  .mallq-root a { text-decoration: none !important; color: inherit; }

  /* ───── 헤더 ───── */
  .mallq-root .guide-title {
    font-size: 1.5rem;
    font-weight: 800;
    color: inherit;
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 8px;
  }
  .mallq-root .guide-desc {
    font-size: 1.0rem;
    color: inherit;
    opacity: 0.72;
    line-height: 1.65;
    margin-bottom: 20px;
  }
  .mallq-root .guide-desc b { color: inherit; opacity: 1; }

  .mallq-root .info-banner {
    background: var(--mq-surface);
    border: 1px solid var(--mq-border);
    border-radius: var(--r-lg);
    padding: 14px 20px;
    font-size: 0.9rem;
    color: inherit;
    opacity: 0.85;
    line-height: 1.6;
    margin-bottom: 36px;
  }
  .mallq-root .info-banner a { color: var(--sauce-orange); font-weight: 700; }
  .mallq-root .info-banner a:hover { text-decoration: underline !important; }

  /* ───── 섹션 헤더 ───── */
  .mallq-root .section-container {
    margin: 40px 0 14px 0;
    display: flex; align-items: center; gap: 8px; flex-wrap: wrap;
  }
  .mallq-root .section-num {
    width: 28px; height: 28px;
    border: 2px solid var(--sauce-orange);
    border-radius: 50%;
    background: transparent;
    display: inline-flex; align-items: center; justify-content: center;
    font-weight: 800; font-size: 0.8rem; color: var(--sauce-orange);
    flex-shrink: 0;
  }
  .mallq-root .section-title { font-size: 1.2rem; font-weight: 800; color: inherit; }

  .mallq-root .status-badge {
    display: inline-block;
    padding: 4px 10px;
    border-radius: var(--r-md);
    font-size: 12px;
    font-weight: 700;
  }
  .mallq-root .required { background: var(--mint-bg); color: var(--mint); }
  .mallq-root .optional {
    background: var(--mq-surface-strong);
    color: inherit;
    opacity: 0.7;
  }

  .mallq-root .section-desc {
    font-size: 0.92rem; color: inherit; opacity: 0.75;
    margin: 0 0 16px 0; line-height: 1.6;
  }
  .mallq-root .section-desc b { opacity: 1; }
  .mallq-root .section-desc a { color: var(--sauce-orange); font-weight: 700; }
  .mallq-root .section-desc a:hover { text-decoration: underline !important; }

  .mallq-root .subgroup-label {
    font-size: 0.78rem;
    color: inherit;
    opacity: 0.6;
    font-weight: 700;
    letter-spacing: 0.05em;
    margin: 20px 0 10px 2px;
    display: flex; align-items: center; gap: 8px;
  }
  .mallq-root .subgroup-label:first-of-type { margin-top: 0; }
  .mallq-root .subgroup-label .status-badge { letter-spacing: normal; opacity: 1; }

  /* ───── 카드 ───── */
  .mallq-root .card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(270px, 1fr));
    gap: 12px;
  }
  .mallq-root .guide-card {
    background: var(--mq-surface);
    border: 1px solid var(--mq-border);
    border-radius: var(--r-md);
    padding: 20px;
    color: inherit;
    display: flex;
    flex-direction: column;
    gap: 9px;
    transition: transform 0.18s ease, border-color 0.18s ease, box-shadow 0.18s ease;
  }
  .mallq-root a.guide-card:hover {
    border-color: var(--sauce-orange);
    box-shadow: 0 6px 18px rgba(255, 95, 0, 0.14);
    transform: translateY(-2px);
  }

  .mallq-root .card-title-row { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
  .mallq-root .card-title { font-size: 1.0rem; font-weight: 700; color: inherit; }
  .mallq-root .rec-badge {
    background: var(--sauce-orange);
    color: #fff;
    font-size: 10px; font-weight: 800;
    padding: 2px 7px; border-radius: var(--r-sm);
  }
  .mallq-root .req-badge {
    background: var(--mint-bg);
    color: var(--mint);
    font-size: 10px; font-weight: 800;
    padding: 2px 7px; border-radius: var(--r-sm);
  }
  .mallq-root .card-desc {
    font-size: 0.88rem; color: inherit; opacity: 0.72;
    line-height: 1.55; flex: 1;
  }
  .mallq-root .card-note {
    font-size: 12.5px; color: inherit; opacity: 0.55;
    line-height: 1.5; font-weight: 500;
  }

  .mallq-root .card-meta {
    display: flex; align-items: center; justify-content: space-between;
    gap: 8px; margin-top: 2px;
  }
  .mallq-root .effort-badge {
    display: inline-flex; align-items: center; gap: 4px;
    background: rgba(255, 95, 0, 0.14);
    color: var(--sauce-orange);
    font-size: 12px; font-weight: 700;
    padding: 4px 10px; border-radius: var(--r-sm);
    white-space: nowrap;
  }
  .mallq-root .link-arrow {
    color: var(--sauce-orange); font-weight: 700; font-size: 13px; white-space: nowrap;
  }

  /* ───── 태그 ───── */
  .mallq-root .tag-container { display: flex; flex-wrap: wrap; gap: 6px; }
  .mallq-root .sauce-tag {
    display: inline-flex;
    font-size: 12.5px;
    background: var(--mq-surface-strong);
    padding: 5px 12px;
    border-radius: var(--r-sm);
    color: inherit;
    border: 1px solid var(--mq-border);
    font-weight: 600;
    transition: all 0.15s;
  }
  .mallq-root .sauce-tag:hover {
    background: var(--sauce-orange);
    color: #fff;
    border-color: var(--sauce-orange);
  }

  /* ───── 주의/안내 노트: 반투명 배경 + 상속 텍스트 ───── */
  .mallq-root .section-note {
    margin-top: 12px;
    background: rgba(245, 158, 11, 0.12);
    border-left: 3px solid rgba(245, 158, 11, 0.6);
    color: inherit;
    opacity: 0.9;
    border-radius: var(--r-sm);
    padding: 10px 14px;
    font-size: 0.85rem;
    line-height: 1.55;
  }
  .mallq-root .section-note.note-info {
    background: rgba(139, 92, 246, 0.12);
    border-left-color: rgba(139, 92, 246, 0.6);
  }
  .mallq-root .section-note a { color: inherit; font-weight: 700; text-decoration: underline !important; }

  /* ───── 문제 해결 ───── */
  .mallq-root .help-section {
    margin-top: 44px;
    background: var(--mq-surface);
    border: 2px dashed var(--mq-border);
    border-radius: var(--r-lg);
    padding: 22px 24px;
  }
  .mallq-root .help-title { font-size: 0.95rem; font-weight: 800; color: inherit; margin-bottom: 12px; }
  .mallq-root .help-links { display: flex; gap: 10px; flex-wrap: wrap; }
  .mallq-root .help-link {
    display: inline-flex; align-items: center; gap: 6px;
    background: var(--mq-surface-strong);
    border: 1px solid var(--mq-border);
    border-radius: var(--r-sm);
    padding: 8px 14px;
    font-size: 0.85rem; font-weight: 700;
    color: inherit;
    transition: all 0.15s;
  }
  .mallq-root .help-link:hover { border-color: var(--sauce-orange); color: var(--sauce-orange); }

  /* ───── CTA ───── */
  .mallq-root .cta-banner {
    margin-top: 20px;
    display: flex; align-items: center; justify-content: space-between; gap: 12px;
    background: rgba(255, 95, 0, 0.10);
    border: 1.5px solid rgba(255, 95, 0, 0.30);
    border-radius: var(--r-lg);
    padding: 18px 22px;
    transition: background 0.18s;
  }
  .mallq-root .cta-banner:hover { background: rgba(255, 95, 0, 0.16); }
  .mallq-root .cta-text { font-size: 0.95rem; font-weight: 800; color: var(--sauce-orange); }
  .mallq-root .cta-sub { font-size: 0.82rem; color: inherit; opacity: 0.75; font-weight: 500; margin-top: 3px; }
  .mallq-root .cta-arrow { color: var(--sauce-orange); font-size: 20px; font-weight: 800; flex-shrink: 0; }

  .mallq-root .card-grid.card-grid-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }

  @media (max-width: 600px) {
    .mallq-root .card-grid,
    .mallq-root .card-grid.card-grid-2 { grid-template-columns: 1fr; }
  }
</style>

<div class="mallq-root">

  <div class="guide-title">
    <svg width="22" height="22" viewBox="0 0 24 24" fill="var(--sauce-orange)" aria-hidden="true"><path d="M12 2L4.5 20.29l.71.71L12 18l6.79 3 .71-.71L12 2z"></path></svg>
    자사몰 연동 퀵 가이드
  </div>
  <p class="guide-desc">자사몰에 소스라이브를 연동하기 위해 필요한 작업의 전체 범위와 예상 기간을 안내합니다.<br><b>필수</b> 항목을 완료하면 자사몰에서 라이브를 노출하고 정상적으로 운영할 수 있고, <b>선택</b> 항목은 운영 목적에 따라 추가합니다.<br>※ 예상 기간은 개발·테스트를 포함한 일정 기준이며, 고객사 상황(기존 시스템 구조, 개발 리소스 등)에 따라 달라질 수 있습니다.</p>

  <div class="info-banner">

    📘 <a href="https://docs.sauce.im/docs/cafe24-intro" target="_blank" rel="noopener">카페24</a>, <a href="https://docs.sauce.im/docs/godomall-intro" target="_blank" rel="noopener">고도몰</a>, <a href="https://docs.sauce.im/docs/imweb-intro" target="_blank" rel="noopener">아임웹</a>, <a href="https://docs.sauce.im/docs/makeshop-intro" target="_blank" rel="noopener">메이크샵</a>, <a href="https://docs.sauce.im/docs/shopby-intro" target="_blank" rel="noopener">샵바이</a>를 이용 중이라면 별도 개발 없이 웹빌더 간편 연동을 이용할 수 있습니다. 자세한 내용은 <a href="mailto:csm_sol@mobidoo.co.kr">모비두 담당자</a>에게 문의해 주세요.
  </div>

  <!-- ───── 1. 플레이어 설치 (필수) ───── -->
  <div class="section-container">
    <span class="section-num">1</span>
    <span class="section-title">플레이어 설치</span>
    <span class="status-badge required">필수</span>
  </div>
  <p class="section-desc">자사몰 환경에 맞는 설치 방식을 하나 선택합니다. 방식별 상세 비교는 <a href="https://docs.sauce.im/docs/saucelive-player-web" target="_blank" rel="noopener">WEB 개발 가이드</a>에서 확인할 수 있습니다.</p>

  <div class="card-grid">
    <a href="https://docs.sauce.im/docs/saucelive-player-web-url" target="_blank" rel="noopener" class="guide-card">
      <div class="card-title-row"><span class="card-title">라이브 URL 연동</span></div>
      <span class="card-desc">라이브마다 자동 생성되는 URL을 자사몰 버튼·배너에 연결합니다. 빠른 적용이 필요하거나 스크립트 삽입이 어려운 환경에 적합합니다.</span>
      <span class="card-note">💡 로그인·회원 연동 방식을 먼저 확인하세요.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 0.5일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
    <a href="https://docs.sauce.im/docs/saucelive-player-web-library" target="_blank" rel="noopener" class="guide-card">
      <div class="card-title-row"><span class="card-title">라이브러리 연동</span><span class="rec-badge">권장</span></div>
      <span class="card-desc">JavaScript 라이브러리를 페이지에 삽입해 플레이어를 구성합니다. 회원 인증·플로팅 등 부가 기능을 함께 사용할 수 있어 가장 많이 사용하는 방식입니다.</span>
      <span class="card-note">💡 로그인·회원 연동 방식을 먼저 확인하세요.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 0.5일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
    <div class="guide-card">
      <div class="card-title-row"><span class="card-title">앱(WebView) 연동</span></div>
      <span class="card-desc">모바일 앱의 WebView 환경에서 라이브 페이지를 로드해 네이티브 앱 경험을 제공합니다.</span>
      <span class="card-note">💡 앱 플랫폼별 권한·정책 확인이 필요합니다.</span>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/android-webview-saucelive" target="_blank" rel="noopener" class="sauce-tag">AOS 웹뷰 가이드</a>
        <a href="https://docs.sauce.im/docs/ios-webview-saucelive" target="_blank" rel="noopener" class="sauce-tag">iOS 웹뷰 가이드</a>
      </div>
      <div class="card-meta">
        <span class="effort-badge">⏱ iOS·AOS 각 3~5일</span>
      </div>
    </div>
  </div>

  <div class="section-note">⚠️ iframe으로 플레이어를 삽입하는 경우, <a href="https://docs.sauce.im/docs/saucelive-player-web-advanced-iframe" target="_blank" rel="noopener">iframe 연동 가이드</a>의 주의사항을 반드시 확인하세요.</div>

  <!-- ───── 2. 로그인·회원 연동 (필수) ───── -->
  <div class="section-container">
    <span class="section-num">2</span>
    <span class="section-title">로그인·회원 연동</span>
    <span class="status-badge required">필수</span>
  </div>
  <p class="section-desc">소스라이브 플레이어에 자사몰 회원의 로그인 상태를 연동합니다. 시청자의 채팅·쿠폰 참여를 위해 필요합니다.</p>

  <div class="card-grid card-grid-2">
    <a href="https://docs.sauce.im/docs/saucelive-player-web-library-authentication#guest" target="_blank" rel="noopener" class="guide-card">
      <div class="card-title-row"><span class="card-title">게스트 모드</span></div>
      <span class="card-desc">로그인 없이 누구나 라이브를 시청할 수 있습니다. 별도 인증 코드 없이 플레이어만 실행합니다.</span>
      <span class="card-note">💡 채팅·쿠폰 등 회원 기능은 사용할 수 없습니다. 비회원 참여가 필요하면 플레이어 내 로그인을 확인하세요.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 0.5일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
    <a href="https://docs.sauce.im/docs/saucelive-player-web-library-authentication-simple" target="_blank" rel="noopener" class="guide-card">
      <div class="card-title-row"><span class="card-title">간편 인증</span></div>
      <span class="card-desc">사용자 닉네임, ID 등을 코드에 추가해 빠르고 간편하게 회원 정보를 연동합니다.</span>
      <span class="card-note">💡 로그인 이후 리다이렉트 처리는 고객사 대응이 필요합니다.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 0.5일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
    <a href="https://docs.sauce.im/docs/saucelive-player-web-library-authentication-jwt" target="_blank" rel="noopener" class="guide-card">
      <div class="card-title-row"><span class="card-title">JWT 인증</span><span class="rec-badge">권장</span></div>
      <span class="card-desc">토큰 기반으로 회원 로그인 상태를 안전하게 검증해 연동합니다. 보안 강화와 회원 정보의 부정 사용 방지에 적합합니다.</span>
      <span class="card-note">💡 고객사 백엔드 개발이 필요합니다. (PEM 키 발급 선행 필요)</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 1일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
    <a href="https://docs.sauce.im/docs/saucelive-player-web-library-authentication-inplayer" target="_blank" rel="noopener" class="guide-card">
      <div class="card-title-row"><span class="card-title">플레이어 내 로그인</span></div>
      <span class="card-desc">채팅·쿠폰 등 로그인이 필요한 기능을 누르면 플레이어 안의 입력 창에서 정보를 받아 바로 참여할 수 있게 합니다. 별도 개발 코드가 필요 없습니다.</span>
      <span class="card-note">💡 고객성공팀 설정이 필요합니다.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 1일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
  </div>

  <div class="section-note note-info">💡 비로그인 사용자가 로그인 필요 기능에 접근할 때의 동작은 아래 <b>브릿지 이벤트 — 필수</b> 섹션의 "로그인 제어"에서 구현합니다.</div>

  <!-- ───── 3. 인터랙션 기능 ───── -->
  <div class="section-container">
    <span class="section-num">3</span>
    <span class="section-title">인터랙션 기능</span>
  </div>
  <p class="section-desc">플레이어를 라이브러리·iframe·앱 WebView로 임베드한 경우, 상품·쿠폰·리워드 클릭 등 플레이어 내부 동작을 자사몰 페이지와 연결하기 위해 <a href="https://docs.sauce.im/docs/saucelive-player-web-bridge" target="_blank" rel="noopener">브릿지</a> 구현이 필요합니다. 이 중 <b>로그인 제어</b>와 <b>상품 클릭 연동</b>은 대부분의 쇼핑몰에 필수입니다.<br>구매인증, 메시지, 퀴즈, 투표 등 기본 인게이지먼트 킷은 별도 연동 없이 사용할 수 있습니다.</p>

  <div class="subgroup-label">🌉 브릿지 이벤트 — 대부분의 쇼핑몰에 필요 <span class="status-badge required">필수</span></div>
  <div class="card-grid">
    <a href="https://docs.sauce.im/docs/saucelive-player-web-bridge-login" target="_blank" rel="noopener" class="guide-card">
      <div class="card-title-row"><span class="card-title">로그인 제어</span></div>
      <span class="card-desc">비로그인 사용자가 채팅·쿠폰 등 로그인 필요 기능에 접근할 때 전송되는 이벤트를 받아 자사몰 로그인 흐름으로 연결합니다.</span>
      <span class="card-note">💡 로그인 완료 후 returnUrl로 복귀시켜야 시청이 끊기지 않습니다.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 0.5일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
    <a href="https://docs.sauce.im/docs/saucelive-player-web-bridge-product-click" target="_blank" rel="noopener" class="guide-card">
      <div class="card-title-row"><span class="card-title">상품 클릭 연동</span></div>
      <span class="card-desc">플레이어 내 상품 클릭 시 전송되는 이벤트를 받아 현재 창 이동, 새 창 열기, 상품코드 기반 라우팅 등 자사몰에 맞는 동작을 구현합니다.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 0.5일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
  </div>

  <div class="subgroup-label">🎯 선택 기능</div>
  <div class="card-grid">
    <div class="guide-card">
      <div class="card-title-row"><span class="card-title">PIP (플로팅 화면)</span></div>
      <span class="card-desc">라이브를 작은 플로팅 창으로 띄워, 페이지의 다른 콘텐츠를 보면서도 시청을 이어갈 수 있습니다.</span>
      <span class="card-note">💡 WEB/APP 샘플 코드를 제공합니다.</span>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/saucelive-player-web-library-floating" target="_blank" rel="noopener" class="sauce-tag">웹 플로팅</a>
        <a href="https://docs.sauce.im/docs/android-webview-saucelive#6-pippicture-in-picture-%EA%B5%AC%ED%98%84" target="_blank" rel="noopener" class="sauce-tag">AOS PIP</a>
        <a href="https://docs.sauce.im/docs/ios-webview-saucelive#6-ios-pippicture-in-picture-%EA%B5%AC%ED%98%84" target="_blank" rel="noopener" class="sauce-tag">iOS PIP</a>
      </div>
      <div class="card-meta">
        <span class="effort-badge">⏱ 2일</span>
      </div>
    </div>
    <div class="guide-card">
      <div class="card-title-row"><span class="card-title">홈플로팅 연동</span></div>
      <span class="card-desc">홈 영역 접속 시 On-Air 상태의 라이브가 자동으로 노출되도록 구현합니다.</span>
      <span class="card-note">💡 WEB/APP 샘플 코드를 제공합니다.</span>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/saucelive-player-web-library-floating-broadcast" target="_blank" rel="noopener" class="sauce-tag">웹 홈플로팅</a>
        <a href="https://docs.sauce.im/docs/android-webview-saucelive#7-%ED%99%88%ED%94%8C%EB%A1%9C%ED%8C%85home-floating-%EA%B5%AC%ED%98%84" target="_blank" rel="noopener" class="sauce-tag">AOS 홈플로팅</a>
        <a href="https://docs.sauce.im/docs/ios-webview-saucelive#7-%ED%99%88%ED%94%8C%EB%A1%9C%ED%8C%85home-floating-%EA%B5%AC%ED%98%84-%EC%95%88%EB%82%B4" target="_blank" rel="noopener" class="sauce-tag">iOS 홈플로팅</a>
      </div>
      <div class="card-meta">
        <span class="effort-badge">⏱ 2일</span>
      </div>
    </div>
    <a href="https://docs.sauce.im/docs/saucelive-player-web-bridge-coupon" target="_blank" rel="noopener" class="guide-card">
      <div class="card-title-row"><span class="card-title">쿠폰 연동</span></div>
      <span class="card-desc">라이브 혜택을 노출하고, 클릭 시 링크 이동 또는 자사몰 쿠폰 발급을 지원합니다.</span>
      <span class="card-note">💡 고객사 쿠폰 API 연동(다운로드/커스텀 타입) 선택 시 별도 개발·테스트가 필요합니다.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 1일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
    <a href="https://docs.sauce.im/docs/saucelive-player-web-bridge-reward" target="_blank" rel="noopener" class="guide-card">
      <div class="card-title-row"><span class="card-title">리워드 연동</span></div>
      <span class="card-desc">시청 시간과 몰입도를 높이는 보상 시스템을 자사 쿠폰·포인트와 연동합니다.</span>
      <span class="card-note">💡 플레이어 설치 방식에 따라 브릿지 연동 작업이 필요합니다.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 1일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
    <a href="https://docs.sauce.im/docs/saucelive-player-web-bridge-notification" target="_blank" rel="noopener" class="guide-card">
      <div class="card-title-row"><span class="card-title">라이브 알림 버튼 연동</span></div>
      <span class="card-desc">라이브 시작 전 예고 플레이어에 알림 신청 버튼을 노출하고, 신청/해제 이벤트를 받아 알림을 발송합니다.</span>
      <span class="card-note">⚠️ 고객사가 자체 푸시/알림 구독 기능을 보유하고 있어야 설정이 가능합니다.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 별도 협의</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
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
    <a href="https://docs.sauce.im/docs/showroom-web" target="_blank" rel="noopener" class="guide-card">
      <div class="card-title-row"><span class="card-title">쇼룸</span></div>
      <span class="card-desc">기본 템플릿과 라이브러리로 간단한 코드 삽입만으로 전시 페이지를 구현합니다. 전체 페이지 또는 모듈(배너·큐레이션 등) 단위로 삽입할 수 있습니다.</span>
      <span class="card-note">💡 라이브 알림 등 회원 기능을 사용하려면 쇼룸에도 사용자 인증(JWT·간편 인증)이 필요합니다.</span>
      <div class="card-meta">
        <span class="effort-badge">⏱ 1일</span>
        <span class="link-arrow">가이드 →</span>
      </div>
    </a>
    <a href="https://docs.sauce.im/docs/showroom-web-bridge" target="_blank" rel="noopener" class="guide-card">
      <div class="card-title-row"><span class="card-title">쇼룸 확장 (브릿지)</span></div>
      <span class="card-desc">플레이어 이동, 배너, 상품, 라이브 알림 등 특정 이벤트 동작을 직접 구현해 기능을 확장합니다.</span>
      <span class="card-note">💡 구현할 이벤트 종류에 따라 연동 기간이 달라질 수 있습니다.</span>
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
        <a href="https://docs.sauce.im/reference/saucelive-live-get-latest" target="_blank" rel="noopener" class="sauce-tag">최신 라이브 조회</a>
        <a href="https://docs.sauce.im/reference/saucelive-live-get-upcoming" target="_blank" rel="noopener" class="sauce-tag">예정 라이브 조회</a>
        <a href="https://docs.sauce.im/reference/saucelive-live-get-detail" target="_blank" rel="noopener" class="sauce-tag">특정 라이브 조회</a>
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
      <span class="card-note">💡 상품 페이지 크롤링을 통한 등록도 가능합니다(별도 문의). 카페24·고도몰 등 일부 웹빌더는 즉시 사용 가능합니다.</span>
      <div class="tag-container">
        <a href="https://docs.sauce.im/reference/common-product-create-bulk" target="_blank" rel="noopener" class="sauce-tag">일괄 등록</a>
        <a href="https://docs.sauce.im/reference/common-product-update-bulk" target="_blank" rel="noopener" class="sauce-tag">일괄 수정</a>
        <a href="https://docs.sauce.im/reference/common-product-delete-bulk" target="_blank" rel="noopener" class="sauce-tag">일괄 삭제</a>
      </div>
      <div class="card-meta">
        <span class="effort-badge">⏱ 2~3일</span>
      </div>
    </div>
    <a href="https://docs.sauce.im/reference/saucelive-tracking-integration" target="_blank" rel="noopener" class="guide-card">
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
      <a href="https://docs.sauce.im/docs/saucelive-player-web-advanced-errors" target="_blank" rel="noopener" class="help-link">에러 가이드 →</a>
      <a href="https://docs.sauce.im/docs/saucelive-player-web-advanced-release-notes" target="_blank" rel="noopener" class="help-link">릴리즈 노트 →</a>
    </div>
  </div>

  <a href="https://docs.sauce.im/docs/saucelive-player-web" target="_blank" rel="noopener" class="cta-banner">
    <div>
      <div class="cta-text">연동 방식을 선택했다면, WEB 개발 가이드에서 시작하세요</div>
      <div class="cta-sub">설치 → 인증 → 브릿지 → 플로팅 순서로 전체 구현 과정을 안내합니다.</div>
    </div>
    <span class="cta-arrow">→</span>
  </a>

</div>
`}</HTMLBlock>

<br />

<br />

***

# 자사몰 연동 이후 커스텀 설정

파트너의 자사몰 사이트와 연동 후, 플레이어와 모아보기 페이지에서 일부 항목을 커스텀하여 파트너사만의 플레이어를 사용할 수 있습니다.

커스텀 항목은 초기 연동과 온보딩 진행 이후 모비두 담당자가 설문 형태로 안내합니다.

<br />

<br />
