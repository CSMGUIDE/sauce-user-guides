---
title: 라이브 알림 버튼 연동
excerpt: '라이브 알림 기능은 라이브가 시작될 때 사용자에게 알림을 보내 참여를 유도하는 기능입니다. **라이브 예고 플레이어**에 노출되는 알림 버튼을 사용자가 누르면 플레이어가 `sauceflexTurnOnNotification`·`sauceflexTurnOffNotification` 이벤트를 전송합니다. 고객사는 이 이벤트를 받아 알림 신청·해제를 처리하고, 처리 결과를 콜백 이벤트로 다시 플레이어에 전달합니다.'
icon: 🔔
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
<title>라이브 알림 버튼 연동 — 소스라이브 플레이어</title>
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
</style>
</head>
<body>
<div class="sl-wrap" onclick="(function(e){if(e.button!==0)return;if(e.metaKey)return;if(e.ctrlKey)return;if(e.shiftKey)return;if(e.altKey)return;if(e.defaultPrevented)return;var t=e.target;if(!t)return;if(!t.closest)return;var a=t.closest('a');if(!a)return;var h=a.getAttribute('href');if(!h)return;if(h.indexOf('/docs/')!==0)return;if(h.indexOf('#')!==-1)return;if(a.target){if(a.target!=='_self')return}var ls=document.querySelectorAll('a.rm-Sidebar-link');for(var i=0;i!==ls.length;i++){if(ls[i].getAttribute('href')===h){var p=location.pathname;e.preventDefault();ls[i].click();setTimeout(function(){if(location.pathname===p){location.href=h}},400);return}}})(event)">
<div class="page-meta">
    <div class="meta-chip"><span>📋</span> 선행 조건: <a class="sl-link" href="/docs/saucelive-player-web-bridge">브릿지 이벤트 연동</a> 완료</div>

    <div class="meta-chip"><span>⚙️</span> 어드민 '라이브 알림' 사용 설정 필요</div>
    <div class="meta-chip"><span>📨</span> 알림 받기/해제는 고객사 측 구현 필요</div>
</div>

<div class="sl-shot" style="display:flex;gap:24px;align-items:center;justify-content:center;flex-wrap:wrap;margin:0 0 30px;padding:24px 20px;border:1px solid var(--border);border-radius:10px;background:var(--bg);">
    <figure style="margin:0;text-align:center;">
      <img src="data:image/png;base64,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" alt="알림받기 버튼 (신청 전)" style="width:170px;height:auto;display:block;border:1px solid var(--border);border-radius:8px;box-shadow:0 2px 10px rgba(26,35,50,.10);">
      <figcaption style="margin-top:10px;font-size:.82rem;color:var(--text-mid);font-weight:600;">① 알림받기 — 신청 전</figcaption>
    </figure>
    <div style="text-align:center;color:var(--text-light);line-height:1.2;">
      <div style="font-size:1.5rem;">→</div>
      <div style="font-size:.72rem;font-weight:700;color:var(--brand);margin-top:2px;">신청 후</div>
    </div>
    <figure style="margin:0;text-align:center;">
      <img src="data:image/png;base64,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" alt="알림받는중 버튼 (신청 완료)" style="width:170px;height:auto;display:block;border:1px solid var(--border);border-radius:8px;box-shadow:0 2px 10px rgba(26,35,50,.10);">
      <figcaption style="margin-top:10px;font-size:.82rem;color:var(--text-mid);font-weight:600;">② 알림받는중 — 신청 완료</figcaption>
    </figure>
  </div>


