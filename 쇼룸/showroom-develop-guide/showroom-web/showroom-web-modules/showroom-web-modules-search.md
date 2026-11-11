---
title: 검색 영역
excerpt: '검색 영역은 다른 모듈과 달리 반응형 기준이 될 상위 요소를 따로 받고, 검색 범위가 같은 페이지에 표시한 큐레이션으로 제한됩니다.'
deprecated: false
hidden: false
icon: 🔍
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>검색 영역 — 쇼룸 WEB</title>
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
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 10분</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: 큐레이션 모듈 1개 이상</div>
</div>

<div class="section">
  <div class="section-title">호출</div>
<div class="sl-shot" style="margin:16px 0;text-align:center;">
    <img src="data:image/jpeg;base64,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" alt="쇼룸 검색 영역 — 검색어 입력창과 최근 검색어" style="max-width:560px;width:100%;height:auto;border-radius:12px;border:1px solid var(--border);box-shadow:0 6px 20px rgba(26,35,50,.12);">
    <div style="margin-top:10px;font-size:.85rem;color:var(--text-mid);font-weight:600;">▲ 검색 영역 — 테마의 검색 영역 유형에 따라 검색바 또는 검색 아이콘으로 표시됩니다</div>
</div>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">html</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="t">&lt;header</span> id=<span class="s">"my-header"</span>&gt;
  <span class="t">&lt;div</span> id=<span class="s">"my-search-area"</span>&gt;<span class="t">&lt;/div</span>&gt;
<span class="t">&lt;/header</span>&gt;

<span class="t">&lt;script</span>&gt;
  <span class="k">window</span>.SauceShowroomLib.<span class="fn">loadSearchArea</span>({
    elementId: <span class="s">'my-search-area'</span>,
    topElementId: <span class="s">'my-header'</span>
  })
<span class="t">&lt;/script</span>&gt;</pre>
  </div>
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
  <div class="section-title">topElementId 가 따로 있는 이유</div>
  <p class="section-sub">다른 모듈은 마운트한 요소가 전체 너비를 차지하므로 그 폭으로 반응형을 판단합니다. 검색 영역은 헤더 안 일부만 차지해 자기 폭으로는 화면 크기를 알 수 없습니다.</p>
  <div class="table-scroll">
    <table class="info-table">
      <thead><tr><th></th><th>다른 모듈</th><th>검색 영역</th></tr></thead>
      <tbody>
        <tr><td>반응형 기준</td><td>마운트한 요소</td><td><code>topElementId</code> 요소</td></tr>
        <tr><td>지정하지 않으면</td><td>—</td><td><code>body</code> 기준</td></tr>
      </tbody>
    </table>
  </div>
  <div class="note">
    📌 <span>검색 영역을 감싸는 헤더의 반응형 처리를 검색 영역과 같은 기준으로 맞춰야 두 영역의 레이아웃 전환 시점이 어긋나지 않습니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">검색 범위</div>
  <p class="section-sub">개별 모듈로 쓴 검색 영역은 같은 페이지에 표시한 큐레이션 안에서만 검색합니다.</p>
  <ol class="step-list">
    <li><a href="/docs/showroom-web-modules-curation" class="sl-link">VOD·CLIP 큐레이션</a>을 먼저 호출합니다.</li>
    <li>호출한 큐레이션 ID가 검색 범위로 등록됩니다.</li>
    <li><code>loadSearchArea</code> 를 호출합니다.</li>
  </ol>
  <div class="note">
    📌 <span>큐레이션을 하나도 표시하지 않으면 <strong>검색 영역이 표시되지 않습니다</strong>. 전체 페이지(<code>load</code>)의 헤더 검색은 이 제한을 받지 않습니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">검색 결과 구성</div>
  <div class="table-scroll">
    <table class="info-table">
      <thead><tr><th>구간</th><th>표시되는 것</th></tr></thead>
      <tbody>
        <tr><td>키워드 없음</td><td>최근 검색어 (브라우저에 최대 5개 보관)</td></tr>
        <tr><td>키워드 입력</td><td>클립 · 다시보기 결과를 그리드로 표시하고 스크롤에 따라 더 불러옵니다</td></tr>
        <tr><td>결과 없음</td><td>결과 없음 안내</td></tr>
      </tbody>
    </table>
  </div>
  <div class="note-info">
    📘 <span>검색 입력 형태는 테마의 검색 영역 유형에 따라 <strong>검색바</strong>(항상 펼침) 또는 <strong>검색 아이콘</strong>(클릭 시 펼침) 이 됩니다.</span>
  </div>
</div>

<a href="/docs/showroom-web-bridge" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">브릿지 이벤트 연동 — 이동·알림·로그인을 직접 처리</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
