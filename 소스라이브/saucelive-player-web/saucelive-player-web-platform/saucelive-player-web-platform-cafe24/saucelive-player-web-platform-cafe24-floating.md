---
title: 플로팅 플레이어
excerpt: '특정 페이지에서 작은 창으로 따라다니는 플로팅 플레이어를 카페24에 구현합니다.'
deprecated: false
hidden: true
icon: 🪟
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>카페24 플로팅 플레이어 — 소스라이브 플레이어</title>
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

/* ── 페이지 메타 바 ──
   타이틀과 리드 문단은 ReadMe 네이티브(frontmatter title / excerpt)가 담당한다.
   여기엔 '시작하기 전에 판단할 정보'(소요 시간·사전 조건)만 둔다. */
.page-meta {
  display: flex; gap: 8px; flex-wrap: wrap;
  padding-bottom: 22px;
  border-bottom: 1px solid var(--border);
  margin-bottom: 30px;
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



/* ── ReadMe .markdown-body ul/ol/li+li 오버라이드 방어 (R23) ── */
.sl-wrap.sl-wrap .step-list,
.sl-wrap.sl-wrap .toc ol{
  list-style: none !important;
  padding-left: 0 !important;
  margin: 0 !important;
}
.sl-wrap.sl-wrap .step-list > li + li,
.sl-wrap.sl-wrap .toc ol > li + li{ margin-top: 0 !important; }
/* ── 본문 텍스트 링크 확정 스타일 ── */
.sl-wrap.sl-wrap a.sl-link{
  color: var(--brand) !important;
  font-weight: 600;
  text-decoration: underline !important;
  transition: color .15s ease;
}
.sl-wrap.sl-wrap a.sl-link:hover{
  color: #e65600 !important;
  text-decoration: none !important;
}
/* -- 긴 인라인 code 줄바꿈 (세션 37 렌더 감사) -- */
/* URL 이나 긴 API 이름이 든 인라인 code 가 안 쪼개져 본문이 가로로 밀리던 문제.
   코드 블록 안은 자체 가로 스크롤이 정본이므로 제외한다.
   ⚠ 이 주석에 꺾쇠 태그 토큰을 넣지 말 것 — 린터가 실제 마크업으로 오인한다 (세션 37 실측) */
.sl-wrap.sl-wrap code{ overflow-wrap: anywhere; word-break: break-word; }
.sl-wrap.sl-wrap pre code{ overflow-wrap: normal; word-break: normal; }
</style>
</head>
<body>
<div class="sl-wrap" onclick="(function(e){if(e.button!==0)return;if(e.metaKey)return;if(e.ctrlKey)return;if(e.shiftKey)return;if(e.altKey)return;if(e.defaultPrevented)return;var t=e.target;if(!t)return;if(!t.closest)return;var a=t.closest('a');if(!a)return;var h=a.getAttribute('href');if(!h)return;if(h.indexOf('/docs/')!==0)return;if(h.indexOf('#')!==-1)return;if(a.target){if(a.target!=='_self')return}var ls=document.querySelectorAll('a.rm-Sidebar-link');for(var i=0;i!==ls.length;i++){if(ls[i].getAttribute('href')===h){var p=location.pathname;e.preventDefault();ls[i].click();setTimeout(function(){if(location.pathname===p){location.href=h}},400);return}}})(event)">

<div class="page-meta">
    <div class="meta-chip"><span>🛒</span> 카페24</div>
    <div class="meta-chip"><span>📦</span> SauceLiveLib.js</div>
    <div class="meta-chip"><span>🔑</span> platform: CAFE24</div>
</div>

<div class="section" id="floating">
  <div class="section-title">개별 페이지 플로팅 플레이어 구현</div>
  <p class="section-sub">상품 상세 페이지 등 개별 페이지에서 라이브 ID를 URL에 붙이면 플레이어가 작은 창(플로팅) 형태로 자동 노출됩니다. 공통 레이아웃 파일에 코드를 한 번만 삽입하면 전체 페이지에 적용됩니다.</p>

  <div class="note-info">
    📘 <span><strong>플로팅은 두 가지 방식이 있습니다.</strong><br>
    ① <strong>커스텀 플로팅</strong> (권장) — 쿠키 기반으로 페이지를 이동해도 플레이어가 계속 따라다닙니다. 아래 <code>layout.html</code> 코드 설치가 필요하며 가장 안정적입니다.<br>
    ② <strong>간단 플로팅</strong> — 플레이어·회원 연동 스크립트만으로 제공되는 일회성 플로팅입니다. 별도 설치가 없고 <strong>모바일에서만</strong>, <strong>같은 도메인</strong>의 상품·배너 클릭 시에만 노출되며 한 번 이동하면 새로고침과 함께 종료됩니다. 지속적으로 따라다니는 UX가 필요하면 ①을 사용하세요.</span>
  </div>

  <ul class="step-list">
    <li class="step-item">
      <div class="step-num">1</div>
      <div class="step-body">
        <strong>스마트 디자인 편집기에서 공통 레이아웃 파일을 선택합니다.</strong>
        <p>왼쪽 하단에서 <strong>공통 레이아웃(layout.html)</strong>을 클릭합니다.</p>
        <details class="sl-fig"><summary>🖼 화면 보기 — 레이아웃 &gt; 기본 레이아웃(basic) &gt; 공통 레이아웃(layout.html) 선택 → 하단 HTML 영역에 코드 추가</summary><div class="sl-fig-body"><img src="data:image/jpeg;base64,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" alt="공통 레이아웃(layout.html) 편집기" style="max-width:720px;width:100%;height:auto;border-radius:12px;border:1px solid var(--border);box-shadow:0 6px 20px rgba(20,30,50,.1);"></div></details>
        <div class="note-warn" style="margin-top:8px;">⚠️ <span>공통 레이아웃을 사용하지 않는 경우, 상품 상세 페이지에서 사용 중인 레이아웃 파일에 추가합니다.</span></div>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">2</div>
      <div class="step-body">
        <strong>플로팅 코드의 스크립트 부분을 추가합니다.</strong>
        <p>이 페이지 아래 「<a class="sl-link" href="#floating-code">layout.html에 삽입할 플로팅 코드</a>」에서 <code>&lt;script&gt;</code> 부분을 복사해, layout.html의 <code>@js(/js/common.js)</code> 아래(head 영역)에 붙여넣습니다.</p>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">3</div>
      <div class="step-body">
        <strong>플로팅 코드의 마운트 div를 추가합니다.</strong>
        <p>같은 코드에서 <code>&lt;div id="sauce_live"&gt;&lt;/div&gt;</code>(플로팅 플레이어가 표시될 영역)를 <code>&lt;body&gt;</code> 바로 아래에 붙여넣고 <strong>저장</strong>합니다.</p>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">4</div>
      <div class="step-body">
        <strong>상품 상세 페이지 URL 끝에 라이브 ID를 추가해 플로팅이 노출되면 완료입니다.</strong>
        <p>예) <code>https://{상점 아이디}.cafe24.com/product/detail.html?broadcastId={라이브 ID}</code></p>
      </div>
    </li>
  </ul>

  <div class="sub-title" id="floating-code" style="margin-top:8px;">layout.html에 삽입할 플로팅 코드</div>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">HTML — layout.html 삽입 코드</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre><span class="c">...<!--@js(/js/common.js)--></span>
