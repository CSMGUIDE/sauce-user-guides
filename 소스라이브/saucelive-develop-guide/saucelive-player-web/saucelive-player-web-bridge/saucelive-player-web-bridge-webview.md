---
title: 앱 웹뷰 브릿지
excerpt: '앱이 웹뷰로 소스라이브 플레이어를 열 때 앱에서 구현할 브릿지입니다. 웹뷰로 여는 주소가 소스라이브 플레이어 웹 SDK를 설치한 자사몰 페이지인지, 플레이어 주소인지에 따라 이벤트를 받는 곳과 앱이 할 일이 달라집니다.'
icon: 📱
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
<title>앱 웹뷰 브릿지 — 소스라이브 플레이어</title>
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
.meta-chip {
  display: inline-flex; align-items: center; gap: 5px;
  font-size: .78rem; font-weight: 600;
  background: var(--bg); border: 1px solid var(--border);
  border-radius: 20px; padding: 4px 12px; color: var(--text-mid);
}
.meta-chip a { color: var(--brand) !important; font-weight: 700; }

/* ── 섹션 ── */
.section { margin-bottom: 48px; }
.section-title {
  font-size: 1.1rem; font-weight: 800;
  color: var(--text-dark); margin-bottom: 6px;
  display: flex; align-items: center; gap: 8px;
}
.section-title::before {
  content: ''; display: inline-block;
  width: 3px; height: 18px; background: var(--brand);
  border-radius: 2px; flex-shrink: 0;
}
.section-sub {
  font-size: .92rem; color: var(--text-mid);
  margin-bottom: 16px; line-height: 1.7; padding-left: 11px;
}

/* ── 리워드 흐름 타임라인 ── */
.reward-timeline {
  display: flex; flex-direction: column; gap: 0;
  border: 1.5px solid var(--border);
  border-radius: 12px; overflow: hidden;
  margin-bottom: 16px;
}
.rt-row {
  display: flex; align-items: flex-start; gap: 16px;
  padding: 14px 18px;
  border-bottom: 1px solid var(--border);
  background: var(--surface);
}
.rt-row:last-child { border-bottom: none; }
.rt-row:hover { background: var(--bg); }
.rt-num {
  flex-shrink: 0;
  width: 28px; height: 28px;
  background: var(--bg);
  border: 1.5px solid var(--border);
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-size: .78rem; font-weight: 800; color: var(--text-light);
  margin-top: 1px;
}
.rt-row.active .rt-num {
  background: var(--brand-light);
  border-color: var(--brand);
  color: var(--brand);
}
.rt-body { flex: 1; }
.rt-title {
  font-size: .9rem; font-weight: 700; color: var(--text-dark);
  margin-bottom: 3px;
}
.rt-desc { font-size: .83rem; color: var(--text-mid); line-height: 1.6; }
.rt-badge {
  display: inline-block;
  font-size: .7rem; font-weight: 700;
  padding: 2px 8px; border-radius: 20px;
  background: var(--brand-light); border: 1px solid var(--brand-border);
  color: var(--brand); margin-top: 5px;
}

