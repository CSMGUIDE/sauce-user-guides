---
title: 공개 클래스명 레퍼런스
excerpt: '쇼룸이 스타일 오버라이드용으로 공개하는 클래스명 138개를 모듈별로 정리한 목록입니다. 목록에 없는 클래스는 내부 구현이라 예고 없이 바뀝니다.'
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
<title>공개 클래스명 레퍼런스 — 쇼룸 WEB</title>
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
.note, .note-info, .note-green, .note-warn {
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
.note-warn { background: var(--red-light); border: 1px solid rgba(239,68,68,.2); }
.note-warn strong { color: var(--red); }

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
.sl-wrap.sl-wrap .note-green > span, .sl-wrap.sl-wrap .note-warn > span{
  min-width: 0;
}
.sl-wrap.sl-wrap pre span, .sl-wrap.sl-wrap pre code{
  overflow-wrap: normal;                                 /* 코드 블록은 자체 가로 스크롤이 정상 */
}

/* 표의 코드 토큰 열은 단어 중간에서 끊지 않는다 (2026-08-30 피드백).
   위의 overflow-wrap:anywhere 가 셀 최소 폭을 한 글자로 만들어
   파라미터·타입·기본값 열이 'wid/th'·'Num/ber' 로 쪼개지던 것을 막는다.
   마지막 열(설명)은 산문이라 제외한다 — 그쪽은 계속 끊겨야 표가 넓어지지 않는다. */
.sl-wrap.sl-wrap .param-table td:first-child,
.sl-wrap.sl-wrap .param-table td:first-child code,
.sl-wrap.sl-wrap .param-table td:nth-child(2),
.sl-wrap.sl-wrap .param-table td:nth-child(2) code,
.sl-wrap.sl-wrap .param-table td:nth-child(4):not(:last-child),
.sl-wrap.sl-wrap .param-table td:nth-child(4):not(:last-child) code{
  overflow-wrap: normal;
}

/* ── 한글 라벨 표 (2026-08-30) ──
   .param-table 은 첫 열이 mono + 브랜드색이라 파라미터·필드명 전용이다.
   한글 라벨을 그 컴포넌트로 그리면 자간이 벌어지고 코드처럼 보인다.
   ⚠️ 소스라이브(web2-02-4)와 달리 first-child 에 white-space:nowrap 을 두지 않는다 —
   쇼룸의 라벨에는 「배너 클릭 → 라이브 플레이어 이동」처럼 긴 문장이 있어 표를 가로로 민다. */
.info-table {
  width: 100%; border-collapse: collapse;
  border: 1.5px solid var(--border);
  border-radius: 10px; overflow: hidden;
  font-size: .88rem; margin-bottom: 0;
  min-width: 480px;
}
.info-table thead tr { background: var(--bg); }
.info-table th {
  padding: 10px 14px; text-align: left;
  font-size: .78rem; font-weight: 700; letter-spacing: .4px;
  text-transform: uppercase; color: var(--text-light);
  border-bottom: 1.5px solid var(--border);
}
.info-table td {
  padding: 11px 14px;
  border-bottom: 1px solid var(--border);
  color: var(--text-mid); vertical-align: top; line-height: 1.6;
}
.info-table tr:last-child td { border-bottom: none; }
.info-table td:first-child { color: var(--text-dark); font-weight: 700; }
.info-table td strong { color: var(--text-dark); }
.sl-wrap.sl-wrap .info-table{                            /* R29 — 표가 내용 크기로 축소됨 */
  display: table !important;
  width: 100% !important;
}
.sl-wrap.sl-wrap .info-table td:not(:last-child) code{   /* 코드 토큰은 단어 중간에서 끊지 않는다 */
  overflow-wrap: normal;
}
/* 한글은 어절 단위로만 줄을 바꾼다 (2026-10-16 · 쇼룸 먼저 적용).
   위의 overflow-wrap:anywhere 는 긴 URL·코드 방어로 남긴다. 표의 머리글과 라벨 열은
   anywhere 를 풀어야 열이 한 글자 폭으로 줄지 않는다. 마지막 열(설명)은 제외하고 최소 너비를 준다. */
.sl-wrap.sl-wrap { word-break: keep-all; }
.sl-wrap.sl-wrap .info-table th,
.sl-wrap.sl-wrap .param-table th,
.sl-wrap.sl-wrap .info-table td:not(:last-child){
  overflow-wrap: normal;
}
.sl-wrap.sl-wrap .info-table td:last-child,
.sl-wrap.sl-wrap .param-table td:last-child{           /* 앞 열이 줄지 않으니 설명 열이 한 단어 폭 아래로 눌리지 않게 */
  min-width: 8em;
}
</style>
</head>
<body>
<div class="sl-wrap" onclick="(function(e){if(e.button!==0)return;if(e.metaKey)return;if(e.ctrlKey)return;if(e.shiftKey)return;if(e.altKey)return;if(e.defaultPrevented)return;var t=e.target;if(!t)return;if(!t.closest)return;var a=t.closest('a');if(!a)return;var h=a.getAttribute('href');if(!h)return;if(h.indexOf('/docs/')!==0)return;if(h.indexOf('#')!==-1)return;if(a.target){if(a.target!=='_self')return}var ls=document.querySelectorAll('a.rm-Sidebar-link');for(var i=0;i!==ls.length;i++){if(ls[i].getAttribute('href')===h){var p=location.pathname;e.preventDefault();ls[i].click();setTimeout(function(){if(location.pathname===p){location.href=h}},400);return}}})(event)">

<div class="page-meta">
    <div class="meta-chip"><span>📖</span> 레퍼런스</div>
    <div class="meta-chip"><span>🎨</span> 클래스 138개</div>
</div>

<div class="section">
  <div class="section-title">읽는 방법</div>
  <p class="section-sub">각 표의 첫 항목이 그 모듈의 루트 클래스입니다. 오버라이드 원칙과 예제는 <a href="/docs/showroom-web-advanced-css-class" class="sl-link">CSS 클래스 커스터마이징</a>에 있습니다.</p>
  <div class="table-scroll">
    <table class="info-table">
      <thead><tr><th>표기</th><th>의미</th></tr></thead>
      <tbody>
        <tr><td><code>{index}</code></td><td>렌더된 순서. <strong>0부터</strong> 시작합니다</td></tr>
        <tr><td>루트 클래스</td><td>각 표의 첫 항목. 오버라이드 시 함께 지정합니다</td></tr>
      </tbody>
    </table>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">공개 클래스명</div>
  <div class="fn-name">레이아웃 (2)</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>클래스명</th><th>대상</th></tr></thead>
      <tbody>
        <tr><td><code>sauce-showroom-page</code></td><td>페이지(전체) 루트 컨테이너</td></tr>
        <tr><td><code>sauce-showroom-module</code></td><td>모듈(섹션) 단위 컨테이너</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">헤더·검색 (20)</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>클래스명</th><th>대상</th></tr></thead>
      <tbody>
        <tr><td><code>sauce-showroom-header</code></td><td>헤더 루트</td></tr>
        <tr><td><code>sauce-showroom-partner-logo</code></td><td>파트너 로고 영역</td></tr>
        <tr><td><code>sauce-showroom-search-icon</code></td><td>검색 아이콘</td></tr>
        <tr><td><code>sauce-showroom-search-close-icon</code></td><td>검색 닫기 아이콘</td></tr>
        <tr><td><code>sauce-showroom-search-text-input</code></td><td>검색 입력창</td></tr>
        <tr><td><code>sauce-showroom-search-dimmed-overlay</code></td><td>검색 팝오버 뒤 딤 처리 영역</td></tr>
        <tr><td><code>sauce-showroom-search-content-no-data</code></td><td>검색 결과 없음 영역</td></tr>
        <tr><td><code>sauce-showroom-search-content-recent-keyword-area</code></td><td>최근 검색어 영역</td></tr>
        <tr><td><code>sauce-showroom-search-content-recent-keyword-delete-button</code></td><td>최근 검색어 삭제 버튼</td></tr>
        <tr><td><code>sauce-showroom-search-content-recent-keyword-{index}</code></td><td>최근 검색어 n번째</td></tr>
        <tr><td><code>sauce-showroom-search-content-recent-keyword-no-data</code></td><td>최근 검색어 없음</td></tr>
        <tr><td><code>sauce-showroom-search-content-live</code></td><td>검색: 라이브 섹션</td></tr>
        <tr><td><code>sauce-showroom-search-content-live-title</code></td><td>검색: 라이브 타이틀</td></tr>
        <tr><td><code>sauce-showroom-search-content-live-card-{index}</code></td><td>검색: 라이브 카드 n번째</td></tr>
        <tr><td><code>sauce-showroom-search-content-clip</code></td><td>검색: 클립 섹션</td></tr>
        <tr><td><code>sauce-showroom-search-content-clip-title</code></td><td>검색: 클립 타이틀</td></tr>
        <tr><td><code>sauce-showroom-search-content-clip-card-{index}</code></td><td>검색: 클립 카드 n번째</td></tr>
        <tr><td><code>sauce-showroom-search-content-vod</code></td><td>검색: VOD 섹션</td></tr>
        <tr><td><code>sauce-showroom-search-content-vod-title</code></td><td>검색: VOD 타이틀</td></tr>
        <tr><td><code>sauce-showroom-search-content-vod-card-{index}</code></td><td>검색: VOD 카드 n번째</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">배너 (29)</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>클래스명</th><th>대상</th></tr></thead>
      <tbody>
        <tr><td><code>sauce-showroom-banner</code></td><td>배너 루트</td></tr>
        <tr><td><code>sauce-showroom-banner-image-type</code></td><td>이미지형 배너 영역</td></tr>
        <tr><td><code>sauce-showroom-banner-strip-type</code></td><td>스트립형 배너 영역</td></tr>
        <tr><td><code>sauce-showroom-banner-live-type</code></td><td>라이브 배너 타입 루트</td></tr>
        <tr><td><code>sauce-showroom-banner-slide-{index}</code></td><td>n번째 슬라이드</td></tr>
        <tr><td><code>sauce-showroom-banner-play-button</code></td><td>재생 버튼</td></tr>
        <tr><td><code>sauce-showroom-banner-pause-button</code></td><td>일시정지 버튼</td></tr>
        <tr><td><code>sauce-showroom-banner-order</code></td><td>현재 순서 표시</td></tr>
        <tr><td><code>sauce-showroom-banner-total-count</code></td><td>전체 개수 표시</td></tr>
        <tr><td><code>sauce-showroom-banner-prev-button</code></td><td>이전 배너 버튼</td></tr>
        <tr><td><code>sauce-showroom-banner-next-button</code></td><td>다음 배너 버튼</td></tr>
        <tr><td><code>sauce-showroom-banner-indicator-container</code></td><td>인디케이터 전체 영역</td></tr>
        <tr><td><code>sauce-showroom-banner-indicator</code></td><td>인디케이터 항목</td></tr>
        <tr><td><code>sauce-showroom-banner-indicator-active</code></td><td>현재 배너의 인디케이터 항목</td></tr>
        <tr><td><code>sauce-showroom-banner-indicator-text</code></td><td>인디케이터 안 텍스트</td></tr>
        <tr><td><code>sauce-showroom-banner-indicator-gauge</code></td><td>자동 롤링 게이지 영역</td></tr>
        <tr><td><code>sauce-showroom-banner-indicator-gauge-bar</code></td><td>자동 롤링 게이지 바</td></tr>
        <tr><td><code>sauce-showroom-banner-type-badge</code></td><td>배너 영상 유형 뱃지</td></tr>
        <tr><td><code>sauce-showroom-banner-pv-badge</code></td><td>배너 조회수 뱃지</td></tr>
        <tr><td><code>sauce-showroom-banner-notification-button</code></td><td>라이브 배너 알림 버튼</td></tr>
        <tr><td><code>sauce-showroom-banner-live-content-area</code></td><td>라이브 배너 정보 영역</td></tr>
        <tr><td><code>sauce-showroom-banner-live-link-notifier</code></td><td>라이브 배너 링크 안내 요소</td></tr>
        <tr><td><code>sauce-showroom-banner-live-video-control</code></td><td>라이브 배너 영상 컨트롤</td></tr>
        <tr><td><code>sauce-showroom-banner-live-date</code></td><td>라이브 배너 방송 일시</td></tr>
        <tr><td><code>sauce-showroom-banner-live-name</code></td><td>라이브 배너 방송명</td></tr>
        <tr><td><code>sauce-showroom-banner-live-description</code></td><td>라이브 배너 설명</td></tr>
        <tr><td><code>sauce-showroom-banner-live-button-list</code></td><td>라이브 배너 버튼 목록 영역</td></tr>
        <tr><td><code>sauce-showroom-banner-live-fill-button</code></td><td>라이브 배너 채움형 버튼</td></tr>
        <tr><td><code>sauce-showroom-banner-live-text-button</code></td><td>라이브 배너 텍스트형 버튼</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">모두보기 모달 (11)</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>클래스명</th><th>대상</th></tr></thead>
      <tbody>
        <tr><td><code>sauce-showroom-all-view-modal</code></td><td>모두보기 모달 루트</td></tr>
        <tr><td><code>sauce-showroom-all-view-modal-title</code></td><td>모달 타이틀</td></tr>
        <tr><td><code>sauce-showroom-all-view-modal-description</code></td><td>설명</td></tr>
        <tr><td><code>sauce-showroom-all-view-modal-filter-checkbox</code></td><td>모두보기 모달 필터 체크박스</td></tr>
        <tr><td><code>sauce-showroom-all-view-modal-close-button</code></td><td>닫기 버튼</td></tr>
        <tr><td><code>sauce-showroom-all-view-modal-total-count</code></td><td>총 개수</td></tr>
        <tr><td><code>sauce-showroom-all-view-modal-card-{index}</code></td><td>카드 n번째</td></tr>
        <tr><td><code>sauce-showroom-all-view-modal-no-data</code></td><td>데이터 없음</td></tr>
        <tr><td><code>sauce-showroom-all-view-modal-group-tab-container</code></td><td>모두보기 모달 그룹 탭 영역</td></tr>
        <tr><td><code>sauce-showroom-all-view-modal-group-tab-{index}</code></td><td>모두보기 모달 그룹 탭 항목</td></tr>
        <tr><td><code>sauce-showroom-all-view-modal-group-tab-active</code></td><td>모두보기 모달 선택된 그룹 탭</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">최근 라이브 (4)</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>클래스명</th><th>대상</th></tr></thead>
      <tbody>
        <tr><td><code>sauce-showroom-recent-live</code></td><td>섹션 루트</td></tr>
        <tr><td><code>sauce-showroom-recent-live-title</code></td><td>섹션 타이틀</td></tr>
        <tr><td><code>sauce-showroom-recent-live-all-view-button</code></td><td>전체보기 버튼</td></tr>
        <tr><td><code>sauce-showroom-recent-live-card-{index}</code></td><td>카드 n번째</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">예정 라이브 (8)</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>클래스명</th><th>대상</th></tr></thead>
      <tbody>
        <tr><td><code>sauce-showroom-scheduled-live</code></td><td>섹션 루트</td></tr>
        <tr><td><code>sauce-showroom-scheduled-live-title</code></td><td>섹션 타이틀</td></tr>
        <tr><td><code>sauce-showroom-scheduled-live-all-view-button</code></td><td>전체보기 버튼</td></tr>
        <tr><td><code>sauce-showroom-scheduled-live-card-{index}</code></td><td>카드 n번째</td></tr>
        <tr><td><code>sauce-showroom-scheduled-live-current-page</code></td><td>현재 페이지</td></tr>
        <tr><td><code>sauce-showroom-scheduled-live-total-page</code></td><td>전체 페이지</td></tr>
        <tr><td><code>sauce-showroom-scheduled-live-next-page-button</code></td><td>다음 버튼</td></tr>
        <tr><td><code>sauce-showroom-scheduled-live-prev-page-button</code></td><td>이전 버튼</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">라이브 캘린더 (8)</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>클래스명</th><th>대상</th></tr></thead>
      <tbody>
        <tr><td><code>sauce-showroom-live-calendar</code></td><td>섹션 루트</td></tr>
        <tr><td><code>sauce-showroom-live-calendar-title</code></td><td>섹션 타이틀</td></tr>
        <tr><td><code>sauce-showroom-live-calendar-date-{index}</code></td><td>날짜 n번째</td></tr>
        <tr><td><code>sauce-showroom-live-calendar-date-active</code></td><td>선택된 날짜</td></tr>
        <tr><td><code>sauce-showroom-live-calendar-card-{index}</code></td><td>카드 n번째</td></tr>
        <tr><td><code>sauce-showroom-live-calendar-no-data</code></td><td>데이터 없음</td></tr>
        <tr><td><code>sauce-showroom-live-calendar-prev-view-button</code></td><td>이전 보기</td></tr>
        <tr><td><code>sauce-showroom-live-calendar-next-view-button</code></td><td>다음 보기</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">VOD 큐레이션 (15)</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>클래스명</th><th>대상</th></tr></thead>
      <tbody>
        <tr><td><code>sauce-showroom-vod-curation</code></td><td>섹션 루트</td></tr>
        <tr><td><code>sauce-showroom-vod-curation-title</code></td><td>섹션 타이틀</td></tr>
        <tr><td><code>sauce-showroom-vod-curation-filter-checkbox</code></td><td>VOD 큐레이션 필터 체크박스</td></tr>
        <tr><td><code>sauce-showroom-vod-curation-card-{index}</code></td><td>카드 n번째</td></tr>
        <tr><td><code>sauce-showroom-vod-curation-no-data</code></td><td>VOD 큐레이션 콘텐츠 없음 영역</td></tr>
        <tr><td><code>sauce-showroom-vod-curation-group-tab-container</code></td><td>VOD 큐레이션 그룹 탭 영역</td></tr>
        <tr><td><code>sauce-showroom-vod-curation-group-tab-{index}</code></td><td>VOD 큐레이션 그룹 탭 항목</td></tr>
        <tr><td><code>sauce-showroom-vod-curation-group-tab-active</code></td><td>VOD 큐레이션 선택된 그룹 탭</td></tr>
        <tr><td><code>sauce-showroom-vod-curation-indicator-container</code></td><td>VOD 큐레이션 인디케이터 영역</td></tr>
        <tr><td><code>sauce-showroom-vod-curation-indicator</code></td><td>VOD 큐레이션 인디케이터 항목</td></tr>
        <tr><td><code>sauce-showroom-vod-curation-indicator-active</code></td><td>VOD 큐레이션 현재 인디케이터 항목</td></tr>
        <tr><td><code>sauce-showroom-vod-curation-indicator-gauge</code></td><td>VOD 큐레이션 게이지 영역</td></tr>
        <tr><td><code>sauce-showroom-vod-curation-indicator-gauge-bar</code></td><td>VOD 큐레이션 게이지 바</td></tr>
        <tr><td><code>sauce-showroom-vod-curation-prev-button</code></td><td>VOD 큐레이션 이전 버튼</td></tr>
        <tr><td><code>sauce-showroom-vod-curation-next-button</code></td><td>VOD 큐레이션 다음 버튼</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">CLIP 큐레이션 (14)</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>클래스명</th><th>대상</th></tr></thead>
      <tbody>
        <tr><td><code>sauce-showroom-clip-curation</code></td><td>섹션 루트</td></tr>
        <tr><td><code>sauce-showroom-clip-curation-title</code></td><td>섹션 타이틀</td></tr>
        <tr><td><code>sauce-showroom-clip-curation-card-{index}</code></td><td>카드 n번째</td></tr>
        <tr><td><code>sauce-showroom-clip-curation-no-data</code></td><td>CLIP 큐레이션 콘텐츠 없음 영역</td></tr>
        <tr><td><code>sauce-showroom-clip-curation-group-tab-container</code></td><td>CLIP 큐레이션 그룹 탭 영역</td></tr>
        <tr><td><code>sauce-showroom-clip-curation-group-tab-{index}</code></td><td>CLIP 큐레이션 그룹 탭 항목</td></tr>
        <tr><td><code>sauce-showroom-clip-curation-group-tab-active</code></td><td>CLIP 큐레이션 선택된 그룹 탭</td></tr>
        <tr><td><code>sauce-showroom-clip-curation-indicator-container</code></td><td>CLIP 큐레이션 인디케이터 영역</td></tr>
        <tr><td><code>sauce-showroom-clip-curation-indicator</code></td><td>CLIP 큐레이션 인디케이터 항목</td></tr>
        <tr><td><code>sauce-showroom-clip-curation-indicator-active</code></td><td>CLIP 큐레이션 현재 인디케이터 항목</td></tr>
        <tr><td><code>sauce-showroom-clip-curation-indicator-gauge</code></td><td>CLIP 큐레이션 게이지 영역</td></tr>
        <tr><td><code>sauce-showroom-clip-curation-indicator-gauge-bar</code></td><td>CLIP 큐레이션 게이지 바</td></tr>
        <tr><td><code>sauce-showroom-clip-curation-prev-button</code></td><td>CLIP 큐레이션 이전 버튼</td></tr>
        <tr><td><code>sauce-showroom-clip-curation-next-button</code></td><td>CLIP 큐레이션 다음 버튼</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">라이브·VOD 카드 (12)</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>클래스명</th><th>대상</th></tr></thead>
      <tbody>
        <tr><td><code>sauce-showroom-broadcast-card-thumbnail-area</code></td><td>썸네일 영역 컨테이너</td></tr>
        <tr><td><code>sauce-showroom-broadcast-card-thumbnail</code></td><td>썸네일 이미지</td></tr>
        <tr><td><code>sauce-showroom-broadcast-card-video</code></td><td>비디오 영역</td></tr>
        <tr><td><code>sauce-showroom-broadcast-card-date</code></td><td>날짜 텍스트</td></tr>
        <tr><td><code>sauce-showroom-broadcast-card-name</code></td><td>제목/이름</td></tr>
        <tr><td><code>sauce-showroom-broadcast-card-shop-info</code></td><td>샵 정보</td></tr>
        <tr><td><code>sauce-showroom-broadcast-card-curation-filter-badge</code></td><td>카드의 큐레이션 필터 뱃지</td></tr>
        <tr><td><code>sauce-showroom-broadcast-card-pv-badge</code></td><td>PV 뱃지</td></tr>
        <tr><td><code>sauce-showroom-broadcast-card-type-badge</code></td><td>타입 뱃지</td></tr>
        <tr><td><code>sauce-showroom-broadcast-card-purchase-auth-badge</code></td><td>구매인증 뱃지</td></tr>
        <tr><td><code>sauce-showroom-broadcast-card-play-icon</code></td><td>재생 아이콘</td></tr>
        <tr><td><code>sauce-showroom-broadcast-card-notification-button</code></td><td>알림 버튼</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">클립 카드 (9)</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>클래스명</th><th>대상</th></tr></thead>
      <tbody>
        <tr><td><code>sauce-showroom-clip-card-thumbnail-area</code></td><td>썸네일 영역</td></tr>
        <tr><td><code>sauce-showroom-clip-card-thumbnail</code></td><td>썸네일</td></tr>
        <tr><td><code>sauce-showroom-clip-card-video</code></td><td>비디오</td></tr>
        <tr><td><code>sauce-showroom-clip-card-name</code></td><td>클립 제목</td></tr>
        <tr><td><code>sauce-showroom-clip-card-shop-info</code></td><td>채널/샵 정보</td></tr>
        <tr><td><code>sauce-showroom-clip-card-pv-badge</code></td><td>PV 뱃지</td></tr>
        <tr><td><code>sauce-showroom-clip-card-type-badge</code></td><td>타입 뱃지</td></tr>
        <tr><td><code>sauce-showroom-clip-card-play-icon</code></td><td>재생 아이콘</td></tr>
        <tr><td><code>sauce-showroom-clip-card-tag-list</code></td><td>태그 리스트</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">상품 (6)</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>클래스명</th><th>대상</th></tr></thead>
      <tbody>
        <tr><td><code>sauce-showroom-product</code></td><td>상품 영역 루트</td></tr>
        <tr><td><code>sauce-showroom-product-thumbnail</code></td><td>상품 썸네일</td></tr>
        <tr><td><code>sauce-showroom-product-name</code></td><td>상품명</td></tr>
        <tr><td><code>sauce-showroom-product-price</code></td><td>가격</td></tr>
        <tr><td><code>sauce-showroom-product-price-discount-rate</code></td><td>상품 할인율</td></tr>
        <tr><td><code>sauce-showroom-product-price-selling-price</code></td><td>상품 판매가</td></tr>
      </tbody>
    </table>
  </div>
</div>

<a href="/docs/showroom-web-advanced-errors" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">콘솔 경고와 문제 해결 — 표시되지 않을 때</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
