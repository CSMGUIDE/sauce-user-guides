---
title: 브릿지 이벤트 레퍼런스
excerpt: '자사몰에서 처리할 수 있는 브릿지 이벤트의 `key`와 `params` 구조입니다. 웹 환경에서는 `window.postMessage` 리스너의 `jsonData.key`로, Android에서는 `@JavascriptInterface`로, iOS에서는 `WKScriptMessageHandler`로 동일한 이벤트를 수신합니다.'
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
    <div class="meta-chip"><span>📋</span> 사전조건: <a class="sl-link" href="/docs/saucelive-player-web-bridge">브릿지 이벤트 연동</a> 완료</div>
</div>

<!-- TOC -->
<div class="toc">
  <div class="toc-title">목차</div>
  <div class="toc-group">
    <div class="toc-group-label">🔵 라이프사이클</div>
    <div class="toc-chips">
      <a href="#sauceflexEnter" class="toc-chip auto"><span class="toc-chip-key">sauceflexEnter</span><span class="toc-chip-ko">방송 진입</span></a>
      <a href="#sauceflexBroadcastStatus" class="toc-chip auto"><span class="toc-chip-key">sauceflexBroadcastStatus</span><span class="toc-chip-ko">방송 상태 변경</span></a>
      <a href="#sauceflexSendPlayTime" class="toc-chip auto"><span class="toc-chip-key">sauceflexSendPlayTime</span><span class="toc-chip-ko">시청 시간 전송</span></a>
      <a href="#sauceflexFirstPlay" class="toc-chip auto"><span class="toc-chip-key">sauceflexFirstPlay</span><span class="toc-chip-ko">첫 재생</span></a>
      <a href="#sauceflexUpdatePvCount" class="toc-chip auto"><span class="toc-chip-key">sauceflexUpdatePvCount</span><span class="toc-chip-ko">PV 수 변경</span></a>
      <a href="#sauceflexPlayerMuteStatus" class="toc-chip auto"><span class="toc-chip-key">sauceflexPlayerMuteStatus</span><span class="toc-chip-ko">음소거 상태 변경</span></a>
    </div>
  </div>
  <div class="toc-group">
    <div class="toc-group-label">🟠 사용자 액션</div>
    <div class="toc-chips">
      <a href="#sauceflexMoveExit" class="toc-chip action"><span class="toc-chip-key">sauceflexMoveExit</span><span class="toc-chip-ko">나가기</span></a>
      <a href="#sauceflexMoveLogin" class="toc-chip action"><span class="toc-chip-key">sauceflexMoveLogin</span><span class="toc-chip-ko">로그인 요청</span></a>
      <a href="#sauceflexMoveProduct" class="toc-chip action"><span class="toc-chip-key">sauceflexMoveProduct</span><span class="toc-chip-ko">상품 클릭</span></a>
      <a href="#sauceflexMoveCart" class="toc-chip action"><span class="toc-chip-key">sauceflexMoveCart</span><span class="toc-chip-ko">장바구니 클릭</span></a>
      <a href="#sauceflexMoveBanner" class="toc-chip action"><span class="toc-chip-key">sauceflexMoveBanner</span><span class="toc-chip-ko">배너 클릭</span></a>
      <a href="#sauceflexMoveSlotBanner" class="toc-chip action"><span class="toc-chip-key">sauceflexMoveSlotBanner</span><span class="toc-chip-ko">슬롯 배너 클릭</span></a>
      <a href="#sauceflexOnShare" class="toc-chip action"><span class="toc-chip-key">sauceflexOnShare</span><span class="toc-chip-ko">공유하기</span></a>
      <a href="#sauceflexPictureInPicture" class="toc-chip action"><span class="toc-chip-key">sauceflexPictureInPicture</span><span class="toc-chip-ko">PIP 전환</span></a>
      <a href="#sauceflexMoveCoupon" class="toc-chip action"><span class="toc-chip-key">sauceflexMoveCoupon</span><span class="toc-chip-ko">쿠폰 클릭</span></a>
      <a href="#sauceflexMoveReward" class="toc-chip action"><span class="toc-chip-key">sauceflexMoveReward</span><span class="toc-chip-ko">리워드 클릭</span></a>
    </div>
  </div>
  <div class="toc-group">
    <div class="toc-group-label">🟣 앱스킴 (WebView 전용)</div>
    <div class="toc-chips">
      <a href="#sauceflexBannerAndroidScheme" class="toc-chip scheme"><span class="toc-chip-key">sauceflexBannerAndroidScheme</span><span class="toc-chip-ko">배너 · Android</span></a>
      <a href="#sauceflexBannerIosScheme" class="toc-chip scheme"><span class="toc-chip-key">sauceflexBannerIosScheme</span><span class="toc-chip-ko">배너 · iOS</span></a>
      <a href="#sauceflexProductAndroidScheme" class="toc-chip scheme"><span class="toc-chip-key">sauceflexProductAndroidScheme</span><span class="toc-chip-ko">상품 · Android</span></a>
      <a href="#sauceflexProductIosScheme" class="toc-chip scheme"><span class="toc-chip-key">sauceflexProductIosScheme</span><span class="toc-chip-ko">상품 · iOS</span></a>
      <a href="#sauceflexSlotBannerAndroidScheme" class="toc-chip scheme"><span class="toc-chip-key">sauceflexSlotBannerAndroidScheme</span><span class="toc-chip-ko">슬롯 배너 · Android</span></a>
      <a href="#sauceflexSlotBannerIosScheme" class="toc-chip scheme"><span class="toc-chip-key">sauceflexSlotBannerIosScheme</span><span class="toc-chip-ko">슬롯 배너 · iOS</span></a>
      <a href="#sauceflexCouponAndroidScheme" class="toc-chip scheme"><span class="toc-chip-key">sauceflexCouponAndroidScheme</span><span class="toc-chip-ko">쿠폰 · Android</span></a>
      <a href="#sauceflexCouponIosScheme" class="toc-chip scheme"><span class="toc-chip-key">sauceflexCouponIosScheme</span><span class="toc-chip-ko">쿠폰 · iOS</span></a>
    </div>
  </div>
  <div class="toc-group">
    <div class="toc-group-label">🟢 알림 · 포커스 제어</div>
    <div class="toc-chips">
      <a href="#sauceflexFocusBack" class="toc-chip action"><span class="toc-chip-key">sauceflexFocusBack</span><span class="toc-chip-ko">포커스 복구</span></a>
      <a href="#sauceflexTurnOnNotification" class="toc-chip action"><span class="toc-chip-key">sauceflexTurnOnNotification</span><span class="toc-chip-ko">알림 받기</span></a>
      <a href="#sauceflexTurnOffNotification" class="toc-chip action"><span class="toc-chip-key">sauceflexTurnOffNotification</span><span class="toc-chip-ko">알림 해제</span></a>
      <a href="#sauceflexTurnOnNotificationCallback" class="toc-chip action"><span class="toc-chip-key">sauceflexTurnOnNotificationCallback</span><span class="toc-chip-ko">알림 받기 콜백</span></a>
      <a href="#sauceflexTurnOffNotificationCallback" class="toc-chip action"><span class="toc-chip-key">sauceflexTurnOffNotificationCallback</span><span class="toc-chip-ko">알림 해제 콜백</span></a>
    </div>
  </div>
  <div class="toc-group" style="margin-bottom:0;">
    <div class="toc-group-label">🚪 세션 제어</div>
    <div class="toc-chips">
      <a href="#sauceflexEnterAsGuest" class="toc-chip action"><span class="toc-chip-key">sauceflexEnterAsGuest</span><span class="toc-chip-ko">게스트 진입</span></a>
    </div>
  </div>
