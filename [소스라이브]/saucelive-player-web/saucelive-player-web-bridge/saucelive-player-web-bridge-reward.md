---
title: 리워드 연동
excerpt: '시청자가 리워드 조건을 달성하고 버튼을 클릭하면 `sauceflexMoveReward` 이벤트가 전송됩니다. 이 이벤트를 수신하여 자사몰의 리워드 API 호출, 포인트 지급, 링크 이동 등 원하는 처리를 구현할 수 있습니다.'
icon: 🎁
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
<title>리워드 연동 — 소스라이브 플레이어</title>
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
.note-green {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--green-light); border: 1px solid rgba(16,185,129,.2);
  font-size: .88rem; color: var(--text-mid); margin-top: 16px; line-height: 1.65;
}
.note-green strong { color: var(--green); }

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
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 20분</div>

    <div class="meta-chip"><span>📋</span> 선행 조건: <a class="sl-link" href="/docs/saucelive-player-web-bridge">브릿지 이벤트 연동</a> 완료</div>
    <div class="meta-chip"><span>⚙️</span> 라이브콘솔에서 리워드 등록 필요</div>
</div>

<!-- 리워드 동작 흐름 -->
<div class="section">
  <div class="section-title">리워드 동작 흐름</div>
  <p class="section-sub">리워드는 라이브콘솔에서 등록하고 연결 URL을 설정해야 합니다. 시청자가 리워드에 참가한 후 일정 시간이 지나면 CLICK 버튼이 노출되며, 이를 클릭할 때 이벤트가 전송됩니다.</p>

  <div class="reward-timeline">
    <div class="rt-row">
      <div class="rt-num">1</div>
      <div class="rt-body">
        <div class="rt-title">라이브콘솔에서 리워드 등록</div>
        <div class="rt-desc">리워드 이름, 조건, <strong>연결 URL</strong>을 설정합니다. 연결 URL은 필수값이며 <code>linkUrl</code>로 전달됩니다.</div>
      </div>
    </div>
    <div class="rt-row">
      <div class="rt-num">2</div>
      <div class="rt-body">
        <div class="rt-title">시청자가 리워드 참가</div>
        <div class="rt-desc">라이브 중 시청자가 리워드 참가 버튼을 클릭합니다.</div>
      </div>
    </div>
    <div class="rt-row active">
      <div class="rt-num">3</div>
      <div class="rt-body">
        <div class="rt-title">참가 후 1분 경과 · CLICK 버튼 노출</div>
        <div class="rt-desc">참가 클릭 이후 <strong>1분이 지나면</strong> 플레이어에 CLICK 버튼이 표시됩니다.</div>
        <div class="rt-badge">⏱ 1분 대기 필요</div>
      </div>
    </div>
    <div class="rt-row active">
      <div class="rt-num">4</div>
      <div class="rt-body">
        <div class="rt-title">CLICK 버튼 클릭 → 이벤트 전송</div>
        <div class="rt-desc">시청자가 버튼을 클릭하면 <code>sauceflexMoveReward</code> 이벤트가 자사몰로 전송됩니다.</div>
        <div class="rt-badge">🎯 브릿지 이벤트 발생</div>
      </div>
    </div>
    <div class="rt-row">
      <div class="rt-num">5</div>
      <div class="rt-body">
        <div class="rt-title">자사몰에서 처리</div>
        <div class="rt-desc">리워드 API 호출, 포인트 지급, 링크 이동 등 자사몰의 비즈니스 로직을 수행합니다.</div>
      </div>
    </div>
  </div>

  <div class="sl-shot" style="display:flex;gap:20px;align-items:center;justify-content:center;flex-wrap:wrap;margin:20px 0;padding:20px;border:1px solid var(--border);border-radius:10px;background:var(--bg);">
    <figure style="margin:0;text-align:center;">
      <img src="data:image/png;base64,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" alt="리워드 참가 버튼" style="width:116px;height:176px;object-fit:cover;border-radius:10px;display:block;box-shadow:0 4px 14px rgba(26,35,50,.12);">
      <figcaption style="margin-top:8px;font-size:.82rem;color:var(--text-mid);font-weight:600;">① 참가 버튼</figcaption>
    </figure>
    <div style="text-align:center;color:var(--text-light);line-height:1.2;">
      <div style="font-size:1.5rem;">→</div>
      <div style="font-size:.72rem;font-weight:700;color:var(--amber);margin-top:2px;">1분 후</div>
    </div>
    <figure style="margin:0;text-align:center;">
      <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAIIAAACqCAYAAABh/JemAAAMUGlDQ1BJQ0MgUHJvZmlsZQAASImVVwdYU8kWnltSIQQIREBK6E0QkBJASggtgPQiiEpIAoQSY0JQsaPLruDaRQQrugqi6OoKiNiwrywKKupaFgsqyrq4LnblTQigy77yvfm+ufPff878c865c++dAYDexZdKc1FNAPIk+bLYkADW5OQUFukZwIEBYAJT4MwXyKWc6OgIAMtw+/fyuhMgyvaqg1Lrn/3/tWgJRXIBAEg0xOlCuSAP4p8AwJsFUlk+AEQp5M1n5UuVeB3EOjLoIMTVSpypws1KnK7CVwZt4mO5ED8CgKzO58syAdDogzyrQJAJdegwWuAkEYolEPtD7JuXN0MI8SKIbaANnJOu1Genf6WT+TfN9BFNPj9zBKtiGSzkQLFcmsuf83+m43+XvFzF8BzWsKpnyUJjlTHDvD3KmRGuxOoQv5WkR0ZBrA0AiouFg/ZKzMxShCao7FEbgZwLcwafM0AnynPjeEN8rJAfGA6xIcQZktzIiCGbogxxsNIG5g8tF+fz4iHWg7haJA+KG7I5KZsROzxvZ4aMyxnin/Jlgz4o9T8rchI4Kn1MO0vEG9LHHAuz4pMgpkIcWCBOjIRYA+JIeU5c+JBNamEWN3LYRqaIVcZiAbFMJAkJUOljZRmy4Ngh+z158uHYsZNZYl7kEO7Iz4oPVeUKeyTgD/oPY8H6RBJOwrCOSD45YjgWoSgwSBU7ThZJEuJUPK4nzQ+IVY3F7aS50UP2eIAoN0TJm0EcLy+IGx5bkA8Xp0ofL5bmR8er/MQrsvlh0Sp/8AMgAnBBIGABBazpYAbIBuK23oZeeKfqCQZ8IAOZQAQchpjhEUmDPRJ4jQOF4HeIREA+Mi5gsFcECiD/aRSr5MQjnOrqADKG+pQqOeAxxHkgHOTCe8WgkmTEg0TwCDLif3jEh1UAY8iFVdn/7/lh9gvDgUzEEKMYnpFFH7YkBhEDiaHEYKItboD74t54BLz6w+qCs3HP4Ti+2BMeE9oJDwjXCV2EW9PFRbJRXk4CXVA/eCg/6V/nB7eCmm54AO4D1aEyzsQNgAPuCufh4H5wZjfIcof8VmaFNUr7bxF89YSG7ChOFJQyhuJPsRk9UsNOw21ERZnrr/Oj8jV9JN/ckZ7R83O/yr4QtuGjLbHvsEPYeewUdhFrxhoACzuBNWKt2DElHllxjwZX3PBssYP+5ECd0Wvmy5NVZlLuVOvU4/RR1Zcvmp2vfBm5M6RzZOLMrHwWB/4xRCyeROA4juXi5OIOgPL/o/q8vYoZ/K8gzNYv3JLfAPA5MTAwcPQLF3YCgB894CfhyBfOhg1/LWoAXDgiUMgKVByuvBDgl4MO3z59YAzMgQ2MxwW4A2/gD4JAGIgC8SAZTIPeZ8F1LgOzwDywGBSDUrAKrAcVYCvYAarBPnAQNIBmcAqcA5fAFXAd3Iarpxs8B33gNfiAIAgJoSEMRB8xQSwRe8QFYSO+SBASgcQiyUgakolIEAUyD1mClCJrkApkO1KD/IgcQU4hF5F25BZyH+lB/kTeoxiqjuqgRqgVOh5loxw0HI1Hp6KZ6Ey0EF2KrkDL0Sp0L1qPnkIvodfRLvQ52o8BTA1jYqaYA8bGuFgUloJlYDJsAVaClWFVWB3WBJ/zVawL68Xe4UScgbNwB7iCQ/EEXIDPxBfgy/EKvBqvx8/gV/H7eB/+mUAjGBLsCV4EHmEyIZMwi1BMKCPsIhwmnIXvUjfhNZFIZBKtiR7wXUwmZhPnEpcTNxP3E08S24kPif0kEkmfZE/yIUWR+KR8UjFpI2kv6QSpg9RNektWI5uQXcjB5BSyhFxELiPvIR8nd5CfkD9QNCmWFC9KFEVImUNZSdlJaaJcpnRTPlC1qNZUH2o8NZu6mFpOraOepd6hvlJTUzNT81SLUROrLVIrVzugdkHtvto7dW11O3Wueqq6Qn2F+m71k+q31F/RaDQrmj8thZZPW0GroZ2m3aO91WBoOGrwNIQaCzUqNeo1OjRe0Cl0SzqHPo1eSC+jH6JfpvdqUjStNLmafM0FmpWaRzRvaPZrMbSctaK08rSWa+3Ruqj1VJukbaUdpC3UXqq9Q/u09kMGxjBncBkCxhLGTsZZRrcOUcdah6eTrVOqs0+nTadPV1vXVTdRd7Zupe4x3S4mxrRi8pi5zJXMg8xO5vsxRmM4Y0Rjlo2pG9Mx5o3eWD1/PZFeid5+vet67/VZ+kH6Ofqr9Rv07xrgBnYGMQazDLYYnDXoHasz1nusYGzJ2INjfzVEDe0MYw3nGu4wbDXsNzI2CjGSGm00Om3Ua8w09jfONl5nfNy4x4Rh4msiNllncsLkGUuXxWHlsspZZ1h9poamoaYK0+2mbaYfzKzNEsyKzPab3TWnmrPNM8zXmbeY91mYWEyymGdRa/GrJcWSbZllucHyvOUbK2urJKtvrRqsnlrrWfOsC61rre/Y0Gz8bGbaVNlcsyXasm1zbDfbXrFD7dzssuwq7S7bo/bu9mL7zfbt4wjjPMdJxlWNu+Gg7sBxKHCodbjvyHSMcCxybHB8Md5ifMr41ePPj//s5OaU67TT6baztnOYc5Fzk/OfLnYuApdKl2sTaBOCJyyc0Djhpau9q8h1i+tNN4bbJLdv3VrcPrl7uMvc69x7PCw80jw2edxg67Cj2cvZFzwJngGeCz2bPd95uXvlex30+sPbwTvHe4/304nWE0UTd0586GPmw/fZ7tPly/JN893m2+Vn6sf3q/J74G/uL/Tf5f+EY8vJ5uzlvAhwCpAFHA54w/XizueeDMQCQwJLAtuCtIMSgiqC7gWbBWcG1wb3hbiFzA05GUoIDQ9dHXqDZ8QT8Gp4fWEeYfPDzoSrh8eFV4Q/iLCLkEU0TUInhU1aO+lOpGWkJLIhCkTxotZG3Y22jp4ZfTSGGBMdUxnzONY5dl7s+ThG3PS4PXGv4wPiV8bfTrBJUCS0JNITUxNrEt8kBSatSeqaPH7y/MmXkg2SxcmNKaSUxJRdKf1Tgqasn9Kd6pZanNo51Xrq7KkXpxlMy512bDp9On/6oTRCWlLanrSP/Ch+Fb8/nZe+Kb1PwBVsEDwX+gvXCXtEPqI1oicZPhlrMp5m+mSuzezJ8ssqy+oVc8UV4pfZodlbs9/kROXszhnITcrdn0fOS8s7ItGW5EjOzDCeMXtGu9ReWiztmuk1c/3MPlm4bJcckU+VN+brwI1+q8JG8Y3ifoFvQWXB21mJsw7N1potmd06x27OsjlPCoMLf5iLzxXMbZlnOm/xvPvzOfO3L0AWpC9oWWi+cOnC7kUhi6oXUxfnLP6lyKloTdFfS5KWNC01Wrpo6cNvQr6pLdYolhXf+Nb7263f4d+Jv2tbNmHZxmWfS4QlP5c6lZaVflwuWP7z987fl38/sCJjRdtK95VbVhFXSVZ1rvZbXb1Ga03hmodrJ62tX8daV7Lur/XT118scy3buoG6QbGhqzyivHGjxcZVGz9WZFVcrwyo3L/JcNOyTW82Czd3bPHfUrfVaGvp1vfbxNtubg/ZXl9lVVW2g7ijYMfjnYk7z//A/qFml8Gu0l2fdkt2d1XHVp+p8aip2WO4Z2UtWquo7dmbuvfKvsB9jXUOddv3M/eXHgAHFAee/Zj2Y+fB8IMth9iH6n6y/GnTYcbhknqkfk59X0NWQ1djcmP7kbAjLU3eTYePOh7d3WzaXHlM99jK49TjS48PnCg80X9SerL3VOaphy3TW26fnnz62pmYM21nw89eOBd87vR5zvkTF3wuNF/0unjkZ/bPDZfcL9W3urUe/sXtl8Nt7m31lz0uN17xvNLUPrH9eIdfx6mrgVfPXeNdu3Q98np7Z0LnzRupN7puCm8+vZV76+WvBb9+uL3oDuFOyV3Nu2X3DO9V/Wb72/4u965j9wPvtz6Ie3D7oeDh80fyRx+7lz6mPS57YvKk5qnL0+ae4J4rz6Y8634uff6ht/h3rd83vbB58dMf/n+09k3u634peznw5/JX+q92/+X6V0t/dP+913mvP7wpeav/tvod+93590nvn3yY9ZH0sfyT7aemz+Gf7wzkDQxI+TL+4FYAA8qjTQYAf+4GgJYMAAOeG6lTVOfDwYKozrSDCPwnrDpDDha4c6mDe/qYXri7uQHAgZ0AWEF9eioA0TQA4j0BOmHCSB0+yw2eO5WFCM8G25I/peelg39TVGfSr/we3QKlqisY3f4LBbODRVKx1KoAAAAEY0lDUAwNAAFuA+PvAAAAimVYSWZNTQAqAAAACAAEARoABQAAAAEAAAA+ARsABQAAAAEAAABGASgAAwAAAAEAAgAAh2kABAAAAAEAAABOAAAAAAAAAJAAAAABAAAAkAAAAAEAA5KGAAcAAAASAAAAeKACAAQAAAABAAAAgqADAAQAAAABAAAAqgAAAABBU0NJSQAAAFNjcmVlbnNob3RvPHfPAAAACXBIWXMAABYlAAAWJQFJUiTwAAAB1mlUWHRYTUw6Y29tLmFkb2JlLnhtcAAAAAAAPHg6eG1wbWV0YSB4bWxuczp4PSJhZG9iZTpuczptZXRhLyIgeDp4bXB0az0iWE1QIENvcmUgNi4wLjAiPgogICA8cmRmOlJERiB4bWxuczpyZGY9Imh0dHA6Ly93d3cudzMub3JnLzE5OTkvMDIvMjItcmRmLXN5bnRheC1ucyMiPgogICAgICA8cmRmOkRlc2NyaXB0aW9uIHJkZjphYm91dD0iIgogICAgICAgICAgICB4bWxuczpleGlmPSJodHRwOi8vbnMuYWRvYmUuY29tL2V4aWYvMS4wLyI+CiAgICAgICAgIDxleGlmOlBpeGVsWURpbWVuc2lvbj4xNzA8L2V4aWY6UGl4ZWxZRGltZW5zaW9uPgogICAgICAgICA8ZXhpZjpQaXhlbFhEaW1lbnNpb24+MTMwPC9leGlmOlBpeGVsWERpbWVuc2lvbj4KICAgICAgICAgPGV4aWY6VXNlckNvbW1lbnQ+U2NyZWVuc2hvdDwvZXhpZjpVc2VyQ29tbWVudD4KICAgICAgPC9yZGY6RGVzY3JpcHRpb24+CiAgIDwvcmRmOlJERj4KPC94OnhtcG1ldGE+CoU3S70AAAAcaURPVAAAAAIAAAAAAAAAVQAAACgAAABVAAAAVQAAFczo5YsdAAAVmElEQVR4AexdWXMcx5HOwWAwuO+bIgnKIHiIJnVsyNZh0xv75A0pYjdif6JiHeEHr73Sk6iwTftF4i5XPCGRFCFeAg/cNzAYAJtfdWd3dXX1MRcGMFHBYVVlZWVlZX6VVd0z3cjc+Ouf9ohTBv9paW9PkTVKcrGcPpTJhMZOHsnCUbEc1sMwQtJ87jx8Rt8/ekHD/d10bmyE+rraLIrFkxwzl27rkNSk+Se0Z6oFBDWVMsCjJpSgZGjSVkLYkVa2OKKmR1oH/e3b+zTY20lnTw7HSba2VWSzkMTk+Wd4flGpekBwZhU1TjJdc0IycwRHFWSIsZKiQYQGJZHTgi2tUNE9ij+u/eAAIUp7bBzOv0iOShviDFSp7Lj+RxEhzjpRbVVY7VGiQa8bGCqNpGpSydtC0hwPQURQM4WrQoc5tKReVSmAZAPDXr6TMjsFouKmKFL13MeCKpUgv7RoaZufDHb4geBbUeYUk9vBpHcwjbXT8QbRzhZl12d0tpqUU4NajZ48F1NJc256++EHAmaT8molzhAQY7bvcjTYbepEEzUUlqlha1mVa/VfSUBIEeGsenI/W3ptgGA62TSG3r7T1EG7uQ6TRdUbtlcoW1ixtlVKTA+E0qNBkm6HHgiYoL87qFJozrqTQ41MMNsFCJCG9SM5tojG7VU+M2zZxFRMc+Zhn4MvvPoggOx/CCD4RkoumU43e0g77iMUc+2040aGLEcCgKCWKR4ItQGAzKdiIHj4TblPy8Cl51UwRNK+arQDDNv5XsrsFgIg8OasTcK+82oMKYqxQDB0SyGuJJaKgOD43maWknRIx1yxIZKBJNFAV2gnk6Pdhhw1FtcUOdZZEZe4ury4cqzsEubvyMFI4pvky8yygRCrdNxsy2pLdmK82GRD4DTAtrYm/XazXrYyx8ix8/vUWJuWAgQfCb7wBL3KB4J1MG3cahTdyS+sbNDi6qY61MFXJ4e77dJLMJYpwIsGggZtq9MdZAJhaW1L6QZ5aBtj3TxZ5iAJdX2cEGsJczN19GTFyCgLCLEKe6NWXlhg5//4fJ6WOG9oaFAGVjmXTwx2qfrx/nbLQNrSdosaxcIPkkQE5gSzDgQX9Pq87z6ZUzwAKAyPzy768AdAPTXcEzFONFmXH+YS/cItOqVcGamB4AyAIVVJH7smZUSB6/eeOQBgxwMADYxoExBvMBA6W5qooyVX9kr0VrCxYkyjwtk/za3R09kVz/kKBLu7wTrzjQ1109gIHzSTEejZzxzPawgUHKBGiS1XRnogOCMEVKpVZWp6jiPBgh8BBAAxgBjtbaXhruawSoZzwwwOxQMDwgGsjNXtJpRW1gs0Pb9GyxvbtOc6XiIAcg8QzCvtoP3zOz9LDYZ0ToRS0dEhvQyWoqG0BCD4hoEqtUoAwdT0PGUiIoBEhkC7C5CO5hydGmhh1WyGstGCs9ANgxYx6ouFDZpeWFehXzk8xvFo9wGyS93tLfTu6dHgQBE1GS+iOUiOAHi5Mg4UENR2cP8nJxLoUUDKkmuRwQaIgfYc9bc3KsOZzjXrQeuiJkHXAf7LpS16vrjhr3gBgevwNMDoam9OBYaSnGgFuw/e8LxsFH9xZG66v1k02TBBPZl1va1a5esMgkU+G8BZcij0zgV6hHDLCgRcFn6dF2DobW3wVEsGQDBUouPUzDqt8lbghX4BAbYGbpctwI8A7hah87nlsZEeepPPDEiOw7ng7kKK6NGDdpe2cO47UW9zZKeUwXYW2B8YIEzx1QG2hJ2dHVpfX1fOLRQK1JzPU765WR0UO7u6godGFRlgEOcw6QFC0RuopyVDvS0+GGCwNIAA3+P5LQUCmDSNwze3+PsHdvrKKn8XwX2KPI9cYyM15nLUxB/IeXd8hLp4q3ChwDmS79CSnKj1c+Q4/6eX4Y+rtLh5lX/FrHrr4jCnINGsB7krr331vw9oY3NTgUApxmiVHM4TB3Z3d1MPf5yIwZGDQRCKDFrE6ObzY3eeaHFtkxaXNxIVPTXaS08XtmltqxiOBPpKZ0kAyMYG3+NYWqItBoIAUfTV85aWFurtbKV3GAzh5DglvRMhIehIkZkswwlDEgnQD30yN6/+t+PxBMdXGwgwksjEAfHRi0WamZ31HI52JN2Yer2np4d6+SMgCFxWcl/Uhb8rv0ffTk6p8dS4PHU2ozM+QKaNc2J0iIqZRtWmIgG37bLDmRAABqLW/Pw8bTJ4dR1FD52GciNHh3xTE73NQOjmM4OZHL2YavjB5PPrZQDBnasvwynVFQi6Mv/HZ4PpmQVaW3Pu56NNNyTq2P+ZGKL39fVRXy9fr7vbAfhQRn9Jm7xqp6enpapyaVe8TJHx+vr7KYdQLqsfuXsmEEAAsHNzc14f6avnNkBgm3t34pgVCKwBa+GsyYCisRXYxOkpbEpCFJhgG2HU8tKAgI5RA2hCyyn++dspmmXjwviegzSnQ2YUEMAPMPSzA1HWHaDkcV+E7+nnzwMrX40jYzCPAKKXZWH1Yq6hQyLTHj165J1hIMP8iJ66HsKTzWZpiJ+BuPSz0p+BgA2iE/RwWssBAnpmbvHWoA4JBhglbOuDMyMng1FnKKOMW8gPns7QwuKi6i1GQ46Utg4g4AMHmAnh+8WLF1YgiOPUONyxh6MLgGCLCFNTUypq6TqZZRsAhKeRgdDE28PlS2OmipXXAUqWsi9AqETbKAUfvVigu1PT3rYgRkOOVEodQBgYGPAii0QYAOHVq1cOELBtmHJhRPeDwyhWrhkRHj58SKu4ItB49bIAKg4I4Meh8dc/P6HmVu3/ID/Kzmos6B4xKEeEP4UWfy1WPsYPDcQ0AGGSgaAuuwwjo49u7DR1AAFbhZ5wosfWowCQAIQuvkQFEKCrnAke/PCDAoE5vq6blJOA0MpA+FWNgMDGUgDW526Woacthe4j1AoEGFyAkM07D4tmm9tome/hv5pfJtwzQBJFbTn62+jST9oBBPBJHRGhuM3fESTIhxysWNET+crKivqIPNl64vQQfWw5tobj/R1Kv+LmKv8M0j8gg79eKQCEWoIAE4RhW4feJAFCvSZ90MYtLL2iwvKruqrlAgG3RmuvR65zgPJdQ7Uf6BCOsDHziHY4QtQrMRD+WOtA4M2t7Y23vLJTUMHaoOnV16d9e2WGCkt4mmofVqRuYre8b0DAdtA8MGao8Po42pi4W/Xnj7PCJkeFeqWqAKG4x7dQM/FIBhDy/Se9eeLsGtfjdWvfLawffiCs7uaptaFIDbTjOZqPxX6ZS9kmAOGEuoSTdXCU81WSuyAONRA22e/blKOGbI5yfFmU41qmsOZd4ulIyDa1Uq7vCAjieDPfQ0SYfaybbF/LmRt/+WNchE5UZhsPgDS2UhMVKbPtXBPLNbbeWQeC0KMiwuvYfuiBAKft8KPjWX5sXJINCA0cEZp6jwvLUW5YAFvD1twTg7p/1Yojgk3VIyDYrBJPOwBA+C93a8CuVZ0UBYRcD7995ChZLVBcnaPi6qy1bT+IHBH2BwiYTH5oYj/mdCjH+McDAl82RsWWbFsvZduC3wweSq9VWend7Q3ann9aZamliXMjQpTrShHGMpx/sZ0AhgwfHLM5/pZP44QGr1t9hwGwt7VOxTV+jrLOKQyEmBVdTV0L2VbayrQEvi6Wr42rmrPS6jJVvpaOqrt0mWMSMIWv3Dy7t00txSWvO85Vab/0we83zr+Z7ukpb4CEQhgIvKxZp5onAKHAQFCDwQLiKAxeYr004Ih49/cKPNNSgCIAkVwMlVQXPsmtQECjgwZhC+V3H/5E3z16Tv/xL/8UaquEYAGCiOOpOf+EUFauwr1lcoUGBgKDoaLkAsaTEVUXekIugKoqEFk5G9Aa+QZcKCJgItAxJv3+yjX1u8y33jxG507ZnpGI6RzT5AIBHMC0mSqLDlEgwChVAYKprlkXxws9qi70EvO0wBE+PS8HCIgGkz9OKyDgl1L//pt3ZGYV5wlAYPkcqm0QSTMyJh6Vch0D1NjRH9Xs0MUxwhVVF3qJuTgmKQIInzVn3Wwr3tnz8SCN227kuKWs30lU/Jgn5mAk/JQPfxtiZmHFAwGAgA/+TsTEiUGjRwlV178HGwhJ8xHHC19UXegl5uL4WgBlj68YtrQvmaIOi3/5n0l6yUBAOz4CADOfOD5I428kLCyxk56zTKTMt3+WG0qoWVa/jaa6Jv8HQ0alxvb+5IgQ1Xm/6AIcGS+yrmKCs5phWOGLyXHvoJDiu4U7PzxToyMimM5HfaCng86cGFLPVXpqoqBMH2F/i0+DQOBAhnkEkqVToD2mcuiBEDM31SSOFr6outC1PC0QRDTOBzOLKzS3tOYB4uNL49Y/H4RhXCRI9+jcdTgD4Q/cTfO+6XizDpEWmm3wJCBk2w/4XUZxnJgxsg7LJ0cC/JQdj989ePBAOROh/jk/ioc0MjKinrHs6+mk7a1NGunK0+Z68J3POCPgTwchEpw/NUpnToZ/COxgQP2v5Kb9rwwgWKKGO5rpeLMOtievlml1c5sunj9DBx4ISVaMBIZnELVoisUi4Umply9fJkkMtA8NDvBLwpqoL1/06H+/8UBFhX+7/LZH0wu2Bam3R5VDQABKwyna+WFebJHRiHwys0LP+aVUF89PUFd/tR8GtWlTPxoerHn69Kl67rISLS79/AItzkzTcGeOZhdX1efsmN12NiDE+UP0Sj4jCKfK4wGRNOBjjgYAQZYfMsW7Dc6dP+9JB/x0+Jh1j/GQFGZmZuj777+vqrYTp45TT66ggNDfbXu/JBYhhvQtadajFAoCwbL3R3WMowcB4YMH28JzfjsZgIAngwGE9nb7hOLk16sNoX1oKLwv6/rgSeo7d+6oZy11erXK5yfGqTe/rc4RNpl+MHbAoANBL5t9k+8jmD1i6kEA+IyLq1v0bBZng6J65FwBgQ2Gh01HR0dpcHDQu/EivdJGhCtffkmvePXBARcvXqRz586JiKrlAMCtW7eUc3Gou3DhgnoE3xyg1iCQ8fp7u+nssS4rGKKA4IHADxYiTuVaRDDOBlw1KIGOUvEjUXgEvC7v8ctF9aArjKQDQNUZCJLjkXb18CoLhiQBQlx+k50DB+EUjbecIMpcvnyZ8LKLqH6it7SnqX/22WeKDbpinOHhYfroo4+kq5fjiet79+559VoW+ro7aXwQL+Zykg8AoSCXRxnNXHgcOmyhAUEa9dwP6zoV5TgAoB0gWFjdoKe8HchWEAUEHFDb2tqol19S0dbqfxGVBIgvr1xR7z1AZIGT8HmLt5vTExORQBAApM0RDa7wOACbjIH8Vx9/rF6qgbki7ScInBGJcGbobnSeIhdaMBcAsL+AFP44fnNzDyiJQGCxEecGERgcOFxDRMBraZ7z20vFYXre2dmpIgHeG5DkeLP9BTvpq6++CjgIQBg/fTo1EERjAYatjjFw+AMAEBFwTvjggw+ElZ49e0ZPntTnF8hvT5ygpr0tTxezINs18qgy+iREBMUSvtvIZCcUKTiAKTH9xFcLeIupWlW8ghEdhtmg2BIkiaPNutBt+Z3bt2nyu+88B3304YclA8omV4CB/BbGmJxUumNbOHv2LPXz9oN+SHjD2o0bN5xKDf7HOeq9995TN52++OKLwIvBYMMTzh+iC4/MCiodVSRwgAC/edHBpaNjCiCAC+YwkoMEgxhffbG4QTOrzoFxhA2qQADZkFVuLkNKf6P+kl+Zg/SKo4eU1WyYH+EeZUSsQX7Tiop+TD975ozqAyOiXXK8TW2AgSt15HNMu893CmuVAIJPPvnEE487kZ9//rlXR+H9i2f5jWELPg2KuUkVXYfDzF5kAM39YJLpgCBSq5BPTjv3EbCy8Fq8sgEgjo/Jb/NB8jZfymHCOIdIjrICQUz+IUcWpZ82ZxhVgciloY4XbJV6x1ATGVs0QQDm69evq4/eEXcgT3bxe58CCV53QMwTV+DF/J0yQOCDQi2GwLePAUG1qcysbtPWToaOjwxQQwv/cYuQI3lcVtKjixrC59VdPqlb8v/83e9CVIAgDRDOcFQYHx8PRASlljssjNfE7028evVqaIxqEGwgsEUDGevXl06HvpsQAIDHB4GlzO37HhGg1PzGrjog2oHAJgZcxfGwuA4Msw6BSMLv1LhOdPv2HcIZwumOjmBLjgaIFv/62986/UQe5wIEIc3xm1fv378v1arlpYIAA//ynQu0a3lARgGA2wO5HiFcresCBIydaeXX5zbz32aCAyUJAMy60MvI79y9y4C4rSSmAQHeyvaL99939MJ4kkJAy6iXbN1l+dVM5YAA4w/299Gp3ibP4aJTAABMlDoWm5qdO8f6AgFbQ1wSxwtPVF3oMTkAgZO/Dga9DABM8P0H9Wq+GDle5GFg4C2seJFntVK5IMD4uHo42eW8bNRzNtO9Ms9JYO3RmIKpItUNCNTCfw1tHyKC7jg1a3bgLN8TkEgEMMQeWh07WSME7h3I7wmEDTkciss9vP8Zh7s0qRIQQD5ufZ+QP2dtdboGCnTQeFCtLxD2MSLYACHAKDf/5ptvYMNQAgjwQYo74EnHSkEgcn4x4f+8XVa95ODRy9JH8voBoZFfVd9h/05dlNv/HHEyxZnFPTZeu3bNquKnn36qVqg0xoGhWiDAWL88M+o5W5wuuehi1oVePyBAg54x0cO7TBMC3CF7mtD2PzeA4QJA9MCPTqK2Bv0mEPhtYKgmCAJbA48XcLixDYj+el5XIOw1dxHhnFCrhJMQTvuSIuuuw6U9Zf6Uzwj4vsOWkpyc1G6TGUfTD4vgCwBBOvK8bIsLFqorEJR+vD3sZfOi6v7m4nAZNaoudCPHVQO+jIpKUc7GATJNxIiSa6O/dXaC2ne1H7uyrjan2/qCVn8gsBIqMuS7vMDrrs+q1GXi5lZj1oWvlBxfoH399dexXWxgMDvYtg2TJ6nu/IzN/ZErABuRbC24cjoQQFA6c1TYy/EB8hCl5pZW+vu1m4kax4GhGiCAApdtt5gTNXMZDhQQ0ip9wPgeL+3xt5rR24OoawNDtUCAL53GQl86ycgp8iMgpDBSEgvfC7l2K93P03QwVAsEUG/85DHqa9Leepuks9l+BATTIuXVnyxnIq8eTIkAA242mb8pMPnS1vHMQ/Nm5W9jOzhnhLQzP4B8hUyebtyvz8uwTg730VBHriSraBfUXr8jIHimqKywWMzT/R/3FwzOj1e3K1JcQHEEhIrMGOz8w8wmzS/6ryIOtla3hgdd2vdWKxZ6BISKTRgWkMs3073pZZqdXww3VpGCB1zOjHZbH3ApdZgjIJRqsZT8AMNCIUeT9x+m7FEaWy8/2HLuWE9lIOCrBElSKmlrcG5YBe9N4a7UUQpboBZnBnUmyMY90BLWw0rRfCbe+38AAAD//6tUvUAAABwtSURBVO1dB7gUVZY+1f0yjycoCKgEAyOgmMNIEsWEBAM6q6izY0TdMezsNzrGMaxp/VZHXSe4s6siIOAM6rrqt4u4Y8KMIibMoGLEQHqpX/f+/711q25VV9Xr7tfP2AXv1b23zj331Dn/Pffc0P2cFx6+OycFXDlFFU3qOE4BHH58JJ+szUivvpvJ0mUvd+nl+/frJ/2baqUm19olPl5ly160HK3qFA6EaBCQeQUI1EL89UVblaxtbpdPPv0snijiSb9N+8rgfhuLNH8V8bQLRRUgdEF5Zaha19BTPlrTKjW19bL6yzXipFLy0UcfKc4DBgyQXDYr2Y6MbDWwv9RkW6Vl/doytBrBolggJA0HEexLLHLgUUqs+gOrpvXNlyqfQjxOMUrudGjI+VJ9A+qugIFKzle5Z8aSbaA4xICATL9jQKjEGTRKPhCMqXgv7UoCgoFZbLCoBYoPDksTKblWJeCMAEIpJgj1/jAQjPFta8QCgUTf7NBgi/VjTEeZJwIYUE2AMmT0KM2FgRBFw7LY6WMFCHEq667ygImBAvU/r7FCDWsqFkqfAASyKsU3GREq99I04AIiDggFeAG73S4DwTD7NuIF0/aP8q76ngZDuBsWalSjNxdSJsuI3E/bKRg51iPYdExXhoqwRsqYD1vcjQTCxWEgxJi1JMEqQChJbWWuFLZ4BQhlVvD3hd2PHgiffSG5z7+SHNbdc1+vE1nfLE5Lm0gmg3X3PO18X8wakNNJwYFXVUmurkakR704GzWK07tJnD69RPpiQ4lX3qtqpx8u/taHhrIFjDTwux9KbuXHkv3wU3EyHVoRP9Lfuaq0pDbfVBxsMjlbbq4Ao1WRMPpbAV8CVdEajY0RymZ8ioSe37H8PZG33hf5gfT0ojXdWQV6jm0GSnrbIfAUm1jU8eaOf2JVLzCZAISwYyqQo0WW+2S1ZJe9KQIPULmK0MCgAZIaOVScfn0SK333gbChRbJLXpPcGysSX6TyMFkDzk+GSGqXESINdZGE3Q6ErgwLuTdXSO7plyXX1h4pfKWwOA04NdXi7LmDpIYOLq5ikdRlHRqyi1+U3OvvFSlChbwQDaSGbSmpUTsXQloSTVmAkNvQLLm/PSe5j1eXJESlUmEacPr3kdT43cVpqC+sQhFUCUAglwICRqwBdCx6WmTN+iKarZCWrIGmHlI1YS8RrEWU84oFgt1IbMwAEGQXLpbcuhabvJLuZg04jfWS3n90WcHgLFnkf67BWqtQr6IBwGS+Z+BwkH3g8Yon6Gajx7KHZ0gfPK4swwStCyAssKzsHyKN9QKuZNkHHqvEBLFW+mYeMGYgGLp6RQCBW9Z6dpq07VyZHXRV9eWrX47ZRCQQAAVXSstRWHJznSD72AtWSSX5bWsgNXbXLq0zxAAh4bW4YrhgUWWxKEFF38Yjp7Za0ocfoFcg/cAuUZRwNw/FCIl1Jfv4C5Vl42QVfWtPU9isSo3ZNdh+DCjCIGClgoGgNpDufyzYUIm5KEEMKzMwmXzU3dQvhDZcv9i6hj7Mh/lC2jf1i6EtlHdYpvTk8dioMjuXaNk0HiKMKi4YCB0PPdWlXUTTeBYf9DRpymfSRlG8p/DhUF6mjGlDx/r2FUVrP2c6ri6fRdW36U3a5mPkKlVW8mJdw9t+J5Zp/g5kMynW6PxysGuZ3n+URQhuppFgaTAHmsKAwPME9z1qVS48aeTgy9KE6hO/uGfhtswzclNKxYyFEOCnhHmnkUjDZ3Z9U4/lNq1WGwqti7Ssyztb5Mknw5Onh/Q/HxCsardFmbtDVtNOWC79tpQHP/in35FS5l9RZakp+4izKU8+kbN/0xmv1HtgRo+CgNDx+BKRN1YaXgXfKYpRKu8daDXj3jtyyKvOrQVOwyhpJ4UfR6qgBd7T1AYupSxTD7mse7iFPabKpaPKCBxbOeH2M2hfGRV3TpNTbIt3q56p012yGjnNe1EvlKsDd+MrScN3r6I+cKcWNGhZy7/sd/VKsXWdHruLlzV4MAVa2/q3KnOTnQMBx8s6Zt3PbmF4FXQntQaBfsk2WL0t2yHtHTlpz2YACBgFUqZqayXb2qqwXwXDVqeqpDrtSE0qLTVpqASG4stQWe2qvlYclUCwkIa0VWkc+2IZFGcuykAF86cNwGvD0TgCkfgjFQFXi+NiVLiqhfYpc3fJWu3KSrkpP9/ftKX0ARl5sUPUQC6+V7UBA2QLGz6cZ90cO8dxU/xjbyGzBf0wK2iCToFQyroBWRsQtLsAaIERWvAlELX4QoitJx4km+28s/To20eqGxok294u61d/Lh8+t0RWPvKorF2+XGrTVdpIeH32BhoxV18ve156serVfGn26MXn/EbqoLBaAIGGtXu36WVUdkumXbY4ZIpsNnq0+owGAfb+wkWyauFDUHhKgS+bcxTYulNW1RbkpY4yAHYr3qsVxtj1H8+Wxs0HKGPzvXie49UbbhL5+us8r8V35xUJBJSnxpl1hRAK8My1O6vjwnOXpFMgZLGzmFuhv9VDV+78tzaAoPfjJfGyzTB0Kwy1y+mnydYT9k1mAEmXzp0nr8+ZK/UAQw28A4eN1gywjFPAU2bNDNS/57BpUg/F9qiuAhDSyiMYBRlv0AI51sOzDT/pBNlm0sFe/Vfn3SVvz52reh57aYZegzJ3k6wLDp0mtWinBvw5RLXB+xCgO8w4RbadPMmTi4kXrr9BVi9eLHU4AU2vYAPcEJr3NHneaVdn8GaS3m9Pu9hLlwyEzMz7ijptTEF8A2RkQ3uHdPRokHGXXyIbb7WVJ1BniZWLn5Rnr/+dVAFEHDPV+I59+Gl3zg5UnT/1MOkJZTVUVysF0ytQQbYczfBE69DDhp98YkDhy+bOlzfmzFHeh46XPTTb2Ch7d5Osc6YcIg0uWLMAHT3PwP0nyKizzgy80yvz5su7kK0e70UghOMYQ2yA4HZqUyxwb1L186l+HgRBGivnPkv2CCXMFow7bmUvhPLXw5CjfnuRbLH7br5gbmrNJ5/IqhdfkvpevaT/iGFS27NngObjl5bJI+dfiLghpcd2AOqoeXcGaKjcpqpqaayp8YYHGwg07vr2jKxtb5PtTjpRhk/F+OleL945V16ffafUgj8/F9gKrzHmkou7TdbbD56CtnSAypigadi2MvFfrhYHHsJcK59YLM9cc630wDvVw6Aq/oFsnB0Zwxta854mb9/TU/Z2Zw8AgbK7ZXybEGnuKyUCIffaO5J98qVQtfgsmyIQGJAxHmAv3HTf8XmI/2DpUll8082y7v0P4PK0oGmM/7uhx4442HfdbOmRSy6Tz55fIu18GxziPHr+PBZ71+zJUwGEGumJZVYdJ6QDHoHD03q437VtAMLJJ8kICwgvzJ4jr8yaA09ShcAtKwP3myCjzz7L481EOWW95cCJghOIKrapQ3w09aYb0Qk28tpb/fY78tCvz5V6gJceLmlYYKUkIKT2wjnHEVsr3kkbiCToFAjF7jISCAQBx9kN8ARroPwDbrpBem85BE/0tfbTT2XB6b+U9IYNUoeewCif42U7egjjiQmXXooe6S+VfvDkk/LEFVcrGsYI00NAmAUgbFQAENa0tsn2pwSBsARAeHnWbDX74HRx8u9vlo23HOJKKpIoK95xwmXFyXrjfgcACPDcdfVy2A3XyyZb+0Nl85dfygNn/Uqcr75CvKNBUItZBv1AlDegkIlAGDZEUqP1GccuA6HjQRw8+ehzTzGdJfzYoEPWwRWnNtscykXka10LzjhLNrz9dsCVc12AAGqFF9lkl51l70t+69VoXbNG7jv2OMFwKtkedWUHwtI7ZqGHijQNGSKH/eH3XrtMLDjjbMj6VtlkvXb8BDVNnXrpb2Xo3uO8tjrgOR/89TnS8s67AEFNp0OCVzEpMaCvpCeOAQW7Z/LVqUfo+MvCok4gmWGBwRld8RaTJsnu6IXmal27VmYf8XfSVFsjjQr11QiE9FO6fjXPRzbd1KjGNQyNUFwK3zf5JZ5h7QHDx9Hz5xp26t5Vj/DCzDuUcYYdfqjsNWOGx9uXtdaVlUGbfpwoK3p2G96/HbJOD8l62ZhxMv74X8i4E0/w2mFi0dVXy8ePPiEb1dQCBMkBYqBiUoYnmI7YP4nCe9YpELJYSCrm8wkEQjt+1LAAjzDs738u20873GtwFYK/ReeeJxsBCES+GRpIYFbY6BnopjlccK6fQ3TNwKoZ4zyBcFRIuV0BwvOIDwgE2ne3GSfJjtOmJcjK6alGggI85IuStQOyboCsbRFAmHvhRXLU5ZepwNQ09AyGp2W334HOUSs9EfBypsBYh0OmiztDWtSdn4dIHRucksYxsIAQblK7k+xt9xb8qWTW0B7BjdLbWmWXf/qVbDV+b6/9l++9V5b+6c8AAnqZivL1GMg5MutyiOBqG4FgHBqnWVwQIrja6mpLAEJWBYtrsHoZjhE0EGaqYGmfC86TbcaPz5O1F2TtAVnrrPGaoKXBo2XV8VFLHYexoPfymFuJB//5Sln12GPQSZ30hJdswGyBq6VR6wZWtU6TXIRL/eKQTulIoIAQ9V3MsAMfS8d/3sNEQVcQCDpQ3P3cc2TIGJy2da8X598lr9w20wKCXg3kYyqX5scKtAKFBwSouzXjAqEeQJgXVC49Qi94l0b0AO1h/FkDeXLRhlPYOCAsmTmTmpAJF18oW40da0QVI6sPBF9WglbJihVh7pkEZS0OCC2Igf464zSpXrsOHqEWswV6BO4x6PfwBCohkT7hUK8WjZ10RR5nN0AoxiOwEbpK/lDxnLePwEreiKn+wsbKZ5+TRy6+RHoB/VwJpOGIfH3B1aJhDgNG0YyL2e9YRo/QXl8XCYQmuNOe6Ln1yqUWBwQzNOxx+qky8lC/BxlZe0NWGqcOU0yucPIiCCiT2SzS/svIqkHbiplBnEfIYsaRgqzmWvnMs/LoJZdKEzyPmjGkETuxR3dheDAeoTMAGBmSgVBCjEAgMFhkDxx82CGy6/HHm7awn7Ba5h9zHIIiN0aAAblqxsvbVKLLZS8DgPUjbAThXwtWKDNcRwh5hDsmYR0BhmpkzOHyI0fiX+0ggpECZtTQgPH5RYzPbGe7nx0pe1pBHGW9C7I2oZeSt9mc0rIyFuIGlgvasKwIbBkjHBMxNCyePVs2fPGl7HfGL8nKu5644Qb5cOHDqq2GGiytO/RA8VNHr2JMwsQIZQFCKbMG9mau7XP6WI+Vs/2vviog6qzpx0rqq6+VK+fGEpeETQ9jtF03cKDsdMrJyl0TDVnweeqKq6S1Dbug+GDH9BAQbp04GUCo1j2JO4mqF2lwkS+DV+51rMUUjTHCdtaCEtcRXsT0EdsZ0mf7kTLp2msCss6GrI4rax16KT0CeTI+4FS3HrLuGCNrO9Y8jg0B4e3FT8k9F1yo+ByJdYTNt9/eay/T3Cz3Yn0l9cUXiBMYNHL3tQtBoztrKAQIpEn0CMWuI7AXckmXwd06TB/XoWdMvvXP0qOP/zn/VcuWyf9g5lCHjRSOhRoI3KBCLIC6u546Q4ZNmewp6LOXX5G/nX+BdCB4yDYiAJsXXFm85aCJ0gOAokvVy7EMtDio0Gj0DPQmWOXEzw4zTs4DwrI7ZquelwEYpt12mzRixc9cQVl1DyVPJSvAvutpUbKeD1nhjbDmcUxo8euPUzFm44NBwJP0xBrLkbf8QaowpJlr1Usv4V0vkkaAQM+q9HBU0gxiAD4neZAfn5k24oCRCIRSVhbpEQiGDUr5bbL1UUfJjtOPMnKo+7L77pOnb/4jhoWc8BSB8QhDJx4oY7kB4w4XJH7mxn+TFdgqVlNKLiiFgMDVOm7k1GF4qAG4qDRzyIVsCIc27FxuyLTJTgCZ7RHUEjO8QjXqc7o6DHLufMz0SFmrISvnOIQWV0HjZV2oAt4shrHwKiiXmGshI8FPPW0D7zQKsYl9PfOnf5cV/32/GiK4pmBWF4uNF5xtB4szaiebtZodBAqsTCIQStlr0FMr9m4dNDbDGPtff530GjzIalakdd06+eD55+Uj/Jmb2qYmGbTH7tJv2LAAzVfvrZD/PfNsqYI5CS4ODUdj29i+Fl53naQRvVO5PLHE3pbiti1BAcK1K1bI58vflBYchtkZ2702ELjp9BqAQE9CA2fgig/83fWdyjoYsm4aK6sOmrMYGsIzHG461UNOtpehp4Lr2PeqK2SzHXbwXomrjA+ccabksCHH/QZuxWtwF7eu4Px0pDjDt0o0vtcoEolAUN99VORZRbpO4xXUOQCMz9WbbyETrrlSarHFW+j12euvyxOXXynO+nXohzwwgpAR29BHzJ1TKAtFt/zue2Tpf9yKTausAoK96bT0znnyJs491GGXD/hRK5s1gwbKfleXKCvArWTNYTsbB27Css6ZfAiGMT3200VzYy7Vp69ahq/CuoO5Pn/jDXnsnPOkASBgrFCNOjr2MRSd31OTx0quT+/OCV2KZCCAqJTzCPQKnF3rk0EZNYtIbdJHxl54fmADKk5KbsU+fd31UoMew51BGomHRjoQiR8y+464apHlBMKyW29X4Nzp1OABEO77v8UDMJhtMKZgG4xT0pB1TDGy/qsrK4ymZOVsAqANy8qDKSo2quJwqGMNrkJuceCBsuc/nBaQ/1Vsj69ccLeSTS0wgTM9QyGX+rY2d1UxLiYI80nchiZxKSeU+JJmiOC6fAuCRkbZbXDXA8aMkqEHT5RNhw8PyyKfvvqavPvQQ/LBov9TZwR4bo8mostvw6JSFucRDpp5a169pII37/kveRVBIBUyEhH+1tYJpeV3/UUdAOHxMcYVnA1wStjSgVVMlA0YXYisD2PcRy/nYRDKisCEu6/ZHj3yZH1g2s8wLOBcJugNuHk4pRnD1pjLLpN+O470XiUHHs/85gJpXblSeQRCoFAgyGAcedtnd8WrbEAo5cwiJTBDBAFBMHDezfN5dNEZKooHL/r2ldreG0nr12ukDdOmXHMLXppjKI+o6aDKrO8zQOOmFA/A8tAL+ZmlaCrVXHTN6nQyDMm6dKk8DAoR4KXwD3fuXzD44hEwHnqpUR5Bc9CLYroNrkpmMJvJ4nkDZK2BrG2QtVXJ2qyCTE7x+MMDsOjo6mpHzKIP2urDsiykHNUANtcHqiEXL5C5syVsqGFWRI/Ei48VX8QSZt+BILDfUxHG/RqzkzjbDFJPywYEfgtqKaeYKQXBYIYJ1dsIAioXP3qt3iXCG3IuzwCPxmMUrw1Ih+3yUWCy6oMX+fPHvkjPHxUsghdtk1LBIGXBAViXIzlTuWyHRmQdXmoGg7YYnBo5GfMoE7ExEGqeGmTs3ZTZGMq8s155ZD0tIWdHPBdpaHVbJp7SIODMhYajByS/atDzrsCNu5GRdeMunmJOTZ/onmImvzjKYHmnQwPJS/1cA+saxfBOJXNjyfRk5lnOF6Rh2JP5Q1Awr17cVQABRWruRVBhSmmolw8Fvy4V6nJRvNiWfZE/vQXvpOVF+bSs3AXVhtJ5V1ZkyJPkSla3DVU7JKvhRb6mDSMRD5vwwz6GNzuGbkFTE2z2h3cMD97jL3AYOsg9kELO0I6+xVdxnxQEhFJmD3bLRhYak5d+eZNSRfilTabNQcP4PcCub9Lmng8EzcHw4Z0K5WUUr8pUiW6HSUNv+BYjq32CyNRnW7xM3vA3sjBvntm0pszQUw+8TF5l8n65tXBzJo/DN7f28ijKCwSw7epnH41k5kVNPuqe9NKF1A/zNPyi6ppnrGOnmTf05s6y8BWuYz8P1yuGlnyS6H3p3BbRWG5Qf0lN2MMTQbUfFsJ7aicwYAa/Osd+GEyX89PQQc6VXHEaiLCsW+RMwtE09blHwxFDRQS5eWrfCwYCK1W+H8FW3TeVLsCSJPnJIHFG7xgQqlAQsFJRQJDKN6YEFF3ODIeBaJNHl3pt8zGO8juH7oPj/v4GVrhW0jBDwBQHBApb+Q4lzwblSIQNFDZgHDy8tllhLNcNBnpFdoKPw23Yz026aCCwYrG7kqaxyj2ogSgDFQ2EbbHLuBeHhPyawdaScyUBgSwr37OYrNjw0yijh2lMPmjSYM7QqHv/TcSZiDMHAZJAJkCuM1GSFDFrCHOsfPNqWCPx+SjVx1PrJ0FzBnOkyOEEUmriqLxvXtUBYj695oq1mhhhSvYIinHlu5i1fov8HWOLAJegKYM5wbmM1H4/lVwvbuu73HBjSlH6v1ye8QAwjXYNCOTyQ/129pDulcIKsaDRbAH3JHZ+836KLOkJ0vvu4YLAbkQjIYmngoohCIGl60CgcD+Uv9cQ0Hkg42pcK9tWf2Q6XNUoP0QcU6yofBZ+ShgT7I3vR6r3D7EEWMLvR/OM9giKs8u+LEAwwnwvZxOWns17uA7Wz3qpAoAQyc9j4HlyUxJtOFsCzdDh7GDUjmp30tTNu+cBIQwAV37F0heUqbICgYJxneF79TedQkrJU25eQSdg8PTrJVwOrslDlg9lFa1d08FnHGSP7cUZOtAd/+2ntnD5Rs8LDF2ghANKciw7EJRo36e/8lbMOqyn95D5mM2zT7jArRNR1WMbYuNg2Ti1y3B8iViNRxI2on5QAAg4aOj/7v6DL1/3AcEV+3vxdx9LAoJnFyRClvUe+YrWRS5dBLldpIyCXURn5Db4Ot2NVVX7lJEvruHfGQg0d9s7RIGpezyCpww3we9iWv7ed+8vwfpaDUtcZN42JasaI9lsXJowKUhYxJNFXCbml2s7fXu7HMBH/Q/xs7MWP3AI4DKc96QJ80S+W4FgI1kJgWNvuXdXSe79jyVXyN+GLpuhPBV8iwnXYpbh8C2h4vBvQ8MDpPG3oXM4G2lApE4ruQb3Ty7Fix82ejjv1VQ8Qxy7Ewh5IPAksRLwFPxr8VyLyOGvxOXWb3D/Wjy/JwfS/RCAgHN3Dgys/1p8gzhYB9B/Lb43ej5cv4UPbXfzm+9vdGXKTN6/6+r4bfHRT/0ynw+fRPBCUbd5hIKA4L9PZKocPCIZxxQqXXrKN0SW4lRS9yatd1/7bspUcu8ulbqFaf08id0czOQKgE4QFCWY8xtCTf0/0Kb/3E75PLyUm/jOAuEbA4GnEV9hxiim9/CJdk6ucUwdzwB+DZ8L7KOKNZFy1XwYruNWdW8BIJDcNMV03OUHgoZLFGWQU9jZOs8/9FePQn0BdhQPt6wrxulK3QSRuv4orBGXY1ilHhCUtozKQla0pNFPYH6V8O+KBGXmuZ3XXF3eMXJZTeikZuSy8TNGQk1keObVVgV8GgCCIYsCRFcN2dX6Rray32MU7qtUtxgNhCRpwEH9t+4kN2Ve2vDgA5jEs6CXMATxd1SNvSw2Osnfnn9S1VSJ7REMswoQlL2MOrSylBYxNJg7S1U6QBbIhL2ByWswkNS1oAJHoCoynTAPk9tgcKuGowy7ShAKkKQQIJSjN5eDh/0iZUuX6BH8agYcIYmUcbWFldKNsYEGbTPzzNQz+SIBYKoH7rZM5Kdb9Eh0U4HykoDwnTWq96ZFJHyLBiqFVOd7AmUno2jrHqhtVA+jK0bxd1XNM4xmouuEGBactWSyMGXkMGzy8qV4hB8UEKgZW2FGU3n3sIKtfICHzczv/Ubx5h4YHooCgsU/T0YU4LGmMPJpIhePyKiU/u0V5uT/AWsHHHEhkInDAAAAAElFTkSuQmCC" alt="리워드 CLICK 버튼" style="width:116px;height:176px;object-fit:cover;border-radius:10px;display:block;box-shadow:0 4px 14px rgba(26,35,50,.12);">
      <figcaption style="margin-top:8px;font-size:.82rem;color:var(--text-mid);font-weight:600;">② CLICK 버튼</figcaption>
    </figure>
  </div>

  <div class="note">
    ⚠️ <span><strong>연결 URL 필수:</strong> 리워드 등록 시 연결 URL이 비어 있으면 CLICK 버튼이 노출되지 않습니다. 라이브콘솔에서 반드시 설정하세요.</span>
  </div>
