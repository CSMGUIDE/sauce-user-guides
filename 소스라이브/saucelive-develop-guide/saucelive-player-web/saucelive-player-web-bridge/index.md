---
title: 브릿지 이벤트 연동
excerpt: '소스라이브 플레이어와 자사몰·네이티브 앱 사이의 양방향 이벤트 통신 구조입니다. 상품 클릭, 쿠폰 다운로드, 로그인 요청 등 플레이어 내 이벤트가 발생하면 자사몰에서 직접 처리할 수 있습니다. 브릿지 이벤트는 실행 환경(웹·Android·iOS)을 자동 감지하여 적합한 방식으로 이벤트를 전달합니다.'
icon: 🌉
deprecated: false
hidden: false
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>브릿지 이벤트 연동 — 소스라이브 플레이어</title>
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
  --red-light: rgba(239,68,68,0.07);
  --surface: #fff;
  --bg: #f8fafc;
  --border: #e8edf3;
  --text-dark: #1a2332;
  --text-mid: #52627a;
  --text-light: #9aaab8;
  --code-bg: #1e2637;
  --code-text: #e2e8f0;
  --code-comment: #64748b;
  --code-string: #86efac;
  --code-key: #93c5fd;
  --code-val: #fca5a5;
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
.sl-wrap a, .sl-wrap a:link, .sl-wrap a:visited, .sl-wrap a:hover, .sl-wrap a:active, .sl-wrap a:focus{
  text-decoration: none !important;
  color: inherit !important;
}
.sl-wrap code{
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .88em;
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

/* ── 섹션 ── */
.section { margin-bottom: 48px; }
.section-title {
  font-size: 1.1rem; font-weight: 800;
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
  margin-bottom: 16px; line-height: 1.7;
  padding-left: 11px;
}

/* ── 코드 블록 ── */
.code-block {
  background: var(--code-bg);
  border-radius: 10px;
  overflow: hidden;
  margin-bottom: 16px;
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
.sl-wrap pre{
  padding: 18px 20px;
  overflow-x: auto;
  font-family: 'SF Mono', 'Fira Code', 'Cascadia Code', monospace;
  font-size: .84rem;
  line-height: 1.75;
  color: var(--code-text);
}
.c  { color: var(--code-comment); font-style: italic; }
.s  { color: var(--code-string); }
.k  { color: var(--code-key); }
.v  { color: var(--code-val); }
.t  { color: #f0abfc; }
.p  { color: #94a3b8; }
.fn { color: #fde68a; }

/* ── 브릿지 이벤트 개념 다이어그램 ── */
.bridge-diagram {
  display: flex;
  align-items: stretch;
  gap: 0;
  border: 1.5px solid var(--border);
  border-radius: 12px;
  overflow: hidden;
  margin-bottom: 16px;
}
.bd-box {
  flex: 1;
  padding: 20px 18px;
  display: flex;
  flex-direction: column;
  gap: 6px;
  background: var(--surface);
}
.bd-box.left { background: var(--brand-light); border-right: 1.5px solid var(--brand-border); }
.bd-box.right { background: var(--dev-light); border-left: 1.5px solid rgba(99,102,241,.2); }
.bd-center {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 16px 12px;
  background: var(--bg);
  border-left: 1px solid var(--border);
  border-right: 1px solid var(--border);
  min-width: 120px;
}
.bd-label {
  font-size: .72rem; font-weight: 700; letter-spacing: .5px;
  text-transform: uppercase;
}
.bd-box.left .bd-label { color: var(--brand); }
.bd-box.right .bd-label { color: var(--dev); }
.bd-center .bd-label { color: var(--text-light); }
.bd-title {
  font-size: 1rem; font-weight: 800; color: var(--text-dark);
}
.bd-desc {
  font-size: .82rem; color: var(--text-mid); line-height: 1.6;
}
.bd-msg {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .76rem;
  background: rgba(255,255,255,.7);
  border: 1px solid var(--border);
  border-radius: 6px;
  padding: 4px 8px;
  color: var(--brand);
  font-weight: 600;
  text-align: center;
}
.bd-arrow {
  font-size: 20px; color: var(--text-light);
}

/* ── 이벤트 테이블 ── */
.simple-table {
  width: 100%;
  border-collapse: collapse;
  border: 1.5px solid var(--border);
  border-radius: 10px;
  overflow: hidden;
  font-size: .88rem;
  margin-bottom: 16px;
}
.simple-table thead tr {
  background: var(--bg);
}
.simple-table th {
  padding: 10px 14px;
  text-align: left;
  font-size: .78rem; font-weight: 700; letter-spacing: .4px;
  text-transform: uppercase; color: var(--text-light);
  border-bottom: 1.5px solid var(--border);
}
.simple-table td {
  padding: 11px 14px;
  border-bottom: 1px solid var(--border);
  color: var(--text-mid);
  vertical-align: top;
  line-height: 1.6;
}
.simple-table tr:last-child td { border-bottom: none; }
.simple-table tr:hover td { background: var(--bg); }
.simple-table td:first-child {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .82rem;
  color: var(--brand);
  font-weight: 600;
  white-space: nowrap;
}
.simple-table td:nth-child(2) {
  font-size: .8rem; color: var(--text-light);
  white-space: nowrap;
}

/* ── 콜아웃 ── */
.note {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px;
  border-radius: 8px;
  background: var(--amber-light);
  border: 1px solid rgba(245,158,11,.2);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note strong { color: var(--text-dark); }

.note-info {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px;
  border-radius: 8px;
  background: var(--dev-light);
  border: 1px solid rgba(99,102,241,.18);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-info strong { color: var(--dev); }
.note-warn,.note-limit {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--red-light);
  border: 1px solid rgba(239,68,68,.2);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-warn strong,.note-limit strong { color: var(--red); }
.note-limit { border-left: 3px solid var(--red); }

/* ── 기능 카드 그리드 ── */
.feature-cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 12px;
  margin-top: 4px;
}
.feature-card {
  display: block;
  padding: 18px 16px;
  border-radius: 10px;
  border: 1.5px solid var(--border);
  background: var(--surface);
  transition: border-color .18s, box-shadow .18s, transform .18s;
  cursor: pointer;
}
.feature-card:hover {
  border-color: var(--brand);
  box-shadow: 0 4px 18px rgba(0,0,0,.07);
  transform: translateY(-2px);
}
.fc-emoji { font-size: 20px; margin-bottom: 10px; }
.fc-title { font-size: .92rem; font-weight: 800; margin-bottom: 4px; color: var(--text-dark); }
.fc-desc  { font-size: .8rem; color: var(--text-mid); line-height: 1.55; }
.fc-arrow { display: inline-block; margin-top: 8px; font-size: .75rem; font-weight: 700; color: var(--brand); }

/* ── nav-next ── */
.nav-next {
  display: flex; align-items: center; justify-content: space-between; gap: 16px;
  padding: 16px 20px;
  border-radius: 10px;
  border: 1.5px solid var(--border);
  background: var(--surface);
  margin-top: 48px;
  transition: border-color .18s, box-shadow .18s;
}
.nav-next:hover { border-color: var(--brand); box-shadow: 0 4px 18px rgba(255,95,0,.08); }
.nav-next-label { font-size: .82rem; color: var(--text-light); margin-bottom: 3px; }
.nav-next-title { font-size: 1rem; font-weight: 800; color: var(--text-dark); }
.nav-next-arrow { font-size: 20px; color: var(--brand); flex-shrink: 0; }

.divider { height: 1px; background: var(--border); margin: 36px 0; }

/* ── intro-meta ── */
.meta-chip {
  display: inline-flex; align-items: center; gap: 5px;
  font-size: .75rem; font-weight: 600;
  padding: 4px 10px; border-radius: 20px;
  background: var(--bg);
  border: 1px solid var(--border);
  color: var(--text-mid);
}

/* ── 우선도 태그 ── */
.priority-tag {
  display: inline-block;
  font-size: .68rem; font-weight: 700;
  padding: 2px 8px; border-radius: 20px;
  margin-left: 4px;
  white-space: nowrap;
}
.priority-tag.must {
  background: var(--brand-light);
  color: var(--brand);
  border: 1px solid var(--brand-border);
}
.priority-tag.recommend {
  background: var(--green-light);
  color: var(--green);
  border: 1px solid rgba(16,185,129,.2);
}
.priority-tag.optional {
  background: var(--bg);
  color: var(--text-light);
  border: 1px solid var(--border);
}

/* ── 환경 탭 ── */
.env-tab-nav {
  display: flex;
  border: 1.5px solid var(--border);
  border-radius: 8px 8px 0 0;
  overflow: hidden;
  border-bottom: none;
}
.env-tab-label {
  flex: 1; text-align: center;
  padding: 10px 16px;
  font-size: .82rem; font-weight: 700;
  cursor: pointer;
  background: var(--bg);
  color: var(--text-light);
  border-right: 1.5px solid var(--border);
  transition: background .15s, color .15s;
  user-select: none;
}
.env-tab-label:last-child { border-right: none; }
.env-panel {
  display: none;
  border: 1.5px solid var(--border);
  border-top: none;
  border-radius: 0 0 8px 8px;
  padding: 20px;
}
.env-panel .code-block { margin-bottom: 12px; }
.env-panel .code-block:last-child { margin-bottom: 0; }
.env-panel .note, .env-panel .note-info { margin-top: 12px; margin-bottom: 0; }
#benv-web:checked  ~ .env-tab-nav .env-tab-label[for="benv-web"], #benv-aos:checked  ~ .env-tab-nav .env-tab-label[for="benv-aos"], #benv-ios:checked  ~ .env-tab-nav .env-tab-label[for="benv-ios"]{
  background: var(--surface); color: var(--brand);
  border-bottom: 2px solid var(--brand);
}
#benv-web:checked ~ #epanel-web, #benv-aos:checked ~ #epanel-aos, #benv-ios:checked ~ #epanel-ios{ display: block; }

/* ── 다이어그램 환경 행 ── */
.bd-env-rows { display: flex; flex-direction: column; gap: 7px; width: 100%; }
.bd-env-row  { display: flex; align-items: center; gap: 6px; }
.bd-env-tag  {
  font-size: .65rem; font-weight: 700; letter-spacing: .3px;
  padding: 2px 7px; border-radius: 4px; white-space: nowrap; flex-shrink: 0;
}
.bd-env-tag.web { background: var(--dev-light);   color: var(--dev);   border: 1px solid rgba(99,102,241,.2); }
.bd-env-tag.aos { background: rgba(16,185,129,.07); color: var(--green); border: 1px solid rgba(16,185,129,.2); }
.bd-env-tag.ios { background: var(--brand-light);  color: var(--brand); border: 1px solid var(--brand-border); }
.bd-env-method  {
  font-family: 'SF Mono','Fira Code',monospace;
  font-size: .68rem; color: var(--text-mid);
  background: rgba(255,255,255,.7);
  border: 1px solid var(--border);
  border-radius: 4px; padding: 2px 7px;
  white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
}

@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
  .simple-table { display: block; overflow-x: auto; -webkit-overflow-scrolling: touch; }
  /* 스크롤이 실제로 생기도록 셀 최소폭 지정 (세션 37).
     데스크톱에서는 표가 display:table + overflow:hidden 이라
     이 미디어쿼리 밖에 두면 넓어진 열이 잘린다 */
  .simple-table th:first-child, .simple-table td:first-child { min-width: 200px; }
  .simple-table th:nth-child(4), .simple-table td:nth-child(4) { min-width: 240px; }
  .simple-table th:last-child, .simple-table td:last-child { min-width: 140px; }
  /* 브릿지 이벤트 다이어그램 세로 적층 */
  .bridge-diagram { flex-direction: column; }
  .bd-box.left  { border-right: none; }
  .bd-center    {
    border-left: none; border-right: none;
    border-top: 1.5px solid var(--brand-border);
    border-bottom: 1.5px solid rgba(99,102,241,.2);
    min-width: unset; padding: 12px 16px;
  }
  .bd-box.right { border-left: none; }
  /* 환경 태그 — 세로 나열 → 가로 한 줄로 */
  .bd-env-rows  { flex-direction: row; flex-wrap: wrap; justify-content: center; gap: 6px; }
  .bd-env-method { display: none; }
  /* 화살표 — → 를 90° 회전하여 ↓ 방향으로 */
  .bd-arrow     { transform: rotate(90deg); display: inline-block; }
  .feature-cards { grid-template-columns: 1fr 1fr; }
  .env-tab-label { font-size: .75rem; padding: 9px 8px; }
}

/* ── ReadMe.io main.css 'pre' override defense (2026-05-26) ── */
.sl-wrap.sl-wrap pre{
  background: transparent !important;
  color: var(--code-text) !important;
}

/* ── ReadMe.io CSS-only radio 탭 노출 방어 (2026-05-26 · R17) ── */
.sl-wrap.sl-wrap input[type="radio"]{
  display: none !important;
  position: absolute !important;
  opacity: 0 !important;
  pointer-events: none !important;
}

/* 라이브 환경 fallback (onclick IIFE가 .is-active 토글) */
.sl-wrap.sl-wrap .env-tab-label.is-active {
  background: var(--surface) !important;
  color: var(--brand) !important;
  border-bottom: 2px solid var(--brand) !important;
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
}

/* ===== 다크 모드 컴포넌트 보정 (세션18) ===== */
[data-color-mode="dark"] .sl-wrap .bd-env-method{ background:rgba(255,255,255,.08); }
[data-color-mode="dark"] .sl-wrap .bd-msg{ background:rgba(255,255,255,.08); }
@media (prefers-color-scheme: dark){
  [data-color-mode="system"] .sl-wrap .bd-env-method{ background:rgba(255,255,255,.08); }
  [data-color-mode="system"] .sl-wrap .bd-msg{ background:rgba(255,255,255,.08); }
}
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

/* ── 자동 처리 목록 (APP 가이드와 동일 컴포넌트) ── */
.auto-list { list-style: none; display: flex; flex-direction: column; gap: 0; }
.auto-item { display: flex; align-items: flex-start; gap: 12px; padding: 13px 0; border-bottom: 1px solid var(--border); }
.auto-item:last-child { border-bottom: none; }
.auto-mark {
  flex-shrink: 0; width: 20px; height: 20px; border-radius: 50%;
  background: var(--green-light); color: var(--green);
  font-size: 12px; font-weight: 800; line-height: 20px; text-align: center;
}
.auto-body { flex: 1; font-size: .92rem; color: var(--text-mid); line-height: 1.6; }
.auto-body strong { color: var(--text-dark); font-weight: 700; }
/* R23 방어 — ReadMe .markdown-body 리스트 룰 무력화 */
.sl-wrap.sl-wrap .auto-list { list-style: none !important; padding-left: 0 !important; margin: 0 !important; }
.sl-wrap.sl-wrap .auto-list > li + li { margin-top: 0 !important; }
</style>
</head>
<body>
<div class="sl-wrap" onclick="(function(e){if(e.button!==0)return;if(e.metaKey)return;if(e.ctrlKey)return;if(e.shiftKey)return;if(e.altKey)return;if(e.defaultPrevented)return;var t=e.target;if(!t)return;if(!t.closest)return;var a=t.closest('a');if(!a)return;var h=a.getAttribute('href');if(!h)return;if(h.indexOf('/docs/')!==0)return;if(h.indexOf('#')!==-1)return;if(a.target){if(a.target!=='_self')return}var ls=document.querySelectorAll('a.rm-Sidebar-link');for(var i=0;i!==ls.length;i++){if(ls[i].getAttribute('href')===h){var p=location.pathname;e.preventDefault();ls[i].click();setTimeout(function(){if(location.pathname===p){location.href=h}},400);return}}})(event)">
<div class="page-meta">
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 5분</div>

    <div class="meta-chip"><span>📋</span> 사전 조건: 라이브러리 기본 설정 또는 URL 연동 완료</div>
</div>

<!-- 브릿지 이벤트 동작 원리 -->
<div class="section">
  <div class="section-title">브릿지 이벤트 동작 원리</div>
  <p class="section-sub">플레이어에서 이벤트가 발생하면 실행 환경을 자동으로 감지하여 아래 세 가지 방식 중 하나로 전달합니다. 자사몰 또는 네이티브 앱은 해당 환경에 맞는 방식으로 수신 처리를 구현합니다.</p>

  <div class="bridge-diagram">
    <div class="bd-box left">
      <div class="bd-label">소스라이브 플레이어</div>
      <div class="bd-title">이벤트 발생</div>
      <div class="bd-desc">상품 클릭, 쿠폰 다운로드, 로그인 버튼 클릭, 리워드 달성 등의 액션 발생 시 브릿지 이벤트를 통해 전달합니다.</div>
    </div>
    <div class="bd-center">
      <div class="bd-label" style="margin-bottom:10px;">환경 자동 감지</div>
      <div class="bd-env-rows">
        <div class="bd-env-row">
          <span class="bd-env-tag web">웹</span>
          <span class="bd-env-method">postMessage / addEventListener</span>
        </div>
        <div class="bd-env-row">
          <span class="bd-env-tag aos">Android</span>
          <span class="bd-env-method">window.sauceflex[key]()</span>
        </div>
        <div class="bd-env-row">
          <span class="bd-env-tag ios">iOS</span>
          <span class="bd-env-method">webkit.messageHandlers[key]</span>
        </div>
      </div>
      <div class="bd-arrow" style="margin-top:10px;">→</div>
    </div>
    <div class="bd-box right">
      <div class="bd-label">자사몰 / 네이티브 앱</div>
      <div class="bd-title">이벤트 처리</div>
      <div class="bd-desc">등록한 리스너 또는 인터페이스에서 이벤트를 수신하고, 페이지 이동·API 호출 등 원하는 동작을 수행합니다.</div>
    </div>
  </div>

  <div class="note-info">
    📘 <span><strong>환경별 수신 데이터 구조가 다릅니다.</strong> 웹 환경은 <code>{"{ key, params }"}</code> 형태의 JSON 문자열을 수신하며 <code>key</code>로 이벤트를 구분합니다. Android·iOS 네이티브 환경은 <code>params</code>만 JSON 문자열로 수신하며, 호출된 메서드·핸들러 이름 자체가 이벤트 key 역할을 합니다.</span>
  </div>
</div>

<!-- 적용 방법 -->
<div class="section">
  <div class="section-title">적용 방법</div>
  <p class="section-sub">실행 환경에 맞는 탭을 선택하세요. 구현해야 할 이벤트만 추가합니다.</p>

  <input type="radio" name="bridge-env" id="benv-web" checked hidden>
  <input type="radio" name="bridge-env" id="benv-aos" hidden>
  <input type="radio" name="bridge-env" id="benv-ios" hidden>
  <div class="env-tab-nav">
    <label for="benv-web" class="env-tab-label is-active" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">웹 (JavaScript)</label>
    <label for="benv-aos" class="env-tab-label" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">Android (Kotlin)</label>
    <label for="benv-ios" class="env-tab-label" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">iOS (Swift)</label>
  </div>

  <!-- 웹 탭 -->
  <div class="env-panel" id="epanel-web" style="display:block;">
    <div class="code-block">
      <div class="code-header">
        <span class="code-lang">JavaScript</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre>window.<span class="fn">addEventListener</span>(<span class="s">'message'</span>, (e) => {
  <span class="c">// 데이터가 문자열인 경우에만 처리</span>
  <span class="k">if</span> (<span class="k">typeof</span> e.data !== <span class="s">'string'</span>) <span class="k">return</span>
  <span class="k">const</span> { key, params } = JSON.<span class="fn">parse</span>(e.data)

  <span class="k">switch</span> (key) {
    <span class="k">case</span> <span class="s">'sauceflexMoveProduct'</span>:
      window.location.href = params.linkUrl
      <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexMoveLogin'</span>:
      <span class="c">// params.broadcastId · shopId · shopName 로 요청 출처 식별 가능</span>
      window.location.href = <span class="s">'/login'</span>
      <span class="k">break</span>
    <span class="c">// 필요한 이벤트를 추가하세요</span>
  }
})</pre>
    </div>
    <div class="note-warn">
      ⚠️ <span><strong>이벤트 데이터 검증:</strong> <code>typeof e.data !== 'string'</code> 조건으로 다른 출처의 메시지를 걸러내세요. 브라우저 확장 프로그램 등에서도 <code>message</code> 이벤트가 발생할 수 있습니다.</span>
    </div>
  </div>

  <!-- Android 탭 -->
  <div class="env-panel" id="epanel-aos">
    <div class="code-block">
      <div class="code-header">
        <span class="code-lang">Kotlin — JavascriptInterface 정의</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="c">// 1. JavascriptInterface 클래스 정의</span>
<span class="k">class</span> <span class="fn">SauceflexBridge</span> {

    <span class="c">// params가 있는 이벤트 — JSON 문자열로 수신</span>
    @JavascriptInterface
    <span class="k">fun</span> <span class="fn">sauceflexMoveProduct</span>(payload: String?) {
        <span class="k">val</span> params = JSONObject(payload ?: <span class="k">return</span>)
        <span class="k">val</span> linkUrl = params.<span class="fn">getString</span>(<span class="s">"linkUrl"</span>)
        <span class="c">// 상품 페이지로 이동</span>
    }

    <span class="c">// params가 없는 이벤트 — 인자 없이 호출됨</span>
    @JavascriptInterface
    <span class="k">fun</span> <span class="fn">sauceflexMoveExit</span>() {
        <span class="c">// 이전 화면으로 이동</span>
    }

    <span class="c">// 로그인 요청 — params(broadcastId·shopId·shopName)와 함께 호출됨</span>
    @JavascriptInterface
    <span class="k">fun</span> <span class="fn">sauceflexMoveLogin</span>(payload: String?) {
        <span class="k">val</span> params = JSONObject(payload ?: <span class="s">"{}"</span>)
        <span class="k">val</span> shopId = params.<span class="fn">optString</span>(<span class="s">"shopId"</span>, <span class="s">""</span>)
        <span class="c">// 로그인 페이지로 이동</span>
    }

    <span class="c">// 필요한 이벤트를 추가하세요</span>
}</pre>
    </div>
    <div class="code-block">
      <div class="code-header">
        <span class="code-lang">Kotlin — WebView에 등록</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="c">// 2. WebView에 "sauceflex" 이름으로 등록</span>
webView.settings.javaScriptEnabled = <span class="k">true</span>
webView.<span class="fn">addJavascriptInterface</span>(<span class="fn">SauceflexBridge</span>(), <span class="s">"sauceflex"</span>)</pre>
    </div>
    <div class="note-info">
      📘 <span>이벤트 이름(예: <code>sauceflexMoveProduct</code>)이 메서드 이름과 동일합니다. 등록 이름은 반드시 <strong><code>"sauceflex"</code></strong>로 고정해야 합니다.</span>
    </div>
  </div>

  <!-- iOS 탭 -->
  <div class="env-panel" id="epanel-ios">
    <div class="code-block">
      <div class="code-header">
        <span class="code-lang">Swift — WKWebView 설정</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="c">// 1. 이벤트별 message handler 등록</span>
<span class="k">let</span> config = <span class="fn">WKWebViewConfiguration</span>()
<span class="k">let</span> contentController = <span class="fn">WKUserContentController</span>()
contentController.<span class="fn">add</span>(self, name: <span class="s">"sauceflexMoveProduct"</span>)
contentController.<span class="fn">add</span>(self, name: <span class="s">"sauceflexMoveLogin"</span>)
contentController.<span class="fn">add</span>(self, name: <span class="s">"sauceflexMoveExit"</span>)
<span class="c">// 필요한 이벤트를 추가하세요</span>
config.userContentController = contentController
<span class="k">let</span> webView = <span class="fn">WKWebView</span>(frame: .zero, configuration: config)</pre>
    </div>
    <div class="code-block">
      <div class="code-header">
        <span class="code-lang">Swift — WKScriptMessageHandler 구현</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="c">// 2. 이벤트 수신 처리</span>
<span class="k">extension</span> <span class="fn">ViewController</span>: WKScriptMessageHandler {
    <span class="k">func</span> <span class="fn">userContentController</span>(
        _ userContentController: WKUserContentController,
        didReceive message: WKScriptMessage
    ) {
        <span class="c">// params가 없는 이벤트는 body가 null</span>
        <span class="k">if let</span> payload = message.body <span class="k">as</span>? String,
           <span class="k">let</span> data = payload.<span class="fn">data</span>(using: .utf8),
           <span class="k">let</span> params = <span class="k">try</span>? JSONSerialization.<span class="fn">jsonObject</span>(with: data) <span class="k">as</span>? [String: Any] {
            <span class="c">// params가 있는 이벤트</span>
            <span class="k">switch</span> message.name {
            <span class="k">case</span> <span class="s">"sauceflexMoveProduct"</span>:
                <span class="k">let</span> linkUrl = params[<span class="s">"linkUrl"</span>] <span class="k">as</span>? String
                <span class="c">// 상품 페이지로 이동</span>
            <span class="k">case</span> <span class="s">"sauceflexMoveLogin"</span>:
                <span class="k">let</span> shopId = params[<span class="s">"shopId"</span>] <span class="k">as</span>? String
                <span class="c">// 로그인 페이지로 이동</span>
            <span class="k">default</span>: <span class="k">break</span>
            }
        } <span class="k">else</span> {
            <span class="c">// params가 없는 이벤트</span>
            <span class="k">switch</span> message.name {
            <span class="k">case</span> <span class="s">"sauceflexMoveExit"</span>:
                <span class="c">// 이전 화면으로 이동</span>
                <span class="k">break</span>
            <span class="k">default</span>: <span class="k">break</span>
            }
        }
    }
}</pre>
    </div>
    <div class="note-info">
      📘 <span>등록한 handler 이름(예: <code>"sauceflexMoveProduct"</code>)이 이벤트 key와 동일합니다. <code>message.name</code>으로 어떤 이벤트인지 구분합니다.</span>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- 지원 이벤트 목록 & 상세 가이드 -->
<!-- 브릿지 없이 동작하는 것 -->
<div class="section">
  <div class="section-title">브릿지 없이 동작하는 것</div>
  <p class="section-sub">아래 동작에는 자사몰 코드가 필요하지 않습니다. 플레이어가 자체적으로 처리합니다.</p>

  <ul class="auto-list">
    <li class="auto-item">
      <div class="auto-mark">&#10003;</div>
      <div class="auto-body"><strong>채팅</strong> — 입력·전송·표시와 금칙어·차단 처리까지 플레이어 안에서 끝납니다</div>
    </li>
    <li class="auto-item">
      <div class="auto-mark">&#10003;</div>
      <div class="auto-body"><strong>상품·쿠폰·리워드 화면</strong> — 목록과 버튼을 그리는 것은 플레이어가 합니다. 브릿지가 필요한 지점은 <strong>클릭한 뒤의 동작</strong>입니다</div>
    </li>
    <li class="auto-item">
      <div class="auto-mark">&#10003;</div>
      <div class="auto-body"><strong>쿠폰 <code>apiDownload</code></strong> — 어드민에 등록한 고객사 API 를 플레이어가 직접 호출합니다</div>
    </li>
    <li class="auto-item">
      <div class="auto-mark">&#10003;</div>
      <div class="auto-body"><strong>쿠폰 <code>link</code>·<code>newWindow</code></strong> — 브릿지를 정의하지 않으면 플레이어가 해당 URL 로 직접 이동시킵니다</div>
    </li>
  </ul>

  <div class="note-limit" style="margin-top:16px;">
    ❗ <span>브릿지가 없으면 <strong>동작하지 않는 것</strong>도 있습니다. 쿠폰 <code>download</code>·<code>custom</code>, 로그인 이동, 상품 이동, 리워드 처리, 라이브 알림 신청·해제는 자사몰이 받아서 처리해야 합니다.</span>
  </div>
</div>

<div class="section">
  <div class="section-title">지원 이벤트 목록</div>
  <p class="section-sub">소스라이브 플레이어가 전송하는 이벤트 목록과 각 이벤트의 상세 가이드입니다. 전체 <code>params</code> 필드 구조는 <a class="sl-link" href="/docs/saucelive-player-web-bridge-payload">브릿지 이벤트 레퍼런스</a>에서 확인하세요.</p>

  <div class="note-info" style="margin-bottom:16px; margin-top:0;">
    📘 <span><strong>구현 우선순위</strong><br>
    대부분의 쇼핑몰은 <strong>로그인 연동</strong>과 <strong>상품 클릭 연동</strong>이 필수입니다. 쿠폰·리워드는 해당 기능을 어드민에서 활성화한 경우에만 구현합니다.</span>
  </div>

  <table class="simple-table">
    <thead>
      <tr>
        <th>이벤트 key</th>
        <th>카테고리</th>
        <th style="min-width:80px;">구현 조건</th>
        <th>설명</th>
        <th style="min-width:100px;">상세 가이드</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>sauceflexMoveLogin</td>
        <td>로그인 연동</td>
        <td><span class="priority-tag must">필수</span></td>
        <td>게스트가 채팅·쿠폰 등 로그인 필요 기능에 접근할 때 전송됩니다. <code>params.broadcastId</code>·<code>shopId</code>·<code>shopName</code>으로 요청 출처를 식별할 수 있습니다.</td>
        <td><a class="sl-link" href="/docs/saucelive-player-web-bridge-login" style="white-space:nowrap;">가이드 보기 →</a></td>
      </tr>
      <tr>
        <td>sauceflexMoveProduct</td>
        <td>상품 클릭</td>
        <td><span class="priority-tag must">필수</span></td>
        <td>플레이어 내 상품을 클릭했을 때 전송됩니다. <code>params.linkUrl</code>에 상품 페이지 URL이 포함됩니다.</td>
        <td><a class="sl-link" href="/docs/saucelive-player-web-bridge-product-click" style="white-space:nowrap;">가이드 보기 →</a></td>
      </tr>
      <tr>
        <td>sauceflexMoveCoupon</td>
        <td>쿠폰 버튼 클릭</td>
        <td><span class="priority-tag recommend">쿠폰 사용 시</span></td>
        <td>쿠폰 버튼 클릭 시 전송됩니다. <code>couponType</code>으로 처리 방식을 구분합니다. 쿠폰 코드·ID 등이 포함됩니다.</td>
        <td><a class="sl-link" href="/docs/saucelive-player-web-bridge-coupon" style="white-space:nowrap;">가이드 보기 →</a></td>
      </tr>
      <tr>
        <td>sauceflexMoveReward</td>
        <td>리워드 CLICK 버튼 클릭</td>
        <td><span class="priority-tag recommend">리워드 캠페인 시</span></td>
        <td>리워드 달성 후 CLICK 버튼을 클릭할 때 전송됩니다. 리워드 처리를 위한 링크 URL이 포함됩니다.</td>
        <td><a class="sl-link" href="/docs/saucelive-player-web-bridge-reward" style="white-space:nowrap;">가이드 보기 →</a></td>
      </tr>
      <tr>
        <td>sauceflexTurnOnNotification</td>
        <td>라이브 알림 버튼</td>
        <td><span class="priority-tag recommend">라이브 알림 사용 시</span></td>
        <td>라이브 예고 플레이어의 알림 버튼을 누를 때 전송됩니다. 알림 받기/해제 처리 후 콜백 이벤트를 다시 전송해야 합니다.</td>
        <td><a class="sl-link" href="/docs/saucelive-player-web-bridge-notification" style="white-space:nowrap;">가이드 보기 →</a></td>
      </tr>
    </tbody>
  </table>
</div>

<div class="divider"></div>

<!-- 플레이어로 보내는 이벤트 -->
<div class="section">
  <div class="section-title">플레이어로 보내는 이벤트</div>
  <p class="section-sub">방향이 반대인 이벤트입니다. 자사몰·네이티브 앱이 플레이어로 전송합니다.<br>
  웹은 플레이어 <code>iframe</code> 의 <code>contentWindow.postMessage</code>, 앱 웹뷰는 <code>evaluateJavascript</code> 로 <code>window.postMessage</code> 를 호출합니다.</p>

  <table class="simple-table">
    <thead>
      <tr>
        <th>이벤트 key</th>
        <th style="min-width:80px;">전송 시점</th>
        <th>설명</th>
        <th style="min-width:100px;">상세 가이드</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>sauceflexEnterAsGuest</code></td>
        <td><code>sauceflexEnter</code> 수신 직후</td>
        <td>플레이어에 저장된 회원 토큰을 폐기하고 게스트로 진입시킵니다. 자사몰 로그아웃을 플레이어에 반영할 때 사용합니다.</td>
        <td><a class="sl-link" href="/docs/saucelive-player-web-library-authentication-logout">가이드 보기 →</a></td>
      </tr>
      <tr>
        <td><code>sauceflexTurnOnNotificationCallback</code><br><code>sauceflexTurnOffNotificationCallback</code></td>
        <td>알림 처리 후</td>
        <td>라이브 알림 신청·해제 결과를 알립니다. 콜백이 올 때까지 알림 버튼이 잠깁니다.</td>
        <td><a class="sl-link" href="/docs/saucelive-player-web-bridge-notification">가이드 보기 →</a></td>
      </tr>
    </tbody>
  </table>
</div>

<!-- 레퍼런스 안내 -->
<div class="note-info" style="margin-top: 48px;">
  📘 <span>각 이벤트의 전체 <code>params</code> 필드 구조와 타입은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-payload">브릿지 이벤트 레퍼런스</a>에서 확인하세요.</span>
</div>


<a href="/docs/saucelive-player-web-bridge-login" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">👤 로그인 연동 — 게스트의 로그인 흐름을 자사몰과 연동하기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
