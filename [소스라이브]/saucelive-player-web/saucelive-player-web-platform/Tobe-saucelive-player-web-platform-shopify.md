---
title: 쇼피파이 연동
deprecated: false
hidden: true
icon: 🛍️
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>쇼피파이 연동 — 소스라이브 플레이어</title>
<style>
@import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css');

html { scroll-behavior: smooth; }
body {
  --brand: #FF5F00;
  --brand-light: rgba(255,95,0,0.06);
  --brand-border: rgba(255,95,0,0.2);
  --dev: #6366f1;
  --dev-light: rgba(99,102,241,0.07);
  --green: #10b981;
  --green-light: rgba(16,185,129,0.07);
  --amber: #f59e0b;
  --amber-light: rgba(245,158,11,0.07);
  --red: #ef4444;
  --red-light: rgba(239,68,68,0.06);
  --surface: #fff;
  --bg: #f8fafc;
  --border: #e8edf3;
  --text-dark: #1a2332;
  --text-mid: #52627a;
  --text-light: #9aaab8;
  --code-bg: #1e2637;
  --code-text: #e2e8f0;
}
 /* ===== 다크 모드 (ReadMe data-color-mode) ===== */
 [data-color-mode="dark"] .sl-wrap{
   --bg: #0d1117;
   --surface: #161b26;
   --border: #2a3340;
   --text-dark: #e6edf3;
   --text-mid: #9bacc0;
   --text-light: #6b7a8d;
   color: var(--text-dark);
   --brand-light: rgba(255,122,51,.14);
   --brand-border: rgba(255,122,51,.32);
   --dev: #818cf8;
   --dev-light: rgba(129,140,248,.15);
   --green: #34d399;
   --green-light: rgba(52,211,153,.15);
   --amber: #fbbf24;
   --amber-light: rgba(251,191,36,.15);
   --red: #f87171;
   --red-light: rgba(248,113,113,.15);
   --purple: #a78bfa;
   --purple-light: rgba(167,139,250,.15);
   --code-bg: #11151f;
   --code-comment: #7d8da3;
 }
 [data-color-mode="dark"] .sl-wrap .intro p{ color:#c4d2e0; }
 [data-color-mode="dark"] .sl-wrap .toc{ background: var(--surface); }
 @media (prefers-color-scheme: dark){
   [data-color-mode="system"] .sl-wrap{
   --bg: #0d1117;
   --surface: #161b26;
   --border: #2a3340;
   --text-dark: #e6edf3;
   --text-mid: #9bacc0;
   --text-light: #6b7a8d;
   color: var(--text-dark);
   --brand-light: rgba(255,122,51,.14);
   --brand-border: rgba(255,122,51,.32);
   --dev: #818cf8;
   --dev-light: rgba(129,140,248,.15);
   --green: #34d399;
   --green-light: rgba(52,211,153,.15);
   --amber: #fbbf24;
   --amber-light: rgba(251,191,36,.15);
   --red: #f87171;
   --red-light: rgba(248,113,113,.15);
   --purple: #a78bfa;
   --purple-light: rgba(167,139,250,.15);
   --code-bg: #11151f;
   --code-comment: #7d8da3;
   }
   [data-color-mode="system"] .sl-wrap .intro p{ color:#c4d2e0; }
   [data-color-mode="system"] .sl-wrap .toc{ background: var(--surface); }
 }


* { box-sizing: border-box; margin: 0; padding: 0; }
body {
  font-family: 'Pretendard', -apple-system, sans-serif;
  color: var(--text-dark);
  line-height: 1.6;
}
.sl-wrap {
  max-width: 860px;
  margin: 0 auto;
  padding: 0 32px 80px;
}
@media (max-width: 600px) { .sl-wrap { padding: 0 16px 60px; } }
.sl-wrap a, .sl-wrap a:link, .sl-wrap a:visited, .sl-wrap a:hover, .sl-wrap a:active, .sl-wrap a:focus {
  text-decoration: none !important;
  color: inherit !important;
}
.sl-wrap code {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .85em;
  background: var(--bg);
  padding: 2px 6px;
  border-radius: 4px;
  border: 1px solid var(--border);
  color: var(--brand);
}

/* ── 인트로 ── */
.intro {
  padding: 0 0 28px;
  border-bottom: 1px solid var(--border);
  margin-bottom: 36px;
}
.intro-eyebrow {
  font-size: 11px; font-weight: 700; letter-spacing: .8px;
  text-transform: uppercase; color: var(--brand); margin-bottom: 10px;
}
.intro h1 { font-size: 1.75rem; font-weight: 800; line-height: 1.25; margin-bottom: 10px; }
.intro p  { font-size: 1.05rem; color: #3d4a60; max-width: 560px; line-height: 1.7; }
.intro-meta {
  display: flex; gap: 10px; flex-wrap: wrap;
  margin-top: 16px;
}
.meta-chip {
  display: flex; align-items: center; gap: 6px;
  font-size: .82rem; font-weight: 600; color: var(--text-mid);
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 20px;
  padding: 4px 12px;
}
.meta-chip span { font-size: 14px; }

/* ── 섹션 ── */
.section { margin-bottom: 52px; }
.section-title {
  font-size: 1.15rem; font-weight: 800;
  color: var(--text-dark);
  margin-bottom: 6px;
  display: flex; align-items: center; gap: 8px;
}
.section-title::before {
  content: '';
  display: inline-block;
  width: 3px; height: 18px;
  background: var(--brand);
  border-radius: 2px;
  flex-shrink: 0;
}
.section-sub {
  font-size: .92rem; color: var(--text-mid);
  margin-bottom: 20px; line-height: 1.7;
  padding-left: 11px;
}

/* ── 서브 섹션 ── */
.sub-section { margin-bottom: 36px; }
.sub-title {
  font-size: 1rem; font-weight: 800;
  color: var(--text-dark);
  margin-bottom: 12px;
  padding-bottom: 8px;
  border-bottom: 1px solid var(--border);
}

/* ── 탭 (CSS-only) ── */
input[type="radio"] { display: none; }
.tab-wrap { margin-bottom: 4px; }
.tabs {
  display: flex; gap: 4px;
  border-bottom: 2px solid var(--border);
  margin-bottom: 24px;
}
.tab-label {
  padding: 9px 20px;
  font-size: .9rem; font-weight: 700;
  color: var(--text-light);
  cursor: pointer;
  border-bottom: 2.5px solid transparent;
  margin-bottom: -2px;
  transition: color .15s, border-color .15s;
  white-space: nowrap;
}
.tab-label:hover { color: var(--brand); }
#tab-pc:checked   ~ .tabs label[for="tab-pc"],
#tab-mob:checked  ~ .tabs label[for="tab-mob"] {
  color: var(--brand); border-bottom-color: var(--brand);
}
.panel { display: none; }
#tab-pc:checked  ~ .panels #p-pc,
#tab-mob:checked ~ .panels #p-mob { display: block; }

/* ── STEP 리스트 ── */
.step-list { list-style: none; display: flex; flex-direction: column; gap: 0; }
.step-item {
  display: flex; align-items: flex-start; gap: 16px;
  padding: 16px 0;
  border-bottom: 1px solid var(--border);
}
.step-item:last-child { border-bottom: none; }
.step-num {
  flex-shrink: 0;
  width: 28px; height: 28px;
  border-radius: 50%;
  background: var(--brand);
  color: #fff;
  font-size: .8rem; font-weight: 800;
  display: flex; align-items: center; justify-content: center;
  margin-top: 1px;
}
.step-body { flex: 1; min-width: 0; }
.step-body > strong {
  display: block; font-size: .97rem; font-weight: 700;
  color: var(--text-dark); margin-bottom: 4px;
}
.step-body p {
  font-size: .88rem; color: var(--text-mid);
  line-height: 1.65;
}
.step-body .step-note {
  margin-top: 8px;
}

/* ── 코드 블록 ── */
.code-block {
  position: relative;
  background: var(--code-bg);
  border-radius: 10px;
  overflow: hidden;
  margin: 16px 0;
}
.code-header {
  display: flex; align-items: center; justify-content: space-between;
  padding: 10px 16px;
  background: rgba(255,255,255,.04);
  border-bottom: 1px solid rgba(255,255,255,.07);
}
.code-lang {
  font-size: 11px; font-weight: 700; letter-spacing: .6px;
  text-transform: uppercase; color: var(--text-light);
}
.copy-btn {
  font-size: 11px; font-weight: 600;
  color: var(--text-light);
  background: rgba(255,255,255,.06);
  border: 1px solid rgba(255,255,255,.1);
  border-radius: 6px;
  padding: 3px 10px;
  cursor: pointer;
  transition: background .15s, color .15s;
  font-family: inherit;
}
.copy-btn:hover { background: rgba(255,255,255,.12); color: #fff; }
.copy-btn.copied { color: var(--green); border-color: var(--green); }
.sl-wrap pre {
  padding: 18px 20px;
  overflow-x: auto;
  font-family: 'SF Mono', 'Fira Code', 'Cascadia Code', monospace;
  font-size: .82rem;
  line-height: 1.7;
  color: #e2e8f0;
}
.c  { color: #64748b; }
.s  { color: #86efac; }
.k  { color: #93c5fd; }
.v  { color: #fca5a5; }
.fn { color: #fde68a; }
.t  { color: #6ee7b7; }
.p  { color: #cbd5e1; }
.hl { background: rgba(255,95,0,.12); border-left: 3px solid var(--brand); padding-left: 6px; margin-left: -6px; }

/* ── 노트 ── */
.note {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 13px 15px; border-radius: 8px;
  background: var(--amber-light);
  border: 1px solid rgba(245,158,11,.2);
  font-size: .875rem; color: var(--text-mid);
  margin: 12px 0; line-height: 1.65;
}
.note strong { color: var(--text-dark); }
.note-warn {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 13px 15px; border-radius: 8px;
  background: var(--red-light);
  border: 1px solid rgba(239,68,68,.18);
  font-size: .875rem; color: var(--text-mid);
  margin: 12px 0; line-height: 1.65;
}
.note-warn strong { color: var(--red); }
.note-info {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 13px 15px; border-radius: 8px;
  background: var(--dev-light);
  border: 1px solid rgba(99,102,241,.18);
  font-size: .875rem; color: var(--text-mid);
  margin: 12px 0; line-height: 1.65;
}
.note-info strong { color: var(--dev); }
.note-green {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 13px 15px; border-radius: 8px;
  background: var(--green-light);
  border: 1px solid rgba(16,185,129,.2);
  font-size: .875rem; color: var(--text-mid);
  margin: 12px 0; line-height: 1.65;
}
.note-green strong { color: var(--green); }

/* ── 태그 ── */
.tag {
  display: inline-block;
  font-size: .72rem; font-weight: 700;
  padding: 2px 8px; border-radius: 20px;
  vertical-align: middle; margin-left: 4px;
}
.tag.required { background: var(--brand-light); color: var(--brand); }
.tag.optional { background: var(--bg); color: var(--text-light); border: 1px solid var(--border); }
.tag.green    { background: var(--green-light); color: var(--green); }

/* ── 기능 레퍼런스 카드 ── */
.feature-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 12px;
  margin-bottom: 16px;
}
.feature-card {
  padding: 16px 18px;
  border: 1.5px solid var(--border);
  border-radius: 10px;
  background: var(--surface);
}
.feature-card .fc-title {
  font-size: .95rem; font-weight: 800;
  color: var(--text-dark); margin-bottom: 6px;
  display: flex; align-items: center; gap: 6px;
}
.feature-card .fc-desc {
  font-size: .85rem; color: var(--text-mid); line-height: 1.65;
}
.feature-card .fc-badge {
  display: inline-block;
  font-size: .7rem; font-weight: 700;
  padding: 2px 7px; border-radius: 20px;
  margin-top: 8px;
}
.fc-badge.auto { background: var(--dev-light); color: var(--dev); }
.fc-badge.opt  { background: var(--bg); color: var(--text-light); border: 1px solid var(--border); }

/* ── 테이블 ── */
.table-scroll {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  margin-bottom: 16px;
}
.param-table {
  width: 100%; min-width: 480px;
  border-collapse: collapse;
  font-size: .875rem;
  border: 1.5px solid var(--border);
  border-radius: 10px;
  overflow: hidden;
  margin-bottom: 0;
}
.param-table th {
  padding: 10px 14px;
  background: var(--bg);
  font-weight: 700; color: var(--text-mid);
  text-align: left;
  border-bottom: 1.5px solid var(--border);
  font-size: .82rem;
}
.param-table td {
  padding: 10px 14px;
  border-bottom: 1px solid var(--border);
  color: var(--text-mid);
  vertical-align: top; line-height: 1.55;
}
.param-table tr:last-child td { border-bottom: none; }
.param-table td:first-child { font-weight: 700; color: var(--text-dark); }

/* ── 구분선 ── */
.divider {
  border: none; border-top: 1px solid var(--border);
  margin: 44px 0;
}

/* ── 목차 (TOC) ── */
.toc {
  background: var(--bg);
  border: 1.5px solid var(--border);
  border-radius: 10px;
  padding: 16px 20px;
  margin-bottom: 40px;
}
.toc-title {
  font-size: .82rem; font-weight: 800;
  color: var(--text-mid);
  text-transform: uppercase; letter-spacing: .6px;
  margin-bottom: 10px;
}
.toc ol {
  list-style: none;
  display: flex; flex-direction: column; gap: 4px;
  counter-reset: toc;
}
.toc ol li {
  counter-increment: toc;
  font-size: .88rem;
  display: flex; align-items: center; gap: 8px;
  color: var(--text-mid);
}
.toc ol li::before {
  content: counter(toc);
  font-size: .72rem; font-weight: 800;
  color: var(--brand);
  width: 18px; height: 18px;
  background: var(--brand-light);
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0;
}
.toc ol li a { color: var(--text-mid); font-weight: 600; }
.toc ol li a:hover { color: var(--brand) !important; }
.toc-badge {
  font-size: .68rem; font-weight: 700;
  padding: 1px 6px; border-radius: 20px;
  background: var(--brand-light); color: var(--brand);
  margin-left: 4px;
}
.toc-badge.opt {
  background: var(--bg); color: var(--text-light);
  border: 1px solid var(--border);
}

.sl-wrap details.sl-fig { margin: 14px 0; border: 1px solid var(--border); border-radius: 10px; overflow: hidden; }
.sl-wrap details.sl-fig > summary { cursor: pointer; list-style: none; font-size: .85rem; font-weight: 600; color: var(--text-mid); padding: 10px 14px; background: var(--bg); }
.sl-wrap details.sl-fig > summary::-webkit-details-marker { display: none; }
.sl-wrap details.sl-fig > summary::before { content: '▸ '; color: var(--brand); font-weight: 800; }
.sl-wrap details.sl-fig[open] > summary::before { content: '▾ '; }
.sl-wrap details.sl-fig[open] > summary { border-bottom: 1px solid var(--border); }
.sl-wrap details.sl-fig .sl-fig-body { padding: 12px 14px; text-align: center; }

/* ── nav-next ── */
.nav-next {
  display: flex; align-items: center; justify-content: space-between; gap: 16px;
  padding: 16px 20px; border-radius: 10px;
  border: 1.5px solid var(--border);
  background: var(--surface); margin-top: 48px;
  transition: border-color .18s, box-shadow .18s;
}
.nav-next:hover { border-color: var(--brand); box-shadow: 0 4px 18px rgba(255,95,0,.08); }
.nav-next-label { font-size: .82rem; color: var(--text-light); margin-bottom: 3px; }
.nav-next-title { font-size: 1rem; font-weight: 800; color: var(--text-dark); }
.nav-next-arrow { font-size: 20px; color: var(--brand); flex-shrink: 0; }

/* ── ReadMe.io CSS-only radio 탭 노출 방어 (2026-05-26 · R17) ── */
.sl-wrap.sl-wrap input[type="radio"]{
  display: none !important;
  position: absolute !important;
  opacity: 0 !important;
  pointer-events: none !important;
}

/* 라이브 환경 fallback (CSS-only :checked 깨질 때 onclick IIFE가 .is-active 토글) */
.sl-wrap.sl-wrap .tab-label.is-active {
  color: var(--brand) !important;
  border-bottom-color: var(--brand) !important;
}
/* R16 방어: ReadMe '.markdown-body pre' override 차단 (2026-05-27 추가) */
.sl-wrap.sl-wrap pre{
  background: transparent !important;
  color: var(--code-text) !important;
}

</style>
</head>
<body>
<div class="sl-wrap">

<div class="intro">
  <p>Shopify 스토어에 소스라이브 라이브 플레이어를 연동하는 방법을 안내합니다. 별도 앱 설치 없이 <strong>페이지 + Custom Liquid 섹션</strong>에 검증된 코드를 넣어, 라이브 플레이어·간편인증·브릿지 이벤트·플로팅 이어보기까지 실제 라이브 커머스 흐름을 구현합니다.</p>
  <div class="intro-meta">
    <div class="meta-chip"><span>🛍️</span> Shopify</div>
    <div class="meta-chip"><span>📦</span> SauceLiveLib.js</div>
    <div class="meta-chip"><span>🧩</span> Custom Liquid</div>
  </div>
</div>

<div class="toc">
  <div class="toc-title">이 페이지에서 다루는 내용</div>
  <ol>
    <li><a href="#scenario">연동 시나리오</a></li>
    <li><a href="#prepare">사전 준비물</a></li>
    <li><a href="#structure">Shopify에 만들 것</a></li>
    <li><a href="#install">설치 단계</a></li>
    <li><a href="#code-player">플레이어 페이지 코드</a></li>
    <li><a href="#code-profile">상품 프로필(이어보기) 코드</a></li>
    <li><a href="#layout">레이아웃 — 1단/3단·전체화면</a></li>
    <li><a href="#pitfalls">반드시 지켜야 할 함정</a></li>
    <li><a href="#bridge">브릿지 이벤트 레퍼런스</a></li>
    <li><a href="#verify">검증 체크리스트</a></li>
    <li><a href="#production">운영 전환</a></li>
  </ol>
</div>

<div class="section" id="scenario">
  <div class="section-title">연동 시나리오</div>
  <p class="section-sub">실제 고객사 사례처럼 동작하는 라이브 커머스 흐름을 Shopify로 구현합니다.</p>
  <div class="note-info">
    💡 <span><strong>지원 페이지</strong>의 「라이브 보러가기」 버튼(href에 <code>broadcastId</code> 부착) → <strong>플레이어 페이지</strong>(전체화면 라이브) → 상품 클릭 시 <strong>상품 페이지</strong>로 이동 → 다른 페이지에서도 <strong>프로필(이어보기)</strong> 플로팅으로 라이브 계속 재생. 게스트가 채팅·쿠폰 등 로그인 필요 기능을 누르면 플레이어가 <code>sauceflexMoveLogin</code>을 전송 → 스토어 로그인 페이지(복귀 URL 포함) → 복귀 후 <code>customer</code> 정보로 간편인증(자동 로그인).</span>
  </div>
  <ul class="step-list">
    <li class="step-item"><div class="step-num">1</div><div class="step-body"><strong>지원 페이지</strong><p>라이브로 진입하는 랜딩. 버튼 href에 <code>broadcastId</code>를 붙여 플레이어 페이지로 이동시킵니다.</p></div></li>
    <li class="step-item"><div class="step-num">2</div><div class="step-body"><strong>플레이어 페이지</strong><p>실제 플레이어 + 간편인증 + 브릿지 이벤트 + 프로필 쿠키 저장. <strong>핵심 코드가 여기 들어갑니다.</strong></p></div></li>
    <li class="step-item"><div class="step-num">3</div><div class="step-body"><strong>상품 페이지</strong><p>플레이어의 상품 클릭 시 이동할 실제 목적지. 상품 페이지에는 프로필 스니펫을 함께 넣습니다.</p></div></li>
    <li class="step-item"><div class="step-num">4</div><div class="step-body"><strong>프로필(이어보기)</strong><p>다른 페이지로 이동해도 작은 플로팅 플레이어로 라이브를 계속 재생(쿠키 기반).</p></div></li>
  </ul>
</div>

<hr class="divider">

<div class="section" id="prepare">
  <div class="section-title">사전 준비물</div>
  <ul class="step-list">
    <li class="step-item"><div class="step-num">✓</div><div class="step-body"><strong>라이브 ID(broadcastId)</strong><p>소스 어드민에서 라이브를 편성한 뒤 <strong>송출정보</strong>에서 확인합니다. 라이브 인스턴스마다 값이 다릅니다.</p></div></li>
    <li class="step-item"><div class="step-num">✓</div><div class="step-body"><strong>Shopify 스토어 관리자 권한</strong><p>페이지·상품 생성, 테마 편집(Custom Liquid) 권한.</p></div></li>
    <li class="step-item"><div class="step-num">✓</div><div class="step-body"><strong>라이브러리 스크립트</strong><p>외부 CDN — 별도 설치 불필요: <code>https://player.sauceflex.com/static/js/SauceLiveLib.js</code></p></div></li>
  </ul>
  <div class="note-info">
    💡 <span>라이브러리 호출 순서(공식): <code>setInit()</code> → (선택) <code>setMemberObject()</code>/<code>setMemberToken()</code> → (선택) <code>setFloatingType()</code> → <code>load()</code>.</span>
  </div>
</div>

<hr class="divider">

<div class="section" id="structure">
  <div class="section-title">Shopify에 만들 것</div>
  <p class="section-sub">페이지 <strong>handle(URL)</strong>이 코드의 경로와 정확히 일치해야 합니다. 한글 제목이면 Shopify가 한글 handle을 만듭니다(공백→하이픈).</p>
  <div class="table-scroll">
  <table class="param-table" style="min-width:480px;">
    <thead><tr><th>항목</th><th>타입</th><th>예시 handle(URL)</th><th>역할</th></tr></thead>
    <tbody>
      <tr><td>라이브 방송</td><td>페이지</td><td><code>/pages/라이브-방송</code></td><td>플레이어 페이지. 본문은 비우고 <strong>Custom Liquid 섹션</strong>에 코드 삽입</td></tr>
      <tr><td>라이브 쇼핑 데모</td><td>페이지</td><td><code>/pages/라이브-쇼핑-데모</code></td><td>지원(진입) 페이지. 「라이브 보러가기」 버튼</td></tr>
      <tr><td>데모 상품</td><td>상품</td><td><code>/products/&lt;상품-handle&gt;</code></td><td>상품 클릭 콜백 목적지 + <strong>프로필 스니펫</strong> 삽입</td></tr>
    </tbody>
  </table>
  </div>
  <div class="note-warn">
    ⚠️ <span>코드의 <code>ENTRY_URL / PRODUCT_URL</code>, 지원 버튼 href, 프로필의 fullscreen 경로가 이 handle과 <strong>반드시 일치</strong>해야 합니다. 한글 handle은 URL 인코딩되어도 동작합니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section" id="install">
  <div class="section-title">설치 단계</div>
  <ul class="step-list">
    <li class="step-item">
      <div class="step-num">1</div>
      <div class="step-body">
        <strong>페이지·상품을 생성합니다.</strong>
        <p>관리자 → <strong>Online Store → Pages → Add page</strong>로 2개 페이지(라이브 방송 / 라이브 쇼핑 데모)를 만듭니다. 제목만 입력하고 본문은 비웁니다. 상품은 <strong>Products → Add product</strong>로 만들고 가격·Active·판매 채널을 설정합니다.</p>
        <details class="sl-fig"><summary>🖼 화면 보기(예정) — Online Store → Pages → Add page — 페이지 생성</summary><div class="sl-fig-body"><div style="max-width:720px;width:100%;aspect-ratio:1000/620;margin:0 auto;border:1.5px dashed var(--border);border-radius:12px;background:var(--bg);display:flex;align-items:center;justify-content:center;text-align:center;"><span style="font-size:.9rem;font-weight:700;color:var(--text-light);">🖼️ 이미지 예정</span></div></div></details>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">2</div>
      <div class="step-body">
        <strong>지원(진입) 페이지에 버튼을 넣습니다.</strong>
        <p>「라이브 쇼핑 데모」 페이지 본문(HTML)에 버튼을 넣고, href에 플레이어 페이지 경로 + <code>?broadcastId=&lt;라이브ID&gt;</code>를 붙입니다.</p>
        <div class="code-block">
<div class="code-header">
<span class="code-lang">HTML — 지원(진입) 페이지 본문 버튼</span>
<button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
</div>
<pre>&lt;div style=&quot;text-align:center;padding:56px 16px;&quot;&gt;
  &lt;h2 style=&quot;font-size:26px;font-weight:700;margin-bottom:10px;&quot;&gt;지금 라이브 방송 중! 🔴&lt;/h2&gt;
  &lt;p style=&quot;color:#555;margin-bottom:28px;&quot;&gt;모바일/PC로 실시간 쇼핑을 즐겨보세요.&lt;/p&gt;
  &lt;a href=&quot;/pages/라이브-방송?broadcastId=&lt;라이브ID를_입력&gt;&quot;
     style=&quot;display:inline-block;background:#111;color:#fff;text-decoration:none;padding:15px 30px;border-radius:9999px;font-weight:600;font-size:16px;&quot;&gt;라이브 보러가기 →&lt;/a&gt;
&lt;/div&gt;</pre>
</div>
        <div class="note-info" style="margin-top:10px;">💡 <span><code>broadcastId</code>는 라이브 인스턴스마다 바뀝니다. 매 방송마다 값을 교체하거나 별도 설정/메타필드로 관리하는 방법을 권장합니다.</span></div>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">3</div>
      <div class="step-body">
        <strong>플레이어 페이지에 Custom Liquid를 적용합니다. (가장 중요)</strong>
        <p>관리자 → <strong>Online Store → Themes → Customize</strong> → 상단 페이지 선택기에서 <strong>페이지 → 라이브 방송</strong> 선택 → 좌측 <strong>섹션 추가 → 사용자 지정 Liquid(Custom Liquid)</strong> 추가 → 아래 <a href="#code-player">플레이어 페이지 코드</a>를 통째로 붙여넣고 저장합니다.</p>
        <details class="sl-fig"><summary>🖼 화면 보기(예정) — Customize → 페이지: 라이브 방송 → 섹션 추가 → Custom Liquid</summary><div class="sl-fig-body"><div style="max-width:720px;width:100%;aspect-ratio:1000/620;margin:0 auto;border:1.5px dashed var(--border);border-radius:12px;background:var(--bg);display:flex;align-items:center;justify-content:center;text-align:center;"><span style="font-size:.9rem;font-weight:700;color:var(--text-light);">🖼️ 이미지 예정</span></div></div></details>
        <div class="note-warn" style="margin-top:10px;">⚠️ <span><strong>왜 Custom Liquid인가:</strong> 간편인증은 로그인 고객 정보(<code>customer.id</code> 등)를 써야 하는데, 이 정보는 <strong>테마 Liquid에서만</strong> 읽힙니다. <strong>일반 페이지 본문 HTML에서는 Liquid가 처리되지 않습니다.</strong> 회원 정보가 필요한 코드는 반드시 Custom Liquid 섹션(또는 테마 파일)에 넣어야 합니다.</span></div>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">4</div>
      <div class="step-body">
        <strong>상품 페이지에 프로필(이어보기) 스니펫을 넣습니다.</strong>
        <p>상품 설명(HTML) 또는 테마 <code>theme.liquid</code>의 <code>&lt;/body&gt;</code> 직전에 <a href="#code-profile">프로필 스니펫</a>을 넣습니다. 쿠키 <code>saucelive_id</code>가 있으면 작은 플로팅 플레이어로 이어집니다.</p>
        <details class="sl-fig"><summary>🖼 화면 보기(예정) — 상품 페이지 — 프로필 플로팅 플레이어 노출</summary><div class="sl-fig-body"><div style="max-width:720px;width:100%;aspect-ratio:1000/620;margin:0 auto;border:1.5px dashed var(--border);border-radius:12px;background:var(--bg);display:flex;align-items:center;justify-content:center;text-align:center;"><span style="font-size:.9rem;font-weight:700;color:var(--text-light);">🖼️ 이미지 예정</span></div></div></details>
      </div>
    </li>
  </ul>
</div>

<hr class="divider">

<div class="section" id="code-player">
  <div class="section-title">플레이어 페이지 코드</div>
  <p class="section-sub">「라이브 방송」 페이지 <strong>Custom Liquid 섹션</strong>에 통째로 붙여넣습니다. 스토어에 맞게 <code>ENTRY_URL / PRODUCT_URL</code>만 수정하세요.</p>
  <div class="code-block">
<div class="code-header">
<span class="code-lang">Liquid — 라이브 방송 페이지 · Custom Liquid 섹션</span>
<button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
</div>
<pre>{%- comment -%} SauceLive 플레이어 + 간편인증 — &quot;라이브 방송&quot; 페이지 Custom Liquid 섹션에 붙여넣기 {%- endcomment -%}

&lt;!-- broadcastId가 있을 때만 JS로 표시 --&gt;
&lt;div id=&quot;sauce_live&quot; style=&quot;display:none;&quot;&gt;&lt;/div&gt;

&lt;style&gt;
  /* 플레이어로 화면 전체를 채우고 헤더·공지바·푸터를 그 위로 덮어 가림.
     화면 비율에 따라 플레이어가 1단(세로)/3단(가로)을 알아서 선택. 나가기는 플레이어 X 버튼. */
  #sauce_live{
    position:fixed; inset:0; z-index:99999;
    width:100vw; height:100vh; height:100dvh;   /* 모바일 주소창 대응 */
    overflow:hidden; background:#000; margin:0;
  }
  #sauce_live &gt; div  { position:relative !important; width:100% !important; height:100% !important; }
  #sauce_live iframe { position:relative !important; width:100% !important; height:100% !important; }
&lt;/style&gt;
&lt;!-- 전체화면이 아니라 페이지 내 영역만 채우려면: position:fixed→relative, inset/z-index 제거, height를 예: 80vh 로 --&gt;

&lt;script type=&quot;text/javascript&quot; id=&quot;sauce-live-lib&quot;
        src=&quot;https://player.sauceflex.com/static/js/SauceLiveLib.js&quot;&gt;&lt;/script&gt;

&lt;script&gt;
(function () {
  // 1) 방송 ID — URL 파라미터로 전달받음
  var BROADCAST_ID = new URLSearchParams(window.location.search).get(&#x27;broadcastId&#x27;);

  // 1-2) 프로필용: 방송 ID를 쿠키에 저장(다른 페이지에서 이어보기)
  function setCookie(n, v, sec) {
    document.cookie = n + &#x27;=&#x27; + v + &#x27;; expires=&#x27; + new Date(Date.now() + sec*1000).toUTCString() + &#x27;; path=/&#x27;;
  }
  if (BROADCAST_ID) { setCookie(&#x27;saucelive_id&#x27;, BROADCAST_ID, 3600); } // 1시간

  // 2) 로그인 고객 정보(간편인증) — Liquid로 주입. memberId/nickName은 반드시 String.
  {% if customer %}
    {%- assign sl_nick = customer.name | default: customer.first_name -%}
    {%- if sl_nick == blank -%}
      {%- assign sl_nick = customer.id | append: &#x27;&#x27; | slice: -4, 4 | prepend: &#x27;회원&#x27; -%}
    {%- endif -%}
    var MEMBER = {
      memberId:   {{ customer.id | append: &#x27;&#x27; | json }},   // 필수 · String (고유 식별자)
      nickName:   {{ sl_nick | append: &#x27;&#x27; | json }},       // 필수 · String (이름 없으면 회원+ID뒤4자리)
      memberType: &#x27;1&#x27;                                       // 1 = 회원
    };
  {% else %}
    var MEMBER = null; // 게스트
  {% endif %}

  // 3) 로그인 후 현재 페이지 복귀 (신 고객 계정: /customer_authentication/login?return_to=)
  function sauceLoginUrl() {
    var returnTo = window.location.pathname + window.location.search;
    return &#x27;/customer_authentication/login?return_to=&#x27; + encodeURIComponent(returnTo);
  }

  // 4) 이 페이지의 다른 섹션/헤더/푸터 숨김(플레이어만)
  function declutterPage() {
    var node = document.getElementById(&#x27;sauce_live&#x27;); if (!node) return;
    var section = node.closest(&#x27;.shopify-section&#x27;) || node.parentElement;
    if (section &amp;&amp; section.parentElement) {
      Array.prototype.forEach.call(section.parentElement.children, function (ch) {
        if (ch !== section &amp;&amp; ch.classList &amp;&amp; ch.classList.contains(&#x27;shopify-section&#x27;)) ch.style.display = &#x27;none&#x27;;
      });
    }
    Array.prototype.forEach.call(
      document.querySelectorAll(&#x27;.shopify-section-group-header-group, .shopify-section-group-footer-group&#x27;),
      function (el) { el.style.display = &#x27;none&#x27;; }
    );
    var h = document.querySelector(&#x27;header&#x27;); if (h) h.style.display = &#x27;none&#x27;;
    var f = document.querySelector(&#x27;footer&#x27;); if (f) f.style.display = &#x27;none&#x27;;
  }

  // 5) 초기화/실행
  function startPlayer() {
    if (!BROADCAST_ID) return;
    declutterPage();
    if (window.SauceLiveLib &amp;&amp; window.SauceLiveLib.setInit) {
      var c = document.getElementById(&#x27;sauce_live&#x27;);
      if (c) { c.style.display = &#x27;block&#x27;;
        document.documentElement.style.overflow = &#x27;hidden&#x27;; document.body.style.overflow = &#x27;hidden&#x27;; }
      window.SauceLiveLib.setInit({ broadcastId: BROADCAST_ID });
      if (MEMBER) window.SauceLiveLib.setMemberObject(MEMBER); // 간편인증(로그인 사용자만)
      window.SauceLiveLib.load();
    } else { setTimeout(startPlayer, 100); }
  }
  startPlayer();

  // 6) 브릿지 이벤트 — 스토어에 맞게 아래 2개 경로 수정
  var ENTRY_URL   = &#x27;/pages/라이브-쇼핑-데모&#x27;;
  var PRODUCT_URL = &#x27;/products/&lt;상품-handle&gt;&#x27;;
  function sameStore(u){ if(!u) return false; if(u.charAt(0)===&#x27;/&#x27;) return true;
    try { return new URL(u, location.origin).host === location.host; } catch(e){ return false; } }

  window.addEventListener(&#x27;message&#x27;, function (e) {
    if (typeof e.data !== &#x27;string&#x27;) return;
    var msg; try { msg = JSON.parse(e.data); } catch(err){ return; }
    if (!msg || !msg.key) return;
    var p = msg.params || {};
    switch (msg.key) {
      case &#x27;sauceflexMoveLogin&#x27;:   window.location.href = sauceLoginUrl(); break;
      case &#x27;sauceflexMoveProduct&#x27;: window.location.href = sameStore(p.linkUrl) ? p.linkUrl : PRODUCT_URL; break;
      case &#x27;sauceflexOnShare&#x27;:
        var u = p.shortUrl || p.linkUrl || window.location.href;
        if (navigator.share) navigator.share({ title: p.broadcastName || document.title, url: u }).catch(function(){});
        else if (navigator.clipboard) navigator.clipboard.writeText(u).then(function(){ alert(&#x27;공유 링크 복사됨: &#x27;+u); }, function(){ window.prompt(&#x27;공유 링크&#x27;, u); });
        else window.prompt(&#x27;공유 링크&#x27;, u);
        break;
      case &#x27;sauceflexMoveExit&#x27;:
        if (document.referrer &amp;&amp; document.referrer.indexOf(location.host) &gt; -1) history.back();
        else window.location.href = ENTRY_URL; break;
    }
  });
})();
&lt;/script&gt;</pre>
</div>
  <div class="note-green" style="margin-top:10px;">✓ <span>포함 기능: 플레이어 실행 · 간편인증(로그인 주입) · 로그인 복귀 URL · 브릿지 이벤트(상품/공유/나가기) · 프로필용 쿠키 저장 · 전체화면 표시.</span></div>
</div>

<hr class="divider">

<div class="section" id="code-profile">
  <div class="section-title">상품 프로필(이어보기) 코드</div>
  <p class="section-sub">상품 설명 또는 <code>theme.liquid</code>의 <code>&lt;/body&gt;</code> 직전에 넣습니다. 스토어 전체(어느 페이지든) 이어보기를 원하면 <code>theme.liquid</code>에 한 번만 넣습니다.</p>
  <div class="code-block">
<div class="code-header">
<span class="code-lang">HTML — 상품 페이지 프로필(이어보기) 스니펫</span>
<button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
</div>
<pre>&lt;div id=&quot;sauce_live&quot;&gt;&lt;/div&gt;
&lt;script type=&quot;text/javascript&quot; id=&quot;sauce-live-lib&quot;
        src=&quot;https://player.sauceflex.com/static/js/SauceLiveLib.js&quot;&gt;&lt;/script&gt;
&lt;script&gt;
(function () {
  function getCookie(n){ var c=document.cookie.split(&#x27;; &#x27;).find(function(r){return r.indexOf(n+&#x27;=&#x27;)===0;}); return c?c.split(&#x27;=&#x27;)[1]:null; }
  function setCookie(n,v,sec){ document.cookie=n+&#x27;=&#x27;+v+&#x27;; expires=&#x27;+new Date(Date.now()+sec*1000).toUTCString()+&#x27;; path=/&#x27;; }
  var bid = getCookie(&#x27;saucelive_id&#x27;);
  var el  = document.getElementById(&#x27;sauce_live&#x27;);
  if (!bid || bid === &#x27;undefined&#x27;) { if (el) el.remove(); return; } // 쿠키 없으면 미표시
  window.sauceflexFloatingModeFullscreen = function(){ window.location.href = &#x27;/pages/라이브-방송?broadcastId=&#x27; + bid; };
  window.sauceflexFloatingModeExit = function(){ setCookie(&#x27;saucelive_id&#x27;,&#x27;&#x27;,-10); var n=document.getElementById(&#x27;sauce_live&#x27;); if(n) n.remove(); };
  function start(){
    if (window.SauceLiveLib &amp;&amp; window.SauceLiveLib.setInit) {
      window.SauceLiveLib.setInit({ broadcastId: bid });
      window.SauceLiveLib.setFloatingType({ type: &#x27;basic&#x27; });
      window.SauceLiveLib.load();
    } else { setTimeout(start, 100); }
  }
  start();
})();
&lt;/script&gt;</pre>
</div>
</div>

<hr class="divider">

<div class="section" id="layout">
  <div class="section-title">레이아웃 — 1단/3단·전체화면</div>
  <p class="section-sub">플레이어는 <strong>컨테이너의 가로:세로 비율</strong>로 1단/3단을 알아서 선택합니다. 가로형(넓고 낮음)→3단(PC), 세로형(좁고 높음)→1단(모바일).</p>
  <div class="note-info">
    💡 <span><strong>권장 (A) 전체화면:</strong> <code>position:fixed; inset:0; width:100vw; height:100vh</code>(현재 코드 채택). 화면 비율=뷰포트 비율이라 기기에 맞춰 자동 선택되고, 헤더/푸터는 덮여서 가려집니다. — 가장 확실한 방법.</span>
  </div>
  <div class="note-info">
    💡 <span><strong>(B) 페이지 내 영역:</strong> 화면 폭(미디어쿼리)으로 박스 모양을 분리 — 넓은 화면은 가로형(3단), 좁은 화면은 세로형(최대폭 ~430px, 1단).</span>
  </div>
  <div class="note-warn">
    ⚠️ <span>플레이어는 <strong>로드 시점의 크기로 레이아웃을 계산</strong>합니다. 로드 후 컨테이너 크기를 JS로 바꾸면 화면이 깨집니다. 크기 변경은 <strong>CSS(로드 전 적용)</strong> 또는 <strong>새로고침</strong>으로 반영하세요. 내부 요소를 <code>position:absolute</code>로 강제하면 레이아웃이 어긋날 수 있어 <code>position:relative + width/height:100%</code>가 안전합니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section" id="pitfalls">
  <div class="section-title">반드시 지켜야 할 함정</div>
  <div class="note-warn">⚠️ <span><strong>1. 페이지 본문 HTML에서는 Liquid가 실행되지 않습니다.</strong> <code>{{ customer }}</code> 같은 회원 정보를 쓰는 코드는 <strong>Custom Liquid 섹션 또는 테마 파일</strong>에 넣어야 합니다. 본문에 넣으면 <code>{{ ... }}</code>가 그대로 출력됩니다.</span></div>
  <div class="note-warn">⚠️ <span><strong>2. <code>memberId</code>·<code>nickName</code>은 반드시 String.</strong> <code>customer.id</code>는 숫자이므로 <code>| append: '' | json</code>으로 문자열화합니다. 숫자로 넘기면 간편인증이 실패(로그인 상태로 인식 안 됨)합니다 — 실제로 이 문제로 로그인 모달이 계속 뜬 사례가 있었습니다.</span></div>
  <div class="note-info">💡 <span><strong>3. 회원 구분은 <code>nickName</code>이 아니라 <code>memberId</code>로 합니다.</strong> 이메일 OTP 계정은 이름이 없어 닉네임이 겹칠 수 있으나, <code>memberId</code>(=customer.id)가 고유하므로 식별에는 문제없습니다. 이름 없는 회원만 <code>회원+ID뒤4자리</code>로 구분값을 줍니다.</span></div>
  <div class="note-info">💡 <span><strong>4. 로그인 복귀 URL은 신 고객 계정 기준</strong> <code>/customer_authentication/login?return_to=&lt;현재경로&gt;</code>. <code>routes.account_login_url</code> + <code>return_url</code> 방식은 신 계정에서 복귀가 안 되는 경우가 있습니다. ('Shop으로 로그인'은 return_to를 무시할 수 있음)</span></div>
  <div class="note-info">💡 <span><strong>5. 헤더/푸터 숨김</strong>은 <code>.shopify-section-group-header-group</code>·<code>.shopify-section-group-footer-group</code>·<code>header</code>·<code>footer</code>를 display:none 하되, 테마·렌더 타이밍에 따라 누락될 수 있어 <strong>전체화면 fixed 오버레이(§플레이어 코드)로 덮는 방식이 가장 확실</strong>합니다.</span></div>
  <div class="note-warn">⚠️ <span><strong>6. 중복 <code>#sauce_live</code> 금지.</strong> 플레이어 페이지 본문과 Custom Liquid 양쪽에 컨테이너가 있으면 충돌합니다. 본문은 비웁니다. (상품 페이지 프로필용 <code>#sauce_live</code>는 다른 페이지이므로 무관)</span></div>
</div>

<hr class="divider">

<div class="section" id="bridge">
  <div class="section-title">브릿지 이벤트 레퍼런스</div>
  <p class="section-sub">플레이어 → 부모 창으로 문자열 JSON <code>{key, params}</code>이 <code>postMessage</code>로 전달됩니다.</p>
  <div class="table-scroll">
  <table class="param-table" style="min-width:480px;">
    <thead><tr><th>key</th><th>의미</th><th>주요 params</th><th>권장 처리</th></tr></thead>
    <tbody>
      <tr><td><code>sauceflexMoveLogin</code></td><td>로그인 필요 기능 클릭</td><td>—</td><td>스토어 로그인 페이지로 이동(복귀 URL 포함)</td></tr>
      <tr><td><code>sauceflexMoveProduct</code></td><td>상품 클릭</td><td><code>linkUrl</code></td><td>자사몰 주소면 그대로, 아니면 폴백 상품 페이지</td></tr>
      <tr><td><code>sauceflexOnShare</code></td><td>공유하기</td><td><code>shortUrl</code>/<code>linkUrl</code>/<code>broadcastName</code></td><td>Web Share, 폴백 클립보드 복사</td></tr>
      <tr><td><code>sauceflexMoveExit</code></td><td>나가기</td><td>—</td><td>이전(지원) 페이지 복귀</td></tr>
    </tbody>
  </table>
  </div>
  <div class="note-info">
    💡 <span>프로필 전용 콜백(윈도우 전역 함수): <code>sauceflexFloatingModeFullscreen()</code> → 플레이어 페이지로 복귀 · <code>sauceflexFloatingModeExit()</code> → 쿠키 삭제 + 프로필 제거.</span>
  </div>
</div>

<hr class="divider">

<div class="section" id="verify">
  <div class="section-title">검증 체크리스트</div>
  <ul class="step-list">
    <li class="step-item"><div class="step-num">✓</div><div class="step-body">지원 페이지 「라이브 보러가기」 → 플레이어 페이지 이동, 라이브 재생</div></li>
    <li class="step-item"><div class="step-num">✓</div><div class="step-body">(게스트) 채팅/쿠폰 등 로그인 필요 기능 → 로그인 페이지 이동(주소에 <code>return_to</code> 포함)</div></li>
    <li class="step-item"><div class="step-num">✓</div><div class="step-body">로그인 완료 후 플레이어 페이지 복귀 → 채팅 닉네임 표시 등 <strong>로그인 상태</strong> 확인</div></li>
    <li class="step-item"><div class="step-num">✓</div><div class="step-body">상품 클릭 → 상품 페이지 이동 + 우측 하단 <strong>프로필 플레이어</strong>로 이어보기</div></li>
    <li class="step-item"><div class="step-num">✓</div><div class="step-body">공유/나가기 동작</div></li>
    <li class="step-item"><div class="step-num">✓</div><div class="step-body">PC(넓게)·모바일(좁게) 각각 새로고침해 3단/1단이 짤림 없이 표시</div></li>
    <li class="step-item"><div class="step-num">✓</div><div class="step-body">라이브가 켜져 있어야 재생됨(종료 시 VOD/미표시)</div></li>
  </ul>
</div>

<hr class="divider">

<div class="section" id="production">
  <div class="section-title">운영 전환</div>
  <div class="note-warn">
    ⚠️ <span><strong>테스트 → 운영:</strong> 테스트에 사용한 <code>broadcastId</code>를 운영 라이브 값으로 교체합니다. (라이브러리는 기본 운영 환경으로 동작합니다.)</span>
  </div>
  <div class="note-info">
    💡 <span><strong>간편인증 → JWT 인증(권장):</strong> 쿠폰·리워드 등 실제 비용/보안이 걸리면 전환합니다. <code>setMemberObject()</code>를 <code>setMemberToken(JWT)</code>로 교체(나머지 코드 유지). 서버에서 RS256 개인키(PEM)로 서명한 JWT를 발급하고, PEM 키는 서버에서만 보관합니다. payload: <code>partnerId</code>·<code>memberId</code>·<code>nickName</code>·<code>memberType</code>.</span>
  </div>
  <div class="note-warn">
    ⚠️ <span><strong>보안:</strong> 간편인증은 클라이언트에서 <code>memberId</code>를 그대로 전달하므로 위·변조가 가능합니다. 민감 기능은 <a href="/docs/saucelive-player-web-library-authentication" target="_blank" rel="noopener noreferrer">JWT 인증</a>을 사용하세요.</span>
  </div>
</div>

<a href="/docs/saucelive-player-web-platform" class="nav-next" target="_blank" rel="noopener noreferrer">
  <div>
    <div class="nav-next-label">관련 가이드</div>
    <div class="nav-next-title">🧩 플랫폼 연동 개요로 돌아가기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>

</div>
</body>
</html>

`}</HTMLBlock>