---
title: 위치·크기·이동 영역
excerpt: '작은 창을 어디에 얼마나 크게 띄울지, 어느 범위 안에서 움직이게 할지 정하는 옵션입니다. `setFloatingType()` 의 전체 파라미터를 함께 정리합니다.'
icon: 📐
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
<title>위치·크기·이동 영역 — 소스라이브 플레이어</title>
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
.note-warn,.note-limit {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--red-light);
  border: 1px solid rgba(239,68,68,.18);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-warn strong,.note-limit strong { color: var(--red); }
.note-limit { border-left: 3px solid var(--red); }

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
    <div class="meta-chip"><span>📋</span> 사전 조건: <a class="sl-link" href="/docs/saucelive-player-web-library-floating-layout">작은 창 UI 레이아웃</a> 선택</div>
    <div class="meta-chip"><span>🔧</span> <strong>선택 단계</strong> — 생략하면 기본 크기·위치로 동작합니다</div>
</div>

<!-- 세부 옵션 커스텀 -->
<div class="section">
  <div class="section-title">위치·크기·이동 영역</div>
  <p class="section-sub">플로팅 플레이어를 어디에 얼마나 크게 띄울지, 어느 범위 안에서 움직이게 할지 정합니다. 아래 옵션은 <strong>초기화 방식(<code>setInit</code> · <code>setOnAirInit</code>)과 UI 레이아웃(컨트롤형 · 뱃지형)에 관계없이 동일하게 적용</strong>됩니다. 전체 파라미터는 <a class="sl-link" href="/docs/saucelive-player-web-library-payload#setFloatingType">파라미터 레퍼런스 — setFloatingType</a>에 있습니다.</p>
  <div class="mode-figure" style="margin:8px 0 18px;border:1px solid var(--border);border-radius:10px;overflow:hidden;background:var(--surface);">
  <svg viewBox="24 58 676 438" xmlns="http://www.w3.org/2000/svg" style="display:block;width:100%;height:auto;" font-family="'Pretendard', -apple-system, sans-serif" role="img" aria-label="컨트롤형 레이아웃의 플로팅 플레이어 노출 위치 4분면(기본값 bottom right)과 닫기·음소거·확대 버튼 구성">
    <rect x="30" y="66" width="660" height="420" rx="12" fill="#ffffff" stroke="#e8edf3" stroke-width="1.5"/>
    <rect x="30" y="66" width="660" height="30" rx="12" fill="#f8fafc"/>
    <rect x="30" y="84" width="660" height="12" fill="#f8fafc"/>
    <circle cx="50" cy="81" r="4" fill="#e8edf3"/><circle cx="64" cy="81" r="4" fill="#e8edf3"/><circle cx="78" cy="81" r="4" fill="#e8edf3"/>
    <text x="350" y="85" text-anchor="middle" font-size="11" font-weight="600" fill="#9aaab8">자사몰 페이지</text>

    <rect x="60" y="120" width="280" height="14" rx="4" fill="#f1f5f9"/>
    <rect x="60" y="144" width="220" height="10" rx="4" fill="#f4f7fa"/>
    <rect x="60" y="300" width="180" height="10" rx="4" fill="#f4f7fa"/>
    <rect x="60" y="320" width="240" height="10" rx="4" fill="#f4f7fa"/>

    <rect x="54" y="112" width="120" height="138" rx="8" fill="none" stroke="#d6dee8" stroke-width="1.3" stroke-dasharray="5 5"/>
    <text x="114" y="186" text-anchor="middle" font-size="11" font-weight="700" fill="#9aaab8" letter-spacing="0.3">top left</text>
    <rect x="546" y="112" width="120" height="138" rx="8" fill="none" stroke="#d6dee8" stroke-width="1.3" stroke-dasharray="5 5"/>
    <text x="606" y="186" text-anchor="middle" font-size="11" font-weight="700" fill="#9aaab8" letter-spacing="0.3">top right</text>
    <rect x="54" y="334" width="120" height="138" rx="8" fill="none" stroke="#d6dee8" stroke-width="1.3" stroke-dasharray="5 5"/>
    <text x="114" y="408" text-anchor="middle" font-size="11" font-weight="700" fill="#9aaab8" letter-spacing="0.3">bottom left</text>

    <rect x="470" y="306" width="148" height="22" rx="11" fill="rgba(255,95,0,0.08)"/>
    <text x="544" y="321" text-anchor="middle" font-size="11" font-weight="800" fill="#FF5F00">기본값 · bottom right</text>

    <rect x="546" y="334" width="120" height="138" rx="10" fill="#1e2637" stroke="#FF5F00" stroke-width="2"/>
    <circle cx="567" cy="352" r="9" fill="#2b3650"/>
    <g transform="translate(561.5,346.5) scale(0.4583)"><path d="M14.0001 3V5H17.5901L12.59 9.59L14 11L19.0001 6.41V10H21.0001V3H14.0001Z M9.99997 20V18H6.40997L10 14.5L8.59001 13.09L4.99997 16.59V13H2.99997V20H9.99997Z" fill="#ffffff"/></g>
    <circle cx="606" cy="352" r="9" fill="#2b3650"/>
    <g transform="translate(600.5,346.5) scale(0.4583)"><path d="M18.7792 4.26462C18.3887 3.87404 17.7556 3.87394 17.365 4.26441C16.9744 4.65487 16.9743 5.28804 17.3648 5.67862C19.052 7.36637 19.9999 9.65514 19.9999 12.0416C19.9999 14.4281 19.052 16.7169 17.3648 18.4046C16.9743 18.7952 16.9744 19.4284 17.365 19.8188C17.7556 20.2093 18.3887 20.2092 18.7792 19.8186C20.8414 17.7558 21.9999 14.9584 21.9999 12.0416C21.9999 9.12481 20.8414 6.32742 18.7792 4.26462Z M15.2492 7.79462C14.8587 7.40404 14.2256 7.40394 13.835 7.79441C13.4444 8.18487 13.4443 8.81804 13.8348 9.20862C14.5847 9.95873 15.0059 10.976 15.0059 12.0366C15.0059 13.0973 14.5847 14.1145 13.8348 14.8646C13.4443 15.2552 13.4444 15.8884 13.835 16.2788C14.2256 16.6693 14.8587 16.6692 15.2492 16.2786C16.374 15.1535 17.0059 13.6276 17.0059 12.0366C17.0059 10.4456 16.374 8.91978 15.2492 7.79462Z M10 4L5.55556 8.42857H2V15.5714H5.55556L10 20H12V4H10Z" fill="#ffffff"/></g>
    <circle cx="645" cy="352" r="9" fill="#2b3650"/>
    <g transform="translate(639.5,346.5) scale(0.4583)"><path d="M12 13.1799L4.35198 21L3 19.6176L10.648 11.7975L3.39616 4.3824L4.74814 3L12 10.4151L19.2519 3L20.6038 4.3824L13.352 11.7975L21 19.6176L19.648 21L12 13.1799Z" fill="#ffffff"/></g>
    <circle cx="606" cy="430" r="15" fill="rgba(255,255,255,0.14)"/>
    <path d="M601 423 L601 437 L613 430 Z" fill="#ffffff"/>

    <path d="M567 343 C 567 270, 300 250, 250 250" stroke="#52627a" stroke-width="1.2" fill="none"/>
    <path d="M606 343 C 606 250, 320 218, 250 218" stroke="#52627a" stroke-width="1.2" fill="none"/>
    <path d="M645 343 C 645 230, 340 186, 250 186" stroke="#52627a" stroke-width="1.2" fill="none"/>

    <text x="244" y="190" text-anchor="end" font-size="12.5" font-weight="700" fill="#1a2332">exit</text>
    <text x="244" y="205" text-anchor="end" font-size="10.5" font-weight="500" fill="#52627a">닫기 — 재접속 시 다시 노출</text>
    <text x="244" y="222" text-anchor="end" font-size="12.5" font-weight="700" fill="#1a2332">mute</text>
    <text x="244" y="237" text-anchor="end" font-size="10.5" font-weight="500" fill="#52627a">음소거 토글</text>
    <text x="244" y="254" text-anchor="end" font-size="12.5" font-weight="700" fill="#1a2332">fullscreen</text>
    <text x="244" y="269" text-anchor="end" font-size="10.5" font-weight="500" fill="#52627a">확대 — 기본 플레이어로 이동</text>

    <text x="606" y="490" text-anchor="middle" font-size="11" font-weight="600" fill="#52627a">size · position · layout 으로 커스텀</text>
  </svg>
  </div>

  <table class="param-table">
    <thead>
      <tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr>
    </thead>
    <tbody>
      <tr>
        <td>type</td>
        <td>'basic' | 'scroll'</td>
        <td><span class="req">필수</span></td>
        <td>—</td>
        <td>플로팅 모드 타입</td>
      </tr>
      <tr>
        <td>size</td>
        <td>{ width, height? }</td>
        <td><span class="opt-badge">선택</span></td>
        <td>—</td>
        <td>플로팅 플레이어 크기. CSS 값으로 지정합니다. (예: <code>{ width: '135px', height: '230px' }</code>)</td>
      </tr>
      <tr>
        <td>position</td>
        <td>{ position, offsetX?, offsetY? }</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>bottom right</code></td>
        <td>플로팅 노출 위치.<br>
          <code>'top left'</code> · <code>'top right'</code> · <code>'bottom left'</code> · <code>'bottom right'</code> 중 선택<br>
          기본 20px 여백이 적용되며, <code>offsetX</code>/<code>offsetY</code>로 미세 조정할 수 있습니다.</td>
      </tr>
      <tr>
        <td>restrictionArea</td>
        <td>{ element? | elementId? }</td>
        <td><span class="opt-badge">선택</span></td>
        <td>—</td>
        <td>플로팅 플레이어가 이동할 수 있는 영역을 특정 HTML 요소 안으로 제한합니다.</td>
      </tr>
      <tr>
        <td>layout</td>
        <td>{ type, badgeImageUrl?, buttonList? }</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>{ type: 'control' }</code></td>
        <td>작은 창 위에 그릴 UI를 지정합니다.<br>
          <code>type</code> — <code>'control'</code>(기본, 버튼형) 또는 <code>'badge'</code>(LIVE 뱃지형)<br>
          <code>badgeImageUrl</code> — 뱃지형 전용, 뱃지 이미지 교체<br>
          <code>buttonList</code> — 컨트롤형 전용, 노출할 버튼 지정. <code>'exit'</code> 닫기 · <code>'mute'</code> 음소거 · <code>'fullscreen'</code> 확대. 미설정 시 기본 3개<br>
          자세한 내용은 <a class="sl-link" href="/docs/saucelive-player-web-library-floating-layout">작은 창 UI 레이아웃</a>에 있습니다.</td>
      </tr>
    </tbody>
  </table>
  <div class="note-warn">
    ⚠️ <span><strong><code>layout.buttonList</code>는 1개 또는 3개만 지정하세요.</strong> 2개만 지정하면 기본 3개 구성(<code>['exit','mute','fullscreen']</code>)으로 되돌아갑니다. 버튼 2개용 레이아웃이 없어 의도적으로 그렇게 처리됩니다.</span>
  </div>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript — 커스텀 옵션 예시</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre>window.SauceLiveLib.<span class="fn">setInit</span>({ <span class="k">broadcastId</span>: <span class="s">'라이브ID를 입력해주세요'</span> });
