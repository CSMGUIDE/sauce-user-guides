---
title: 라이브러리 파라미터 레퍼런스
excerpt: setInit·load·플로팅 제어 등 라이브러리가 제공하는 함수 7종의 파라미터·타입·기본값 목록입니다.
deprecated: false
hidden: false
icon: 📖
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>라이브러리 파라미터 레퍼런스 — 소스클립 플레이어</title>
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
  --purple: #8b5cf6;
  --purple-light: rgba(139,92,246,0.07);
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
@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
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

/* ── 페이지 메타 바 ──
   타이틀과 리드 문단은 ReadMe 네이티브(frontmatter title / excerpt)가 담당한다. */
.page-meta {
  display: flex; gap: 8px; flex-wrap: wrap;
  padding-bottom: 22px;
  border-bottom: 1px solid var(--border);
  margin-bottom: 30px;
}
.meta-chip {
  display: inline-flex; align-items: center; gap: 5px;
  font-size: .75rem; font-weight: 600;
  background: var(--bg); border: 1px solid var(--border);
  border-radius: 20px; padding: 4px 10px; color: var(--text-mid);
}
.meta-chip code { font-size: .95em; padding: 0 3px; }

/* ── 섹션 ── */
.section { margin-bottom: 48px; }
.section-title {
  font-size: 1.1rem; font-weight: 800;
  color: var(--text-dark); margin-bottom: 6px;
  display: flex; align-items: center; gap: 8px;
}
.section-title::before {
  content: '';
  display: inline-block;
  width: 3px; height: 18px;
  background: var(--brand);
  border-radius: 2px; flex-shrink: 0;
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
  border-radius: 6px; padding: 3px 10px;
  cursor: pointer; transition: background .15s, color .15s;
  font-family: inherit;
}
.copy-btn:hover { background: rgba(255,255,255,.12); color: #fff; }
.copy-btn.copied { color: var(--green); border-color: var(--green); }
.sl-wrap pre{
  padding: 18px 20px;
  overflow-x: auto;
  font-family: 'SF Mono', 'Fira Code', 'Cascadia Code', monospace;
  font-size: .84rem; line-height: 1.75;
  color: var(--code-text);
}
.c  { color: var(--code-comment); font-style: italic; }
.s  { color: var(--code-string); }
.k  { color: var(--code-key); }
.v  { color: var(--code-val); }
.fn { color: #fde68a; }
.t  { color: #f9a8d4; }
.p  { color: #94a3b8; }

/* ── 콜아웃 ── */
.note, .note-info, .note-green, .note-warn, .note-limit {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note { background: var(--amber-light); border: 1px solid rgba(245,158,11,.2); }
.note strong { color: var(--text-dark); }
.note-info { background: var(--dev-light); border: 1px solid rgba(99,102,241,.18); }
.note-info strong { color: var(--dev); }
.note-green { background: var(--green-light); border: 1px solid rgba(16,185,129,.2); }
.note-green strong { color: var(--green); }
.note-warn,.note-limit { background: var(--red-light); border: 1px solid rgba(239,68,68,.2); }
.note-warn strong,.note-limit strong { color: var(--red); }
.note-limit { border-left: 3px solid var(--red); }

/* ── 파라미터 테이블 ── */
.table-scroll {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  margin-bottom: 16px;
}
.param-table {
  width: 100%; border-collapse: collapse;
  border: 1.5px solid var(--border);
  border-radius: 10px; overflow: hidden;
  font-size: .88rem; margin-bottom: 0;
  min-width: 480px;
}
.param-table thead tr { background: var(--bg); }
.param-table th {
  padding: 10px 14px; text-align: left;
  font-size: .78rem; font-weight: 700; letter-spacing: .4px;
  text-transform: uppercase; color: var(--text-light);
  border-bottom: 1.5px solid var(--border);
}
.param-table td {
  padding: 11px 14px;
  border-bottom: 1px solid var(--border);
  color: var(--text-mid); vertical-align: top; line-height: 1.6;
}
.param-table tr:last-child td { border-bottom: none; }
.param-table td:first-child {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .82rem; color: var(--brand); font-weight: 600;
}
.param-table td strong { color: var(--text-dark); }

/* ── 비교표 헤더 — 방식 이름 + 함수명 ──
   ⚠️ .param-table th 는 한글 라벨용으로 text-transform: uppercase 다.
   헤더에 함수명을 넣으면 SETMEMBERTOKEN 으로 변환되므로 이 셀만 예외로 둔다.
   (주석에 백틱을 쓰지 않는다 — HTMLBlock 템플릿 리터럴 안에서 escape 대상이 된다) */
.param-table th.th-method { text-transform: none; letter-spacing: 0; }
.th-method .th-name {
  display: block;
  font-size: .92rem; font-weight: 800; color: var(--text-dark);
}
.th-method .th-fn {
  display: block; margin-top: 3px;
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .78rem; font-weight: 600; color: var(--brand);
}

/* ── 필수·선택·폐기 뱃지 ── */
.req {
  display: inline-block; font-size: .72rem; font-weight: 700;
  color: var(--red); background: var(--red-light);
  border: 1px solid rgba(239,68,68,.25);
  border-radius: 4px; padding: 1px 6px; white-space: nowrap;
}
.opt-badge {
  display: inline-block; font-size: .72rem; font-weight: 700;
  color: var(--text-light); background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 4px; padding: 1px 6px; white-space: nowrap;
}
.dep-badge {
  display: inline-block; font-size: .72rem; font-weight: 700;
  color: var(--amber); background: var(--amber-light);
  border: 1px solid rgba(245,158,11,.25);
  border-radius: 4px; padding: 1px 6px; white-space: nowrap;
}

/* ── 번호 절차 ── */
.step-list {
  list-style: none;
  counter-reset: sl-step;
  margin-bottom: 16px;
}
.step-list > li {
  counter-increment: sl-step;
  position: relative;
  padding-left: 34px;
  margin-bottom: 12px;
  font-size: .92rem; color: var(--text-mid); line-height: 1.7;
}
.step-list > li::before {
  content: counter(sl-step);
  position: absolute; left: 0; top: 1px;
  width: 22px; height: 22px;
  border-radius: 50%;
  background: var(--brand-light);
  border: 1px solid var(--brand-border);
  color: var(--brand);
  font-size: .75rem; font-weight: 800;
  text-align: center; line-height: 20px;
}
.step-list > li strong { color: var(--text-dark); }

/* ── 호출 순서 칩 ── */
.flow {
  display: flex; flex-wrap: wrap; align-items: center;
  gap: 10px 0;
  margin-bottom: 16px;
}
.flow-item {
  font-size: .82rem; font-weight: 700;
  background: var(--bg); border: 1px solid var(--border);
  border-radius: 6px; padding: 6px 11px; color: var(--text-dark);
}
.flow-arrow { color: var(--text-light); margin: 0 8px; font-size: .82rem; }

/* ── 하위 가이드 카드 ── */
.guide-card-grid {
  display: grid; grid-template-columns: repeat(2, 1fr);
  gap: 12px; margin-bottom: 16px;
}
@media (max-width: 640px) {
  .guide-card-grid { grid-template-columns: 1fr; }
}
.guide-card {
  display: flex; gap: 12px; align-items: flex-start;
  padding: 16px;
  border: 1.5px solid var(--border); border-radius: 10px;
  background: var(--surface);
  transition: border-color .18s, box-shadow .18s;
}
.guide-card:hover { border-color: var(--brand); box-shadow: 0 4px 18px rgba(255,95,0,.08); }
.guide-card-icon { font-size: 20px; flex-shrink: 0; line-height: 1.3; }
.guide-card-title { font-size: .95rem; font-weight: 800; color: var(--text-dark); margin-bottom: 3px; }
.guide-card-desc { font-size: .84rem; color: var(--text-mid); line-height: 1.6; }

/* ── 레퍼런스 함수명 헤더 ── */
.fn-name {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .95rem; font-weight: 700;
  color: var(--text-dark);
  background: var(--bg);
  border: 1px solid var(--border);
  border-left: 3px solid var(--brand);
  border-radius: 6px;
  padding: 9px 13px;
  margin-bottom: 12px;
  min-width: 0;
  overflow-wrap: anywhere;
}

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

/* ── 섹션 구분선 ── */
.divider { height: 1px; background: var(--border); margin: 36px 0; }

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

/* ══════════ ReadMe 오버라이드 방어 — 지우지 말 것 ══════════
   ReadMe 의 .markdown-body 규칙이 우리 규칙을 specificity 로 이긴다.
   클래스를 두 번 써서(.sl-wrap.sl-wrap) 되받는다. 근거는 CLAUDE.md
   「ReadMe 임베딩 추가 체크리스트」의 R16·R23·R24·R29 항목. */
.sl-wrap.sl-wrap pre{                                    /* R16 — 코드 텍스트가 배경에 묻힘 */
  background: transparent !important;
  color: var(--code-text) !important;
}
.sl-wrap.sl-wrap .param-table{                           /* R29 — 표가 내용 크기로 축소됨 */
  display: table !important;
  width: 100% !important;
}
.sl-wrap.sl-wrap .step-list{                             /* R23 — 불릿 노출·2em 들여쓰기 */
  list-style: none !important; padding-left: 0 !important; margin-left: 0 !important;
}
.sl-wrap.sl-wrap .step-list > li + li{ margin-top: 0 !important; }
/* 긴 URL·API 이름이 본문을 가로로 밀지 않게 (2026-08-16 세션 37-5).
   ⚠️ span·code 까지 포함해야 한다 — .note* 는 flex 라 안쪽 <span> 래퍼가 줄어들지 않으면
   그 안의 긴 <code> 가 본문을 밀어낸다(쇼룸 착수 시 렌더 감사에서 실측). */
.sl-wrap.sl-wrap p, .sl-wrap.sl-wrap li, .sl-wrap.sl-wrap td,
.sl-wrap.sl-wrap span, .sl-wrap.sl-wrap code{
  overflow-wrap: anywhere;
}
.sl-wrap.sl-wrap .note > span, .sl-wrap.sl-wrap .note-info > span,
.sl-wrap.sl-wrap .note-green > span, .sl-wrap.sl-wrap .note-warn > span, .sl-wrap.sl-wrap .note-limit > span{
  min-width: 0;
}
.sl-wrap.sl-wrap pre span, .sl-wrap.sl-wrap pre code{
  overflow-wrap: normal;                                 /* 코드 블록은 자체 가로 스크롤이 정상 */
}

/* ── 호출 순서 (소스라이브 web2-04 와 동일 컴포넌트) ── */
.call-order {
  display: flex; align-items: center; flex-wrap: wrap;
  gap: 10px 0;
  padding: 16px 20px;
  background: var(--bg);
  border: 1.5px solid var(--border);
  border-radius: 10px;
  margin-bottom: 32px;
  font-size: .85rem;
}
.call-order-label {
  font-size: .75rem; font-weight: 700;
  text-transform: uppercase; letter-spacing: .5px;
  color: var(--text-light);
  margin-right: 14px;
  white-space: nowrap;
}
.call-step { display: inline-flex; align-items: center; gap: 6px; }
.call-step-name {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .82rem; font-weight: 700;
  padding: 4px 10px; border-radius: 6px;
  white-space: nowrap;
}
.call-step-name.init  { background: var(--brand-light); color: var(--brand); }
.call-step-name.float { background: var(--green-light); color: var(--green); }
.call-step-name.load  { background: var(--amber-light); color: var(--amber); }
.call-arrow { color: var(--text-light); font-size: .9rem; padding: 0 6px; }
.call-step-opt { font-size: .7rem; color: var(--text-light); font-weight: 600; margin-left: 2px; }

/* ── 목차 (그룹형) ── */
.toc {
  background: var(--bg);
  border: 1.5px solid var(--border);
  border-radius: 10px;
  padding: 18px 20px;
  margin-bottom: 44px;
}
.toc-title {
  font-size: .82rem; font-weight: 700;
  text-transform: uppercase; letter-spacing: .6px;
  color: var(--text-light); margin-bottom: 16px;
}
.toc-groups { display: flex; flex-direction: column; gap: 12px; }
.toc-group-label {
  font-size: .72rem; font-weight: 700;
  text-transform: uppercase; letter-spacing: .5px;
  color: var(--text-light);
  margin-bottom: 6px;
}
.toc-list { list-style: none; display: flex; flex-wrap: wrap; gap: 6px; }
.toc-item a {
  display: inline-flex; align-items: center; gap: 5px;
  font-size: .85rem; font-weight: 600;
  color: var(--brand) !important;
  background: rgba(255,95,0,.07);
  border: 1px solid rgba(255,95,0,.18);
  border-radius: 20px;
  padding: 4px 12px;
  transition: background .15s;
}
.toc-item a:hover { background: rgba(255,95,0,.15) !important; }
.toc-item.green a {
  color: var(--green) !important;
  background: rgba(16,185,129,.07);
  border-color: rgba(16,185,129,.2);
}
.toc-item.green a:hover { background: rgba(16,185,129,.14) !important; }
.toc-item.dev a {
  color: var(--dev) !important;
  background: rgba(99,102,241,.07);
  border-color: rgba(99,102,241,.2);
}
.toc-item.dev a:hover { background: rgba(99,102,241,.14) !important; }
.sl-wrap.sl-wrap .toc-list{ list-style: none !important; padding-left: 0 !important; margin: 0 !important; }
.sl-wrap.sl-wrap .toc-list > li + li{ margin-top: 0 !important; }
</style>
</head>
<body>
<div class="sl-wrap" onclick="(function(e){if(e.button!==0)return;if(e.metaKey)return;if(e.ctrlKey)return;if(e.shiftKey)return;if(e.altKey)return;if(e.defaultPrevented)return;var t=e.target;if(!t)return;if(!t.closest)return;var a=t.closest('a');if(!a)return;var h=a.getAttribute('href');if(!h)return;if(h.indexOf('/docs/')!==0)return;if(h.indexOf('#')!==-1)return;if(a.target){if(a.target!=='_self')return}var ls=document.querySelectorAll('a.rm-Sidebar-link');for(var i=0;i!==ls.length;i++){if(ls[i].getAttribute('href')===h){var p=location.pathname;e.preventDefault();ls[i].click();setTimeout(function(){if(location.pathname===p){location.href=h}},400);return}}})(event)">

<div class="page-meta">
  <span class="meta-chip"><span class="icon">📖</span> 참조 문서</span>
  <span class="meta-chip"><span class="icon">✅</span> 사전조건: 라이브러리 설치 완료</span>
</div>

<div class="call-order">
  <span class="call-order-label">호출 순서</span>
  <span class="call-step"><span class="call-step-name init">setInit()</span></span>
  <span class="call-arrow">&rarr;</span>
  <span class="call-step">
    <span class="call-step-name float">setFloatingType()</span>
    <span class="call-step-opt">선택</span>
  </span>
  <span class="call-arrow">&rarr;</span>
  <span class="call-step"><span class="call-step-name load">load()</span></span>
</div>

<div class="toc">
  <div class="toc-title">목차</div>
  <div class="toc-groups">
    <div class="toc-group">
      <div class="toc-group-label">초기화 · 표시</div>
      <ul class="toc-list">
        <li class="toc-item"><a href="#setInit">setInit()</a></li>
        <li class="toc-item"><a href="#load">load()</a></li>
      </ul>
    </div>
    <div class="toc-group">
      <div class="toc-group-label">플로팅 플레이어 — 필요할 때만</div>
      <ul class="toc-list">
        <li class="toc-item green"><a href="#setFloatingType">setFloatingType()</a></li>
        <li class="toc-item green"><a href="#resetFloatingType">resetFloatingType()</a></li>
        <li class="toc-item green"><a href="#setFloatingProductLinkUrl">setFloatingProductLinkUrl()</a></li>
      </ul>
    </div>
    <div class="toc-group">
      <div class="toc-group-label">파트너 ID</div>
      <ul class="toc-list">
        <li class="toc-item dev"><a href="#partnerId">setPartnerUniqueId() · getPartnerUniqueId()</a></li>
      </ul>
    </div>
  </div>
</div>

<div class="section">
  <div class="section-title">함수 목록</div>
  <p class="section-sub"><code>setInit</code> 을 호출하면 <code>window.SauceClipPlayerLib</code> 가 나머지 함수를 가진 객체로 바뀝니다. 그래서 <code>setInit</code> 이 항상 먼저입니다.</p>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>함수</th><th>역할</th><th>필수</th><th>호출 시점</th></tr></thead>
      <tbody>
        <tr><td><code>setInit</code></td><td>파트너 ID·클립 ID·마운트 요소 등록</td><td><span class="req">필수</span></td><td>가장 먼저 한 번</td></tr>
        <tr><td><code>load</code></td><td>플레이어 표시</td><td><span class="req">필수</span></td><td><code>setInit</code> 이후</td></tr>
        <tr><td><code>setFloatingType</code></td><td>플로팅 모드로 전환</td><td><span class="opt-badge">선택</span></td><td><code>setInit</code> 이후 언제든</td></tr>
        <tr><td><code>resetFloatingType</code></td><td>플로팅 해제</td><td><span class="opt-badge">선택</span></td><td>플로팅 모드에서</td></tr>
        <tr><td><code>setFloatingProductLinkUrl</code></td><td>플로팅 뒤에 띄울 상품 페이지 지정</td><td><span class="opt-badge">선택</span></td><td>플로팅 모드에서</td></tr>
        <tr><td><code>setPartnerUniqueId</code></td><td>파트너 ID 변경</td><td><span class="opt-badge">선택</span></td><td><code>setInit</code> 이후</td></tr>
        <tr><td><code>getPartnerUniqueId</code></td><td>현재 파트너 ID 반환</td><td><span class="opt-badge">선택</span></td><td><code>setInit</code> 이후</td></tr>
      </tbody>
    </table>
  </div>
  <div class="note-limit">
    ❗ <span><code>setInit</code> 은 한 페이지에서 한 번만 적용됩니다. 두 번째 호출부터는 이미 만들어진 플레이어가 그대로 유지됩니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section" id="setInit">
  <div class="section-title">setInit</div>
  <p class="section-sub">플레이어를 초기화합니다.</p>
  <div class="fn-name"><code>setInit({ partnerUniqueId, clipId, elementId })</code></div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>partnerUniqueId</td><td>String</td><td><span class="req">필수</span></td><td>—</td><td>파트너 ID</td></tr>
        <tr><td>clipId</td><td>String</td><td><span class="req">필수</span></td><td>—</td><td>처음 재생할 클립 ID</td></tr>
        <tr><td>elementId</td><td>String</td><td><span class="opt-badge">선택</span></td><td><code>'sauce_clip_player'</code></td><td>플레이어를 붙일 요소 ID</td></tr>
      </tbody>
    </table>
  </div>
</div>

<hr class="divider">

<div class="section" id="load">
  <div class="section-title">load</div>
  <p class="section-sub">초기화한 값으로 플레이어를 그립니다. 반환값은 없습니다.</p>
  <div class="fn-name"><code>load()</code></div>
  <div class="note-warn">
    ⚠️ <span>호출 시점에 <code>elementId</code> 요소가 문서에 없으면 아무것도 그리지 않고 콘솔에 경고가 남습니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section" id="setFloatingType">
  <div class="section-title">setFloatingType</div>
  <p class="section-sub">플레이어를 화면에 고정된 작은 창으로 바꿉니다.</p>
  <div class="fn-name"><code>setFloatingType({ type, size, floatingPosition, restrictionArea })</code></div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>type</td><td><code>'basic'</code> | <code>'none'</code></td><td><span class="req">필수</span></td><td>—</td><td><code>'basic'</code> 이면 플로팅으로 전환.<br><code>'none'</code> 은 상태값만 바꾸고 화면은 그대로</td></tr>
        <tr><td>size</td><td>Number</td><td><span class="opt-badge">선택</span></td><td><code>0.25</code></td><td>크기 배율. <code>1</code> 이 원래 크기</td></tr>
        <tr><td>floatingPosition</td><td>Object</td><td><span class="opt-badge">선택</span></td><td><code>{ position: 'bottom right' }</code></td><td>노출 위치. 아래 표 참조</td></tr>
        <tr><td>restrictionArea</td><td>Object</td><td><span class="opt-badge">선택</span></td><td>—</td><td>드래그로 움직일 수 있는 범위. 아래 표 참조</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name"><code>floatingPosition</code></div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>position</td><td>String</td><td><span class="req">필수</span></td><td><code>'bottom right'</code></td><td>세로·가로를 공백으로 구분.<br>세로 <code>top</code> · <code>bottom</code> / 가로 <code>left</code> · <code>right</code></td></tr>
        <tr><td>offsetX</td><td>Number</td><td><span class="opt-badge">선택</span></td><td><code>0</code></td><td>가로 여백에 더할 값(px). 기본 여백은 20px</td></tr>
        <tr><td>offsetY</td><td>Number</td><td><span class="opt-badge">선택</span></td><td><code>0</code></td><td>세로 여백에 더할 값(px). 기본 여백은 20px</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name"><code>restrictionArea</code></div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>element</td><td>HTMLElement</td><td><span class="opt-badge">선택</span></td><td>—</td><td>범위가 될 요소. <code>elementId</code> 보다 우선</td></tr>
        <tr><td>elementId</td><td>String</td><td><span class="opt-badge">선택</span></td><td>—</td><td>범위가 될 요소의 ID</td></tr>
      </tbody>
    </table>
  </div>
</div>

<hr class="divider">

<div class="section" id="resetFloatingType">
  <div class="section-title">resetFloatingType</div>
  <p class="section-sub">플로팅을 해제하고 원래 자리로 되돌립니다. <code>size</code> 는 기본값으로, 상품 페이지 지정은 빈 값으로 초기화됩니다.</p>
  <div class="fn-name"><code>resetFloatingType()</code></div>
</div>

<hr class="divider">

<div class="section" id="setFloatingProductLinkUrl">
  <div class="section-title">setFloatingProductLinkUrl</div>
  <p class="section-sub">플로팅 플레이어 뒤에 상품 페이지를 전체 화면 <code>iframe</code> 으로 띄웁니다.</p>
  <div class="fn-name"><code>setFloatingProductLinkUrl(url)</code></div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>url</td><td>String</td><td><span class="req">필수</span></td><td>—</td><td>상품 페이지 주소. 빈 값이면 아무 동작도 하지 않음</td></tr>
      </tbody>
    </table>
  </div>
  <div class="note-warn">
    ⚠️ <span>상품 페이지가 <strong>라이브러리를 넣은 페이지와 다른 도메인</strong>이면 <code>iframe</code> 대신 그 주소로 페이지가 이동합니다. 동작 조건은 <a href="/docs/sauceclip-player-web-library-floating-product" class="sl-link">상품 페이지 연동 플로팅</a>에 있습니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section" id="partnerId">
  <div class="section-title">setPartnerUniqueId · getPartnerUniqueId</div>
  <p class="section-sub">파트너 ID를 바꾸거나 현재 값을 읽습니다.</p>
  <div class="fn-name"><code>setPartnerUniqueId(partnerUniqueId)</code></div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>partnerUniqueId</td><td>String</td><td><span class="req">필수</span></td><td>—</td><td>파트너 ID. 빈 값이면 무시되고 콘솔에 경고가 남음</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name"><code>getPartnerUniqueId()</code></div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>반환</th><th>타입</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>파트너 ID</td><td>String | null</td><td>등록된 값이 없으면 빈 문자열</td></tr>
      </tbody>
    </table>
  </div>
</div>

<a href="/docs/sauceclip-player-web-url" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">URL 연동 — 플레이어 주소와 파라미터</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>