</div>

<!-- ════════════════════════ 라이프사이클 ═══════════════════════ -->
<div class="event-group">
  <div class="event-group-title auto">🔵 라이프사이클 이벤트 — 사용자 액션 없이 플레이어가 자동 전송</div>

  <!-- sauceflexEnter -->
  <div class="event-card" id="sauceflexEnter">
    <div class="event-card-header">
      <span class="event-name auto">sauceflexEnter</span>
      <span class="event-trigger auto">페이지 진입 시 자동</span>
    </div>
    <div class="event-desc">방송 페이지에 진입하면 자동으로 호출됩니다. 시청자의 방송 입장 시점을 감지하는 데 활용합니다.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody><tr class="void-row"><td colspan="4">params 없음 (Void)</td></tr></tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexBroadcastStatus -->
  <div class="event-card" id="sauceflexBroadcastStatus">
    <div class="event-card-header">
      <span class="event-name auto">sauceflexBroadcastStatus</span>
      <span class="event-trigger auto">방송 상태 변경 시 자동</span>
    </div>
    <div class="event-desc">방송 상태가 변경될 때마다 자동으로 호출됩니다. <code>broadcastStateCode</code>를 통해 현재 방송 상태를 파악할 수 있습니다.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr>
          <td>broadcastStateCode</td><td>BroadcastStateCode</td><td><span class="priority-tag must">필수</span></td><td>현재 방송 상태 코드. 가능한 값은 어드민 문서에 있습니다.</td>
        </tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexSendPlayTime -->
  <div class="event-card" id="sauceflexSendPlayTime">
    <div class="event-card-header">
      <span class="event-name auto">sauceflexSendPlayTime</span>
      <span class="event-trigger auto">재생 위치 변경 시 자동</span>
    </div>
    <div class="event-desc">라이브 또는 VOD의 재생 위치가 변경될 때마다 지속적으로 전송됩니다. 시청 시간 추적 등에 활용합니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
          <tr>
            <td>position</td><td>Number</td><td><span class="priority-tag must">필수</span></td><td>현재 영상 재생 위치 (초 단위)</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>

  <!-- sauceflexFirstPlay -->
  <div class="event-card" id="sauceflexFirstPlay">
    <div class="event-card-header">
      <span class="event-name auto">sauceflexFirstPlay</span>
      <span class="event-trigger auto">첫 재생 시 자동</span>
    </div>
    <div class="event-desc">시청자가 방송에 입장한 후 영상이 최초로 재생될 때 한 번 전송됩니다. 첫 재생 시점 기록이나 온보딩 UI 표시 등에 활용합니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody><tr class="void-row"><td colspan="4">params 없음 (Void)</td></tr></tbody>
      </table>
    </div>
  </div>

  <!-- sauceflexUpdatePvCount -->
  <div class="event-card" id="sauceflexUpdatePvCount">
    <div class="event-card-header">
      <span class="event-name auto">sauceflexUpdatePvCount</span>
      <span class="event-trigger auto">PV 수 변경 시 자동</span>
    </div>
    <div class="event-desc">방송의 PV(Page View) 수가 업데이트될 때마다 전송됩니다. 현재 시청자 수를 자사몰 UI에 표시하는 데 활용합니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
          <tr><td>pvCount</td><td>Number | null</td><td><span class="priority-tag optional">선택</span></td><td>현재 PV 수. 집계 중이거나 비공개인 경우 <code>null</code></td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <!-- sauceflexPlayerMuteStatus -->
  <div class="event-card" id="sauceflexPlayerMuteStatus">
    <div class="event-card-header">
      <span class="event-name auto">sauceflexPlayerMuteStatus</span>
      <span class="event-trigger auto">음소거 상태 변경 시 자동</span>
    </div>
    <div class="event-desc">플레이어의 음소거 상태가 변경될 때마다 전송됩니다. 자사몰에서 음소거 상태에 따라 별도 UI를 제어할 때 활용합니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
          <tr><td>isMute</td><td>Boolean</td><td><span class="priority-tag must">필수</span></td><td>음소거 여부. <code>true</code>: 음소거 / <code>false</code>: 소리 켜짐</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- ════════════════════════ 사용자 액션 ════════════════════════ -->