</div>

<!-- Payload -->
<div class="section">
  <div class="section-title">이벤트 데이터</div>
  <p class="section-sub"><code>sauceflexMoveReward</code> 수신 시 <code>jsonData.params</code>에 아래 필드가 전달됩니다.</p>

  <div class="table-scroll">
  <table class="param-table">
    <thead>
      <tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr>
    </thead>
    <tbody>
      <tr>
        <td>linkUrl</td>
        <td>String</td>
        <td><span class="badge-req">필수</span></td>
        <td>라이브콘솔에서 설정한 리워드 연결 URL</td>
      </tr>
      <tr>
        <td>broadcastIdx</td>
        <td>String</td>
        <td><span class="badge-req">필수</span></td>
        <td>이벤트가 발생한 라이브 ID</td>
      </tr>
    </tbody>
  </table>
  </div>
</div>

<div class="divider"></div>

<!-- 구현 시나리오 -->
<div class="section">
  <div class="section-title">처리 시나리오</div>
  <p class="section-sub">리워드 클릭 시 로그인 상태에 따라 처리 방식이 달라집니다. 두 경우를 모두 처리해야 합니다.</p>

  <div class="scenario-cards">
    <div class="scenario-card">
      <div class="sc-header login">✅ 로그인 상태</div>
      <div class="sc-body">
        <strong>자사몰 리워드 API를 호출</strong>하여 포인트·쿠폰 등을 즉시 지급합니다. 회원 식별값을 API에 함께 전달하세요.
      </div>
    </div>
    <div class="scenario-card">
      <div class="sc-header guest">⚠️ 로그인 하지 않은 상태</div>
      <div class="sc-body">
        <code>linkUrl</code>로 이동시킵니다. 로그인 후 리워드를 수령하도록 안내하는 페이지로 연결하는 것을 권장합니다.
      </div>
    </div>
  </div>