/* ── 코드 블록 ── */
.code-block {
  background: var(--code-bg); border-radius: 10px;
  overflow: hidden; margin-bottom: 16px;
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
  cursor: pointer; transition: background .15s, color .15s; font-family: inherit;
}
.sl-wrap .copy-btn { white-space: nowrap; flex-shrink: 0; }
.copy-btn:hover { background: rgba(255,255,255,.12); color: #fff; }
.copy-btn.copied { color: var(--green); border-color: var(--green); }
.sl-wrap pre{
  padding: 18px 20px; overflow-x: auto;
  font-family: 'SF Mono', 'Fira Code', 'Cascadia Code', monospace;
  font-size: .84rem; line-height: 1.75; color: var(--code-text);
}
.c  { color: var(--code-comment); font-style: italic; }
.s  { color: var(--code-string); }
.k  { color: var(--code-key); }
.v  { color: var(--code-val); }
.fn { color: #fde68a; }
.p  { color: #94a3b8; }

/* ── 파라미터 테이블 ── */
.table-scroll {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  margin-bottom: 16px;
}
.param-table {
  width: 100%; border-collapse: collapse;
  border: 1.5px solid var(--border); border-radius: 10px;
  overflow: hidden; font-size: .88rem; margin-bottom: 0;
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
  padding: 11px 14px; border-bottom: 1px solid var(--border);
  color: var(--text-mid); vertical-align: top; line-height: 1.6;
}
.param-table tr:last-child td { border-bottom: none; }
.param-table tr:hover td { background: var(--bg); }
.param-table td:first-child {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .82rem; color: var(--brand); font-weight: 600; white-space: nowrap;
}
.param-table td:nth-child(2) {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .8rem; color: var(--dev); white-space: nowrap;
}
.badge-req {
  display: inline-block; font-size: .7rem; font-weight: 700;
  padding: 2px 7px; border-radius: 20px;
  background: var(--brand-light); border: 1px solid var(--brand-border); color: var(--brand);
  white-space: nowrap;
}
.param-table th:last-child { min-width: 260px; }

/* ── 시나리오 카드 ── */
.scenario-cards {
  display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 16px;
}
.scenario-card {
  border: 1.5px solid var(--border); border-radius: 10px;
  overflow: hidden; background: var(--surface);
}
.sc-header {
  padding: 10px 14px; font-size: .78rem; font-weight: 700;
  letter-spacing: .4px; text-transform: uppercase;
  border-bottom: 1px solid var(--border);
}
.sc-header.login { background: var(--green-light); color: var(--green); }
.sc-header.guest { background: var(--amber-light); color: var(--amber); }
.sc-body { padding: 12px 14px; font-size: .83rem; color: var(--text-mid); line-height: 1.65; }
.sc-body strong { color: var(--text-dark); }

/* ── 콜아웃 ── */
.note {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--amber-light); border: 1px solid rgba(245,158,11,.2);
  font-size: .88rem; color: var(--text-mid); margin-top: 16px; line-height: 1.65;
}
.note strong { color: var(--text-dark); }
.note-info {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--dev-light); border: 1px solid rgba(99,102,241,.18);
  font-size: .88rem; color: var(--text-mid); margin-top: 16px; line-height: 1.65;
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
.note-green {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--green-light); border: 1px solid rgba(16,185,129,.2);
  font-size: .88rem; color: var(--text-mid); margin-top: 16px; line-height: 1.65;
}
.note-green strong { color: var(--green); }

/* 첫 열이 한글 라벨이고 나머지가 문장인 표 — .param-table 과 달리 mono·nowrap 을 쓰지 않는다 */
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
.info-table td:first-child { color: var(--text-dark); font-weight: 700; white-space: nowrap; }

/* ── nav-next ── */
.nav-next {
  display: flex; align-items: center; justify-content: space-between; gap: 16px;
  padding: 16px 20px; border: 1.5px solid var(--border); border-radius: 10px;
  background: var(--surface); margin-top: 48px;
  cursor: pointer; transition: border-color .18s, box-shadow .18s;
}
.nav-next:hover { border-color: var(--brand); box-shadow: 0 4px 18px rgba(0,0,0,.07); }
.nav-next-label {
  font-size: .82rem; font-weight: 700; letter-spacing: .5px;
  text-transform: uppercase; color: var(--text-light); margin-bottom: 4px;
}
.nav-next-title { font-size: 1rem; font-weight: 800; color: var(--text-dark); }
.nav-next-arrow { font-size: 20px; color: var(--brand); }

.divider { height: 1px; background: var(--border); margin: 36px 0; }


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
#renv-web:checked ~ .env-tab-nav .env-tab-label[for="renv-web"], #renv-aos:checked ~ .env-tab-nav .env-tab-label[for="renv-aos"], #renv-ios:checked ~ .env-tab-nav .env-tab-label[for="renv-ios"]{
  background: var(--surface); color: var(--brand);
  border-bottom: 2px solid var(--brand);
}
#renv-web:checked ~ #rpanel-web, #renv-aos:checked ~ #rpanel-aos, #renv-ios:checked ~ #rpanel-ios{ display: block; }
#r2env-web:checked ~ .env-tab-nav .env-tab-label[for="r2env-web"], #r2env-aos:checked ~ .env-tab-nav .env-tab-label[for="r2env-aos"], #r2env-ios:checked ~ .env-tab-nav .env-tab-label[for="r2env-ios"]{
  background: var(--surface); color: var(--brand);
  border-bottom: 2px solid var(--brand);
}
#r2env-web:checked ~ #r2panel-web, #r2env-aos:checked ~ #r2panel-aos, #r2env-ios:checked ~ #r2panel-ios{ display: block; }
@media (max-width: 640px) {
  .env-tab-label { font-size: .75rem; padding: 9px 8px; }
}
@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
  .scenario-cards { grid-template-columns: 1fr; }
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
/* ── R29 방어: ReadMe .markdown-body table { display:block } 무력화 ──
   main.css 가 모든 <table> 을 display:block 으로 만든다. 그러면 내부에
   anonymous table box 가 생겨 **셀이 내용 크기로 축소**되고, width:100% 는
   block 인 <table> 에만 적용돼 표가 좁게 그려진다.
   내용이 긴 표는 우연히 넓어 보여 눈에 안 띄지만, 셀이 짧은 표에서 바로 드러난다.
   ReadMe 자신도 .rdmd-table table { display:table } 로 되돌린다. */