<div class="event-group">
  <div class="event-group-title action">🟠 사용자 액션 이벤트 — 시청자가 특정 UI를 클릭할 때 전송</div>

  <!-- sauceflexMoveExit -->
  <div class="event-card" id="sauceflexMoveExit">
    <div class="event-card-header">
      <span class="event-name action">sauceflexMoveExit</span>
      <span class="event-trigger action">나가기 버튼 클릭</span>
    </div>
    <div class="event-desc">방송 나가기 버튼을 클릭할 때 호출됩니다. 이전 페이지로 이동하거나 플레이어를 닫는 처리에 활용합니다.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody><tr class="void-row"><td colspan="4">params 없음 (Void)</td></tr></tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexMoveLogin -->
  <div class="event-card" id="sauceflexMoveLogin">
    <div class="event-card-header">
      <span class="event-name action">sauceflexMoveLogin</span>
      <span class="event-trigger action">로그인 버튼 클릭</span>
    </div>
    <div class="event-desc">게스트가 채팅·쿠폰 등 로그인이 필요한 기능에 접근할 때 로그인 버튼을 클릭하면 호출됩니다. 로그인이 요청된 라이브·상점 정보가 함께 전달됩니다. 자세한 구현은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-login">로그인 연동 가이드</a>에 있습니다.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>로그인이 요청된 라이브 ID</td></tr>
        <tr><td>shopId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브를 진행 중인 상점 ID</td></tr>
        <tr><td>shopName</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브를 진행 중인 상점 이름</td></tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexMoveProduct -->
  <div class="event-card" id="sauceflexMoveProduct">
    <div class="event-card-header">
      <span class="event-name action">sauceflexMoveProduct</span>
      <span class="event-trigger action">상품 클릭</span>
    </div>
    <div class="event-desc">플레이어 내 상품을 클릭할 때 전송됩니다. 자세한 구현은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-product-click">상품 클릭 연동 가이드</a>에 있습니다.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>linkUrl</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>상품 페이지 링크 URL</td></tr>
        <tr><td>broadcastIdx</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>price</td><td>String | Number</td><td><span class="priority-tag must">필수</span></td><td>상품 가격</td></tr>
        <tr><td>externalProductId</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>자사몰에서 등록한 상품 코드</td></tr>
        <tr><td>isSoldout</td><td>Boolean</td><td><span class="priority-tag must">필수</span></td><td>품절 여부</td></tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexMoveCart -->
  <div class="event-card" id="sauceflexMoveCart">
    <div class="event-card-header">
      <span class="event-name action">sauceflexMoveCart</span>
      <span class="event-trigger action">장바구니 버튼 클릭</span>
    </div>
    <div class="event-desc">플레이어 내 상품의 장바구니 버튼을 클릭할 때 전송됩니다. <code>externalProductId</code>로 자사몰 상품을 식별하고 장바구니 담기 처리를 수행합니다.</div>
    <div class="table-scroll">
      <table class="payload-table">
        <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
        <tbody>
          <tr><td>externalProductId</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>자사몰에서 등록한 상품 코드. 등록되지 않은 경우 <code>null</code></td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <!-- sauceflexMoveBanner -->
  <div class="event-card" id="sauceflexMoveBanner">
    <div class="event-card-header">
      <span class="event-name action">sauceflexMoveBanner</span>
      <span class="event-trigger action">배너 클릭</span>
    </div>
    <div class="event-desc">플레이어 내 배너를 클릭할 때 전송됩니다. 배너 링크로 이동하거나 커스텀 동작을 정의하세요.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>linkUrl</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>배너에 설정된 링크 URL</td></tr>
        <tr><td>broadcastIdx</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>bannerId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>배너 ID</td></tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexMoveSlotBanner -->
  <div class="event-card" id="sauceflexMoveSlotBanner">
    <div class="event-card-header">
      <span class="event-name action">sauceflexMoveSlotBanner</span>
      <span class="event-trigger action">슬롯 배너 클릭</span>
    </div>
    <div class="event-desc">슬롯 배너를 클릭할 때 전송됩니다. <code>webUrlTargetTypeCode</code>로 현재 창 또는 새 창 여부를 구분하세요.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>slotBannerId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>슬롯 배너 ID</td></tr>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>url</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>이동할 Web URL 링크</td></tr>
        <tr><td>webUrlTargetTypeCode</td><td>"BLANK" | "SELF"</td><td><span class="priority-tag must">필수</span></td><td><code>"BLANK"</code>: 새 창 / <code>"SELF"</code>: 현재 창</td></tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexOnShare -->
  <div class="event-card" id="sauceflexOnShare">
    <div class="event-card-header">
      <span class="event-name action">sauceflexOnShare</span>
      <span class="event-trigger action">공유하기 버튼 클릭</span>
    </div>
    <div class="event-desc">공유하기 버튼 클릭 시 전송됩니다. 공유 URL과 방송 정보로 자사몰의 공유 기능을 구성합니다.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>linkUrl</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>방송 공유 링크 URL</td></tr>
        <tr><td>shortUrl</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>방송 단축 링크</td></tr>
        <tr><td>broadcastIdx</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>broadcastThumbnailUrl</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>방송 썸네일 이미지 URL</td></tr>
        <tr><td>broadcastName</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>방송명</td></tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexPictureInPicture -->
  <div class="event-card" id="sauceflexPictureInPicture">
    <div class="event-card-header">
      <span class="event-name action">sauceflexPictureInPicture</span>
      <span class="event-trigger action">PIP 버튼 클릭 (WebView 전용)</span>
    </div>
    <div class="event-desc">PIP(Picture-in-Picture) 버튼 클릭 시 전송됩니다. 클릭 시 플레이어 내 버튼 UI가 자동으로 숨겨집니다. PIP 기능 자체는 자사몰에서 별도 개발이 필요합니다.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody><tr class="void-row"><td colspan="4">params 없음 (Void)</td></tr></tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexMoveCoupon -->
  <div class="event-card" id="sauceflexMoveCoupon">
    <div class="event-card-header">
      <span class="event-name action">sauceflexMoveCoupon</span>
      <span class="event-trigger action">쿠폰 버튼 클릭</span>
    </div>
    <div class="event-desc">쿠폰 버튼 클릭 시 전송됩니다. <code>couponType</code>으로 처리 방식을 구분합니다. 자세한 구현은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-coupon">쿠폰 연동 가이드</a>에 있습니다.</div>
    <div class="table-scroll">
        <table class="payload-table" style="min-width:640px;">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>broadcastIdx</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>couponType</td><td>'link' | 'newWindow' | 'download' | 'custom' | 'apiDownload'</td><td><span class="priority-tag must">필수</span></td><td>어드민에서 설정한 쿠폰 클릭 이벤트 유형</td></tr>
        <tr><td>couponCode</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>쿠폰 코드</td></tr>
        <tr><td>couponId</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>등록된 쿠폰 ID</td></tr>
        <tr><td>couponName</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>등록된 쿠폰명</td></tr>
        <tr><td>linkUrl</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>링크 이동 URL</td></tr>
        <tr><td>metaData</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>사용자 정의 데이터 (JSON 문자열)</td></tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexMoveReward -->
  <div class="event-card" id="sauceflexMoveReward">
    <div class="event-card-header">
      <span class="event-name action">sauceflexMoveReward</span>
      <span class="event-trigger action">리워드 CLICK 버튼 클릭</span>
    </div>
    <div class="event-desc">리워드 달성 후 CLICK 버튼을 클릭할 때 전송됩니다. 자세한 구현은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-reward">리워드 연동 가이드</a>에 있습니다.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>broadcastIdx</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>linkUrl</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브콘솔에서 설정한 리워드 연결 URL</td></tr>
      </tbody>
    </table>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- ════════════════════════ 앱스킴 ════════════════════════ -->
