---
title: 작은 창 UI 레이아웃
excerpt: '작은 창 위에 그릴 UI 를 정하는 설정입니다. 버튼을 노출하는 컨트롤형과 LIVE 뱃지만 노출하는 뱃지형 두 가지가 있습니다.'
icon: 🪟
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
<title>작은 창 UI 레이아웃 — 소스라이브 플레이어</title>
<style>
@import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css');


html { scroll-behavior: smooth; }
body {
  --brand: #FF5F00;
  --brand-light: rgba(255,95,0,0.06);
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

/* ── 인트로 메타 ── */
.meta-chip span { font-size: 14px; }
.meta-chip {
  display: inline-flex; align-items: center; gap: 6px;
  font-size: .82rem; font-weight: 600; color: var(--text-mid);
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 20px;
  padding: 4px 12px;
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

/* ── 플로팅 모드 카드 ── */
.mode-cards {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 14px;
  margin-bottom: 20px;
}
.mode-card {
  padding: 20px 18px;
  border-radius: 12px;
  border: 1.5px solid var(--border);
  background: var(--surface);
}
.mode-card h3 {
  font-size: 1rem; font-weight: 800;
  margin-bottom: 6px;
  display: flex; align-items: center; gap: 8px;
}
.mode-card p {
  font-size: .87rem; color: var(--text-mid);
  line-height: 1.65; margin-bottom: 12px;
}
.mode-behavior { font-size: .84rem; color: var(--text-mid); }
.mode-behavior li {
  display: flex; gap: 6px; margin-bottom: 4px;
  padding-left: 4px;
}
.mode-behavior li::before {
  content: '•';
  color: var(--brand);
  flex-shrink: 0;
}

/* ── 코드 블록 ── */
.code-block {
  position: relative;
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
  padding: 18px 20px; overflow-x: auto;
  font-family: 'SF Mono','Fira Code','Cascadia Code',monospace;
  font-size: .84rem; line-height: 1.75; color: var(--code-text);
}
.c  { color: #64748b; font-style: italic; }
.s  { color: #86efac; }
.k  { color: #93c5fd; }
.v  { color: #fca5a5; }
.t  { color: #f0abfc; }
.p  { color: #94a3b8; }
.fn { color: #fde68a; }

/* ── 파라미터 테이블 ── */
.param-table {
  display: block;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  width: 100%;
  border-collapse: collapse;
  font-size: .87rem;
  margin: 16px 0;
  border-radius: 10px;
  border: 1.5px solid var(--border);
}
.param-table th:nth-child(2), .param-table td:nth-child(2) { min-width: 300px; }
.param-table th:nth-child(4), .param-table td:nth-child(4) { min-width: 120px; }
.param-table th:nth-child(5), .param-table td:nth-child(5) { min-width: 280px; }
.param-table th:last-child, .param-table td:last-child { min-width: 420px; }
.param-table th {
  padding: 10px 14px;
  background: var(--bg);
  font-weight: 700; color: var(--text-mid);
  text-align: left; border-bottom: 1.5px solid var(--border);
  font-size: .81rem; text-transform: uppercase; letter-spacing: .3px;
}
.param-table td {
  padding: 10px 14px;
  border-bottom: 1px solid var(--border);
  color: var(--text-mid); vertical-align: top; line-height: 1.6;
}
.param-table tr:last-child td { border-bottom: none; }
.param-table td:first-child {
  font-family: 'SF Mono','Fira Code',monospace;
  font-size: .82rem; color: var(--brand);
  font-weight: 600; white-space: nowrap;
}
.param-table td:nth-child(2) {
  font-family: 'SF Mono','Fira Code',monospace;
  font-size: .81rem; color: var(--dev);
}
.req { display: inline-block; font-size: 10px; font-weight: 700;
  padding: 1px 7px; border-radius: 20px;
  background: rgba(255,95,0,.1); color: var(--brand); white-space: nowrap; }
.opt-badge { display: inline-block; font-size: 10px; font-weight: 700;
  padding: 1px 7px; border-radius: 20px;
  background: var(--bg); color: var(--text-light);
  border: 1px solid var(--border); white-space: nowrap; }

/* ── data-action 테이블 ── */
.simple-table {
  display: block;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  width: 100%;
  border-collapse: collapse;
  font-size: .87rem;
  margin: 16px 0;
  border-radius: 10px;
  border: 1.5px solid var(--border);
}
.simple-table th {
  padding: 10px 14px; background: var(--bg);
  font-weight: 700; color: var(--text-mid);
  text-align: left; border-bottom: 1.5px solid var(--border);
  font-size: .81rem; text-transform: uppercase; letter-spacing: .3px;
}
.simple-table td {
  padding: 10px 14px; border-bottom: 1px solid var(--border);
  color: var(--text-mid); vertical-align: middle; line-height: 1.6;
}
.simple-table tr:last-child td { border-bottom: none; }
.simple-table td:last-child, .simple-table th:last-child { min-width: 280px; }
.simple-table td:first-child {
  min-width: 260px;
  font-family: 'SF Mono','Fira Code',monospace;
  font-size: .82rem; color: var(--brand); font-weight: 600;
}
.simple-table td:nth-child(2) {
  font-family: 'SF Mono','Fira Code',monospace;
  font-size: .81rem; color: var(--green);
  min-width: 260px;
}

/* ── note ── */
.note {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--amber-light);
  border: 1px solid rgba(245,158,11,.2);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note strong { color: var(--text-dark); }
.note-info {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--dev-light);
  border: 1px solid rgba(99,102,241,.18);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-info strong { color: var(--dev); }
.note-warn {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--red-light);
  border: 1px solid rgba(239,68,68,.18);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-warn strong { color: var(--red); }

/* ── 서브 섹션 ── */
.sub-section { margin-bottom: 32px; }
/* 접기/펼치기 — FAQ 아코디언(saucelive-player/web5-03)과 동일한 원형 chevron 규격 */
.sl-wrap details.sl-fold { margin: 14px 0; border: 1.5px solid var(--border); border-radius: 10px; overflow: hidden; background: var(--surface); }
.sl-wrap details.sl-fold > summary {
  display: flex; align-items: center; justify-content: space-between; gap: 12px;
  cursor: pointer; list-style: none; user-select: none;
  padding: 13px 16px; background: var(--surface);
  font-size: .92rem; font-weight: 700; color: var(--text-dark);
  transition: background .15s;
}
.sl-wrap details.sl-fold > summary:hover { background: var(--bg); }
.sl-wrap details.sl-fold .sl-fold-title { flex: 1; line-height: 1.45; }
.sl-wrap details.sl-fold > summary::-webkit-details-marker { display: none; }
.sl-wrap details.sl-fold > summary::after {
  content: '\25BE'; flex-shrink: 0;
  width: 20px; height: 20px; border-radius: 50%;
  background: var(--bg); color: var(--text-light);
  font-size: 11px; line-height: 20px; text-align: center;
  transition: transform .2s, background .15s, color .15s;
}
.sl-wrap details.sl-fold[open] > summary::after { transform: rotate(180deg); background: var(--brand-light); color: var(--brand); }
.sl-wrap details.sl-fold[open] > summary { border-bottom: 1px solid var(--border); }
.sl-wrap details.sl-fold .sl-fold-body { padding: 12px 16px 14px; }
.sl-wrap details.sl-fold .fl-cmp-scroll { margin: 0; }
.sub-title {
  font-size: .95rem; font-weight: 800;
  color: var(--text-dark); margin-bottom: 8px;
  padding-bottom: 8px;
  border-bottom: 1px solid var(--border);
}

/* ── 코드 탭 ── */
input[type="radio"] { display: none; }
.tab-wrap { margin-bottom: 8px; }
.tabs {
  display: flex; gap: 4px;
  border-bottom: 2px solid var(--border);
  margin-bottom: 20px;
}
.tab-label {
  padding: 8px 18px;
  font-size: .88rem; font-weight: 700;
  color: var(--text-light); cursor: pointer;
  border-bottom: 2.5px solid transparent;
  margin-bottom: -2px;
  transition: color .15s, border-color .15s;
}
.tab-label:hover { color: var(--brand); }
#tab-ios:checked ~ .tabs label[for="tab-ios"], #tab-aos:checked ~ .tabs label[for="tab-aos"]{
  color: var(--brand); border-bottom-color: var(--brand);
}
.panel { display: none; }
#tab-ios:checked ~ .panels #p-ios, #tab-aos:checked ~ .panels #p-aos{ display: block; }

/* ── 다음 페이지 네비 ── */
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

.divider { height: 1px; background: var(--border); margin: 36px 0; }

/* 플로팅 모드 비교표 (scoped, var()로 다크 자동 대응) */
.sl-wrap .fl-cmp-scroll{ overflow-x:auto; -webkit-overflow-scrolling:touch; margin:4px 0 20px; }
.sl-wrap .fl-cmp{ width:100%; border-collapse:collapse; font-size:.9rem; min-width:520px; }
.sl-wrap .fl-cmp th, .sl-wrap .fl-cmp td{ border:1px solid var(--border); padding:10px 13px; text-align:left; vertical-align:top; line-height:1.5; }
.sl-wrap .fl-cmp thead th{ background:var(--bg); font-weight:700; color:var(--text-dark); }
.sl-wrap .fl-cmp tbody th, .sl-wrap .fl-cmp td:first-child{ background:var(--bg); font-weight:600; color:var(--text-mid); white-space:nowrap; }

@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
  .mode-cards { grid-template-columns: 1fr; }
  .param-table, .compare-table{ display: block; overflow-x: auto; -webkit-overflow-scrolling: touch; }
}

/* ── ReadMe.io main.css 'pre' override defense (2026-05-26) ── */
.sl-wrap.sl-wrap pre{
  background: transparent !important;
  color: var(--code-text) !important;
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
/* ── R29 방어: ReadMe .markdown-body table { display:block } 무력화 ──
   main.css 가 모든 <table> 을 display:block 으로 만든다. 그러면 내부에
   anonymous table box 가 생겨 **셀이 내용 크기로 축소**되고, width:100% 는
   block 인 <table> 에만 적용돼 표가 좁게 그려진다.
   내용이 긴 표는 우연히 넓어 보여 눈에 안 띄지만, 셀이 짧은 표에서 바로 드러난다.
   ReadMe 자신도 .rdmd-table table { display:table } 로 되돌린다. */
.sl-wrap.sl-wrap .fl-cmp{ display: table !important; width: 100% !important; }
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
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 5~10분</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: <a class="sl-link" href="/docs/saucelive-player-web-library-floating-broadcast">띄울 방송</a> 지정</div>
    <div class="meta-chip"><span>🔧</span> <strong>선택 단계</strong> — 생략하면 컨트롤형으로 동작합니다</div>
</div>

<!-- 작은 창 UI 레이아웃 -->
<div class="section" id="sl-floating-layout">
  <div class="section-title">작은 창 UI 레이아웃</div>
  <p class="section-sub">플로팅 플레이어 위에 <strong>무엇을 그릴지</strong>를 <code>layout.type</code>으로 선택합니다. 시청 제어 버튼을 그대로 노출하는 <code>control</code>과, LIVE 뱃지만 얹어 최소한으로 노출하는 <code>badge</code> 두 가지입니다.<br>
  <code>layout</code> 은 선택 항목이고, 생략하면 <code>control</code> 로 동작합니다.</p>

  <div class="note-info">
    📘 <span><strong>기본값은 <code>control</code>이라 기존 코드는 그대로 두어도 동작이 바뀌지 않습니다.</strong> 뱃지형이 필요할 때만 <code>layout</code>을 추가하세요.</span>
  </div>

  <div class="mode-figure" style="margin:8px 0 18px;border:1px solid var(--border);border-radius:10px;overflow:hidden;background:var(--surface);">
  <svg viewBox="0 0 660 300" xmlns="http://www.w3.org/2000/svg" style="display:block;width:100%;height:auto;" font-family="'Pretendard', -apple-system, sans-serif" role="img" aria-label="컨트롤형은 닫기·음소거·확대 3개 버튼이 작은 창 위에 표시되고 영상을 탭하면 재생·일시정지, 뱃지형은 좌상단 LIVE 뱃지와 컨테이너 밖으로 걸친 우상단 닫기 버튼만 표시되고 영상을 탭하면 전체화면으로 전환된다">
    <rect x="0" y="0" width="660" height="300" fill="var(--surface)"/>

    <!-- 컨트롤형 -->
    <text x="165" y="34" text-anchor="middle" font-size="13" font-weight="800" fill="var(--text-dark)">컨트롤형 · control (기본)</text>
    <g transform="translate(112,52)">
      <rect x="0" y="0" width="106" height="160" rx="8" fill="#1e2637" stroke="var(--border)" stroke-width="1.5"/>
      <circle cx="22" cy="20" r="11" fill="#2b3650"/>
      <g transform="translate(15.5,13.5) scale(0.5417)"><path d="M14.0001 3V5H17.5901L12.59 9.59L14 11L19.0001 6.41V10H21.0001V3H14.0001Z M9.99997 20V18H6.40997L10 14.5L8.59001 13.09L4.99997 16.59V13H2.99997V20H9.99997Z" fill="#ffffff"/></g>
      <circle cx="53" cy="20" r="11" fill="#2b3650"/>
      <g transform="translate(46.5,13.5) scale(0.5417)"><path d="M18.7792 4.26462C18.3887 3.87404 17.7556 3.87394 17.365 4.26441C16.9744 4.65487 16.9743 5.28804 17.3648 5.67862C19.052 7.36637 19.9999 9.65514 19.9999 12.0416C19.9999 14.4281 19.052 16.7169 17.3648 18.4046C16.9743 18.7952 16.9744 19.4284 17.365 19.8188C17.7556 20.2093 18.3887 20.2092 18.7792 19.8186C20.8414 17.7558 21.9999 14.9584 21.9999 12.0416C21.9999 9.12481 20.8414 6.32742 18.7792 4.26462Z M15.2492 7.79462C14.8587 7.40404 14.2256 7.40394 13.835 7.79441C13.4444 8.18487 13.4443 8.81804 13.8348 9.20862C14.5847 9.95873 15.0059 10.976 15.0059 12.0366C15.0059 13.0973 14.5847 14.1145 13.8348 14.8646C13.4443 15.2552 13.4444 15.8884 13.835 16.2788C14.2256 16.6693 14.8587 16.6692 15.2492 16.2786C16.374 15.1535 17.0059 13.6276 17.0059 12.0366C17.0059 10.4456 16.374 8.91978 15.2492 7.79462Z M10 4L5.55556 8.42857H2V15.5714H5.55556L10 20H12V4H10Z" fill="#ffffff"/></g>
      <circle cx="84" cy="20" r="11" fill="#2b3650"/>
      <g transform="translate(77.5,13.5) scale(0.5417)"><path d="M12 13.1799L4.35198 21L3 19.6176L10.648 11.7975L3.39616 4.3824L4.74814 3L12 10.4151L19.2519 3L20.6038 4.3824L13.352 11.7975L21 19.6176L19.648 21L12 13.1799Z" fill="#ffffff"/></g>
      <circle cx="53" cy="88" r="12" fill="#3a465e"/>
      <path d="M35 128 a18 17 0 0 1 36 0 Z" fill="#3a465e"/>
      <circle cx="53" cy="88" r="17" fill="rgba(255,255,255,0.14)"/>
      <path d="M48 81 L48 95 L60 88 Z" fill="#ffffff"/>
    </g>
    <text x="165" y="238" text-anchor="middle" font-size="11.5" font-weight="600" fill="var(--text-mid)">버튼 3개 · 영상 탭 → 재생/일시정지</text>
    <text x="165" y="258" text-anchor="middle" font-size="11" fill="var(--text-light)">layout.buttonList 로 버튼 구성 변경</text>

    <!-- 구분선 -->
    <line x1="330" y1="40" x2="330" y2="270" stroke="var(--border)" stroke-width="1.5" stroke-dasharray="4 5"/>

    <!-- 뱃지형 -->
    <text x="495" y="34" text-anchor="middle" font-size="13" font-weight="800" fill="var(--text-dark)">뱃지형 · badge</text>
    <g transform="translate(442,52)">
      <rect x="0" y="0" width="106" height="160" rx="8" fill="#1e2637" stroke="var(--border)" stroke-width="1.5"/>
      <rect x="8" y="8" width="34" height="16" rx="4" fill="#db3344"/>
      <text x="25" y="20" text-anchor="middle" font-size="9" font-weight="800" fill="#ffffff">LIVE</text>
      <circle cx="53" cy="88" r="12" fill="#3a465e"/>
      <path d="M35 128 a18 17 0 0 1 36 0 Z" fill="#3a465e"/>
      <circle cx="101" cy="5" r="12" fill="rgba(0,0,0,0.6)" stroke="var(--surface)" stroke-width="1.5"/>
      <g transform="translate(94.5,-1.5) scale(0.7222)"><path d="M4.5 4.5L13.5 13.5M13.5 4.5L4.5 13.5" stroke="#ffffff" stroke-width="1.8" stroke-linecap="round" fill="none"/></g>
    </g>
    <text x="495" y="238" text-anchor="middle" font-size="11.5" font-weight="600" fill="var(--text-mid)">LIVE 뱃지 + 닫기 · 영상 탭 → 전체화면</text>
    <text x="495" y="258" text-anchor="middle" font-size="11" fill="var(--text-light)">layout.badgeImageUrl 로 뱃지 이미지 교체</text>
  </svg>
  </div>

  <div class="fl-cmp-scroll">
    <table class="fl-cmp">
      <thead><tr><th>비교 항목</th><th>🎛 컨트롤형 <code>control</code> (기본)</th><th>🔴 뱃지형 <code>badge</code></th></tr></thead>
      <tbody>
        <tr><td>작은 창 위에</td><td>닫기·음소거·확대 버튼</td><td>LIVE 뱃지 + 닫기(×) 버튼</td></tr>
        <tr><td>영상을 탭하면</td><td>재생 / 일시정지</td><td><strong>전체화면으로 전환</strong></td></tr>
        <tr><td>버튼 구성 변경</td><td>가능 (<code>layout.buttonList</code>)</td><td>불가 — 버튼이 없는 구성</td></tr>
        <tr><td>뱃지 이미지 교체</td><td>해당 없음</td><td>가능 (<code>layout.badgeImageUrl</code>)</td></tr>
        <tr><td>뱃지 표시 조건</td><td>해당 없음</td><td><strong>실제 방송 중일 때만</strong> 표시 (편성표 상태에서는 노출 안 됨)</td></tr>
        <tr><td>추천 상황</td><td>시청 중 제어(음소거·확대)를 <strong>바로 쓸 수 있게</strong> 하고 싶을 때</td><td>홈·목록처럼 <strong>화면을 덜 가리면서</strong> 라이브 중임을 알리고 싶을 때</td></tr>
      </tbody>
    </table>
  </div>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript — 컨트롤형 레이아웃</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre>window.SauceLiveLib.<span class="fn">setInit</span>({ <span class="k">broadcastId</span>: <span class="s">'라이브ID를 입력해주세요'</span> });
window.SauceLiveLib.<span class="fn">setFloatingType</span>({
  <span class="k">type</span>: <span class="s">'basic'</span>,
  <span class="k">layout</span>: {
    <span class="k">type</span>: <span class="s">'control'</span>,               <span class="c">// 기본값 — layout 자체를 생략해도 동일</span>
    <span class="k">buttonList</span>: [<span class="s">'exit'</span>]           <span class="c">// 선택 — 닫기 버튼만 노출</span>
  }
});
window.SauceLiveLib.<span class="fn">load</span>();</pre>
  </div>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript — 뱃지형 레이아웃</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre>window.SauceLiveLib.<span class="fn">setInit</span>({ <span class="k">broadcastId</span>: <span class="s">'라이브ID를 입력해주세요'</span> });
window.SauceLiveLib.<span class="fn">setFloatingType</span>({
  <span class="k">type</span>: <span class="s">'basic'</span>,
  <span class="k">layout</span>: {
    <span class="k">type</span>: <span class="s">'badge'</span>,
    <span class="k">badgeImageUrl</span>: <span class="s">'https://example.com/live-badge.png'</span>  <span class="c">// 선택 — 미설정 시 기본 LIVE 뱃지</span>
  }
});
window.SauceLiveLib.<span class="fn">load</span>();</pre>
  </div>

  <details class="sl-fold">
    <summary><span class="sl-fold-title">뱃지 이미지 교체 시 확인할 것 <code>.png</code> · <code>.svg</code>만 지원</span></summary>
    <div class="sl-fold-body">
      <div class="fl-cmp-scroll">
        <table class="fl-cmp">
          <thead>
            <tr><th>항목</th><th>기준</th></tr>
          </thead>
          <tbody>
            <tr>
              <td>지원 형식</td>
              <td><code>.png</code> · <code>.svg</code> — <strong><code>.jpg</code>/<code>.jpeg</code>는 사용할 수 없습니다.</strong> 배경을 투명하게 만들 수 없어 뱃지 주변에 사각형 배경이 남기 때문입니다.</td>
            </tr>
            <tr>
              <td>권장 크기</td>
              <td>높이 24px 기준으로 표시되며, 가로는 최대 80px까지 노출됩니다. 비율은 유지된 채 맞춰집니다.</td>
            </tr>
            <tr>
              <td>실패 시 동작</td>
              <td>이미지 로딩이 3초를 넘기거나 실패하면 <strong>기본 LIVE 뱃지로 자동 대체</strong>됩니다. 뱃지가 아예 사라지지는 않습니다.</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </details>

  <div class="note-warn">
    ⚠️ <span><strong>레이아웃에 맞지 않는 옵션은 무시됩니다.</strong> 뱃지형에 <code>buttonList</code>를 주거나 컨트롤형에 <code>badgeImageUrl</code>을 주면 해당 값만 조용히 버려지고 브라우저 콘솔에 경고가 남습니다. 설정이 반영되지 않으면 콘솔을 먼저 확인하세요.</span>
  </div>
</div>

<!-- 다음 페이지 -->
<a href="/docs/saucelive-player-web-library-floating-options" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">📐 위치·크기·이동 영역 — 작은 창의 세부 옵션</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