.sl-wrap.sl-wrap .param-table{ display: table !important; width: 100% !important; }
.sl-wrap.sl-wrap .info-table{ display: table !important; width: 100% !important; }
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
.sl-wrap.sl-wrap .info-table td:nth-child(2) code{ white-space: nowrap; overflow-wrap: normal; }
.sl-wrap.sl-wrap .info-table td:first-child{ white-space: normal; min-width: 7em; }
</style>
</head>

<body>
<div class="sl-wrap" onclick="(function(e){if(e.button!==0)return;if(e.metaKey)return;if(e.ctrlKey)return;if(e.shiftKey)return;if(e.altKey)return;if(e.defaultPrevented)return;var t=e.target;if(!t)return;if(!t.closest)return;var a=t.closest('a');if(!a)return;var h=a.getAttribute('href');if(!h)return;if(h.indexOf('/docs/')!==0)return;if(h.indexOf('#')!==-1)return;if(a.target){if(a.target!=='_self')return}var ls=document.querySelectorAll('a.rm-Sidebar-link');for(var i=0;i!==ls.length;i++){if(ls[i].getAttribute('href')===h){var p=location.pathname;e.preventDefault();ls[i].click();setTimeout(function(){if(location.pathname===p){location.href=h}},400);return}}})(event)">
<div class="page-meta">
    <div class="meta-chip"><span>📱</span> 대상: Android · iOS 앱 개발자</div>

    <div class="meta-chip"><span>📋</span> 사전 조건: 웹뷰 JavaScript 활성화</div>
</div>

<!-- 여는 주소에 따른 차이 -->
<div class="section">
  <div class="section-title">웹뷰로 여는 주소에 따른 차이</div>
  <p class="section-sub">앱 화면 구성에 맞는 방식을 선택하세요.</p>

  <div class="table-scroll">
    <table class="info-table">
      <thead><tr><th style="min-width:7em;">웹뷰로 여는 주소</th><th style="min-width:9em;">이럴 때</th><th style="min-width:7em;">이벤트를 받는 곳</th><th style="min-width:9em;">앱이 등록할 것</th></tr></thead>
      <tbody>
        <tr><td>웹 SDK를 설치한 자사몰 페이지</td><td>자사몰 웹 화면을 앱에서 그대로 보여 줄 때</td><td>자사몰 페이지의 <code>on()</code> 처리 함수</td><td>앱이 정한 이름의 브릿지 하나. <code>sauceflex…</code> 이름은 등록하지 않음</td></tr>
        <tr><td>플레이어 주소(웹 SDK 없이 iframe으로 넣은 플레이어도 같음)</td><td>플레이어만 열 때. PIP 해제 알림 · 앱스플라이어 이벤트가 필요할 때</td><td>앱의 네이티브 브릿지</td><td>받을 <code>sauceflex…</code> 이름</td></tr>
      </tbody>
    </table>
  </div>

  <div class="note-info" style="margin-top:0;">
    📘 <span><strong>방식 선택 기준</strong><br>
    자사몰 웹 화면을 보여 준다면 <strong>자사몰 페이지</strong>를 여는 방식을 선택하세요. 플레이어만 열거나 PIP 해제 알림 · 앱스플라이어 이벤트가 필요하면 <strong>플레이어 주소</strong>를 여는 방식을 권장합니다.</span>
  </div>
  <div class="note-limit">
    ❗ <span>PIP 해제 알림과 앱스플라이어 이벤트는 웹 SDK에 없습니다. PIP 버튼 클릭은 <code>pipClick</code>으로 받습니다.</span>
  </div>
  <div class="note-info">
    📘 <span>웹뷰 설정과 PIP 창 구현은 <a class="sl-link" href="https://docs.sauce.im/docs/android-webview-saucelive">Android 웹뷰 연동</a> · <a class="sl-link" href="https://docs.sauce.im/docs/ios-webview-saucelive">iOS 웹뷰 연동</a>을 확인하세요.</span>
  </div>