<div class="event-group">
  <div class="event-group-title scheme">🟣 앱스킴 이벤트 — WebView 환경에서 앱 전용 링크(앱스킴) 사용 시</div>

  <div class="note-limit">
    ❗ <span>앱스킴 이벤트는 <strong>네이티브 앱의 WebView 환경에서만</strong> 발생합니다. 어드민에서 해당 배너·상품·쿠폰에 앱스킴 URL이 설정된 경우에 전송되며, 앱 전용 링크 처리에 실패할 경우 <code>webUrl</code>로 폴백합니다.</span>
  </div>

  <!-- sauceflexBannerAndroidScheme -->
  <div class="event-card" id="sauceflexBannerAndroidScheme">
    <div class="event-card-header">
      <span class="event-name scheme">sauceflexBannerAndroidScheme</span>
      <span class="event-trigger scheme">배너 클릭 · Android</span>
    </div>
    <div class="event-desc">배너 클릭 시 Android 앱 전용 링크(앱스킴)가 설정된 경우 전송됩니다.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>url</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>Android 앱 전용 링크 (앱스킴 URL)</td></tr>
        <tr><td>broadcastIdx</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>bannerId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>배너 ID</td></tr>
        <tr><td>webUrl</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>앱스킴 실패 시 Fallback Web URL</td></tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexBannerIosScheme -->
  <div class="event-card" id="sauceflexBannerIosScheme">
    <div class="event-card-header">
      <span class="event-name scheme">sauceflexBannerIosScheme</span>
      <span class="event-trigger scheme">배너 클릭 · iOS</span>
    </div>
    <div class="event-desc">배너 클릭 시 iOS 앱 전용 링크(앱스킴)가 설정된 경우 전송됩니다.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>url</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>iOS 앱 전용 링크 (앱스킴 URL)</td></tr>
        <tr><td>broadcastIdx</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>bannerId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>배너 ID</td></tr>
        <tr><td>webUrl</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>앱스킴 실패 시 Fallback Web URL</td></tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexProductAndroidScheme -->
  <div class="event-card" id="sauceflexProductAndroidScheme">
    <div class="event-card-header">
      <span class="event-name scheme">sauceflexProductAndroidScheme</span>
      <span class="event-trigger scheme">상품 클릭 · Android</span>
    </div>
    <div class="event-desc">상품 클릭 시 Android 앱 전용 링크(앱스킴)가 설정된 경우 전송됩니다.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>url</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>Android 앱 전용 링크</td></tr>
        <tr><td>broadcastIdx</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>price</td><td>String | Number</td><td><span class="priority-tag must">필수</span></td><td>상품 가격</td></tr>
        <tr><td>externalProductId</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>상품 코드</td></tr>
        <tr><td>isSoldout</td><td>Boolean</td><td><span class="priority-tag must">필수</span></td><td>품절 여부</td></tr>
        <tr><td>webUrl</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>앱스킴 실패 시 Fallback Web URL</td></tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexProductIosScheme -->
  <div class="event-card" id="sauceflexProductIosScheme">
    <div class="event-card-header">
      <span class="event-name scheme">sauceflexProductIosScheme</span>
      <span class="event-trigger scheme">상품 클릭 · iOS</span>
    </div>
    <div class="event-desc">상품 클릭 시 iOS 앱 전용 링크(앱스킴)가 설정된 경우 전송됩니다.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>url</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>iOS 앱 전용 링크</td></tr>
        <tr><td>broadcastIdx</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>price</td><td>String | Number</td><td><span class="priority-tag must">필수</span></td><td>상품 가격</td></tr>
        <tr><td>externalProductId</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>상품 코드</td></tr>
        <tr><td>isSoldout</td><td>Boolean</td><td><span class="priority-tag must">필수</span></td><td>품절 여부</td></tr>
        <tr><td>webUrl</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>앱스킴 실패 시 Fallback Web URL</td></tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexSlotBannerAndroidScheme -->
  <div class="event-card" id="sauceflexSlotBannerAndroidScheme">
    <div class="event-card-header">
      <span class="event-name scheme">sauceflexSlotBannerAndroidScheme</span>
      <span class="event-trigger scheme">슬롯 배너 클릭 · Android</span>
    </div>
    <div class="event-desc">슬롯 배너 클릭 시 Android 앱 전용 링크(앱스킴)가 설정된 경우 전송됩니다.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>slotBannerId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>슬롯 배너 ID</td></tr>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>url</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>앱스킴 URL</td></tr>
        <tr><td>webUrlTargetTypeCode</td><td>"BLANK" | "SELF"</td><td><span class="priority-tag must">필수</span></td><td>새 창 / 현재 창</td></tr>
        <tr><td>webUrl</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>Fallback Web URL</td></tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexSlotBannerIosScheme -->
  <div class="event-card" id="sauceflexSlotBannerIosScheme">
    <div class="event-card-header">
      <span class="event-name scheme">sauceflexSlotBannerIosScheme</span>
      <span class="event-trigger scheme">슬롯 배너 클릭 · iOS</span>
    </div>
    <div class="event-desc">슬롯 배너 클릭 시 iOS 앱 전용 링크(앱스킴)가 설정된 경우 전송됩니다.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>slotBannerId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>슬롯 배너 ID</td></tr>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>url</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>앱스킴 URL</td></tr>
        <tr><td>webUrlTargetTypeCode</td><td>"BLANK" | "SELF"</td><td><span class="priority-tag must">필수</span></td><td>새 창 / 현재 창</td></tr>
        <tr><td>webUrl</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>Fallback Web URL</td></tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexCouponAndroidScheme -->
  <div class="event-card" id="sauceflexCouponAndroidScheme">
    <div class="event-card-header">
      <span class="event-name scheme">sauceflexCouponAndroidScheme</span>
      <span class="event-trigger scheme">쿠폰 버튼 클릭 · Android</span>
    </div>
    <div class="event-desc">쿠폰 버튼 클릭 시 Android 앱 전용 링크(앱스킴)가 설정된 경우 전송됩니다.</div>
    <div class="table-scroll">
        <table class="payload-table" style="min-width:640px;">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>broadcastIdx</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>couponType</td><td>'link' | 'newWindow' | 'download' | 'custom' | 'apiDownload'</td><td><span class="priority-tag must">필수</span></td><td>쿠폰 클릭 이벤트 유형</td></tr>
        <tr><td>couponCode</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>쿠폰 코드</td></tr>
        <tr><td>couponId</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>등록된 쿠폰 ID</td></tr>
        <tr><td>couponName</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>등록된 쿠폰명</td></tr>
        <tr><td>linkUrl</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>링크 이동 URL</td></tr>
        <tr><td>metaData</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>사용자 정의 데이터 (JSON 문자열)</td></tr>
        <tr><td>schemeUrl</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>앱스킴 URL</td></tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexCouponIosScheme -->
  <div class="event-card" id="sauceflexCouponIosScheme">
    <div class="event-card-header">
      <span class="event-name scheme">sauceflexCouponIosScheme</span>
      <span class="event-trigger scheme">쿠폰 버튼 클릭 · iOS</span>
    </div>
    <div class="event-desc">쿠폰 버튼 클릭 시 iOS 앱 전용 링크(앱스킴)가 설정된 경우 전송됩니다.</div>
    <div class="table-scroll">
        <table class="payload-table" style="min-width:640px;">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>broadcastIdx</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>couponType</td><td>'link' | 'newWindow' | 'download' | 'custom' | 'apiDownload'</td><td><span class="priority-tag must">필수</span></td><td>쿠폰 클릭 이벤트 유형</td></tr>
        <tr><td>couponCode</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>쿠폰 코드</td></tr>
        <tr><td>couponId</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>등록된 쿠폰 ID</td></tr>
        <tr><td>couponName</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>등록된 쿠폰명</td></tr>
        <tr><td>linkUrl</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>링크 이동 URL</td></tr>
        <tr><td>metaData</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>사용자 정의 데이터 (JSON 문자열)</td></tr>
        <tr><td>schemeUrl</td><td>String | null</td><td><span class="priority-tag optional">선택</span></td><td>앱스킴 URL</td></tr>
      </tbody>
    </table>
        </div>
  </div>
