---
title: 브릿지 이벤트 레퍼런스
excerpt: '자사몰에서 처리할 수 있는 브릿지 이벤트의 이름과 이벤트 값 구조입니다. 자사몰 페이지에서는 소스라이브 플레이어 웹 SDK의 `SauceLive.Player(''on'', …)`로 이벤트를 수신하고, 앱이 플레이어 주소를 웹뷰로 바로 열면 Android `@JavascriptInterface`, iOS `WKScriptMessageHandler`로 수신합니다.'
icon: 📋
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
<title>브릿지 이벤트 레퍼런스 — 소스라이브 플레이어</title>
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
  --purple: #a855f7;
  --purple-light: rgba(168,85,247,0.07);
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

/* ── TOC ── */
.toc {
  background: var(--bg);
  border: 1.5px solid var(--border);
  border-radius: 12px;
  padding: 20px 22px;
  margin-bottom: 48px;
}
.toc-title {
  font-size: .78rem; font-weight: 700; letter-spacing: .5px;
  text-transform: uppercase; color: var(--text-light);
  margin-bottom: 14px;
}
.toc-group { margin-bottom: 12px; }
.toc-group-label {
  font-size: .75rem; font-weight: 700;
  color: var(--text-light); margin-bottom: 6px;
  display: flex; align-items: center; gap: 6px;
}
.toc-chips {
  display: flex; flex-wrap: wrap; gap: 6px;
}
.toc-chip {
  display: inline-flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 3px;
  padding: 7px 11px; border-radius: 8px;
  cursor: pointer; transition: background .15s, color .15s;
  border: 1px solid transparent;
}
.toc-chip-key {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .76rem; font-weight: 600;
  line-height: 1.2;
}
.toc-chip-ko {
  font-family: 'Pretendard', -apple-system, sans-serif;
  font-size: .72rem; font-weight: 500;
  line-height: 1.2;
  opacity: 0.75;
}
.toc-chip.auto {
  background: var(--dev-light); color: var(--dev);
  border-color: rgba(99,102,241,.18);
}
.toc-chip.auto:hover { background: rgba(99,102,241,.15); }
.toc-chip.action {
  background: var(--brand-light); color: var(--brand);
  border-color: var(--brand-border);
}
.toc-chip.action:hover { background: rgba(255,95,0,.12); }
.toc-chip.scheme {
  background: var(--purple-light); color: var(--purple);
  border-color: rgba(168,85,247,.2);
}
.toc-chip.scheme:hover { background: rgba(168,85,247,.14); }

/* ── 이벤트 그룹 ── */
.event-group { margin-bottom: 52px; }
.event-group-title {
  font-size: .75rem; font-weight: 700; letter-spacing: .6px;
  text-transform: uppercase;
  padding: 6px 12px; border-radius: 6px;
  display: inline-flex; align-items: center; gap: 6px;
  margin-bottom: 20px;
}
.event-group-title.auto  { background: var(--dev-light);    color: var(--dev);    }
.event-group-title.action{ background: var(--brand-light);  color: var(--brand);  }
.event-group-title.scheme{ background: var(--purple-light); color: var(--purple); }

/* ── 이벤트 카드 ── */
.event-card {
  border: 1.5px solid var(--border);
  border-radius: 12px;
  overflow: hidden;
  margin-bottom: 16px;
  scroll-margin-top: 16px;
}
.event-card-header {
  display: flex; align-items: center; justify-content: space-between;
  padding: 14px 18px;
  background: var(--bg);
  border-bottom: 1px solid var(--border);
}
.event-name {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .95rem; font-weight: 700;
}
.event-name.auto   { color: var(--dev); }
.event-name.action { color: var(--brand); }
.event-name.scheme { color: var(--purple); }
.event-trigger {
  font-size: .75rem; font-weight: 600;
  padding: 3px 10px; border-radius: 20px;
  flex-shrink: 0;
}
.event-trigger.auto   { background: var(--dev-light);    color: var(--dev);    border: 1px solid rgba(99,102,241,.18); }
.event-trigger.action { background: var(--brand-light);  color: var(--brand);  border: 1px solid var(--brand-border); }
.event-trigger.scheme { background: var(--purple-light); color: var(--purple); border: 1px solid rgba(168,85,247,.2); }

.event-desc {
  padding: 12px 18px;
  font-size: .87rem; color: var(--text-mid); line-height: 1.65;
  border-bottom: 1px solid var(--border);
  background: var(--surface);
}

/* ── 이벤트 데이터 테이블 ── */
.table-scroll {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  margin-bottom: 0;
}
.payload-table {
  width: 100%; border-collapse: collapse;
  font-size: .85rem;
  min-width: 480px;
}
.payload-table th {
  padding: 8px 16px; text-align: left;
  font-size: .72rem; font-weight: 700; letter-spacing: .4px;
  text-transform: uppercase; color: var(--text-light);
  background: var(--bg);
  border-bottom: 1px solid var(--border);
}
.payload-table th:last-child { min-width: 200px; }
.payload-table td {
  padding: 9px 16px;
  border-bottom: 1px solid var(--border);
  color: var(--text-mid); vertical-align: top; line-height: 1.55;
}
.payload-table tr:last-child td { border-bottom: none; }
.payload-table tr:hover td { background: var(--bg); }
.payload-table td:first-child {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .82rem; color: var(--brand); font-weight: 600; white-space: nowrap;
}
.payload-table td:nth-child(2) {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .78rem; color: var(--dev); white-space: nowrap;
}
.void-row td { color: var(--text-light); font-style: italic; text-align: center; padding: 14px; }

