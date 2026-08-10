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
  <title>쇼피파이 연동 가이드 — 소스라이브 플레이어</title>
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
<body>
<div class="sl-wrap">

<div class="intro">
  <p>쇼피파이(Shopify) 스토어에 소스라이브 라이브 플레이어를 연동하는 방법을 안내합니다. 별도 앱 설치 없이 <strong>페이지 + Custom Liquid 섹션</strong>에 검증된 코드를 넣어, 라이브 플레이어·간편인증·브릿지 이벤트·플로팅 이어보기까지 실제 라이브 커머스 흐름을 구현합니다.</p>
  <div class="intro-meta">
    <div class="meta-chip"><span>🛍️</span> Shopify</div>
    <div class="meta-chip"><span>📦</span> SauceLiveLib.js</div>
    <div class="meta-chip"><span>🧩</span> Custom Liquid</div>
  </div>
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

<div class="section">
<div class="section-title">쇼피파이 연동 가이드</div>
<p class="section-sub">쇼피파이 연동은 아래 항목으로 구성됩니다.</p>
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px;">
<a href="/docs/saucelive-player-web-platform-shopify-install" target="_blank" rel="noopener noreferrer" style="display:block;padding:16px 18px;border:1.5px solid var(--border);border-radius:12px;background:var(--surface);">
<div style="font-size:1rem;font-weight:800;color:var(--text-dark);margin-bottom:6px;">플레이어 설치·회원 연동 →</div>
<div style="font-size:.85rem;color:var(--text-mid);line-height:1.6;">페이지 + Custom Liquid에 코드를 넣어 플레이어·간편인증 구현</div>
</a>
<a href="/docs/saucelive-player-web-platform-shopify-floating" target="_blank" rel="noopener noreferrer" style="display:block;padding:16px 18px;border:1.5px solid var(--border);border-radius:12px;background:var(--surface);">
<div style="font-size:1rem;font-weight:800;color:var(--text-dark);margin-bottom:6px;">플로팅 플레이어 →</div>
<div style="font-size:.85rem;color:var(--text-mid);line-height:1.6;">상품 페이지 프로필(이어보기) 플로팅 플레이어 구현</div>
</a>
</div>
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


<a href="/docs/saucelive-player-web-platform-shopify-install" class="nav-next" target="_blank" rel="noopener noreferrer">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🧩 플레이어 설치·회원 연동</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>

</div>
</body>
</html>

`}</HTMLBlock>