</div>

<div class="divider"></div>

<!-- ════════════════════════ 알림 · 포커스 제어 ════════════════════════ -->
<div class="event-group">
  <div class="event-group-title action">🟢 알림 · 포커스 제어 이벤트 — 라이브 알림 버튼과 포커스 복구</div>

  <div class="note-info">
    📘 <span><strong>알림 받기/해제</strong>(<code>sauceflexTurnOnNotification</code> · <code>sauceflexTurnOffNotification</code>)는 사용자가 라이브 예고 플레이어의 알림 버튼을 누를 때 플레이어가 전송합니다. 고객사는 처리 결과(<code>success</code>·<code>fail</code>·<code>cancel</code>)를 <strong>콜백</strong>(<code>...NotificationCallback</code>)으로 플레이어에 다시 전송합니다. 콜백이 오기 전까지 알림 버튼은 로딩 상태로 잠깁니다. 전체 흐름은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-notification">라이브 알림 버튼 연동 가이드</a>에 있습니다.</span>
  </div>

  <!-- sauceflexFocusBack -->
  <div class="event-card" id="sauceflexFocusBack">
    <div class="event-card-header">
      <span class="event-name action">sauceflexFocusBack</span>
      <span class="event-trigger action">포커스 복구 (고객사 → 플레이어)</span>
    </div>
    <div class="event-desc">고객사 페이지에서 특정 UI 동작(예: 공유하기 시트) 이후 라이브 플레이어 내부로 포커스를 복구할 때 <strong>고객사가 플레이어로 전송</strong>하는 이벤트입니다.</div>
    <div class="table-scroll">
        <table class="payload-table" style="min-width:640px;">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>elementId</td><td>'share-bottom-sheet'</td><td><span class="priority-tag must">필수</span></td><td>포커스를 복구할 대상의 매핑 ID. <code>'share-bottom-sheet'</code>: 공유하기 버튼으로 복구</td></tr>
        <tr><td>delayMsec</td><td>Number | null</td><td><span class="priority-tag optional">선택</span></td><td>포커스 복구까지 지연 시간(ms). <code>null</code>이면 즉시 복구</td></tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexTurnOnNotification -->
  <div class="event-card" id="sauceflexTurnOnNotification">
    <div class="event-card-header">
      <span class="event-name action">sauceflexTurnOnNotification</span>
      <span class="event-trigger action">알림 받기 클릭</span>
    </div>
    <div class="event-desc">라이브 예고 플레이어에서 사용자가 알림 받기를 클릭할 때 전송됩니다.</div>
    <div class="table-scroll">
        <table class="payload-table" style="min-width:640px;">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>accessToken</td><td>String</td><td><span class="priority-tag optional">선택</span></td><td>플레이어에 설정된 회원 토큰. 없으면 <code>null</code></td></tr>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>broadcastUrl</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 플레이어 링크</td></tr>
        <tr><td>memberId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>유저 식별 ID</td></tr>
        <tr><td>partnerUniqueId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>파트너 ID</td></tr>
        <tr><td>programmingStartDt</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 시작 예정 시간 (YYYY-MM-DDThh:mm:ss.sssZ · UTC)</td></tr>
        <tr><td>programmingEndDt</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 종료 예정 시간 (YYYY-MM-DDThh:mm:ss.sssZ · UTC)</td></tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexTurnOffNotification -->
  <div class="event-card" id="sauceflexTurnOffNotification">
    <div class="event-card-header">
      <span class="event-name action">sauceflexTurnOffNotification</span>
      <span class="event-trigger action">알림 해제 클릭</span>
    </div>
    <div class="event-desc">라이브 예고 플레이어에서 사용자가 알림 해제를 클릭할 때 전송됩니다.</div>
    <div class="table-scroll">
        <table class="payload-table" style="min-width:640px;">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>accessToken</td><td>String</td><td><span class="priority-tag optional">선택</span></td><td>플레이어에 설정된 회원 토큰. 없으면 <code>null</code></td></tr>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 ID</td></tr>
        <tr><td>broadcastUrl</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 플레이어 링크</td></tr>
        <tr><td>memberId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>유저 식별 ID</td></tr>
        <tr><td>partnerUniqueId</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>파트너 ID</td></tr>
        <tr><td>programmingStartDt</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 시작 예정 시간 (YYYY-MM-DDThh:mm:ss.sssZ · UTC)</td></tr>
        <tr><td>programmingEndDt</td><td>String</td><td><span class="priority-tag must">필수</span></td><td>라이브 종료 예정 시간 (YYYY-MM-DDThh:mm:ss.sssZ · UTC)</td></tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexTurnOnNotificationCallback -->
  <div class="event-card" id="sauceflexTurnOnNotificationCallback">
    <div class="event-card-header">
      <span class="event-name action">sauceflexTurnOnNotificationCallback</span>
      <span class="event-trigger action">알림 받기 결과 콜백 (고객사 → 플레이어)</span>
    </div>
    <div class="event-desc">고객사 측 알림 받기 처리가 끝나면 결과와 함께 <strong>고객사가 플레이어로 전송</strong>합니다. 실패·취소도 전송합니다.<br>플레이어는 이 콜백이 올 때까지 시간 제한 없이 알림 버튼을 로딩 상태로 잠급니다.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag optional">선택</span></td><td>라이브 ID. 플레이어는 이 값을 판정에 쓰지 않습니다</td></tr>
        <tr><td>result</td><td>String</td><td><span class="priority-tag optional">선택</span></td><td>처리 결과<br><code>'success'</code> — 버튼 상태 변경<br><code>'fail'</code> — 실패 토스트, 버튼 유지<br><code>'cancel'</code> — 토스트 없이 버튼 유지<br>생략하거나 그 밖의 값이면 <code>'success'</code> 로 처리합니다</td></tr>
      </tbody>
    </table>
    </div>
  </div>

  <!-- sauceflexTurnOffNotificationCallback -->
  <div class="event-card" id="sauceflexTurnOffNotificationCallback">
    <div class="event-card-header">
      <span class="event-name action">sauceflexTurnOffNotificationCallback</span>
      <span class="event-trigger action">알림 해제 결과 콜백 (고객사 → 플레이어)</span>
    </div>
    <div class="event-desc">고객사 측 알림 해제 처리가 끝나면 결과와 함께 <strong>고객사가 플레이어로 전송</strong>합니다. 실패·취소도 전송합니다.<br>플레이어는 이 콜백이 올 때까지 시간 제한 없이 알림 버튼을 로딩 상태로 잠급니다.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td>broadcastId</td><td>String</td><td><span class="priority-tag optional">선택</span></td><td>라이브 ID. 플레이어는 이 값을 판정에 쓰지 않습니다</td></tr>
        <tr><td>result</td><td>String</td><td><span class="priority-tag optional">선택</span></td><td>처리 결과<br><code>'success'</code> — 버튼 상태 변경<br><code>'fail'</code> — 실패 토스트, 버튼 유지<br><code>'cancel'</code> — 토스트 없이 버튼 유지<br>생략하거나 그 밖의 값이면 <code>'success'</code> 로 처리합니다</td></tr>
      </tbody>
    </table>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- ════════════════════════ 세션 제어 ════════════════════════ -->
