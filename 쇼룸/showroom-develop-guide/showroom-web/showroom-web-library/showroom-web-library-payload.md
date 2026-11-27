---
title: 라이브러리 파라미터 레퍼런스
excerpt: '`window.SauceShowroomLib` 함수 18종의 파라미터·타입·필수 여부·기본값과, 요소 ID를 생략했을 때 쓰이는 기본 요소 ID 목록입니다.'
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
<title>라이브러리 파라미터 레퍼런스 — 쇼룸 WEB</title>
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
    <div class="meta-chip"><span>🧩</span> 함수 18종</div>
</div>

<div class="section">
  <div class="section-title">함수 목록</div>
  <p class="section-sub">설정 함수는 <code>setInit</code> 다음에, 표시 함수는 설정이 끝난 뒤에 호출합니다.</p>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>함수</th><th>구분</th><th>필수 파라미터</th></tr></thead>
      <tbody>
        <tr><td>setInit</td><td>설정</td><td><code>partnerUniqueId</code></td></tr>
        <tr><td>getPartnerUniqueId</td><td>설정</td><td>—</td></tr>
        <tr><td>setMemberToken</td><td>설정</td><td>JWT 토큰</td></tr>
        <tr><td>setMemberObject</td><td>설정</td><td><code>memberId</code> · <code>nickname</code></td></tr>
        <tr><td>setThemeUniqueId</td><td>설정</td><td>테마 ID</td></tr>
        <tr><td>setMaxWidth</td><td>설정</td><td>너비</td></tr>
        <tr><td>setPlatform</td><td>설정</td><td>웹빌더 값</td></tr>
        <tr><td>setPlayerModalEnabled</td><td>설정</td><td>모달 사용 여부</td></tr>
        <tr><td>load</td><td>표시</td><td>—</td></tr>
        <tr><td>loadImageBanner</td><td>표시</td><td><code>bannerGroupId</code></td></tr>
        <tr><td>loadStripBanner</td><td>표시</td><td><code>bannerGroupId</code></td></tr>
        <tr><td>loadLiveBanner</td><td>표시</td><td><code>bannerGroupId</code></td></tr>
        <tr><td>loadRecentLive</td><td>표시</td><td>—</td></tr>
        <tr><td>loadScheduledLive</td><td>표시</td><td>—</td></tr>
        <tr><td>loadLiveCalendar</td><td>표시</td><td>—</td></tr>
        <tr><td>loadVodCuration</td><td>표시</td><td><code>curationId</code></td></tr>
        <tr><td>loadClipCuration</td><td>표시</td><td><code>curationId</code></td></tr>
        <tr><td>loadSearchArea</td><td>표시</td><td>—</td></tr>
      </tbody>
    </table>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">설정 함수</div>
  <div class="fn-name">setInit({ partnerUniqueId })</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>partnerUniqueId</td><td>String</td><td><span class="req">필수</span></td><td>파트너 ID</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">getPartnerUniqueId()</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>반환</th><th>타입</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>partnerUniqueId</td><td>String</td><td><code>setInit</code> 으로 등록한 파트너 ID</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">setMemberToken(memberToken)</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>memberToken</td><td>String</td><td><span class="req">필수</span></td><td>회원 JWT 토큰.<br>유효하지 않거나 회원 토큰이 아니면 세션이 비워집니다</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">setMemberObject({ memberId, nickname, age, gender })</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>memberId</td><td>String</td><td><span class="req">필수</span></td><td>—</td><td>회원 식별 ID</td></tr>
        <tr><td>nickname</td><td>String</td><td><span class="req">필수</span></td><td>—</td><td>닉네임</td></tr>
        <tr><td>age</td><td>String</td><td><span class="opt-badge">선택</span></td><td><code>'etc'</code></td><td>연령대 — 10대 <code>'10'</code> · 20대 <code>'20'</code><br>숫자 형식의 문자열이 아니면 <code>'etc'</code></td></tr>
        <tr><td>gender</td><td>String</td><td><span class="opt-badge">선택</span></td><td><code>'e'</code></td><td>남성 <code>'m'</code> · 여성 <code>'w'</code> · 기타 <code>'e'</code></td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">setThemeUniqueId(themeUniqueId)</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>themeUniqueId</td><td>String</td><td><span class="opt-badge">선택</span></td><td>기본 테마</td><td>어드민에서 만든 테마 ID</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">setMaxWidth(width)</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>width</td><td>Number</td><td><span class="opt-badge">선택</span></td><td><code>1024</code></td><td>최대 너비(px). <strong>1024 이상</strong>만 반영됩니다</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">setPlatform(platform)</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>platform</td><td>String</td><td><span class="req">필수</span></td><td>몰의 웹빌더. <code>'cafe24'</code> 와 <code>'makeshop'</code> 을 받습니다.<br>다른 값이면 브라우저 콘솔에 <code>플랫폼은 'cafe24' 또는 'makeshop'으로 설정해주세요.</code> 를 남기고 무시합니다.<br>카페24 몰은 <a href="https://docs.sauce.im/docs/cafe24-saucelive-web-sdk" class="sl-link">카페24와 소스라이브 연동</a>에서 호출합니다.</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">setPlayerModalEnabled(isEnabled)</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>isEnabled</td><td>Boolean</td><td><span class="req">필수</span></td><td><code>false</code></td><td><code>true</code> 면 방송 · 클립 카드와 라이브 배너를 모달로 엽니다.<br>불리언이 아니면 브라우저 콘솔에 <code>플레이어 모달 표시 여부는 true 또는 false로 설정해주세요.</code> 를 남기고 무시합니다.</td></tr>
      </tbody>
    </table>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">표시 함수</div>
  <p class="section-sub"><code>elementId</code> 는 모두 선택입니다. 생략하면 함수마다 정해진 기본 요소 ID를 찾습니다.</p>
  <div class="fn-name">load({ elementId })</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>elementId</td><td>String</td><td><span class="opt-badge">선택</span></td><td><code>sauce-showroom</code></td><td>전체 페이지를 표시할 요소의 ID</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">loadImageBanner({ bannerGroupId, elementId })<br>loadStripBanner({ bannerGroupId, elementId })<br>loadLiveBanner({ bannerGroupId, elementId })</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>bannerGroupId</td><td>String</td><td><span class="req">필수</span></td><td>배너 그룹 ID. 숫자 형식의 문자열이어야 합니다</td></tr>
        <tr><td>elementId</td><td>String</td><td><span class="opt-badge">선택</span></td><td>배너를 표시할 요소의 ID.<br>생략하면 배너 종류별 기본 ID + 배너 그룹 ID</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">loadRecentLive({ elementId, typeCode })</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>elementId</td><td>String</td><td><span class="opt-badge">선택</span></td><td><code>sauce-showroom-recent-live</code></td><td>최근 라이브를 표시할 요소의 ID</td></tr>
        <tr><td>typeCode</td><td>String</td><td><span class="opt-badge">선택</span></td><td>—</td><td><code>'WIDE'</code> 를 주면 와이드형.<br>생략하면 기본형</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">loadScheduledLive({ elementId })<br>loadLiveCalendar({ elementId })</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>elementId</td><td>String</td><td><span class="opt-badge">선택</span></td><td><code>sauce-showroom-scheduled-live</code><br><code>sauce-showroom-live-calendar</code></td><td>콘텐츠를 표시할 요소의 ID</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">loadVodCuration({ curationId, elementId })<br>loadClipCuration({ curationId, elementId })</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>curationId</td><td>String</td><td><span class="req">필수</span></td><td>큐레이션 ID. 숫자 형식의 문자열이어야 합니다</td></tr>
        <tr><td>elementId</td><td>String</td><td><span class="opt-badge">선택</span></td><td>큐레이션을 표시할 요소의 ID.<br>생략하면 큐레이션 종류별 기본 ID + 큐레이션 ID</td></tr>
      </tbody>
    </table>
  </div>
  <div class="fn-name">loadSearchArea({ elementId, topElementId })</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>elementId</td><td>String</td><td><span class="opt-badge">선택</span></td><td><code>sauce-showroom-search-area</code></td><td>검색 영역을 표시할 요소의 ID</td></tr>
        <tr><td>topElementId</td><td>String</td><td><span class="opt-badge">선택</span></td><td><code>body</code></td><td>반응형 기준이 될 상위 요소의 ID</td></tr>
      </tbody>
    </table>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">표시 함수 공통 동작</div>
  <p class="section-sub">10종 모두에 같이 적용됩니다.</p>
  <div class="table-scroll">
    <table class="info-table">
      <thead><tr><th>항목</th><th>동작</th></tr></thead>
      <tbody>
        <tr><td>표시 위치</td><td><code>elementId</code> 로 지정한 요소 <strong>안에</strong> 그립니다</td></tr>
        <tr><td>요소가 없을 때</td><td>콘솔에 <code>{요소 ID} ID를 가진 엘리먼트가 없습니다.</code> 를 남기고 건너뜁니다</td></tr>
        <tr><td>초기화 전 호출</td><td><code>setInit</code> 을 먼저 호출해야 함수가 노출됩니다</td></tr>
        <tr><td>반응형 기준</td><td>화면 폭이 아니라 마운트한 요소의 폭</td></tr>
        <tr><td>표시 항목·색상</td><td>어드민 테마 설정이 결정합니다</td></tr>
        <tr><td>중복 마운트</td><td>같은 요소에 두 번 호출하면 두 개가 겹쳐 그려집니다</td></tr>
      </tbody>
    </table>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">기본 요소 ID</div>
  <p class="section-sub"><code>elementId</code> 를 생략하면 이 ID를 가진 요소를 찾습니다. 요소가 없으면 콘솔에 경고를 남기고 표시를 건너뜁니다.</p>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>함수</th><th>기본 요소 ID</th></tr></thead>
      <tbody>
        <tr><td>load</td><td><code>sauce-showroom</code></td></tr>
        <tr><td>loadSearchArea</td><td><code>sauce-showroom-search-area</code></td></tr>
        <tr><td>loadRecentLive</td><td><code>sauce-showroom-recent-live</code></td></tr>
        <tr><td>loadScheduledLive</td><td><code>sauce-showroom-scheduled-live</code></td></tr>
        <tr><td>loadLiveCalendar</td><td><code>sauce-showroom-live-calendar</code></td></tr>
        <tr><td>loadImageBanner</td><td><code>sauce-showroom-image-banner-{배너 그룹 ID}</code></td></tr>
        <tr><td>loadStripBanner</td><td><code>sauce-showroom-strip-banner-{배너 그룹 ID}</code></td></tr>
        <tr><td>loadLiveBanner</td><td><code>sauce-showroom-live-banner-{배너 그룹 ID}</code></td></tr>
        <tr><td>loadVodCuration</td><td><code>sauce-showroom-vod-curation-{큐레이션 ID}</code></td></tr>
        <tr><td>loadClipCuration</td><td><code>sauce-showroom-clip-curation-{큐레이션 ID}</code></td></tr>
      </tbody>
    </table>
  </div>
</div>

<a href="/docs/showroom-web-modules" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">콘텐츠 모듈 — 무엇을 어디에 표시할지 정하기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