<!-- 사전 준비 -->
<div class="section">
  <div class="section-title">사전 준비</div>
  <p class="section-sub">라이브 알림 기능을 사용하려면 아래 세 가지가 모두 준비되어야 합니다.</p>

  <div class="reward-timeline">
    <div class="rt-row">
      <div class="rt-num">1</div>
      <div class="rt-body">
        <div class="rt-title">고객사 측 알림 기능 준비</div>
        <div class="rt-desc">사용자에게 <strong>알림 받기/해제</strong>를 제공하는 기능(푸시 구독 등)을 고객사 측에서 준비합니다.</div>
      </div>
    </div>
    <div class="rt-row">
      <div class="rt-num">2</div>
      <div class="rt-body">
        <div class="rt-title">알림 받기/해제 브릿지 이벤트 구현</div>
        <div class="rt-desc"><code>sauceflexTurnOnNotification</code>·<code>sauceflexTurnOffNotification</code> 이벤트를 수신하는 리스너를 구현합니다. 이벤트 데이터 구조는 <a class="sl-link" href="/docs/saucelive-player-web-bridge-payload#sauceflexTurnOnNotification">브릿지 이벤트 레퍼런스</a>에 있습니다.</div>
      </div>
    </div>
    <div class="rt-row">
      <div class="rt-num">3</div>
      <div class="rt-body">
        <div class="rt-title">알림 받기 기능 설정 요청</div>
        <div class="rt-desc">고객성공팀에 파트너 설정의 <strong>'라이브 알림 기능'</strong>을 <strong>'사용함'</strong>으로 설정 요청합니다.</div>
        <div class="rt-badge">📨 고객성공팀 문의</div>
      </div>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- 버튼 노출 조건 -->
<div class="section">
  <div class="section-title">알림 버튼 노출 조건</div>
  <p class="section-sub">어드민의 라이브 편성·라이브 정보 페이지에서 <strong>'라이브 알림'</strong>을 <strong>'사용함'</strong>으로 설정한 경우, 라이브 시작 전 <strong>라이브 예고 플레이어</strong>에 알림 버튼이 노출됩니다.</p>
  <div class="note-info">
    📘 <span>알림 버튼은 <strong>라이브 예고(시작 전) 상태의 플레이어</strong>에만 표시됩니다. 라이브가 시작되면 일반 플레이어로 전환되어 알림 버튼은 사라집니다.</span>
  </div>
</div>

<div class="divider"></div>

<!-- 동작 순서 -->
<div class="section">
  <div class="section-title">알림 버튼 동작 순서</div>
  <p class="section-sub">사용자가 알림 버튼을 누른 시점부터 버튼 상태가 갱신되기까지의 흐름입니다.</p>

  <div class="reward-timeline">
    <div class="rt-row active">
      <div class="rt-num">1</div>
      <div class="rt-body">
        <div class="rt-title">알림 버튼 클릭 → 이벤트 전송 (또는 로그인 모달)</div>
        <div class="rt-desc">로그인 상태이면 플레이어가 <code>sauceflexTurnOnNotification</code>(또는 해제 시 <code>sauceflexTurnOffNotification</code>) 이벤트를 전송합니다. 로그인 상태가 아니면 로그인 모달을 먼저 노출합니다.</div>
        <div class="rt-badge">🎯 브릿지 이벤트 발생</div>
      </div>
    </div>
    <div class="rt-row">
      <div class="rt-num">2</div>
      <div class="rt-body">
        <div class="rt-title">고객사 측 알림 받기/해제 처리</div>
        <div class="rt-desc">고객사는 이벤트를 받아 직접 구현한 알림 받기/해제 기능을 처리합니다.</div>
      </div>
    </div>
    <div class="rt-row active">
      <div class="rt-num">3</div>
      <div class="rt-body">
        <div class="rt-title">처리 결과 → 콜백 이벤트 전송</div>
        <div class="rt-desc">고객사는 처리 결과를 <code>result</code>(<code>success</code>·<code>fail</code>·<code>cancel</code>)에 담아 <code>sauceflexTurnOnNotificationCallback</code>(또는 <code>sauceflexTurnOffNotificationCallback</code>)으로 플레이어에 전송합니다.</div>
        <div class="rt-badge">↩ 콜백 필수 · 실패·취소 포함</div>
      </div>
    </div>
    <div class="rt-row">
      <div class="rt-num">4</div>
      <div class="rt-body">
        <div class="rt-title">플레이어가 콜백 대기</div>
        <div class="rt-desc">플레이어는 콜백이 도착할 때까지 시간 제한 없이 대기하고, 그동안 알림 버튼을 잠급니다.</div>
      </div>
    </div>
  </div>

  <div class="table-scroll" style="margin-top:16px;">
    <table class="info-table">
      <thead><tr><th>콜백 결과값</th><th>플레이어 동작</th></tr></thead>
      <tbody>
        <tr><td><code>success</code></td><td>알림 신청자 목록에 등록(해제면 삭제)하고 버튼 상태를 바꿉니다. 신청이면 완료 토스트 표시</td></tr>
        <tr><td><code>fail</code></td><td>실패 토스트 · 버튼 유지</td></tr>
        <tr><td><code>cancel</code></td><td>버튼 유지(토스트 없음) · 사용자가 거절한 경우</td></tr>
        <tr><td>생략 · 그 밖의 값</td><td><code>success</code> 로 처리</td></tr>
      </tbody>
    </table>
  </div>

  <div class="note-warn">
    ⚠️ <span><strong>콜백을 보내지 않으면 알림 버튼이 잠긴 채 남습니다.</strong> 실패·취소도 콜백으로 전송합니다.</span>
  </div>

  <div class="note-info">
    📘 <span>이벤트를 받을 브릿지가 없는 환경에서는 대기 없이 바로 실패 토스트를 표시합니다.</span>
  </div>