/* 문장 칸이 있는 표(앱 웹뷰 이름) — 소스라이브 APP 「2. 플레이어 실행하기」와 같은 diag-table · var()로 다크 자동 대응 */
.sl-wrap .diag-scroll{ overflow-x:auto; -webkit-overflow-scrolling:touch; margin:0 0 34px; }
.sl-wrap .diag-table{ width:100%; border-collapse:collapse; font-size:.9rem; min-width:560px; }
.sl-wrap .diag-table th, .sl-wrap .diag-table td{ border:1px solid var(--border); padding:11px 13px; text-align:left; vertical-align:top; line-height:1.5; }
.sl-wrap .diag-table thead th{ background:var(--bg); font-weight:700; color:var(--text-dark); }
.sl-wrap .diag-table td:first-child{ font-weight:600; color:var(--text-dark); min-width:150px; }
.sl-wrap .diag-table code{ white-space:nowrap; }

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
  color: var(--text-light); background: rgba(255,255,255,.06);
  border: 1px solid rgba(255,255,255,.1); border-radius: 6px;
  padding: 3px 10px; cursor: pointer;
  transition: background .15s, color .15s; font-family: inherit;
}
.copy-btn:hover { background: rgba(255,255,255,.12); color: #fff; }
.copy-btn.copied { color: var(--green); border-color: var(--green); }
.sl-wrap pre{
  padding: 18px 20px; overflow-x: auto;
  font-family: 'SF Mono', 'Fira Code', 'Cascadia Code', monospace;
  font-size: .82rem; line-height: 1.75; color: var(--code-text);
}
.c  { color: var(--code-comment); font-style: italic; }
.s  { color: var(--code-string); }
.k  { color: var(--code-key); }
.v  { color: var(--code-val); }
.fn { color: #fde68a; }
.p  { color: #94a3b8; }

/* ── 콜아웃 ── */
.note {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--amber-light); border: 1px solid rgba(245,158,11,.2);
  font-size: .88rem; color: var(--text-mid);
  margin-bottom: 16px; line-height: 1.65;
}
.note strong { color: var(--text-dark); }
.note-info {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--dev-light); border: 1px solid rgba(99,102,241,.18);
  font-size: .88rem; color: var(--text-mid);
  margin-bottom: 16px; line-height: 1.65;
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
.nav-next-arrow { font-size: 20px; color: var(--brand); flex-shrink: 0; }

.divider { height: 1px; background: var(--border); margin: 40px 0; }

@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
  .event-card-header { flex-wrap: wrap; gap: 6px; }
  .event-name { font-size: .82rem; }

  /* ── TOC 모바일 개선 ── */
  .toc-chips {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6px;
  }
  .toc-chip {
    width: 100%;
    min-width: 0;
    align-items: stretch;
    overflow: hidden;
  }
  .toc-chip-key {
    font-size: .68rem;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }
  .toc-chip-ko {
    font-size: .70rem;
  }
}

    /* 필수/선택 뱃지 (브릿지 이벤트 연동와 동일) */
    .priority-tag { display: inline-block; font-size: .68rem; font-weight: 700;
      padding: 2px 8px; border-radius: 20px; margin-left: 0; white-space: nowrap; }
    .priority-tag.must { background: var(--brand-light); color: var(--brand);
      border: 1px solid var(--brand-border); }
    .priority-tag.optional { background: var(--bg); color: var(--text-light);
      border: 1px solid var(--border); }
  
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

/* ===== 다크 모드 컴포넌트 보정 (세션18) ===== */
[data-color-mode="dark"] .sl-wrap .toc{ background:var(--surface); }
[data-color-mode="dark"] .sl-wrap .toc-chip.auto{ background:rgba(129,140,248,.18); border-color:rgba(129,140,248,.42); }
[data-color-mode="dark"] .sl-wrap .toc-chip.scheme{ background:rgba(167,139,250,.18); border-color:rgba(167,139,250,.42); }
@media (prefers-color-scheme: dark){
  [data-color-mode="system"] .sl-wrap .toc{ background:var(--surface); }
  [data-color-mode="system"] .sl-wrap .toc-chip.auto{ background:rgba(129,140,248,.18); border-color:rgba(129,140,248,.42); }
  [data-color-mode="system"] .sl-wrap .toc-chip.scheme{ background:rgba(167,139,250,.18); border-color:rgba(167,139,250,.42); }
}
/* ── R29 방어: ReadMe .markdown-body table { display:block } 무력화 ──
   main.css 가 모든 <table> 을 display:block 으로 만든다. 그러면 내부에
   anonymous table box 가 생겨 **셀이 내용 크기로 축소**되고, width:100% 는
   block 인 <table> 에만 적용돼 표가 좁게 그려진다.
   내용이 긴 표는 우연히 넓어 보여 눈에 안 띄지만, 셀이 짧은 표에서 바로 드러난다.
   ReadMe 자신도 .rdmd-table table { display:table } 로 되돌린다. */
.sl-wrap.sl-wrap .payload-table{ display: table !important; width: 100% !important; }
.sl-wrap.sl-wrap .diag-table{ display: table !important; width: 100% !important; }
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
    <div class="meta-chip"><span>📖</span> 참조 문서</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: <a class="sl-link" href="/docs/saucelive-player-web-bridge">브릿지 이벤트 연동</a> 완료</div>
</div>

<div class="note-info" style="margin:0 0 30px;">
  📘 <span>이벤트는 <code>SauceLive.Player('on', 이벤트 이름, 처리 함수)</code>로 수신하고, 명령은 <code>SauceLive.Player('명령', 인자)</code>로 호출합니다. 위치 · 열림 · 오류 같은 나머지 이벤트와 시작 옵션은 <a class="sl-link" href="/docs/saucelive-player-web-library-payload">라이브러리 파라미터 레퍼런스</a>에 있습니다. 값 표의 「필수」는 항상 들어 있는 필드이고, 타입에 <code>null</code>이 있으면 값이 <code>null</code>일 수 있습니다.<br>
  앱이 플레이어 주소를 웹뷰로 바로 열 때 주고받는 <code>sauceflex…</code> 이름은 맨 아래 <a class="sl-link" href="#sl-webview-names">앱 웹뷰 이름</a> 절에 있습니다.</span>
</div>

<!-- TOC -->
<div class="toc">
  <div class="toc-title">목차</div>
  <div class="toc-group">
    <div class="toc-group-label">🔵 라이프사이클</div>
    <div class="toc-chips">
      <a href="#ready" class="toc-chip auto"><span class="toc-chip-key">ready</span><span class="toc-chip-ko">연결 완료</span></a>
      <a href="#broadcastStatusChange" class="toc-chip auto"><span class="toc-chip-key">broadcastStatusChange</span><span class="toc-chip-ko">방송 상태 변경</span></a>
      <a href="#firstPlay" class="toc-chip auto"><span class="toc-chip-key">firstPlay</span><span class="toc-chip-ko">첫 재생</span></a>
      <a href="#pvCountChange" class="toc-chip auto"><span class="toc-chip-key">pvCountChange</span><span class="toc-chip-ko">조회 수 변경</span></a>
      <a href="#timeUpdate" class="toc-chip auto"><span class="toc-chip-key">timeUpdate</span><span class="toc-chip-ko">재생 위치 변경</span></a>
      <a href="#muteChange" class="toc-chip auto"><span class="toc-chip-key">muteChange</span><span class="toc-chip-ko">소리 상태 변경</span></a>
      <a href="#rewardCouponIssue" class="toc-chip auto"><span class="toc-chip-key">rewardCouponIssue</span><span class="toc-chip-ko">리워드 쿠폰 달성</span></a>
    </div>
  </div>
  <div class="toc-group">
    <div class="toc-group-label">🟠 사용자 액션</div>
    <div class="toc-chips">
      <a href="#productClick" class="toc-chip action"><span class="toc-chip-key">productClick</span><span class="toc-chip-ko">상품 클릭</span></a>
      <a href="#productLayerClick" class="toc-chip action"><span class="toc-chip-key">productLayerClick</span><span class="toc-chip-ko">상품 레이어 클릭</span></a>
      <a href="#cartClick" class="toc-chip action"><span class="toc-chip-key">cartClick</span><span class="toc-chip-ko">장바구니 클릭</span></a>
      <a href="#bannerClick" class="toc-chip action"><span class="toc-chip-key">bannerClick</span><span class="toc-chip-ko">배너 클릭</span></a>
      <a href="#slotBannerClick" class="toc-chip action"><span class="toc-chip-key">slotBannerClick</span><span class="toc-chip-ko">슬롯 배너 클릭</span></a>
      <a href="#couponClick" class="toc-chip action"><span class="toc-chip-key">couponClick</span><span class="toc-chip-ko">쿠폰 클릭</span></a>
      <a href="#rewardClick" class="toc-chip action"><span class="toc-chip-key">rewardClick</span><span class="toc-chip-ko">리워드 클릭</span></a>
      <a href="#shareClick" class="toc-chip action"><span class="toc-chip-key">shareClick</span><span class="toc-chip-ko">공유 클릭</span></a>
      <a href="#loginClick" class="toc-chip action"><span class="toc-chip-key">loginClick</span><span class="toc-chip-ko">로그인 버튼 클릭</span></a>
      <a href="#closeClick" class="toc-chip action"><span class="toc-chip-key">closeClick</span><span class="toc-chip-ko">닫기 클릭</span></a>
      <a href="#pipClick" class="toc-chip action"><span class="toc-chip-key">pipClick</span><span class="toc-chip-ko">PIP 버튼 (앱 웹뷰)</span></a>
      <a href="#floatingClick" class="toc-chip action"><span class="toc-chip-key">floatingClick 외 2</span><span class="toc-chip-ko">플로팅 버튼</span></a>
      <a href="#notificationRequest" class="toc-chip action"><span class="toc-chip-key">notificationRequest</span><span class="toc-chip-ko">알림 신청 · 해제</span></a>
    </div>
  </div>
  <div class="toc-group">
    <div class="toc-group-label">🟢 명령 (자사몰 → 플레이어)</div>
    <div class="toc-chips">
      <a href="#respondToNotification" class="toc-chip action"><span class="toc-chip-key">respondToNotification</span><span class="toc-chip-ko">알림 결과 돌려주기</span></a>
      <a href="#enterAsGuest" class="toc-chip action"><span class="toc-chip-key">enterAsGuest</span><span class="toc-chip-ko">게스트로 들어가기</span></a>
      <a href="#play" class="toc-chip action"><span class="toc-chip-key">play · pause · playLive</span><span class="toc-chip-ko">재생 · 정지 · 라이브 지점</span></a>
      <a href="#mute" class="toc-chip action"><span class="toc-chip-key">mute · unmute</span><span class="toc-chip-ko">소리 끄기 · 켜기</span></a>
      <a href="#restoreFocus" class="toc-chip action"><span class="toc-chip-key">restoreFocus</span><span class="toc-chip-ko">포커스 돌려놓기</span></a>
      <a href="#showToast" class="toc-chip action"><span class="toc-chip-key">showToast</span><span class="toc-chip-ko">알림 문구 띄우기</span></a>
    </div>
  </div>
  <div class="toc-group" style="margin-bottom:0;">
    <div class="toc-group-label">🟣 앱 웹뷰 이름 (플레이어 주소를 웹뷰로 바로 열 때)</div>
    <div class="toc-chips">
      <a href="#sl-webview-names" class="toc-chip scheme"><span class="toc-chip-key">sauceflex…</span><span class="toc-chip-ko">플레이어 ↔ 앱 네이티브 브릿지</span></a>
    </div>
  </div>
</div>

<!-- ════════════════════════ 상태 이벤트 ═══════════════════════ -->
<div class="event-group">
  <div class="event-group-title auto">🔵 라이프사이클 이벤트 — 사용자 액션 없이 플레이어가 자동 전송</div>

  <div class="event-card" id="ready">
    <div class="event-card-header">
      <span class="event-name auto">ready</span>
      <span class="event-trigger auto">연결 완료</span>
    </div>
    <div class="event-desc">플레이어와 연결이 완료되면 자동으로 전송됩니다. 시청자의 방송 입장 시점을 감지하는 데 활용합니다. <code>saucelive-player.min.js</code> 스크립트가 실행되기 전에 호출한 명령은 Promise를 돌려주지 않으므로, 결과를 받을 명령은 페이지가 로드된 뒤에 호출하세요.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>protocol</td><td>1 | 2</td><td><span class="priority-tag must">필수</span></td><td>플레이어 통신 규약 버전</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="broadcastStatusChange">
    <div class="event-card-header">
      <span class="event-name auto">broadcastStatusChange</span>
      <span class="event-trigger auto">방송 상태 변경</span>
    </div>
    <div class="event-desc">방송 상태가 변경될 때마다 자동으로 전송됩니다. <code>broadcastStateCode</code>를 통해 현재 방송 상태를 파악할 수 있습니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>broadcastStateCode</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>방송 상태 코드. 예: <code>'onair'</code> · <code>'ready'</code> · <code>'vod'</code></td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="firstPlay">
    <div class="event-card-header">
      <span class="event-name auto">firstPlay</span>
      <span class="event-trigger auto">첫 재생</span>
    </div>
    <div class="event-desc">시청자가 방송에 입장한 후 영상이 최초로 재생될 때 한 번 전송됩니다. 플레이어의 로딩 화면이 사라진 뒤입니다. 첫 재생 시점 기록이나 온보딩 UI 표시 등에 활용합니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr class="void-row"><td colspan="4">값 없음</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="pvCountChange">
    <div class="event-card-header">
      <span class="event-name auto">pvCountChange</span>
      <span class="event-trigger auto">조회 수 변경</span>
    </div>
    <div class="event-desc">방송의 누적 조회 수가 바뀔 때마다 전송됩니다. 누적 조회 수를 자사몰 UI에 표시하는 데 활용합니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>pvCount</td><td>Number | null</td><td><span class="priority-tag must">필수</span></td><td>누적 조회 수. 집계 전이면 <code>null</code></td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="timeUpdate">
    <div class="event-card-header">
      <span class="event-name auto">timeUpdate</span>
      <span class="event-trigger auto">재생 위치 변경</span>
    </div>
    <div class="event-desc">라이브 또는 VOD의 재생 위치가 변경될 때마다 지속적으로 전송됩니다. 시청 시간 추적 등에 활용합니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>currentTime</td><td>Number</td><td><span class="priority-tag must">필수</span></td><td>영상 처음부터 센 재생 위치(초)</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="muteChange">
    <div class="event-card-header">
      <span class="event-name auto">muteChange</span>
      <span class="event-trigger auto">소리 상태 변경</span>
    </div>
    <div class="event-desc">플레이어의 음소거 상태가 변경될 때마다 전송됩니다. 자사몰에서 음소거 상태에 따라 별도 UI를 제어할 때 활용합니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>isMuted</td><td>Boolean</td><td><span class="priority-tag must">필수</span></td><td><code>true</code>: 소리 꺼짐 / <code>false</code>: 소리 켜짐</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="rewardCouponIssue">
    <div class="event-card-header">
      <span class="event-name auto">rewardCouponIssue</span>
      <span class="event-trigger auto">리워드 쿠폰 달성</span>
    </div>
    <div class="event-desc">리워드 조건 시간을 채웠을 때 달성한 쿠폰 목록과 함께 전송됩니다. 커스텀 쿠폰을 쓰도록 따로 설정한 파트너에만 전송되므로, 쓰려면 고객성공팀에 문의하세요. 달성한 쿠폰을 자사몰에서 발급할 때 활용합니다. 리워드 흐름은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-reward">리워드 연동</a>에 있습니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>couponList</td><td>Array</td><td><span class="priority-tag must">필수</span></td><td>달성한 쿠폰 목록</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- ════════════════════════ 클릭 이벤트 ════════════════════════ -->
<div class="event-group">
  <div class="event-group-title action">🟠 사용자 액션 이벤트 — 시청자가 특정 UI를 클릭할 때 전송</div>

  <div class="note-warn" style="margin:0 0 16px;">
    ⚠️ <span><strong>등록한 클릭은 자사몰 코드가 모두 처리합니다.</strong> 등록하면 아래 「등록하지 않으면」 동작은 실행되지 않습니다. 이벤트 값의 <code>broadcastId</code>로 방송마다 처리를 구분할 수 있습니다.</span>
  </div>

  <div class="event-card" id="productClick">
    <div class="event-card-header">
      <span class="event-name action">productClick</span>
      <span class="event-trigger action">상품 클릭</span>
    </div>
    <div class="event-desc">플레이어 내 상품을 클릭할 때 전송됩니다. 등록하지 않으면 웹 SDK가 <code>linkUrl</code>로 이동합니다. 자세한 구현은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-product-click">상품 클릭 연동 가이드</a>에 있습니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>linkUrl</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>상품 페이지 주소</td></tr>
        <tr><td>price</td><td>Number | String | null</td><td><span class="priority-tag must">필수</span></td><td>상품 가격</td></tr>
        <tr><td>externalProductId</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>어드민에 등록한 외부 상품 코드. 등록하지 않은 상품은 <code>null</code></td></tr>
        <tr><td>isSoldout</td><td>Boolean</td><td><span class="priority-tag must">필수</span></td><td>품절 여부</td></tr>
        <tr><td>scheme</td><td>{ url, webUrl }</td><td><span class="priority-tag optional">선택</span></td><td>앱 웹뷰로 연 자사몰 페이지에서, 어드민에 앱스킴을 넣은 항목을 클릭할 때만 들어 있습니다. <code>url</code> 앱스킴 · <code>webUrl</code> 웹 주소</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="productLayerClick">
    <div class="event-card-header">
      <span class="event-name action">productLayerClick</span>
      <span class="event-trigger action">상품 레이어 클릭</span>
    </div>
    <div class="event-desc">플레이어 내 상품 레이어를 클릭할 때 전송됩니다. 등록하지 않으면 플레이어가 처리합니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>externalProductId</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>외부 상품 코드</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="cartClick">
    <div class="event-card-header">
      <span class="event-name action">cartClick</span>
      <span class="event-trigger action">장바구니 클릭</span>
    </div>
    <div class="event-desc">플레이어 내 상품의 장바구니 버튼을 클릭할 때 전송됩니다. <code>externalProductId</code>로 자사몰 상품을 식별하고 장바구니 담기 처리를 수행합니다. 등록하지 않으면 플레이어가 상품 시트를 닫습니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>externalProductId</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>외부 상품 코드</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="bannerClick">
    <div class="event-card-header">
      <span class="event-name action">bannerClick</span>
      <span class="event-trigger action">배너 클릭</span>
    </div>
    <div class="event-desc">플레이어 내 배너를 클릭할 때 전송됩니다. 등록하지 않으면 웹 SDK가 <code>linkUrl</code>로 이동하고, <code>tel:</code> 배너는 휴대폰에서 전화를 겁니다. 다른 동작이 필요하면 등록해 커스텀 동작을 정의하세요.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>bannerId</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>배너 ID</td></tr>
        <tr><td>linkUrl</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>배너 링크 주소</td></tr>
        <tr><td>scheme</td><td>{ url, webUrl }</td><td><span class="priority-tag optional">선택</span></td><td>앱 웹뷰로 연 자사몰 페이지에서, 어드민에 앱스킴을 넣은 항목을 클릭할 때만 들어 있습니다. <code>url</code> 앱스킴 · <code>webUrl</code> 웹 주소</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="slotBannerClick">
    <div class="event-card-header">
      <span class="event-name action">slotBannerClick</span>
      <span class="event-trigger action">슬롯 배너 클릭</span>
    </div>
    <div class="event-desc">슬롯 배너를 클릭할 때 전송됩니다. 등록하지 않으면 웹 SDK가 <code>target</code>에 따라 같은 창 또는 새 창으로 엽니다. 등록했다면 <code>target</code>으로 현재 창 또는 새 창 여부를 구분하세요.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>slotBannerId</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>슬롯 배너 ID</td></tr>
        <tr><td>url</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>이동할 주소. 앱스킴 클릭이면 앱스킴 주소</td></tr>
        <tr><td>target</td><td>'BLANK' | 'SELF'</td><td><span class="priority-tag must">필수</span></td><td><code>'BLANK'</code>: 새 창 / <code>'SELF'</code>: 같은 창</td></tr>
        <tr><td>scheme</td><td>{ url, webUrl }</td><td><span class="priority-tag optional">선택</span></td><td>앱 웹뷰로 연 자사몰 페이지에서, 어드민에 앱스킴을 넣은 항목을 클릭할 때만 들어 있습니다. <code>url</code> 앱스킴 · <code>webUrl</code> 웹 주소</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="couponClick">
    <div class="event-card-header">
      <span class="event-name action">couponClick</span>
      <span class="event-trigger action">쿠폰 클릭</span>
    </div>
    <div class="event-desc">쿠폰 버튼 클릭 시 전송됩니다. <code>couponType</code>으로 처리 방식을 구분합니다. <code>apiDownload</code> 쿠폰은 전송되지 않습니다. 자세한 구현은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-coupon">쿠폰 연동 가이드</a>에 있습니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>couponType</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td><code>'link'</code> · <code>'newWindow'</code> · <code>'download'</code> · <code>'custom'</code></td></tr>
        <tr><td>couponCode</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>쿠폰 코드</td></tr>
        <tr><td>couponId</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>쿠폰 ID</td></tr>
        <tr><td>couponName</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>쿠폰 이름</td></tr>
        <tr><td>linkUrl</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>이동할 주소</td></tr>
        <tr><td>metaData</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>사용자 정의 데이터(JSON 문자열)</td></tr>
        <tr><td>scheme</td><td>{ url, webUrl }</td><td><span class="priority-tag optional">선택</span></td><td>앱 웹뷰로 연 자사몰 페이지에서, 어드민에 앱스킴을 넣은 항목을 클릭할 때만 들어 있습니다. <code>url</code> 앱스킴 · <code>webUrl</code> 웹 주소</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="rewardClick">
    <div class="event-card-header">
      <span class="event-name action">rewardClick</span>
      <span class="event-trigger action">리워드 클릭</span>
    </div>
    <div class="event-desc">리워드 달성 후 CLICK 버튼을 클릭할 때 전송됩니다. 등록하지 않으면 웹 SDK가 <code>linkUrl</code>로 이동합니다. 자세한 구현은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-reward">리워드 연동 가이드</a>에 있습니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>linkUrl</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>리워드 연결 URL</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="shareClick">
    <div class="event-card-header">
      <span class="event-name action">shareClick</span>
      <span class="event-trigger action">공유 클릭</span>
    </div>
    <div class="event-desc">공유하기 버튼 클릭 시 전송됩니다. 공유 URL과 방송 정보로 자사몰의 공유 기능을 구성할 때 등록하세요. 등록하지 않으면 웹 SDK가 플레이어를 연 자사몰 페이지 주소를 복사하거나 기기 공유 창을 띄웁니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>broadcastName</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>방송 이름</td></tr>
        <tr><td>broadcastThumbnailUrl</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>방송 썸네일 이미지 주소</td></tr>
        <tr><td>linkUrl</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>방송 공유 주소</td></tr>
        <tr><td>shortUrl</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>방송 단축 주소</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="loginClick">
    <div class="event-card-header">
      <span class="event-name action">loginClick</span>
      <span class="event-trigger action">로그인 버튼 클릭</span>
    </div>
    <div class="event-desc">게스트가 채팅·쿠폰 등 로그인이 필요한 기능에 접근할 때 로그인 버튼을 클릭하면 전송됩니다. 로그인이 요청된 라이브·상점 정보가 함께 전달됩니다. 등록하지 않으면 로그인 버튼을 눌러도 이동하지 않으므로, 자사몰은 반드시 등록하세요. 자세한 구현은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-login">로그인 연동 가이드</a>에 있습니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>shopId</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>상점 ID</td></tr>
        <tr><td>shopName</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>상점 이름</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="closeClick">
    <div class="event-card-header">
      <span class="event-name action">closeClick</span>
      <span class="event-trigger action">닫기 클릭</span>
    </div>
    <div class="event-desc">플레이어의 닫기 버튼을 클릭할 때 전송됩니다. 등록하지 않으면 웹 SDK가 플레이어를 닫습니다. 이전 페이지로 이동하는 등 다른 처리가 필요할 때 등록하세요.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="pipClick">
    <div class="event-card-header">
      <span class="event-name action">pipClick</span>
      <span class="event-trigger action">PIP 버튼 (앱 웹뷰)</span>
    </div>
    <div class="event-desc">앱 웹뷰에서 PIP(Picture-in-Picture) 버튼 클릭 시 전송됩니다. 버튼은 어드민 PIP 설정을 켠 방송에서 보이고, 클릭 시 플레이어가 PIP 화면 배치로 바뀝니다. PIP 기능 자체는 앱에서 별도 개발이 필요합니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="floatingClick">
    <div class="event-card-header">
      <span class="event-name action">floatingClick · floatingCloseClick · floatingFullscreenClick</span>
      <span class="event-trigger action">플로팅 버튼</span>
    </div>
    <div class="event-desc">플로팅 플레이어의 버튼을 클릭할 때 전송됩니다. 등록하지 않았을 때의 동작은 <a class="sl-link" href="/docs/saucelive-player-web-library-floating-buttons">버튼 동작 · 이벤트 추적</a>에 있습니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="notificationRequest">
    <div class="event-card-header">
      <span class="event-name action">notificationRequest</span>
      <span class="event-trigger action">알림 신청 · 해제</span>
    </div>
    <div class="event-desc">라이브 예고 플레이어에서 사용자가 알림 신청·해제를 클릭할 때 전송됩니다. 자사몰은 처리 결과를 <code>respondToNotification</code> 명령으로 플레이어에 다시 전송합니다. 전체 흐름은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-notification">라이브 알림 버튼 연동 가이드</a>에 있습니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>requestId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td><code>respondToNotification</code>에 넘길 요청 ID</td></tr>
        <tr><td>state</td><td>'on' | 'off'</td><td><span class="priority-tag must">필수</span></td><td>신청 · 해제</td></tr>
        <tr><td>programmingStartDt</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>라이브 시작 예정 시간(UTC)</td></tr>
        <tr><td>programmingEndDt</td><td>String | null</td><td><span class="priority-tag must">필수</span></td><td>라이브 종료 예정 시간(UTC)</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- ════════════════════════ 명령 ════════════════════════ -->
<div class="event-group">
  <div class="event-group-title action">🟢 명령 — 자사몰이 플레이어로 전송하고 Promise를 돌려받음</div>

  <div class="event-card" id="respondToNotification">
    <div class="event-card-header">
      <span class="event-name action">respondToNotification</span>
      <span class="event-trigger action">알림 결과 돌려주기</span>
    </div>
    <div class="event-desc">자사몰의 알림 신청·해제 처리가 끝나면 결과와 함께 전송합니다. 실패·취소도 전송하세요. 플레이어는 결과를 받을 때까지 시간 제한 없이 알림 버튼을 잠급니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>인자</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>requestId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td><code>notificationRequest</code>로 받은 요청 ID</td></tr>
        <tr><td>result</td><td>'success' | 'fail' | 'cancel'</td><td><span class="priority-tag must">필수</span></td><td>처리 결과. 그 밖의 값이면 <code>INVALID_OPTIONS</code>로 실패합니다</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="enterAsGuest">
    <div class="event-card-header">
      <span class="event-name action">enterAsGuest</span>
      <span class="event-trigger action">게스트로 들어가기</span>
    </div>
    <div class="event-desc">시청자를 게스트로 전환합니다. 자사몰 로그아웃을 플레이어에 반영할 때 사용합니다. <code>logOut</code>과 동작이 같습니다. <a class="sl-link" href="/docs/saucelive-player-web-library-authentication-logout">로그아웃 처리</a></div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>인자</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr class="void-row"><td colspan="4">인자 없음</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="play">
    <div class="event-card-header">
      <span class="event-name action">play · pause · playLive</span>
      <span class="event-trigger action">재생 · 정지 · 라이브 지점</span>
    </div>
    <div class="event-desc">재생 · 정지 · 라이브 지점으로 이동합니다. 플레이어가 닫힌 동안 호출하면 <code>NOT_OPEN</code>으로 실패합니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>인자</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr class="void-row"><td colspan="4">인자 없음</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="mute">
    <div class="event-card-header">
      <span class="event-name action">mute · unmute</span>
      <span class="event-trigger action">소리 끄기 · 켜기</span>
    </div>
    <div class="event-desc">플레이어 소리를 끄거나 켭니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>인자</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr class="void-row"><td colspan="4">인자 없음</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="restoreFocus">
    <div class="event-card-header">
      <span class="event-name action">restoreFocus</span>
      <span class="event-trigger action">포커스 돌려놓기</span>
    </div>
    <div class="event-desc">플레이어 안 요소로 포커스를 돌려놓습니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>인자</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>elementId</td><td>String</td><td><span class="priority-tag optional">선택</span></td><td>닫힌 플레이어 창 이름. 그 창을 연 버튼으로 포커스가 돌아갑니다. 생략하면 포커스를 이동하지 않습니다.<br>예: <code>'share-bottom-sheet'</code>(공유 버튼)</td></tr>
        <tr><td>delayMs</td><td>Number</td><td><span class="priority-tag optional">선택</span></td><td>돌려놓기까지 기다릴 시간(ms)</td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div class="event-card" id="showToast">
    <div class="event-card-header">
      <span class="event-name action">showToast</span>
      <span class="event-trigger action">알림 문구 띄우기</span>
    </div>
    <div class="event-desc">플레이어 안에 알림 문구를 띄웁니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>인자</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
        <tr><td>문구</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>띄울 문구</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<!-- 상태 이벤트 로그 예시 -->
<div style="margin-bottom:48px;">
  <div style="font-size:1.1rem;font-weight:800;color:var(--text-dark);margin-bottom:6px;display:flex;align-items:center;gap:8px;">
    <span style="display:inline-block;width:3px;height:18px;background:var(--brand);border-radius:2px;flex-shrink:0;"></span>
    전체 이벤트 리스너 예시
  </div>
  <p style="font-size:.92rem;color:var(--text-mid);margin-bottom:16px;line-height:1.7;padding-left:11px;">라이프사이클 이벤트를 <code>console.log</code>로 확인하는 디버깅용 리스너입니다. 개발 초기 단계용입니다. 클릭 이벤트는 실제 처리 함수를 만든 뒤 하나씩 등록하세요.</p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript — 이벤트 디버깅 리스너</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre><span class="c">// 라이프사이클 이벤트만 로그로 확인한다. 클릭 이벤트를 등록하면 그 클릭의 기본 동작이 실행되지 않는다</span>
[<span class="s">'ready'</span>, <span class="s">'broadcastStatusChange'</span>, <span class="s">'firstPlay'</span>, <span class="s">'pvCountChange'</span>, <span class="s">'timeUpdate'</span>, <span class="s">'muteChange'</span>, <span class="s">'rewardCouponIssue'</span>]
  .<span class="fn">forEach</span>((name) =&gt; {
    SauceLive.<span class="fn">Player</span>(<span class="s">'on'</span>, name, (e) =&gt; console.<span class="fn">log</span>(name, e))
  })</pre>
  </div>
</div>

<div class="divider"></div>

<!-- ════════════════════════ 앱 웹뷰 이름 ════════════════════════ -->
<div id="sl-webview-names" style="scroll-margin-top:16px;">
  <div style="font-size:1.1rem;font-weight:800;color:var(--text-dark);margin-bottom:6px;display:flex;align-items:center;gap:8px;">
    <span style="display:inline-block;width:3px;height:18px;background:var(--brand);border-radius:2px;flex-shrink:0;"></span>
    앱 웹뷰 이름
  </div>
  <p style="font-size:.92rem;color:var(--text-mid);margin-bottom:16px;line-height:1.7;padding-left:11px;">앱이 플레이어 주소를 웹뷰로 바로 열 때 네이티브 브릿지로 주고받는 이름입니다. 위의 웹 SDK <code>on()</code> 이벤트·명령과는 다른 이름이고, 웹 SDK를 설치한 자사몰 페이지에서는 쓰지 않습니다. 웹 SDK 없이 플레이어를 iframe으로 넣은 페이지도 같은 이름을 씁니다. 앱이 그 이름을 등록하지 않았으면 부모 페이지가 <code>postMessage</code>로 받습니다(<a class="sl-link" href="/docs/saucelive-player-web-advanced-iframe">iframe 연동 가이드</a>).<br>
  브릿지 등록과 보내는 방법은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-webview">앱 웹뷰 브릿지</a>에 있습니다.</p>

  <div class="event-group" style="margin-bottom:32px;">
    <div class="event-group-title scheme">🟣 플레이어 → 앱: 플레이어가 호출하는 이름</div>
    <p style="font-size:.92rem;color:var(--text-mid);margin-bottom:16px;line-height:1.7;padding-left:11px;">플레이어가 앱 브릿지로 보내는 이름과 값입니다. 앱은 받을 이름만 등록하세요. 오른쪽 열은 웹 SDK를 설치한 자사몰 페이지에서 같은 일을 받는 이벤트입니다.<br>
    <code>…Scheme</code> 이름은 어드민에 앱스킴을 넣은 항목을 클릭할 때 호출됩니다. 앱은 <code>url</code>(쿠폰은 <code>schemeUrl</code>)의 앱스킴을 열고, 열지 못하면 <code>webUrl</code>로 이동하세요.</p>
    <div class="diag-scroll">
      <table class="diag-table">
        <thead><tr><th>이름</th><th style="min-width:200px;">값</th><th style="min-width:180px;">자사몰 페이지에서는</th></tr></thead>
        <tbody>
          <tr><td><code>sauceflexEnter</code></td><td>없음</td><td><code>ready</code></td></tr>
          <tr><td><code>sauceflexBroadcastStatus</code></td><td><code>broadcastStateCode</code></td><td><code>broadcastStatusChange</code></td></tr>
          <tr><td><code>sauceflexFirstPlay</code></td><td>없음</td><td><code>firstPlay</code></td></tr>
          <tr><td><code>sauceflexUpdatePvCount</code></td><td><code>pvCount</code></td><td><code>pvCountChange</code></td></tr>
          <tr><td><code>sauceflexSendPlayTime</code></td><td><code>position</code>(초)</td><td><code>timeUpdate</code></td></tr>
          <tr><td><code>sauceflexPlayerMuteStatus</code></td><td><code>isMute</code></td><td><code>muteChange</code></td></tr>
          <tr><td><code>sauceflexIssueCoupon</code></td><td>쿠폰 목록(배열)</td><td><code>rewardCouponIssue</code></td></tr>
          <tr><td><code>sauceflexMoveLogin</code></td><td>Android 없음(설정에 따라 일부 파트너는 JSON 문자열) · iOS <code>broadcastId</code> · <code>shopId</code> · <code>shopName</code>. 앱은 로그인 뒤 <code>accessToken</code> 쿼리를 붙인 플레이어 주소를 다시 불러옴</td><td><code>loginClick</code></td></tr>
          <tr><td><code>sauceflexMoveProduct</code></td><td><code>linkUrl</code> · <code>broadcastIdx</code> · <code>price</code> · <code>externalProductId</code> · <code>isSoldout</code></td><td><code>productClick</code></td></tr>
          <tr><td><code>sauceflexProductAndroidScheme</code><br><code>sauceflexProductIosScheme</code></td><td><code>sauceflexMoveProduct</code>의 <code>linkUrl</code> 대신 <code>url</code>(앱스킴) · <code>webUrl</code></td><td><code>productClick</code></td></tr>
          <tr><td><code>sauceflexMoveProductLayer</code></td><td><code>externalProductId</code></td><td><code>productLayerClick</code></td></tr>
          <tr><td><code>sauceflexMoveCart</code></td><td><code>externalProductId</code></td><td><code>cartClick</code></td></tr>
          <tr><td><code>sauceflexMoveBanner</code></td><td><code>linkUrl</code> · <code>broadcastIdx</code> · <code>bannerId</code></td><td><code>bannerClick</code></td></tr>
          <tr><td><code>sauceflexBannerAndroidScheme</code><br><code>sauceflexBannerIosScheme</code></td><td><code>url</code> · <code>broadcastIdx</code> · <code>bannerId</code> · <code>webUrl</code></td><td><code>bannerClick</code></td></tr>
          <tr><td><code>sauceflexMoveSlotBanner</code></td><td><code>slotBannerId</code> · <code>broadcastId</code> · <code>url</code> · <code>webUrlTargetTypeCode</code>(<code>'BLANK'</code> · <code>'SELF'</code>)</td><td><code>slotBannerClick</code></td></tr>
          <tr><td><code>sauceflexSlotBannerAndroidScheme</code><br><code>sauceflexSlotBannerIosScheme</code></td><td><code>sauceflexMoveSlotBanner</code> 값 · <code>webUrl</code>. <code>url</code>은 앱스킴</td><td><code>slotBannerClick</code></td></tr>
          <tr><td><code>sauceflexMoveCoupon</code></td><td><code>broadcastIdx</code> · <code>couponType</code> · <code>couponCode</code> · <code>couponId</code> · <code>couponName</code> · <code>linkUrl</code> · <code>metaData</code>. <code>apiDownload</code> 쿠폰은 플레이어가 API를 직접 호출하므로 호출하지 않음</td><td><code>couponClick</code></td></tr>
          <tr><td><code>sauceflexCouponAndroidScheme</code><br><code>sauceflexCouponIosScheme</code></td><td><code>sauceflexMoveCoupon</code> 값 · <code>schemeUrl</code></td><td><code>couponClick</code></td></tr>
          <tr><td><code>sauceflexMoveReward</code></td><td><code>broadcastIdx</code> · <code>linkUrl</code></td><td><code>rewardClick</code></td></tr>
          <tr><td><code>sauceflexOnShare</code></td><td><code>linkUrl</code> · <code>shortUrl</code> · <code>broadcastIdx</code> · <code>broadcastThumbnailUrl</code> · <code>broadcastName</code></td><td><code>shareClick</code></td></tr>
          <tr><td><code>sauceflexMoveExit</code></td><td>없음</td><td><code>closeClick</code></td></tr>
          <tr><td><code>sauceflexPictureInPicture</code></td><td>없음. PIP 창은 앱이 구현</td><td><code>pipClick</code></td></tr>
          <tr><td><code>sauceflexTurnOnNotification</code><br><code>sauceflexTurnOffNotification</code></td><td><code>accessToken</code> · <code>broadcastId</code> · <code>broadcastUrl</code> · <code>memberId</code> · <code>partnerUniqueId</code> · <code>programmingStartDt</code> · <code>programmingEndDt</code></td><td><code>notificationRequest</code></td></tr>
          <tr><td><code>sauceflexSendAppsFlyerEvent</code></td><td><code>event</code> · <code>params</code></td><td>없음</td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <div class="event-group" style="margin-bottom:48px;">
    <div class="event-group-title scheme">🟣 앱 → 플레이어: 앱이 플레이어로 보내는 이름</div>
    <p style="font-size:.92rem;color:var(--text-mid);margin-bottom:16px;line-height:1.7;padding-left:11px;">앱이 웹뷰에서 <code>window.postMessage(JSON.stringify({ key, params }), '*')</code>로 보내는 <code>key</code>와 <code>params</code>입니다.</p>
    <div class="diag-scroll">
      <table class="diag-table">
        <thead><tr><th>이름</th><th style="min-width:200px;">값</th><th style="min-width:180px;">자사몰 페이지에서는</th></tr></thead>
        <tbody>
          <tr><td><code>sauceflexEnterAsGuest</code></td><td>없음</td><td><code>enterAsGuest</code>. <code>sauceflexEnter</code>를 받은 직후에만 반영</td></tr>
          <tr><td><code>sauceflexTurnOnNotificationCallback</code><br><code>sauceflexTurnOffNotificationCallback</code></td><td><code>broadcastId</code> · <code>result</code>(<code>'success'</code> · <code>'fail'</code> · <code>'cancel'</code>). 보내지 않으면 알림 버튼이 잠긴 채 남음</td><td><code>respondToNotification</code></td></tr>
          <tr><td><code>sauceflexPlay</code><br><code>sauceflexPause</code><br><code>sauceflexPlayLive</code></td><td>없음</td><td><code>play</code> · <code>pause</code> · <code>playLive</code></td></tr>
          <tr><td><code>sauceflexFloatingModeMuteOn</code><br><code>sauceflexFloatingModeMuteOff</code></td><td>없음</td><td><code>mute</code> · <code>unmute</code></td></tr>
          <tr><td><code>sauceflexFocusBack</code></td><td><code>elementId</code> · <code>delayMsec</code></td><td><code>restoreFocus</code></td></tr>
          <tr><td><code>sauceflexOpenCustomToast</code></td><td>문구(문자열)</td><td><code>showToast</code></td></tr>
          <tr><td><code>sauceFlexPIP</code></td><td><code>true</code> PIP 시작 · <code>false</code> PIP 해제</td><td>없음</td></tr>
          <tr><td><code>sauceflexWebviewReloading</code></td><td>없음</td><td>없음. Android에서 재생을 다시 시작</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<!-- 다음 단계 -->
<a href="/docs/saucelive-player-web-bridge-webview" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">📱 앱 웹뷰 브릿지 — 앱이 웹뷰로 플레이어를 열 때 앱이 할 일</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
