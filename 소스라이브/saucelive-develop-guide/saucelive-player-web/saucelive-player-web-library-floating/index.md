---
title: 플로팅 플레이어
excerpt: '사용자가 다른 페이지로 이동해도 플레이어를 작은 창으로 계속 시청하게 하는 기능입니다. 플로팅 모드·띄울 방송·작은 창 UI 세 가지를 조합해 구성합니다.'
icon: 🪄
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
<title>플로팅 플레이어 — 소스라이브 플레이어</title>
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
    <div class="meta-chip"><span>📋</span> 사전 조건: 라이브러리 설치 및 플레이어 실행 확인</div>
</div>



<!-- 자주 쓰는 조합 -->
<div class="section">
  <div class="section-title">자주 쓰는 조합</div>
  <p class="section-sub">자주 쓰이는 네 가지 구성입니다. 옵션은 설치 코드의 <code>init</code>에 넣습니다.<br>
  각 항목을 고르는 기준은 아래 「구성 단계」에서 이어집니다.</p>

  <div class="fl-cmp-scroll">
    <table class="fl-cmp">
      <thead><tr><th>하고 싶은 것</th><th>설정</th></tr></thead>
      <tbody>
        <tr>
          <td>상세페이지에서 스크롤로 지나쳐도 계속 보이게</td>
          <td><code>floating.type: 'scroll'</code> + 컨트롤형 + 플레이어 컨테이너</td>
        </tr>
        <tr>
          <td>라이브 링크를 공유해 바로 시청하게</td>
          <td><code>broadcastId</code> + <code>floating.type: 'basic'</code> + 컨트롤형</td>
        </tr>
        <tr>
          <td>홈에서 "지금 하는 라이브"를 알리기</td>
          <td><code>broadcastId</code> 생략 + <code>floating.type: 'basic'</code> + <strong>뱃지형</strong> + 플레이어 컨테이너</td>
        </tr>
        <tr>
          <td>특정 영역 안에서만 움직이게</td>
          <td><code>floating.restrictionArea</code></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

<!-- 구성 단계 -->
<div class="section">
  <div class="section-title">구성 단계</div>
  <p class="section-sub">플로팅 플레이어는 아래 순서로 구성합니다.<br>
  <strong>1~2단계는 꼭 정하고</strong>, 3~5단계는 필요할 때만 추가합니다.</p>

  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>단계</th><th>정하는 것</th><th>필수</th><th>옵션 · 이벤트</th></tr></thead>
      <tbody>
        <tr><td><a class="sl-link" href="/docs/saucelive-player-web-library-floating-mode">1. 플로팅 모드</a></td>
            <td>언제 작은 창으로 전환할지</td>
            <td><span class="req">필수</span></td>
            <td><code>floating.type</code> — <code>'basic'</code> · <code>'scroll'</code></td></tr>
        <tr><td><a class="sl-link" href="/docs/saucelive-player-web-library-floating-broadcast">2. 띄울 방송</a></td>
            <td>어떤 라이브를 띄울지</td>
            <td><span class="req">필수(정하기)</span></td>
            <td><code>broadcastId</code> 넣음 · 생략(진행 중인 라이브)</td></tr>
        <tr><td><a class="sl-link" href="/docs/saucelive-player-web-library-floating-layout">3. 작은 창 UI</a></td>
            <td>작은 창 위에 무엇을 그릴지</td>
            <td><span class="opt-badge">선택</span></td>
            <td><code>floating.layout.type</code> — 기본값 <code>'control'</code></td></tr>
        <tr><td><a class="sl-link" href="/docs/saucelive-player-web-library-floating-options">4. 위치·크기</a></td>
            <td>어디에 얼마나 크게 띄울지</td>
            <td><span class="opt-badge">선택</span></td>
            <td><code>floating</code>의 <code>size</code> · <code>position</code> · <code>restrictionArea</code></td></tr>
        <tr><td><a class="sl-link" href="/docs/saucelive-player-web-library-floating-buttons">5. 버튼 동작</a></td>
            <td>버튼을 눌렀을 때의 동작과 추적</td>
            <td><span class="opt-badge">선택</span></td>
            <td><code>on</code> 이벤트</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="section">
  <div class="section-title">완성 예시 코드</div>
  <p class="section-sub">가장 기본이 되는 구성입니다. <code>partnerId</code>와 <code>broadcastId</code>를 교체하면 실행됩니다.</p>


  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">HTML — 완성 예시</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre><span class="t">&lt;html&gt;</span>
<span class="t">&lt;head&gt;</span>
  <span class="t">&lt;meta</span> <span class="k">name</span><span class="p">=</span><span class="s">"viewport"</span> <span class="k">content</span><span class="p">=</span><span class="s">"width=device-width, initial-scale=1.0, maximum-scale=1.0, viewport-fit=cover"</span> <span class="t">/&gt;</span>
  <span class="t">&lt;style&gt;</span>
    html, body { margin: <span class="v">0</span>; padding: <span class="v">0</span>; background-color: <span class="s">#333</span>; }
  <span class="t">&lt;/style&gt;</span>
  <span class="c">&lt;!-- 설치 코드 --&gt;</span>
  <span class="t">&lt;script&gt;</span>(function(w,n){var s=w[n]=w[n]||{};s.Player=s.Player||function(){(s.Player.q=s.Player.q||[]).push(arguments)}})(window,<span class="s">'SauceLive'</span>);<span class="t">&lt;/script&gt;</span>
  <span class="t">&lt;script</span> <span class="k">async</span> <span class="k">src</span><span class="p">=</span><span class="s">"https://player.sauceflex.com/static/web-sdk/saucelive-player.min.js"</span><span class="t">&gt;&lt;/script&gt;</span>
  <span class="t">&lt;script&gt;</span>
    SauceLive.<span class="fn">Player</span>(<span class="s">'init'</span>, {
      <span class="k">partnerId</span>: <span class="s">'파트너 ID'</span>,
      <span class="k">broadcastId</span>: <span class="s">'라이브 ID'</span>,
      <span class="k">floating</span>: { <span class="k">type</span>: <span class="s">'basic'</span> }
    });
  <span class="t">&lt;/script&gt;</span>
<span class="t">&lt;/head&gt;</span>
<span class="t">&lt;body&gt;</span>
  <span class="c">&lt;!-- 플레이어 컨테이너 --&gt;</span>
  <span class="t">&lt;div</span> <span class="k">id</span><span class="p">=</span><span class="s">"saucelive-player"</span><span class="t">&gt;&lt;/div&gt;</span>
<span class="t">&lt;/body&gt;</span>
<span class="t">&lt;/html&gt;</span></pre>
  </div>

  <div class="note-info">
    📘 <span>상품을 눌러 옮긴 같은 몰 페이지에서 작은 창으로 이어 보게 하려면, 그 페이지에도 설치 코드를 넣으세요. 조건은 <a class="sl-link" href="/docs/saucelive-player-web-library-payload#sl-default-actions">파라미터 레퍼런스 — 클릭 기본 동작</a>에 있습니다.</span>
  </div>
</div>

<!-- 다음 페이지 -->
<a href="/docs/saucelive-player-web-library-floating-mode" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🎬 플로팅 모드 — 언제 작은 창으로 전환할지 정하기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