</div>

<div class="divider"></div>

<!-- 구현 예시 -->
<div class="section">
  <div class="section-title">구현 예시</div>
  <p class="section-sub">플레이어가 보낸 알림 받기/해제 이벤트를 고객사가 수신하고, 처리 결과를 콜백으로 플레이어에 전송하는 예시입니다. 웹·Android·iOS 모두 동일한 <code>key</code>와 <code>params</code>로 이벤트를 수신합니다.<br>
  콜백은 웹이면 플레이어 <code>iframe</code> 의 <code>contentWindow.postMessage</code>, 앱 웹뷰면 <code>evaluateJavascript</code> 로 <code>window.postMessage</code> 를 호출해 전송합니다.</p>

  <p class="section-sub" style="margin-bottom:8px;"><strong style="color:var(--text-dark);">수신 이벤트 데이터(params)</strong> — 플레이어 → 고객사 · 받기/해제 공통</p>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>accessToken</td><td>String</td><td>-</td><td>플레이어에 설정된 회원 토큰. 없으면 <code>null</code></td></tr>
        <tr><td>broadcastId</td><td>String</td><td><span class="badge-req">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>broadcastUrl</td><td>String</td><td><span class="badge-req">필수</span></td><td>라이브 플레이어 링크</td></tr>
        <tr><td>memberId</td><td>String</td><td><span class="badge-req">필수</span></td><td>유저 식별 ID</td></tr>
        <tr><td>partnerUniqueId</td><td>String</td><td><span class="badge-req">필수</span></td><td>파트너 ID</td></tr>
        <tr><td>programmingStartDt</td><td>String</td><td><span class="badge-req">필수</span></td><td>라이브 시작 예정 시간 (UTC, YYYY-MM-DDThh:mm:ss.sssZ)</td></tr>
        <tr><td>programmingEndDt</td><td>String</td><td><span class="badge-req">필수</span></td><td>라이브 종료 예정 시간 (UTC, YYYY-MM-DDThh:mm:ss.sssZ)</td></tr>
      </tbody>
    </table>
  </div>
  <div class="note-info" style="margin-top:10px;">
    📘 <span>콜백(<code>sauceflexTurnOnNotificationCallback</code>·<code>sauceflexTurnOffNotificationCallback</code>)은 고객사 → 플레이어 방향이고, <code>params</code>는 <code>{ broadcastId, result }</code> 입니다. 전체 구조는 <a class="sl-link" href="/docs/saucelive-player-web-bridge-payload#sauceflexTurnOnNotification">브릿지 이벤트 레퍼런스</a>에 있습니다.</span>
  </div>

  <input type="radio" id="renv-web" name="renv1" checked style="display:none">
  <input type="radio" id="renv-aos" name="renv1" style="display:none">
  <input type="radio" id="renv-ios" name="renv1" style="display:none">
  <div class="env-tab-nav" style="margin-top:16px;">
    <label class="env-tab-label is-active" for="renv-web" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">웹</label>
    <label class="env-tab-label" for="renv-aos" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">Android</label>
    <label class="env-tab-label" for="renv-ios" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">iOS</label>
  </div>

  <!-- 웹 패널 -->
  <div class="env-panel" id="rpanel-web" style="display:block;">
    <div class="code-block" style="margin-bottom:0;">
      <div class="code-header">
        <span class="code-lang">JavaScript — 이벤트 수신 · 콜백 전송</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="k">const</span> iframe = document.<span class="fn">getElementById</span>(<span class="s">'sauce-player'</span>)