</div>

<div class="divider"></div>

<!-- 자사몰 페이지를 열 때 -->
<div class="section">
  <div class="section-title">자사몰 페이지를 열 때</div>
  <p class="section-sub">앱에 브릿지 하나(예: <code>shopApp</code>)를 등록하고, 자사몰 페이지의 처리 함수가 이벤트를 그 브릿지로 넘기게 하세요.<br>
  처리 함수는 앱 웹뷰 안에서만 등록하세요. 웹 브라우저에서도 등록하면 상품이나 닫기를 눌러도 기본 이동이 실행되지 않습니다.</p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript — 자사몰 페이지</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre><span class="c">// 자사몰 페이지 코드. shopApp은 예시 이름이다. 앱에서 등록한 이름으로 바꾼다</span>
<span class="k">const</span> androidApp = window.shopApp
<span class="k">const</span> iosApp = window.webkit?.messageHandlers?.shopApp
<span class="k">const</span> sendToApp = (name, value) =&gt; {
  <span class="k">const</span> message = JSON.<span class="fn">stringify</span>({ name, value })
  <span class="k">if</span> (androidApp) androidApp.<span class="fn">postMessage</span>(message)  <span class="c">// Android</span>
  <span class="k">else if</span> (iosApp) iosApp.<span class="fn">postMessage</span>(message)  <span class="c">// iOS</span>
}

<span class="c">// 앱 웹뷰 안에서 열렸을 때만 등록한다. 웹 브라우저에서는 웹 SDK 기본 동작을 쓴다</span>
<span class="k">if</span> (androidApp || iosApp) {
  SauceLive.<span class="fn">Player</span>(<span class="s">'on'</span>, <span class="s">'productClick'</span>, (e) =&gt; <span class="fn">sendToApp</span>(<span class="s">'productClick'</span>, e))
  SauceLive.<span class="fn">Player</span>(<span class="s">'on'</span>, <span class="s">'closeClick'</span>, (e) =&gt; <span class="fn">sendToApp</span>(<span class="s">'closeClick'</span>, e))
}</pre>
  </div>

  <input type="radio" id="menv-aos" name="menv" checked style="display:none">
  <input type="radio" id="menv-ios" name="menv" style="display:none">
  <div class="env-tab-nav">
    <label class="env-tab-label is-active" for="menv-aos" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">Android (Kotlin)</label>
    <label class="env-tab-label" for="menv-ios" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">iOS (Swift)</label>
  </div>

  <div class="env-panel" id="mpanel-aos" style="display:block;">
    <div class="code-block">
      <div class="code-header">
        <span class="code-lang">Kotlin</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="c">// 자사몰 페이지의 window.shopApp.postMessage(message)가 이 메서드를 호출한다</span>
