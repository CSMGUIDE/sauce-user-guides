---
title: 플로팅 모드
excerpt: '작은 창으로 전환하는 시점을 정하는 설정입니다. `basic` 은 처음부터 작은 창으로, `scroll` 은 원래 플레이어가 화면 밖으로 나갈 때 전환합니다.'
icon: 🎬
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
<title>플로팅 모드 — 소스라이브 플레이어</title>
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
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 5분</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: <a class="sl-link" href="/docs/saucelive-player-web-library-floating">플로팅 플레이어</a> 개요 확인</div>
    <div class="meta-chip"><span>🔧</span> <span style="font-size:inherit;"><strong>필수 단계</strong> — 플로팅을 쓰려면 <code style="white-space:nowrap;">floating.type</code> 을 넣으세요</span></div>
</div>

<!-- 플로팅 모드 선택 -->
<div class="section" id="sl-floating-mode">
  <div class="section-title">플로팅 모드 선택</div>
  <p class="section-sub">설치 코드 <code>init</code>의 <code>floating.type</code>으로 모드를 선택합니다.<br>
  플로팅을 쓰려면 <code>floating.type</code> 은 <strong>필수</strong>이고, 나머지 옵션은 선택입니다.</p>

  <div class="fl-cmp-scroll">
    <table class="fl-cmp">
      <thead><tr><th>비교 항목</th><th>📌 기본 플로팅 <code>basic</code></th><th>📜 스크롤 플로팅 <code>scroll</code></th></tr></thead>
      <tbody>
        <tr><td>등장 시점</td><td>페이지 로드 시 바로 플로팅(재생 시작 때 보임)</td><td>플레이어 컨테이너를 지나 스크롤하면 플로팅, 다시 보이면 컨테이너에 표시</td></tr>
        <tr><td>전제 조건</td><td>컨테이너가 없어도 됨</td><td>컨테이너가 있어야 함(<code>&lt;span&gt;</code> 등이면 높이를 줌)</td></tr>
        <tr><td>닫기 버튼</td><td>플레이어를 닫음</td><td>플레이어를 닫지 않고 컨테이너로 돌려보냄</td></tr>
        <tr><td>확대 버튼</td><td>방송을 모달로 크게 보여 줌</td><td>컨테이너 위치로 스크롤</td></tr>
        <tr><td>위치 이동(드래그)</td><td>가능 — 모서리 가까이 놓으면 붙음</td><td>가능 — 같음</td></tr>
        <tr><td>추천 상황</td><td>플로팅을 단독으로 사용하거나, 라이브 링크를 공유해 바로 시청하게 할 때</td><td>상세페이지에 플레이어가 있고, 스크롤로 지나쳐도 시청을 유지하고 싶을 때</td></tr>
      </tbody>
    </table>
  </div>

  <div class="mode-cards">
    <div class="mode-card">
      <h3>📌 기본 플로팅 <code style="font-size:.78rem;">type: 'basic'</code></h3>
      <p>페이지 로드 시 바로 플로팅으로 나타납니다.</p>
      <div class="mode-figure" style="margin:6px 0 14px;border:1px solid var(--border);border-radius:10px;overflow:hidden;background:var(--surface);">
      <svg viewBox="34 50 692 410" xmlns="http://www.w3.org/2000/svg" style="display:block;width:100%;height:auto;" font-family="'Pretendard', -apple-system, sans-serif" role="img" aria-label="기본 플로팅: 페이지 로드 시 우하단에 플로팅 플레이어가 바로 나타나는 모습">
        <rect x="40" y="56" width="680" height="398" rx="12" fill="#ffffff" stroke="#e8edf3" stroke-width="1.5"/>
        <rect x="40" y="56" width="680" height="26" rx="12" fill="#f8fafc"/>
        <rect x="40" y="74" width="680" height="10" fill="#f8fafc"/>
        <circle cx="58" cy="69" r="3.5" fill="#e8edf3"/><circle cx="70" cy="69" r="3.5" fill="#e8edf3"/><circle cx="82" cy="69" r="3.5" fill="#e8edf3"/>
        <rect x="72" y="104" width="300" height="16" rx="4" fill="#e8edf3"/>
        <rect x="72" y="130" width="210" height="10" rx="4" fill="#eef2f7"/>
        <rect x="72" y="160" width="556" height="150" rx="10" fill="#eef2f7"/>
        <text x="350" y="240" text-anchor="middle" font-size="12" font-weight="700" fill="#cdd6e0">상품 상세 이미지</text>
        <rect x="72" y="328" width="556" height="10" rx="4" fill="#eef2f7"/>
        <rect x="72" y="348" width="430" height="10" rx="4" fill="#eef2f7"/>
        <rect x="72" y="368" width="480" height="10" rx="4" fill="#eef2f7"/>
        <rect x="72" y="388" width="360" height="10" rx="4" fill="#eef2f7"/>
        <rect x="706" y="64" width="5" height="384" rx="2.5" fill="#f1f5f9"/>
        <rect x="706" y="64" width="5" height="120" rx="2.5" fill="#cdd6e0"/>
        <g>
          <animateTransform attributeName="transform" type="translate" values="620 342; 620 318; 620 318; 620 318; 620 342" keyTimes="0;0.13;0.5;0.88;1" dur="6s" repeatCount="indefinite"/>
          <animate attributeName="opacity" values="0;1;1;1;0" keyTimes="0;0.13;0.5;0.88;1" dur="6s" repeatCount="indefinite"/>
          <rect x="0" y="0" width="84" height="126" rx="9" fill="#ffffff" stroke="#FF5F00" stroke-width="2"/>
          <rect x="5" y="5" width="74" height="90" rx="4" fill="#1e2637"/>
          <circle cx="42" cy="46" r="9" fill="#3a465e"/>
          <path d="M28 74 a14 13 0 0 1 28 0 Z" fill="#3a465e"/>
          <circle cx="71" cy="13" r="5" fill="rgba(255,255,255,.9)"/>
          <text x="71" y="16" text-anchor="middle" font-size="7" font-weight="800" fill="#52627a">×</text>
          <rect x="6" y="100" width="48" height="6" rx="2" fill="#e8edf3"/>
          <rect x="6" y="111" width="72" height="11" rx="3" fill="#f8fafc" stroke="#e8edf3"/>
        </g>
        <text x="556" y="300" text-anchor="end" font-size="12" font-weight="700" fill="#52627a">⚡ 로드 시 바로 →</text>
      </svg>
      </div>
      <ul class="mode-behavior">
        <li>닫기 버튼: 플레이어를 닫음</li>
        <li>확대 버튼: 모달로 크게 보기</li>
      </ul>
      <div style="margin-top:12px;padding-top:12px;border-top:1px solid var(--border);font-size:.8rem;color:var(--text-light);font-weight:700;letter-spacing:.3px;text-transform:uppercase;">이런 상황에 적합</div>
      <ul class="mode-behavior" style="margin-top:6px;">
        <li>컨테이너 없이 플로팅만 단독으로 사용할 때</li>
        <li>라이브 링크를 공유해 바로 플로팅으로 시청하게 할 때</li>
      </ul>
    </div>
    <div class="mode-card">
      <h3>📜 스크롤 플로팅 <code style="font-size:.78rem;">type: 'scroll'</code></h3>
      <p>컨테이너가 화면에서 벗어나면 플로팅으로 전환됩니다.</p>
      <div class="mode-figure" style="margin:6px 0 14px;border:1px solid var(--border);border-radius:10px;overflow:hidden;background:var(--surface);">
      <svg viewBox="34 50 692 410" xmlns="http://www.w3.org/2000/svg" style="display:block;width:100%;height:auto;" font-family="'Pretendard', -apple-system, sans-serif" role="img" aria-label="스크롤 플로팅: 임베드된 플레이어를 지나 스크롤하면 우하단 플로팅으로 전환되는 모습">
        <defs>
          <clipPath id="sl-floatScrollClip"><rect x="48" y="62" width="664" height="386" rx="2"/></clipPath>
        </defs>
        <rect x="40" y="56" width="680" height="398" rx="12" fill="#ffffff" stroke="#e8edf3" stroke-width="1.5"/>
        <rect x="40" y="56" width="680" height="26" rx="12" fill="#f8fafc"/>
        <rect x="40" y="74" width="680" height="10" fill="#f8fafc"/>
        <circle cx="58" cy="69" r="3.5" fill="#e8edf3"/><circle cx="70" cy="69" r="3.5" fill="#e8edf3"/><circle cx="82" cy="69" r="3.5" fill="#e8edf3"/>
        <g clip-path="url(#sl-floatScrollClip)">
          <g>
            <animateTransform attributeName="transform" type="translate" values="0 0; 0 -300; 0 -300; 0 0" keyTimes="0;0.4;0.62;1" dur="6s" repeatCount="indefinite"/>
            <rect x="72" y="80" width="300" height="14" rx="4" fill="#e8edf3"/>
            <rect x="72" y="104" width="200" height="10" rx="4" fill="#eef2f7"/>
            <g transform="translate(72,132)">
              <rect x="0" y="0" width="170" height="252" rx="8" fill="#ffffff" stroke="#e8edf3" stroke-width="1.5"/>
              <rect x="8" y="8" width="154" height="182" rx="4" fill="#1e2637"/>
              <rect x="16" y="17" width="40" height="15" rx="3" fill="#FF5F00"/>
              <text x="36" y="28" text-anchor="middle" font-size="9" font-weight="800" fill="#fff">LIVE</text>
              <circle cx="85" cy="92" r="15" fill="#3a465e"/>
              <path d="M62 145 a23 22 0 0 1 46 0 Z" fill="#3a465e"/>
              <circle cx="148" cy="150" r="6" fill="rgba(255,255,255,.18)"/>
              <rect x="10" y="198" width="120" height="9" rx="3" fill="#e8edf3"/>
              <rect x="10" y="213" width="86" height="8" rx="3" fill="#eef2f7"/>
              <rect x="10" y="228" width="152" height="18" rx="4" fill="#f8fafc" stroke="#e8edf3"/>
              <rect x="14" y="231" width="12" height="12" rx="2" fill="#d6dee8"/>
              <text x="31" y="241" font-size="8" font-weight="800" fill="#FF5F00">63% 43,070원</text>
            </g>
            <rect x="72" y="400" width="300" height="118" rx="10" fill="#eef2f7"/>
            <text x="222" y="463" text-anchor="middle" font-size="12" font-weight="700" fill="#9aaab8">상품 설명 영역 1</text>
            <rect x="72" y="534" width="300" height="118" rx="10" fill="#eef2f7"/>
            <text x="222" y="597" text-anchor="middle" font-size="12" font-weight="700" fill="#9aaab8">상품 설명 영역 2</text>
            <rect x="72" y="668" width="300" height="118" rx="10" fill="#eef2f7"/>
            <text x="222" y="731" text-anchor="middle" font-size="12" font-weight="700" fill="#9aaab8">상품 설명 영역 3</text>
          </g>
        </g>
        <rect x="706" y="64" width="5" height="384" rx="2.5" fill="#f1f5f9"/>
        <rect x="706" y="64" width="5" height="90" rx="2.5" fill="#cdd6e0">
          <animate attributeName="y" values="64;294;294;64" keyTimes="0;0.4;0.62;1" dur="6s" repeatCount="indefinite"/>
        </rect>
        <g transform="translate(620,318)">
          <animate attributeName="opacity" values="0;0;1;1;0;0" keyTimes="0;0.32;0.44;0.58;0.66;1" dur="6s" repeatCount="indefinite"/>
          <rect x="0" y="0" width="84" height="126" rx="9" fill="#ffffff" stroke="#FF5F00" stroke-width="2"/>
          <rect x="5" y="5" width="74" height="90" rx="4" fill="#1e2637"/>
          <circle cx="42" cy="46" r="9" fill="#3a465e"/>
          <path d="M28 74 a14 13 0 0 1 28 0 Z" fill="#3a465e"/>
          <circle cx="71" cy="13" r="5" fill="rgba(255,255,255,.9)"/>
          <text x="71" y="16" text-anchor="middle" font-size="7" font-weight="800" fill="#52627a">×</text>
          <rect x="6" y="100" width="48" height="6" rx="2" fill="#e8edf3"/>
          <rect x="6" y="111" width="72" height="11" rx="3" fill="#f8fafc" stroke="#e8edf3"/>
        </g>
        <text x="470" y="250" font-size="12" font-weight="700" fill="#52627a">스크롤 ↓</text>
      </svg>
      </div>
      <ul class="mode-behavior">
        <li>닫기 버튼: 컨테이너로 돌려보냄</li>
        <li>확대 버튼: 컨테이너로 스크롤</li>
      </ul>
      <div style="margin-top:12px;padding-top:12px;border-top:1px solid var(--border);font-size:.8rem;color:var(--text-light);font-weight:700;letter-spacing:.3px;text-transform:uppercase;">이런 상황에 적합</div>
      <ul class="mode-behavior" style="margin-top:6px;">
        <li>자사몰 페이지에 컨테이너를 둘 때</li>
        <li>사용자가 스크롤해 플레이어를 지나쳐도 시청을 유지시키고 싶을 때</li>
      </ul>
    </div>
  </div>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript — 기본 플로팅</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre>SauceLive.<span class="fn">Player</span>(<span class="s">'init'</span>, {
  <span class="k">partnerId</span>: <span class="s">'파트너 ID'</span>,
  <span class="k">broadcastId</span>: <span class="s">'라이브 ID'</span>,
  <span class="k">floating</span>: { <span class="k">type</span>: <span class="s">'basic'</span> }
});</pre>
  </div>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript — 스크롤 플로팅</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre>SauceLive.<span class="fn">Player</span>(<span class="s">'init'</span>, {
  <span class="k">partnerId</span>: <span class="s">'파트너 ID'</span>,
  <span class="k">broadcastId</span>: <span class="s">'라이브 ID'</span>,
  <span class="k">floating</span>: { <span class="k">type</span>: <span class="s">'scroll'</span> }
});
<span class="c">// body 에 플레이어 컨테이너 &lt;div id="saucelive-player"&gt;&lt;/div&gt; 가 있어야 합니다</span></pre>
  </div>

  <div class="note-info">
    📘 <span><code>floating.type</code> 을 넣지 않으면(<code>'none'</code>) 컨테이너에 띄우고 작은 창으로 전환하지 않습니다. 컨테이너가 없는 페이지는 <a class="sl-link" href="/docs/saucelive-player-web-library-payload#sl-floating">파라미터 레퍼런스 — floating 옵션</a>을 보세요.</span>
  </div>
</div>

<!-- 다음 페이지 -->
<a href="/docs/saucelive-player-web-library-floating-broadcast" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">📡 띄울 방송 정하기 — 라이브 ID 지정과 자동 선택</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