<span class="c">// 처리 결과를 플레이어로 전송 — result: success · fail · cancel</span>
<span class="k">const</span> <span class="fn">sendCallback</span> = (key, broadcastId, result) =&gt; {
  iframe.contentWindow.<span class="fn">postMessage</span>(
    JSON.<span class="fn">stringify</span>({ key, params: { broadcastId, result } }),
    <span class="s">'*'</span>
  )
}

window.<span class="fn">addEventListener</span>(<span class="s">'message'</span>, <span class="k">async</span> (e) =&gt; {
  <span class="k">if</span> (<span class="k">typeof</span> e.data !== <span class="s">'string'</span>) <span class="k">return</span>
  <span class="k">const</span> { key, params } = JSON.<span class="fn">parse</span>(e.data)

  <span class="k">switch</span> (key) {
    <span class="k">case</span> <span class="s">'sauceflexTurnOnNotification'</span>: {
      <span class="c">// 알림 신청 처리 후 결과('success'·'fail'·'cancel')를 돌려준다</span>
      <span class="k">const</span> result = <span class="k">await</span> <span class="fn">subscribeLiveAlarm</span>(params)
      <span class="fn">sendCallback</span>(<span class="s">'sauceflexTurnOnNotificationCallback'</span>, params.broadcastId, result)
      <span class="k">break</span>
    }
    <span class="k">case</span> <span class="s">'sauceflexTurnOffNotification'</span>: {
      <span class="k">const</span> result = <span class="k">await</span> <span class="fn">unsubscribeLiveAlarm</span>(params)
      <span class="fn">sendCallback</span>(<span class="s">'sauceflexTurnOffNotificationCallback'</span>, params.broadcastId, result)
      <span class="k">break</span>
    }
  }
})</pre>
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
    <span class="k">fun</span> <span class="fn">sauceflexTurnOnNotification</span>(payload: String?) {
        <span class="k">val</span> params      = JSONObject(payload ?: <span class="s">"{}"</span>)
        <span class="k">val</span> broadcastId = params.<span class="fn">optString</span>(<span class="s">"broadcastId"</span>, <span class="s">""</span>)

        <span class="c">// 알림 신청 처리 후 결과("success"·"fail"·"cancel")를 넘긴다</span>
        <span class="fn">subscribeLiveAlarm</span>(params) { result -&gt;
            <span class="fn">sendCallback</span>(<span class="s">"sauceflexTurnOnNotificationCallback"</span>, broadcastId, result)
        }
    }

    <span class="p">@</span><span class="fn">JavascriptInterface</span>
    <span class="k">fun</span> <span class="fn">sauceflexTurnOffNotification</span>(payload: String?) {
        <span class="k">val</span> params      = JSONObject(payload ?: <span class="s">"{}"</span>)
        <span class="k">val</span> broadcastId = params.<span class="fn">optString</span>(<span class="s">"broadcastId"</span>, <span class="s">""</span>)

        <span class="fn">unsubscribeLiveAlarm</span>(params) { result -&gt;
            <span class="fn">sendCallback</span>(<span class="s">"sauceflexTurnOffNotificationCallback"</span>, broadcastId, result)
        }
    }

    <span class="c">// 처리 결과를 플레이어로 전송</span>
    <span class="k">private fun</span> <span class="fn">sendCallback</span>(key: String, broadcastId: String, result: String) {
        <span class="k">val</span> message = JSONObject()
            .<span class="fn">put</span>(<span class="s">"key"</span>, key)
            .<span class="fn">put</span>(<span class="s">"params"</span>, JSONObject()
                .<span class="fn">put</span>(<span class="s">"broadcastId"</span>, broadcastId)
                .<span class="fn">put</span>(<span class="s">"result"</span>, result))
        activity?.<span class="fn">runOnUiThread</span> {
            webView.<span class="fn">evaluateJavascript</span>(
                <span class="s">"window.postMessage(JSON.stringify($message), '*')"</span>,
                <span class="k">null</span>
            )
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
      <pre>contentController.<span class="fn">add</span>(<span class="k">self</span>, name: <span class="s">"sauceflexTurnOnNotification"</span>)
contentController.<span class="fn">add</span>(<span class="k">self</span>, name: <span class="s">"sauceflexTurnOffNotification"</span>)</pre>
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
    <span class="k">guard let</span> body = message.body <span class="k">as</span>? String,
          <span class="k">let</span> data = body.<span class="fn">data</span>(using: .utf8),
          <span class="k">let</span> params = <span class="k">try</span>? JSONSerialization.<span class="fn">jsonObject</span>(with: data) <span class="k">as</span>? [String: Any]
    <span class="k">else</span> { <span class="k">return</span> }
    <span class="k">let</span> broadcastId = params[<span class="s">"broadcastId"</span>] <span class="k">as</span>? String ?? <span class="s">""</span>

    <span class="k">switch</span> message.name {
    <span class="k">case</span> <span class="s">"sauceflexTurnOnNotification"</span>:
        <span class="c">// 알림 신청 처리 후 결과("success"·"fail"·"cancel")를 넘긴다</span>
        <span class="fn">subscribeLiveAlarm</span>(params) { result <span class="k">in</span>
            <span class="fn">sendCallback</span>(<span class="s">"sauceflexTurnOnNotificationCallback"</span>, broadcastId, result)
        }
    <span class="k">case</span> <span class="s">"sauceflexTurnOffNotification"</span>:
        <span class="fn">unsubscribeLiveAlarm</span>(params) { result <span class="k">in</span>
            <span class="fn">sendCallback</span>(<span class="s">"sauceflexTurnOffNotificationCallback"</span>, broadcastId, result)
        }
    <span class="k">default</span>: <span class="k">break</span>
    }
}

<span class="c">// 처리 결과를 플레이어로 전송</span>
<span class="k">func</span> <span class="fn">sendCallback</span>(_ key: String, _ broadcastId: String, _ result: String) {
    <span class="k">let</span> message: [String: Any] = [
        <span class="s">"key"</span>: key,
        <span class="s">"params"</span>: [<span class="s">"broadcastId"</span>: broadcastId, <span class="s">"result"</span>: result]
    ]
    <span class="k">guard let</span> data = <span class="k">try</span>? JSONSerialization.<span class="fn">data</span>(withJSONObject: message),
          <span class="k">let</span> json = String(data: data, encoding: .utf8)
    <span class="k">else</span> { <span class="k">return</span> }

    webView.<span class="fn">evaluateJavaScript</span>(<span class="s">"window.postMessage(JSON.stringify(\(json)), '*')"</span>)
}</pre>
    </div>
  </div>

  <div class="note-info">
    📘 <span><code>subscribeLiveAlarm</code>·<code>unsubscribeLiveAlarm</code>은 고객사가 구현하는 알림 처리 함수의 예시입니다.</span>
  </div>

</div>

<!-- 다음 단계 -->
<a href="/docs/saucelive-player-web-bridge-payload" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">📋 브릿지 이벤트 레퍼런스 — 전체 이벤트 데이터 구조</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