</div>

<!-- 구현 코드 -->
<div class="section">
  <div class="section-title">구현 예시</div>
  <p class="section-sub">로그인 여부를 확인하여 분기 처리하는 패턴입니다. <code>YOUR_REWARD_API</code>와 <code>memberData</code>는 자사몰 환경에 맞게 교체하세요.</p>

  <input type="radio" id="renv-web" name="renv1" checked style="display:none">
  <input type="radio" id="renv-aos" name="renv1" style="display:none">
  <input type="radio" id="renv-ios" name="renv1" style="display:none">
  <div class="env-tab-nav">
    <label class="env-tab-label is-active" for="renv-web" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">웹</label>
    <label class="env-tab-label" for="renv-aos" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">Android</label>
    <label class="env-tab-label" for="renv-ios" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">iOS</label>
  </div>

  <!-- 웹 패널 -->
  <div class="env-panel" id="rpanel-web" style="display:block;">
    <div class="code-block" style="margin-bottom:0;">
      <div class="code-header">
        <span class="code-lang">JavaScript — 기본 패턴</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="k">case</span> <span class="s">'sauceflexMoveReward'</span>: {
  <span class="k">const</span> { linkUrl, broadcastIdx } = jsonData.params

  <span class="c">// 로그인 상태이면 자사몰 리워드 API 호출</span>
  <span class="k">if</span> (isLogin && memberData) {
    <span class="fn">fetch</span>(<span class="s">\`<span class="v">${YOUR_REWARD_API}</span>/<span class="v">${memberData}</span>\`</span>, {
      method: <span class="s">'POST'</span>,
      headers: { <span class="s">'Content-Type'</span>: <span class="s">'application/json'</span> },
      body: JSON.<span class="fn">stringify</span>({ broadcastIdx })
    })
      .<span class="fn">then</span>((res) => res.<span class="fn">json</span>())
      .<span class="fn">then</span>((res) => {
        <span class="k">if</span> (res.success) {
          window.<span class="fn">alert</span>(<span class="s">'리워드 포인트가 지급되었습니다.'</span>)
        } <span class="k">else</span> {
          window.<span class="fn">alert</span>(<span class="s">'리워드 포인트가 모두 소진되었습니다.'</span>)
        }
      })
      .<span class="fn">catch</span>(() => window.<span class="fn">alert</span>(<span class="s">'리워드 지급 중 오류가 발생했습니다.'</span>))
  } <span class="k">else</span> {
    <span class="c">// 게스트 모드이면 연결 URL(로그인 안내 페이지 등)로 이동</span>
    location.href = linkUrl
  }
  <span class="k">break</span>
}</pre>
    </div>
  </div>

  <!-- Android 패널 -->
  <div class="env-panel" id="rpanel-aos">
    <div class="code-block" style="margin-bottom:12px;">
      <div class="code-header">
        <span class="code-lang">Kotlin — SauceflexBridge.kt</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre>    <span class="p">@</span><span class="fn">JavascriptInterface</span>
    <span class="k">fun</span> <span class="fn">sauceflexMoveReward</span>(payload: String?) {
        <span class="k">val</span> params       = JSONObject(payload ?: <span class="s">"{}"</span>)
        <span class="k">val</span> linkUrl      = params.<span class="fn">optString</span>(<span class="s">"linkUrl"</span>, <span class="s">""</span>)
        <span class="k">val</span> broadcastIdx = params.<span class="fn">optString</span>(<span class="s">"broadcastIdx"</span>, <span class="s">""</span>)

        activity?.<span class="fn">runOnUiThread</span> {
            <span class="k">if</span> (<span class="fn">isLoggedIn</span>() && memberData != <span class="k">null</span>) {
                <span class="c">// 자사몰 리워드 API 호출 (예: Retrofit / OkHttp)</span>
                <span class="c">// YOUR_REWARD_API + memberData + broadcastIdx</span>
            } <span class="k">else</span> {
                <span class="c">// 게스트 모드 → linkUrl로 이동</span>
                <span class="k">val</span> intent = Intent(Intent.ACTION_VIEW, Uri.<span class="fn">parse</span>(linkUrl))
                context.<span class="fn">startActivity</span>(intent)
            }
        }
    }</pre>
    </div>
    <div class="code-block" style="margin-bottom:0;">
      <div class="code-header">
        <span class="code-lang">Kotlin — WebView 등록</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre>webView.<span class="fn">addJavascriptInterface</span>(<span class="fn">SauceflexBridge</span>(context, activity), <span class="s">"sauceflex"</span>)</pre>
    </div>
  </div>

  <!-- iOS 패널 -->
  <div class="env-panel" id="rpanel-ios">
    <div class="code-block" style="margin-bottom:12px;">
      <div class="code-header">
        <span class="code-lang">Swift — WKWebView 등록</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre>contentController.<span class="fn">add</span>(<span class="k">self</span>, name: <span class="s">"sauceflexMoveReward"</span>)</pre>
    </div>
    <div class="code-block" style="margin-bottom:0;">
      <div class="code-header">
        <span class="code-lang">Swift — ViewController.swift</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="k">func</span> <span class="fn">userContentController</span>(
    _ userContentController: WKUserContentController,
    <span class="fn">didReceive</span> message: WKScriptMessage
) {
    <span class="k">switch</span> message.name {
    <span class="k">case</span> <span class="s">"sauceflexMoveReward"</span>:
        <span class="k">guard let</span> body = message.body <span class="k">as</span>? String,
              <span class="k">let</span> data = body.<span class="fn">data</span>(using: .utf8),
              <span class="k">let</span> params = <span class="k">try</span>? JSONSerialization.<span class="fn">jsonObject</span>(with: data) <span class="k">as</span>? [String: Any]
        <span class="k">else</span> { <span class="k">return</span> }

        <span class="k">let</span> linkUrl      = params[<span class="s">"linkUrl"</span>]      <span class="k">as</span>? String ?? <span class="s">""</span>
        <span class="k">let</span> broadcastIdx = params[<span class="s">"broadcastIdx"</span>] <span class="k">as</span>? String ?? <span class="s">""</span>

        <span class="k">if</span> isLoggedIn, <span class="k">let</span> memberData = <span class="k">self</span>.memberData {
            <span class="c">// 자사몰 리워드 API 호출 — broadcastIdx, memberData 전달</span>
            DispatchQueue.main.<span class="fn">async</span> { <span class="c">/* 결과 UI 처리 */</span> }
        } <span class="k">else</span> {
            <span class="c">// 게스트 모드 → linkUrl로 이동</span>
            <span class="k">guard let</span> url = URL(<span class="fn">string</span>: linkUrl) <span class="k">else</span> { <span class="k">return</span> }
            DispatchQueue.main.<span class="fn">async</span> { UIApplication.shared.<span class="fn">open</span>(url) }
        }
    <span class="k">default</span>: <span class="k">break</span>
    }
}</pre>
    </div>
  </div>

  <div class="note-info" style="margin-top:12px;">
    ⚡ <span>개발 단계에서는 이벤트 데이터를 로그로 출력해 전달값을 먼저 확인합니다. 값이 확인되면 API 연동을 붙입니다.</span>
  </div>
</div>

<!-- 전체 브릿지 이벤트 리스너 통합 예시 -->
<div class="section">
  <div class="section-title">브릿지 이벤트 리스너 통합 예시</div>
  <p class="section-sub">로그인 연동·상품 클릭·쿠폰·리워드를 하나의 리스너로 통합 관리하는 구조입니다. 실제 서비스에서 많이 쓰는 구조입니다.</p>

  <input type="radio" id="r2env-web" name="renv2" checked style="display:none">
  <input type="radio" id="r2env-aos" name="renv2" style="display:none">
  <input type="radio" id="r2env-ios" name="renv2" style="display:none">
  <div class="env-tab-nav">
    <label class="env-tab-label is-active" for="r2env-web" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">웹</label>
    <label class="env-tab-label" for="r2env-aos" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">Android</label>
    <label class="env-tab-label" for="r2env-ios" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">iOS</label>
  </div>

  <!-- 웹 패널 -->
  <div class="env-panel" id="r2panel-web" style="display:block;">
    <div class="code-block" style="margin-bottom:0;">
      <div class="code-header">
        <span class="code-lang">JavaScript — 통합 리스너</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre>window.<span class="fn">addEventListener</span>(<span class="s">'message'</span>, (e) => {
  <span class="k">if</span> (<span class="k">typeof</span> e.data !== <span class="s">'string'</span>) <span class="k">return</span>
  <span class="k">const</span> { key, params } = JSON.<span class="fn">parse</span>(e.data)

  <span class="k">switch</span> (key) {

    <span class="c">// 로그인 연동</span>
    <span class="k">case</span> <span class="s">'sauceflexMoveLogin'</span>:
      window.location.href = <span class="s">\`/signin?returnUrl=<span class="v">${window.location.href}</span>\`</span>
      <span class="k">break</span>

    <span class="c">// 상품 클릭</span>
    <span class="k">case</span> <span class="s">'sauceflexMoveProduct'</span>:
      <span class="k">if</span> (params.linkUrl) window.location.href = params.linkUrl
      <span class="k">break</span>

    <span class="c">// 쿠폰</span>
    <span class="k">case</span> <span class="s">'sauceflexMoveCoupon'</span>:
      <span class="c">// couponType 에 따라 분기 처리 (쿠폰 연동 가이드 참고)</span>
      <span class="k">break</span>

    <span class="c">// 리워드</span>
    <span class="k">case</span> <span class="s">'sauceflexMoveReward'</span>: {
      <span class="k">if</span> (isLogin && memberData) {
        <span class="c">// 리워드 API 호출</span>
      } <span class="k">else</span> {
        location.href = params.linkUrl
      }
      <span class="k">break</span>
    }

  }
})</pre>
    </div>
  </div>

  <!-- Android 패널 -->
  <div class="env-panel" id="r2panel-aos">
    <div class="code-block" style="margin-bottom:12px;">
      <div class="code-header">
        <span class="code-lang">Kotlin — SauceflexBridge.kt (전체)</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="k">class</span> <span class="fn">SauceflexBridge</span>(
    <span class="k">private val</span> context: Context,
    <span class="k">private val</span> activity: Activity?,
    <span class="k">private val</span> webView: WebView
) {
    <span class="c">// ── 로그인 연동 ─────────────────────────────────────</span>
    <span class="p">@</span><span class="fn">JavascriptInterface</span>
    <span class="k">fun</span> <span class="fn">sauceflexMoveLogin</span>(payload: String?) {
        <span class="k">val</span> params    = JSONObject(payload ?: <span class="s">"{}"</span>)
        <span class="k">val</span> shopId    = params.<span class="fn">optString</span>(<span class="s">"shopId"</span>, <span class="s">""</span>)
        <span class="k">val</span> returnUrl = webView.url ?: <span class="s">""</span>
        activity?.<span class="fn">runOnUiThread</span> {
            <span class="k">val</span> intent = Intent(context, LoginActivity::<span class="k">class</span>.java)
            intent.<span class="fn">putExtra</span>(<span class="s">"returnUrl"</span>, returnUrl)
            context.<span class="fn">startActivity</span>(intent)
        }
    }

    <span class="c">// ── 상품 클릭 ───────────────────────────────────────</span>
    <span class="p">@</span><span class="fn">JavascriptInterface</span>
    <span class="k">fun</span> <span class="fn">sauceflexMoveProduct</span>(payload: String?) {
        <span class="k">val</span> params     = JSONObject(payload ?: <span class="s">"{}"</span>)
        <span class="k">val</span> isSoldout  = params.<span class="fn">optBoolean</span>(<span class="s">"isSoldout"</span>, <span class="k">false</span>)
        <span class="k">val</span> externalId = params.<span class="fn">optString</span>(<span class="s">"externalProductId"</span>, <span class="s">""</span>)
        <span class="k">val</span> linkUrl    = params.<span class="fn">optString</span>(<span class="s">"linkUrl"</span>, <span class="s">""</span>)
        <span class="k">if</span> (isSoldout) { activity?.<span class="fn">runOnUiThread</span> { Toast.<span class="fn">makeText</span>(context, <span class="s">"품절된 상품입니다."</span>, Toast.LENGTH_SHORT).<span class="fn">show</span>() }; <span class="k">return</span> }
        <span class="k">val</span> url = <span class="k">if</span> (externalId.<span class="fn">isNotEmpty</span>()) <span class="s">"https://myshop.com/products/<span class="v">$externalId</span>"</span> <span class="k">else</span> linkUrl
        <span class="k">if</span> (url.<span class="fn">isEmpty</span>()) <span class="k">return</span>
        activity?.<span class="fn">runOnUiThread</span> { context.<span class="fn">startActivity</span>(Intent(Intent.ACTION_VIEW, Uri.<span class="fn">parse</span>(url))) }
    }

    <span class="c">// ── 쿠폰 ────────────────────────────────────────────</span>
    <span class="p">@</span><span class="fn">JavascriptInterface</span>
    <span class="k">fun</span> <span class="fn">sauceflexMoveCoupon</span>(payload: String?) {
        <span class="k">val</span> params     = JSONObject(payload ?: <span class="s">"{}"</span>)
        <span class="k">val</span> couponType = params.<span class="fn">optString</span>(<span class="s">"couponType"</span>, <span class="s">""</span>)
        <span class="k">val</span> linkUrl    = params.<span class="fn">optString</span>(<span class="s">"linkUrl"</span>, <span class="s">""</span>)
        <span class="k">val</span> couponCode = params.<span class="fn">optString</span>(<span class="s">"couponCode"</span>, <span class="s">""</span>)
        <span class="k">when</span> (couponType) {
            <span class="s">"link"</span>, <span class="s">"newWindow"</span> -> {
                <span class="k">if</span> (linkUrl.<span class="fn">isEmpty</span>()) <span class="k">return</span>
                activity?.<span class="fn">runOnUiThread</span> { context.<span class="fn">startActivity</span>(Intent(Intent.ACTION_VIEW, Uri.<span class="fn">parse</span>(linkUrl))) }
            }
            <span class="s">"download"</span>         -> { <span class="c">/* 쿠폰 API 호출 후 Toast 표시 */</span> }
            <span class="s">"custom"</span>           -> { <span class="k">val</span> meta = JSONObject(params.<span class="fn">optString</span>(<span class="s">"metaData"</span>, <span class="s">"{}"</span>)); <span class="c">/* meta["couponId"]로 API 호출 */</span> }
            <span class="s">"apiDownload"</span>      -> { <span class="c">/* 플레이어가 자동 처리 */</span> }
        }
    }

    <span class="c">// ── 리워드 ──────────────────────────────────────────</span>
    <span class="p">@</span><span class="fn">JavascriptInterface</span>
    <span class="k">fun</span> <span class="fn">sauceflexMoveReward</span>(payload: String?) {
        <span class="k">val</span> params       = JSONObject(payload ?: <span class="s">"{}"</span>)
        <span class="k">val</span> linkUrl      = params.<span class="fn">optString</span>(<span class="s">"linkUrl"</span>, <span class="s">""</span>)
        <span class="k">val</span> broadcastIdx = params.<span class="fn">optString</span>(<span class="s">"broadcastIdx"</span>, <span class="s">""</span>)
        activity?.<span class="fn">runOnUiThread</span> {
            <span class="k">if</span> (<span class="fn">isLoggedIn</span>() && memberData != <span class="k">null</span>) { <span class="c">/* 리워드 API 호출 */</span> }
            <span class="k">else</span> { context.<span class="fn">startActivity</span>(Intent(Intent.ACTION_VIEW, Uri.<span class="fn">parse</span>(linkUrl))) }
        }
    }
}</pre>
    </div>
    <div class="code-block" style="margin-bottom:0;">
      <div class="code-header">
        <span class="code-lang">Kotlin — WebView 등록</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre>webView.<span class="fn">addJavascriptInterface</span>(<span class="fn">SauceflexBridge</span>(context, activity, webView), <span class="s">"sauceflex"</span>)</pre>
    </div>
  </div>

  <!-- iOS 패널 -->
  <div class="env-panel" id="r2panel-ios">
    <div class="code-block" style="margin-bottom:12px;">
      <div class="code-header">
        <span class="code-lang">Swift — WKWebView 전체 핸들러 등록</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre>[<span class="s">"sauceflexMoveLogin"</span>, <span class="s">"sauceflexMoveProduct"</span>, <span class="s">"sauceflexMoveCoupon"</span>, <span class="s">"sauceflexMoveReward"</span>]
    .<span class="fn">forEach</span> { contentController.<span class="fn">add</span>(<span class="k">self</span>, name: $0) }</pre>
    </div>
    <div class="code-block" style="margin-bottom:0;">
      <div class="code-header">
        <span class="code-lang">Swift — ViewController.swift (전체)</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="k">func</span> <span class="fn">userContentController</span>(
    _ userContentController: WKUserContentController,
    <span class="fn">didReceive</span> message: WKScriptMessage
) {
    <span class="k">func</span> <span class="fn">parseParams</span>() -> [String: Any]? {
        <span class="k">guard let</span> body = message.body <span class="k">as</span>? String,
              <span class="k">let</span> data = body.<span class="fn">data</span>(using: .utf8),
              <span class="k">let</span> params = <span class="k">try</span>? JSONSerialization.<span class="fn">jsonObject</span>(with: data) <span class="k">as</span>? [String: Any]
        <span class="k">else</span> { <span class="k">return nil</span> }
        <span class="k">return</span> params
    }

    <span class="k">switch</span> message.name {

    <span class="c">// 로그인 연동 — params(broadcastId·shopId·shopName)</span>
    <span class="k">case</span> <span class="s">"sauceflexMoveLogin"</span>:
        <span class="k">let</span> shopId = <span class="fn">parseParams</span>()?[<span class="s">"shopId"</span>] <span class="k">as</span>? String ?? <span class="s">""</span>
        <span class="k">let</span> returnUrl = webView.url?.absoluteString ?? <span class="s">""</span>
        DispatchQueue.main.<span class="fn">async</span> {
            <span class="k">let</span> vc = LoginViewController(); vc.returnUrl = returnUrl
            <span class="k">self</span>.navigationController?.<span class="fn">pushViewController</span>(vc, animated: <span class="k">true</span>)
        }

    <span class="c">// 상품 클릭</span>
    <span class="k">case</span> <span class="s">"sauceflexMoveProduct"</span>:
        <span class="k">guard let</span> p = <span class="fn">parseParams</span>() <span class="k">else</span> { <span class="k">return</span> }
        <span class="k">let</span> isSoldout  = p[<span class="s">"isSoldout"</span>]         <span class="k">as</span>? Bool   ?? <span class="k">false</span>
        <span class="k">let</span> externalId = p[<span class="s">"externalProductId"</span>]  <span class="k">as</span>? String ?? <span class="s">""</span>
        <span class="k">let</span> linkUrl    = p[<span class="s">"linkUrl"</span>]            <span class="k">as</span>? String ?? <span class="s">""</span>
        <span class="k">if</span> isSoldout { <span class="k">return</span> }
        <span class="k">let</span> target = !externalId.<span class="fn">isEmpty</span>() ? <span class="s">"https://myshop.com/products/\(externalId)"</span> : linkUrl
        <span class="k">guard let</span> url = URL(<span class="fn">string</span>: target) <span class="k">else</span> { <span class="k">return</span> }
        DispatchQueue.main.<span class="fn">async</span> { UIApplication.shared.<span class="fn">open</span>(url) }

    <span class="c">// 쿠폰</span>
    <span class="k">case</span> <span class="s">"sauceflexMoveCoupon"</span>:
        <span class="k">guard let</span> p = <span class="fn">parseParams</span>() <span class="k">else</span> { <span class="k">return</span> }
        <span class="k">switch</span> p[<span class="s">"couponType"</span>] <span class="k">as</span>? String ?? <span class="s">""</span> {
        <span class="k">case</span> <span class="s">"link"</span>, <span class="s">"newWindow"</span>:
            <span class="k">guard let</span> url = URL(<span class="fn">string</span>: p[<span class="s">"linkUrl"</span>] <span class="k">as</span>? String ?? <span class="s">""</span>) <span class="k">else</span> { <span class="k">return</span> }
            DispatchQueue.main.<span class="fn">async</span> { UIApplication.shared.<span class="fn">open</span>(url) }
        <span class="k">case</span> <span class="s">"download"</span>:    <span class="k">break</span> <span class="c">/* 쿠폰 API 호출 */</span>
        <span class="k">case</span> <span class="s">"custom"</span>:      <span class="k">break</span> <span class="c">/* metaData 파싱 후 API 호출 */</span>
        <span class="k">case</span> <span class="s">"apiDownload"</span>: <span class="k">break</span> <span class="c">/* 플레이어 자동 처리 */</span>
        <span class="k">default</span>:            <span class="k">break</span>
        }

    <span class="c">// 리워드</span>
    <span class="k">case</span> <span class="s">"sauceflexMoveReward"</span>:
        <span class="k">guard let</span> p = <span class="fn">parseParams</span>() <span class="k">else</span> { <span class="k">return</span> }
        <span class="k">let</span> rewardUrl    = p[<span class="s">"linkUrl"</span>]      <span class="k">as</span>? String ?? <span class="s">""</span>
        <span class="k">let</span> broadcastIdx = p[<span class="s">"broadcastIdx"</span>] <span class="k">as</span>? String ?? <span class="s">""</span>
        <span class="k">if</span> isLoggedIn, <span class="k">let</span> memberData = <span class="k">self</span>.memberData {
            <span class="c">/* 리워드 API 호출 — broadcastIdx, memberData 전달 */</span>
        } <span class="k">else</span> {
            <span class="k">guard let</span> url = URL(<span class="fn">string</span>: rewardUrl) <span class="k">else</span> { <span class="k">return</span> }
            DispatchQueue.main.<span class="fn">async</span> { UIApplication.shared.<span class="fn">open</span>(url) }
        }

    <span class="k">default</span>: <span class="k">break</span>
    }
}</pre>
    </div>
  </div>

  <div class="note-green" style="margin-top:12px;">
    ✅ <span>라이브 시작 알림은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-notification">라이브 알림 버튼 연동</a>에서 다룹니다. 각 이벤트의 상세 데이터는 <a class="sl-link" href="/docs/saucelive-player-web-bridge-payload">브릿지 이벤트 레퍼런스</a>에 있습니다.</span>
  </div>
</div>

<!-- 다음 단계 -->
<a href="/docs/saucelive-player-web-bridge-notification" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🔔 라이브 알림 버튼 연동 — 라이브 시작 알림 신청·해제 연동</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