window.SauceLiveLib.<span class="fn">setFloatingType</span>({
  <span class="k">type</span>: <span class="s">'basic'</span>,
  <span class="k">size</span>: { <span class="k">width</span>: <span class="s">'135px'</span>, <span class="k">height</span>: <span class="s">'230px'</span> },
  <span class="k">restrictionArea</span>: { <span class="k">element</span>: document.body },
  <span class="k">position</span>: { <span class="k">position</span>: <span class="s">'bottom right'</span> },
  <span class="k">layout</span>: { <span class="k">type</span>: <span class="s">'control'</span>, <span class="k">buttonList</span>: [<span class="s">'exit'</span>] }  <span class="c">// 닫기 버튼만 노출</span>
});
window.SauceLiveLib.<span class="fn">load</span>();</pre>
  </div>

  <div class="note-limit">
    ❗ <span><strong>드래그와 스냅(자동 정렬)은 기본 플로팅(<code>basic</code>) 전용입니다.</strong> 기본 플로팅에서는 시청자가 플로팅 플레이어를 끌어서 옮길 수 있고, 손을 떼면 화면 모서리(상단 좌/우, 하단 좌/우) 중 가장 가까운 곳으로 자동 정렬됩니다. 별도 설정 없이 적용되며, <code>restrictionArea</code>로 이동 영역을 제한한 경우 그 영역의 모서리를 기준으로 정렬됩니다.<br>
    <strong>스크롤 플로팅(<code>scroll</code>)은 위치가 고정</strong>되어 시청자가 옮길 수 없습니다. 단 <code>position</code>으로 <strong>노출 위치를 지정하는 것은 두 모드 모두 가능</strong>합니다 — "개발자가 위치를 정하는 것"과 "시청자가 옮기는 것"은 다른 기능입니다.</span>
  </div>
</div>

<!-- 다음 페이지 -->
<a href="/docs/saucelive-player-web-library-floating-buttons" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🖲 버튼 동작·이벤트 추적 — 기본 동작 교체와 태깅</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