<span class="t">&lt;script</span> <span class="k">type</span>=<span class="s">"text/javascript"</span> <span class="k">defer</span> <span class="k">id</span>=<span class="s">"sauce-live-lib"</span>
  <span class="k">src</span>=<span class="s">"https://player.sauceflex.com/static/js/SauceLiveLib.js"</span><span class="t">&gt;&lt;/script&gt;</span>
<span class="t">&lt;script&gt;</span>
  <span class="k">const</span> <span class="fn">setSauceCookie</span> = (n, v, e) =&gt; {
    <span class="k">if</span> (v === <span class="k">undefined</span> || v === <span class="s">'undefined'</span> || v === <span class="k">null</span>) <span class="k">return</span>;
    document.cookie = <span class="s">\`</span>${n}<span class="s">=</span>${v}<span class="s">; expires=</span>${<span class="k">new</span> <span class="fn">Date</span>(Date.<span class="fn">now</span>() + e * <span class="v">1000</span>).<span class="fn">toUTCString</span>()}<span class="s">; path=/\`</span>;
  }
  <span class="k">const</span> <span class="fn">getSauceCookie</span> = (n) =&gt; {
    <span class="k">const</span> v = document.cookie.<span class="fn">split</span>(<span class="s">';'</span>).<span class="fn">find</span>(r =&gt; r.<span class="fn">trim</span>().<span class="fn">startsWith</span>(n + <span class="s">'='</span>))?.<span class="fn">split</span>(<span class="s">'='</span>)[<span class="v">1</span>] ?? <span class="k">null</span>;
    <span class="k">return</span> v === <span class="s">'undefined'</span> ? <span class="k">null</span> : v;
  }

  <span class="c">// 플로팅 확대 버튼 클릭 시 플레이어 페이지로 이동</span>
  window.<span class="fn">sauceflexFloatingModeFullscreen</span> = () =&gt; {
    <span class="k">const</span> broadcastId = <span class="k">new</span> <span class="fn">URL</span>(location.href).searchParams.<span class="fn">get</span>(<span class="s">'broadcastId'</span>)
      || <span class="fn">getSauceCookie</span>(<span class="s">'saucelive_id'</span>);
    window.location.href = <span class="s">'/saucelive/saucelive-player.html?broadcastId='</span> + broadcastId;
  }

  <span class="c">// 플로팅 닫기 클릭 시 쿠키 삭제 및 플레이어 제거</span>
  window.<span class="fn">sauceflexFloatingModeExit</span> = () =&gt; {
    <span class="fn">setSauceCookie</span>(<span class="s">'saucelive_id'</span>, <span class="s">''</span>, -<span class="v">10</span>);
    document.<span class="fn">getElementById</span>(<span class="s">'sauce_live'</span>)?.<span class="fn">remove</span>();
  }

  <span class="k">const</span> <span class="fn">init</span> = (broadcastId) =&gt; {
    <span class="k">if</span> (!broadcastId || broadcastId === <span class="s">'undefined'</span>) <span class="k">return</span>;
    <span class="fn">setSauceCookie</span>(<span class="s">'saucelive_id'</span>, broadcastId, <span class="v">3600</span>);
    window.SauceLiveLib.<span class="fn">setInit</span>({ broadcastId });
    window.SauceLiveLib.<span class="fn">setFloatingType</span>({ type: <span class="s">'basic'</span> });
    window.SauceLiveLib.<span class="fn">load</span>();
  };

  document.<span class="fn">getElementById</span>(<span class="s">'sauce-live-lib'</span>).onload = () =&gt; {
    <span class="k">const</span> broadcastId = <span class="k">new</span> <span class="fn">URL</span>(location.href).searchParams.<span class="fn">get</span>(<span class="s">'broadcastId'</span>)
      || <span class="fn">getSauceCookie</span>(<span class="s">'saucelive_id'</span>);
    <span class="fn">init</span>(broadcastId);
  };
<span class="t">&lt;/script&gt;</span>

<span class="c">... &lt;/head&gt;</span>
<span class="t">&lt;body&gt;</span>
  <span class="t">&lt;div</span> <span class="k">id</span>=<span class="s">'sauce_live'</span><span class="t">&gt;&lt;/div&gt;</span>  <span class="c">&lt;!-- 플로팅 플레이어 마운트 영역 --&gt;</span>
  <span class="c">... (레이아웃의 기존 내용) ...</span>
<span class="t">&lt;/body&gt;</span>
<span class="t">&lt;/html&gt;</span></pre>
  </div>

  <div class="note-info">
    📘 <span><strong>플로팅 위치·사이즈 커스터마이징:</strong> <code>setFloatingType()</code>에 옵션을 추가합니다.<br>
    위치: <code>position: { position: 'bottom right' }</code><br>
    사이즈: <code>size: { width: '300px', height: '200px' }</code><br>
    버튼: <code>buttonList: ['exit', 'fullscreen', 'mute']</code></span>
  </div>

  <div class="note-warn">
    ⚠️ <span><strong>PC에서 흰 화면이 뜬다면</strong> 상단 레이아웃에서 실행 중인 기존 라이브/플로팅 코드와 충돌했을 가능성이 큽니다. <code>&lt;!--@layout(/layout/basic/main.html)--&gt;</code> 같은 코드가 있으면 제거해 주세요.</span>
  </div>
  <div class="note-info">
    📘 <span><strong>플로팅 노출 범위</strong> — 장바구니 페이지까지는 플로팅이 유지되고 결제 단계에서는 자동 종료됩니다(정상 동작). 카페24 내부 로직으로 PC 상품 URL이 모바일 URL로 강제 이동되며 <code>broadcastId</code>가 제거되는 경우 플로팅이 동작하지 않을 수 있습니다.</span>
  </div>
</div>



<a href="/docs/saucelive-player-web-platform-cafe24-live-url" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🔗 라이브 URL 확인·사용</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>

</div>
</body>
</html>

`}</HTMLBlock>