<div class="event-group">
  <div class="event-group-title action">🚪 세션 제어 이벤트 — 고객사가 플레이어로 전송</div>

  <!-- sauceflexEnterAsGuest -->
  <div class="event-card" id="sauceflexEnterAsGuest">
    <div class="event-card-header">
      <span class="event-name action">sauceflexEnterAsGuest</span>
      <span class="event-trigger action">게스트 진입 요청 (고객사 → 플레이어)</span>
    </div>
    <div class="event-desc">플레이어에 저장된 회원 토큰을 폐기하고 게스트로 진입시킵니다. 자사몰 로그아웃을 플레이어에 반영할 때 <strong>고객사가 플레이어로 전송</strong>합니다.<br>
    <code>sauceflexEnter</code> 수신 직후에 전송해야 하며, 세션 처리가 끝난 뒤 도착한 요청은 무시됩니다. 전송 코드는 <a class="sl-link" href="/docs/saucelive-player-web-library-authentication-logout">로그아웃 처리</a>에 있습니다.</div>
    <div class="table-scroll">
        <table class="payload-table">
      <thead><tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody><tr class="void-row"><td colspan="4">params 없음 (Void)</td></tr></tbody>
    </table>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- 전체 리스너 예시 -->
<div style="margin-bottom:48px;">
  <div style="font-size:1.1rem;font-weight:800;color:var(--text-dark);margin-bottom:6px;display:flex;align-items:center;gap:8px;">
    <span style="display:inline-block;width:3px;height:18px;background:var(--brand);border-radius:2px;flex-shrink:0;"></span>
    전체 이벤트 리스너 예시
  </div>
  <p style="font-size:.92rem;color:var(--text-mid);margin-bottom:16px;line-height:1.7;padding-left:11px;">모든 이벤트를 <code>console.log</code>로 확인하는 디버깅용 전체 리스너입니다. 개발 초기 단계용입니다.</p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript — 전체 이벤트 디버깅 리스너</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre>window.<span class="fn">addEventListener</span>(<span class="s">'message'</span>, (e) => {
  <span class="k">if</span> (<span class="k">typeof</span> e.data !== <span class="s">'string'</span>) <span class="k">return</span>
  <span class="k">const</span> { key, params } = JSON.<span class="fn">parse</span>(e.data)

  <span class="k">switch</span> (key) {
    <span class="c">// ── 라이프사이클 ───────────────────</span>
    <span class="k">case</span> <span class="s">'sauceflexEnter'</span>:
      console.<span class="fn">log</span>(<span class="s">'방송 입장'</span>); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexBroadcastStatus'</span>:
      console.<span class="fn">log</span>(<span class="s">'방송 상태'</span>, params.broadcastStateCode); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexSendPlayTime'</span>:
      console.<span class="fn">log</span>(<span class="s">'재생 위치'</span>, params.position); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexFirstPlay'</span>:
      console.<span class="fn">log</span>(<span class="s">'첫 재생'</span>); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexUpdatePvCount'</span>:
      console.<span class="fn">log</span>(<span class="s">'PV 수'</span>, params.pvCount); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexPlayerMuteStatus'</span>:
      console.<span class="fn">log</span>(<span class="s">'음소거'</span>, params.isMute); <span class="k">break</span>

    <span class="c">// ── 사용자 액션 ────────────────────</span>
    <span class="k">case</span> <span class="s">'sauceflexMoveExit'</span>:
      console.<span class="fn">log</span>(<span class="s">'나가기'</span>); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexMoveLogin'</span>:
      console.<span class="fn">log</span>(<span class="s">'로그인 클릭'</span>, params.broadcastId, params.shopId); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexMoveProduct'</span>:
      console.<span class="fn">log</span>(<span class="s">'상품 클릭'</span>, params.linkUrl, params.externalProductId); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexMoveCart'</span>:
      console.<span class="fn">log</span>(<span class="s">'장바구니 클릭'</span>, params.externalProductId); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexMoveBanner'</span>:
      console.<span class="fn">log</span>(<span class="s">'배너 클릭'</span>, params.linkUrl, params.bannerId); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexMoveSlotBanner'</span>:
      console.<span class="fn">log</span>(<span class="s">'슬롯 배너 클릭'</span>, params.url); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexOnShare'</span>:
      console.<span class="fn">log</span>(<span class="s">'공유'</span>, params.linkUrl, params.shortUrl); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexPictureInPicture'</span>:
      console.<span class="fn">log</span>(<span class="s">'PIP'</span>); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexMoveCoupon'</span>:
      console.<span class="fn">log</span>(<span class="s">'쿠폰'</span>, params.couponType, params.couponCode); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexMoveReward'</span>:
      console.<span class="fn">log</span>(<span class="s">'리워드'</span>, params.linkUrl); <span class="k">break</span>

    <span class="c">// ── 앱스킴 (WebView 전용) ──────────</span>
    <span class="k">case</span> <span class="s">'sauceflexBannerAndroidScheme'</span>:
    <span class="k">case</span> <span class="s">'sauceflexBannerIosScheme'</span>:
      console.<span class="fn">log</span>(<span class="s">'배너 앱스킴'</span>, params.url); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexProductAndroidScheme'</span>:
    <span class="k">case</span> <span class="s">'sauceflexProductIosScheme'</span>:
      console.<span class="fn">log</span>(<span class="s">'상품 앱스킴'</span>, params.url); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexSlotBannerAndroidScheme'</span>:
    <span class="k">case</span> <span class="s">'sauceflexSlotBannerIosScheme'</span>:
      console.<span class="fn">log</span>(<span class="s">'슬롯 배너 앱스킴'</span>, params.url); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexCouponAndroidScheme'</span>:
    <span class="k">case</span> <span class="s">'sauceflexCouponIosScheme'</span>:
      console.<span class="fn">log</span>(<span class="s">'쿠폰 앱스킴'</span>, params.schemeUrl); <span class="k">break</span>

    <span class="c">// ── 라이브 알림 (예고 플레이어) ─────</span>
    <span class="k">case</span> <span class="s">'sauceflexTurnOnNotification'</span>:
      console.<span class="fn">log</span>(<span class="s">'알림 받기'</span>, params.broadcastId); <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceflexTurnOffNotification'</span>:
      console.<span class="fn">log</span>(<span class="s">'알림 해제'</span>, params.broadcastId); <span class="k">break</span>
  }
})</pre>
  </div>
</div>

<!-- 다음 단계 -->
<a href="/docs/saucelive-player-web-advanced-iframe" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🖼️ iframe 연동 가이드 — 직접 삽입 시 주의사항</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