<span class="k">class</span> <span class="fn">ShopAppBridge</span>(<span class="k">private</span> <span class="k">val</span> activity: Activity) {
    @JavascriptInterface
    <span class="k">fun</span> <span class="fn">postMessage</span>(message: String) {
        <span class="k">val</span> json = <span class="fn">JSONObject</span>(message)    <span class="c">// { name, value }</span>
        <span class="k">val</span> value = json.<span class="fn">optJSONObject</span>(<span class="s">"value"</span>)
        <span class="k">when</span> (json.<span class="fn">optString</span>(<span class="s">"name"</span>)) {
            <span class="s">"productClick"</span> -&gt; {
                <span class="k">val</span> linkUrl = value?.<span class="fn">optString</span>(<span class="s">"linkUrl"</span>)
                activity.runOnUiThread { /* 상품 화면으로 이동 */ }
            }
            <span class="s">"closeClick"</span> -&gt; activity.runOnUiThread { activity.<span class="fn">finish</span>() }
        }
    }
}

<span class="c">// 등록 이름은 자사몰 페이지 코드의 shopApp과 같게</span>
webView.settings.javaScriptEnabled = <span class="k">true</span>
webView.<span class="fn">addJavascriptInterface</span>(<span class="fn">ShopAppBridge</span>(this), <span class="s">"shopApp"</span>)

<span class="c">// 앱에서 플레이어를 제어할 때는 웹 SDK 명령을 실행한다</span>
webView.<span class="fn">evaluateJavascript</span>(<span class="s">"SauceLive.Player('pause')"</span>, <span class="k">null</span>)</pre>
    </div>
  </div>

  <div class="env-panel" id="mpanel-ios">
    <div class="code-block">
      <div class="code-header">
        <span class="code-lang">Swift</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="c">// 등록 이름은 자사몰 페이지 코드의 shopApp과 같게</span>
<span class="k">let</span> contentController = <span class="fn">WKUserContentController</span>()
contentController.<span class="fn">add</span>(<span class="k">self</span>, name: <span class="s">"shopApp"</span>)
<span class="k">let</span> config = <span class="fn">WKWebViewConfiguration</span>()
config.userContentController = contentController
<span class="k">let</span> webView = <span class="fn">WKWebView</span>(frame: .zero, configuration: config)

<span class="k">extension</span> ViewController: WKScriptMessageHandler {
    <span class="k">func</span> <span class="fn">userContentController</span>(_ userContentController: WKUserContentController,
                               didReceive message: WKScriptMessage) {
        <span class="c">// body는 자사몰 페이지가 보낸 JSON 문자열 { name, value }</span>
        <span class="k">guard</span> message.name == <span class="s">"shopApp"</span>,
              <span class="k">let</span> data = (message.body <span class="k">as</span>? String)?.<span class="fn">data</span>(using: .utf8),
              <span class="k">let</span> json = (<span class="k">try</span>? JSONSerialization.<span class="fn">jsonObject</span>(with: data)) <span class="k">as</span>? [String: Any]
        <span class="k">else</span> { <span class="k">return</span> }
        <span class="k">let</span> value = json[<span class="s">"value"</span>] <span class="k">as</span>? [String: Any] ?? [:]

        <span class="k">switch</span> json[<span class="s">"name"</span>] <span class="k">as</span>? String {
        <span class="k">case</span> <span class="s">"productClick"</span>:
            <span class="k">let</span> linkUrl = value[<span class="s">"linkUrl"</span>] <span class="k">as</span>? String
            <span class="c">// 상품 화면으로 이동</span>
        <span class="k">case</span> <span class="s">"closeClick"</span>:
            navigationController?.<span class="fn">popViewController</span>(animated: <span class="k">true</span>)
        <span class="k">default</span>: <span class="k">break</span>
        }
    }
}

<span class="c">// 앱에서 플레이어를 제어할 때는 웹 SDK 명령을 실행한다</span>
webView.<span class="fn">evaluateJavaScript</span>(<span class="s">"SauceLive.Player('pause')"</span>)</pre>
    </div>
  </div>

  <div class="note-warn">
    ⚠️ <span><strong>이 방식에서는 <code>sauceflex…</code> 이름을 하나도 등록하지 마세요.</strong> 앱이 등록한 이름의 이벤트는 라이프사이클 이벤트까지 앱으로만 전달되어 <code>on()</code>이 받지 못합니다.</span>
  </div>

</div>

<div class="divider"></div>

