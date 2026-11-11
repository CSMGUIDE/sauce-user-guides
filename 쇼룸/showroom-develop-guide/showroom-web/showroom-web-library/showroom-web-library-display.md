---
title: 표시 설정
excerpt: '테마와 최대 너비를 지정하는 선택 단계입니다. 호출하지 않으면 기본 테마와 1024px 이 적용됩니다.'
deprecated: false
hidden: false
icon: 🎨
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>표시 설정 — 쇼룸 WEB</title>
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
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 5분</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: 라이브러리 설치</div>
</div>

<div class="section">
  <div class="section-title">테마 지정</div>
  <p class="section-sub">어드민에서 만든 추가 테마를 쓸 때 호출합니다.</p>
<div class="sl-shot" style="margin:0 0 16px;text-align:center;">
    <img src="data:image/jpeg;base64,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" alt="어드민 테마 설정 화면 — 테마 이름 오른쪽에 테마 ID가 표시된다" style="max-width:760px;width:100%;height:auto;border-radius:12px;border:1px solid var(--border);box-shadow:0 6px 20px rgba(26,35,50,.12);">
    <div style="margin-top:10px;font-size:.85rem;color:var(--text-mid);font-weight:600;">▲ 테마 ID 확인 — 어드민 <strong>쇼룸 &gt; 쇼룸 설정 &gt; 테마 설정</strong>에서 테마를 고르면 이름 아래에 표시됩니다</div>
</div>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">javascript</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="k">window</span>.SauceShowroomLib.<span class="fn">setThemeUniqueId</span>(<span class="s">'테마 ID'</span>)</pre>
  </div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>themeUniqueId</td><td>String</td><td><span class="opt-badge">선택</span></td><td>어드민에서 만든 테마 ID.<br>호출하지 않으면 기본 테마가 적용됩니다.<br>값이 없으면 브라우저 콘솔에 <code>테마ID를 설정해주세요.</code> 를 남기고 무시합니다</td></tr>
      </tbody>
    </table>
  </div>
  <div class="note-info">
    📘 <span>테마는 로고·배경색·텍스트색·콘텐츠 표시 개수·검색 영역 형태·커스텀 폰트를 담습니다. 항목별 설정은 어드민 <a href="https://docs.sauce.im/docs/showroom-management" class="sl-link">테마 설정</a>에 있고, 기본 테마 외에 추가 테마를 최대 5개까지 만들 수 있습니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">최대 너비 지정</div>
  <p class="section-sub">쇼룸이 차지할 최대 너비를 픽셀로 지정합니다.</p>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">javascript</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="k">window</span>.SauceShowroomLib.<span class="fn">setMaxWidth</span>(<span class="v">1280</span>)</pre>
  </div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>width</td><td>Number</td><td><span class="opt-badge">선택</span></td><td><code>1024</code></td><td><strong>1024 이상</strong>만 반영됩니다.<br>그 밖의 값은 브라우저 콘솔에 경고를 남기고 무시합니다 — 숫자가 아니면 <code>최대 너비는 숫자 형식의 값으로 설정해주세요.</code> · 1024 미만이면 <code>최대 너비는 '1024' 이상의 값으로 설정해주세요.</code></td></tr>
      </tbody>
    </table>
  </div>
  <div class="note-warn">
    ⚠️ <span>1024 미만 값은 경고를 남기고 무시됩니다. 더 좁은 영역에 넣으려면 최대 너비를 줄이는 대신 감싸는 요소의 폭을 제한합니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">반응형 기준</div>
  <p class="section-sub">쇼룸은 화면 폭이 아니라 <strong>마운트한 요소의 폭</strong>을 기준으로 레이아웃을 바꿉니다.</p>
  <div class="table-scroll">
    <table class="info-table">
      <thead><tr><th>대상</th><th>기준 요소</th></tr></thead>
      <tbody>
        <tr><td><code>load</code> · 대부분의 <code>load*</code></td><td>지정한 <code>elementId</code> 요소</td></tr>
        <tr><td><a href="/docs/showroom-web-modules-search" class="sl-link">검색 영역</a></td><td><code>topElementId</code> 로 지정한 상위 요소.<br>지정하지 않으면 <code>body</code></td></tr>
      </tbody>
    </table>
  </div>
  <div class="note-info">
    📘 <span>요소 폭이 바뀌면 레이아웃이 다시 계산됩니다. 좁은 컬럼에 넣어 데스크톱 레이아웃이 나오지 않는 경우, 감싸는 요소의 폭을 확인합니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">색·여백 직접 조정</div>
  <p class="section-sub">테마로 조정되지 않는 항목은 공개 클래스명으로 덮어씁니다. 클래스 목록과 적용 원칙은 <a href="/docs/showroom-web-advanced-css-class" class="sl-link">CSS 클래스 커스터마이징</a>에 있습니다.</p>
</div>

<a href="/docs/showroom-web-library-player-modal" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">플레이어 모달 — 카드를 누르면 그 자리에서 재생</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