<!-- 플레이어 주소를 열 때 -->
<div class="section">
  <div class="section-title">플레이어 주소를 열 때: 브릿지 등록</div>
  <p class="section-sub">받을 이름만 <code>sauceflex…</code> 이름으로 등록하세요. 등록한 이름은 플레이어 대신 앱이 처리합니다.<br>
  이름 · 값 · 앱이 할 일은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-payload#sl-webview-names">브릿지 이벤트 레퍼런스의 sauceflex… 이름 표</a>에 있습니다.</p>

  <input type="radio" id="wenv-aos" name="wenv" checked style="display:none">
  <input type="radio" id="wenv-ios" name="wenv" style="display:none">
  <div class="env-tab-nav">
    <label class="env-tab-label is-active" for="wenv-aos" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">Android (Kotlin)</label>
    <label class="env-tab-label" for="wenv-ios" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">iOS (Swift)</label>
  </div>

  <div class="env-panel" id="wpanel-aos" style="display:block;">
    <div class="code-block">
      <div class="code-header">
        <span class="code-lang">Kotlin</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="k">class</span> <span class="fn">SauceflexBridge</span>(<span class="k">private</span> <span class="k">val</span> activity: Activity) {
    <span class="c">// 값이 있는 이름: JSON 문자열 하나를 받는다</span>
    @JavascriptInterface
    <span class="k">fun</span> <span class="fn">sauceflexMoveProduct</span>(payload: String) {
        <span class="k">val</span> linkUrl = <span class="fn">JSONObject</span>(payload).<span class="fn">optString</span>(<span class="s">"linkUrl"</span>)
        activity.runOnUiThread { /* 상품 화면으로 이동 */ }
    }

    <span class="c">// 값이 없는 이름: 인자 없이 호출된다</span>
    @JavascriptInterface
    <span class="k">fun</span> <span class="fn">sauceflexMoveExit</span>() {
        activity.runOnUiThread { activity.<span class="fn">finish</span>() }
    }

    <span class="c">// 로그인 요청도 Android에서는 기본으로 인자 없이 호출된다</span>
    @JavascriptInterface
    <span class="k">fun</span> <span class="fn">sauceflexMoveLogin</span>() {
        activity.runOnUiThread { /* 로그인 화면으로 이동 */ }
    }
}

<span class="c">// 등록 이름은 "sauceflex"로 고정</span>
webView.settings.javaScriptEnabled = <span class="k">true</span>
webView.<span class="fn">addJavascriptInterface</span>(<span class="fn">SauceflexBridge</span>(this), <span class="s">"sauceflex"</span>)</pre>
    </div>
  </div>

  <div class="env-panel" id="wpanel-ios">
    <div class="code-block">
      <div class="code-header">
        <span class="code-lang">Swift</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="c">// 받을 이름마다 핸들러를 등록</span>
<span class="k">let</span> contentController = <span class="fn">WKUserContentController</span>()
[<span class="s">"sauceflexMoveProduct"</span>, <span class="s">"sauceflexMoveLogin"</span>, <span class="s">"sauceflexMoveExit"</span>]
    .forEach { contentController.<span class="fn">add</span>(<span class="k">self</span>, name: $0) }
<span class="k">let</span> config = <span class="fn">WKWebViewConfiguration</span>()
config.userContentController = contentController
<span class="k">let</span> webView = <span class="fn">WKWebView</span>(frame: .zero, configuration: config)

<span class="k">extension</span> ViewController: WKScriptMessageHandler {
    <span class="k">func</span> <span class="fn">userContentController</span>(_ userContentController: WKUserContentController,
                               didReceive message: WKScriptMessage) {
        <span class="c">// message.name으로 구분한다. 값이 있으면 body가 JSON 문자열, 없으면 NSNull</span>
        <span class="k">let</span> params = (message.body <span class="k">as</span>? String)
            .flatMap { $0.<span class="fn">data</span>(using: .utf8) }
            .flatMap { <span class="k">try</span>? JSONSerialization.<span class="fn">jsonObject</span>(with: $0) <span class="k">as</span>? [String: Any] } ?? [:]

        <span class="k">switch</span> message.name {
        <span class="k">case</span> <span class="s">"sauceflexMoveProduct"</span>:
            <span class="k">let</span> linkUrl = params[<span class="s">"linkUrl"</span>] <span class="k">as</span>? String
            <span class="c">// 상품 화면으로 이동</span>
        <span class="k">case</span> <span class="s">"sauceflexMoveLogin"</span>:
            <span class="k">let</span> shopId = params[<span class="s">"shopId"</span>] <span class="k">as</span>? String
            <span class="c">// 로그인 화면으로 이동</span>
        <span class="k">case</span> <span class="s">"sauceflexMoveExit"</span>:
            navigationController?.<span class="fn">popViewController</span>(animated: <span class="k">true</span>)
        <span class="k">default</span>: <span class="k">break</span>
        }
    }
}</pre>
    </div>
  </div>

  <div class="note-warn">
    ⚠️ <span><strong>Android 메서드는 인자 수를 맞게 선언하세요.</strong> 표에서 값이 「없음」인 이름은 인자 없이 선언합니다. 인자 수가 다르면 호출되지 않습니다.</span>
  </div>

</div>

<!-- 앱 → 플레이어 -->
<div class="section">
  <div class="section-title">플레이어 주소를 열 때: 플레이어로 보내기</div>
  <p class="section-sub">앱은 웹뷰에서 <code>window.postMessage(JSON.stringify({ key, params }), '*')</code>를 실행해 플레이어로 보냅니다.<br>
  라이브 알림 요청을 받았다면 결과를 반드시 보내세요. 보내지 않으면 알림 버튼이 잠긴 채 남습니다. 시청자가 앱에서 로그인하면 <code>accessToken</code> 쿼리를 붙인 플레이어 주소를 웹뷰에 다시 불러오세요(<a class="sl-link" href="/docs/saucelive-player-web-url">URL 연동</a>).</p>

  <input type="radio" id="cenv-aos" name="cenv" checked style="display:none">
  <input type="radio" id="cenv-ios" name="cenv" style="display:none">
  <div class="env-tab-nav">
    <label class="env-tab-label is-active" for="cenv-aos" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">Android (Kotlin)</label>
    <label class="env-tab-label" for="cenv-ios" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">iOS (Swift)</label>
  </div>

  <div class="env-panel" id="cpanel-aos" style="display:block;">
    <div class="code-block">
      <div class="code-header">
        <span class="code-lang">Kotlin</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="c">// 플레이어에 정지 요청</span>
webView.<span class="fn">evaluateJavascript</span>(
    <span class="s">"window.postMessage(JSON.stringify({ key: 'sauceflexPause' }), '*')"</span>, <span class="k">null</span>
)

<span class="c">// 알림 신청 결과 돌려주기</span>
webView.<span class="fn">evaluateJavascript</span>(
    <span class="s">"window.postMessage(JSON.stringify({ key: 'sauceflexTurnOnNotificationCallback', "</span> +
    <span class="s">"params: { broadcastId: '$broadcastId', result: 'success' } }), '*')"</span>, <span class="k">null</span>
)</pre>
    </div>
  </div>

  <div class="env-panel" id="cpanel-ios">
    <div class="code-block">
      <div class="code-header">
        <span class="code-lang">Swift</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="c">// 앱이 PIP 로 바뀌었음을 플레이어에 알림</span>
webView.<span class="fn">evaluateJavaScript</span>(
    <span class="s">"window.postMessage(JSON.stringify({ key: 'sauceFlexPIP', params: true }), '*')"</span>
)

<span class="c">// 알림 신청 결과 돌려주기</span>
webView.<span class="fn">evaluateJavaScript</span>(
    <span class="s">"window.postMessage(JSON.stringify({ key: 'sauceflexTurnOnNotificationCallback', "</span> +
    <span class="s">"params: { broadcastId: '\(broadcastId)', result: 'success' } }), '*')"</span>
)</pre>
    </div>
  </div>

</div>

<!-- 다음 단계 -->
<a href="/docs/saucelive-player-web-advanced-iframe" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🖼️ iframe 연동 가이드 — 이미 iframe으로 넣은 고객사용 참고</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
