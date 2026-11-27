---
title: 라이브러리 파라미터 레퍼런스
excerpt: '소스라이브 플레이어 웹 SDK의 시작 옵션 · 명령 · 이벤트 · 오류 코드를 한 곳에서 확인할 수 있습니다. 실제 구현 예시는 각 기능별 연동 가이드에 있습니다.'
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
<title>라이브러리 파라미터 레퍼런스 — 소스라이브 플레이어</title>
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
.meta-chip {
  display: inline-flex; align-items: center; gap: 5px;
  font-size: .8rem; font-weight: 600;
  color: var(--text-mid);
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 20px;
  padding: 4px 12px;
}
.meta-chip .icon { font-size: .85rem; }

/* ── 호출 순서 callout ── */
.call-order {
  display: flex; align-items: center; flex-wrap: wrap;
  gap: 10px 0;
  padding: 16px 20px;
  background: var(--bg);
  border: 1.5px solid var(--border);
  border-radius: 10px;
  margin-bottom: 32px;
  font-size: .85rem;
}
.call-order-label {
  font-size: .75rem; font-weight: 700;
  text-transform: uppercase; letter-spacing: .5px;
  color: var(--text-light);
  margin-right: 14px;
  white-space: nowrap;
}
.call-step {
  display: inline-flex; align-items: center; gap: 6px;
}
.call-step-name {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .82rem; font-weight: 700;
  padding: 4px 10px; border-radius: 6px;
  white-space: nowrap;
}
.call-step-name.init  { background: var(--brand-light); color: var(--brand); }
.call-step-name.auth  { background: var(--dev-light);   color: var(--dev); }
.call-step-name.float { background: var(--green-light); color: var(--green); }
.call-step-name.load  { background: var(--amber-light); color: var(--amber); }
.call-arrow { color: var(--text-light); font-size: .9rem; padding: 0 6px; }
.call-step-opt {
  font-size: .7rem; color: var(--text-light); font-weight: 600;
  margin-left: 2px;
}

/* ── 목차 (그룹형) ── */
.toc {
  background: var(--bg);
  border: 1.5px solid var(--border);
  border-radius: 10px;
  padding: 18px 20px;
  margin-bottom: 44px;
}
.toc-title {
  font-size: .82rem; font-weight: 700;
  text-transform: uppercase; letter-spacing: .6px;
  color: var(--text-light); margin-bottom: 16px;
}
.toc-groups {
  display: flex; flex-direction: column; gap: 12px;
}
.toc-group-label {
  font-size: .72rem; font-weight: 700;
  text-transform: uppercase; letter-spacing: .5px;
  color: var(--text-light);
  margin-bottom: 6px;
}
.toc-list {
  list-style: none;
  display: flex; flex-wrap: wrap; gap: 6px;
}
.toc-item a {
  display: inline-flex; align-items: center; gap: 5px;
  font-size: .85rem; font-weight: 600;
  color: var(--brand) !important;
  background: rgba(255,95,0,.07);
  border: 1px solid rgba(255,95,0,.18);
  border-radius: 20px;
  padding: 4px 12px;
  transition: background .15s;
}
.toc-item a:hover { background: rgba(255,95,0,.15) !important; }
.toc-item.dev a {
  color: var(--dev) !important;
  background: rgba(99,102,241,.07);
  border-color: rgba(99,102,241,.2);
}
.toc-item.dev a:hover { background: rgba(99,102,241,.14) !important; }
.toc-item.green a {
  color: var(--green) !important;
  background: rgba(16,185,129,.07);
  border-color: rgba(16,185,129,.2);
}
.toc-item.green a:hover { background: rgba(16,185,129,.14) !important; }

/* ── 섹션 타이틀 ── */
.section-title {
  display: flex; align-items: center; gap: 12px;
  font-size: 1.05rem; font-weight: 800;
  margin-bottom: 20px; margin-top: 40px;
}
.section-title::before {
  content: '';
  display: block; width: 3px; height: 18px;
  background: var(--brand); border-radius: 2px; flex-shrink: 0;
}

/* ── 함수 섹션 ── */
.fn-section {
  margin-bottom: 52px;
  scroll-margin-top: 24px;
}
.fn-header {
  display: flex; align-items: flex-start;
  justify-content: space-between;
  gap: 12px;
  padding-bottom: 14px;
  border-bottom: 2px solid var(--border);
  margin-bottom: 16px;
}
.fn-name {
  font-size: 1.2rem; font-weight: 800;
  font-family: 'SF Mono', 'Fira Code', monospace;
  color: var(--text-dark);
  margin-bottom: 4px;
}
.fn-name span { color: var(--brand); }
.fn-desc {
  font-size: .9rem; color: var(--text-mid); line-height: 1.65;
}
.sub-title {
  font-size: .92rem; font-weight: 800;
  color: var(--text-dark);
  margin: 20px 0 8px; padding-bottom: 8px;
  border-bottom: 1px solid var(--border);
}
.fn-link {
  display: inline-flex; align-items: center; gap: 5px;
  font-size: .8rem; font-weight: 600;
  color: var(--dev) !important;
  background: var(--dev-light);
  border: 1px solid rgba(99,102,241,.2);
  border-radius: 20px;
  padding: 5px 12px;
  white-space: nowrap;
  flex-shrink: 0;
  transition: background .15s;
}
.fn-link:hover { background: rgba(99,102,241,.14) !important; }

/* ── 파라미터 테이블 ── */
.param-table {
  display: block;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  width: 100%;
  border-collapse: collapse;
  font-size: .87rem;
  border-radius: 10px;
  border: 1.5px solid var(--border);
}
.param-table th {
  padding: 10px 14px;
  background: var(--bg);
  font-weight: 700; color: var(--text-mid);
  text-align: left; border-bottom: 1.5px solid var(--border);
  font-size: .8rem; text-transform: uppercase; letter-spacing: .3px;
}
.param-table td {
  padding: 11px 14px;
  border-bottom: 1px solid var(--border);
  color: var(--text-mid); vertical-align: top; line-height: 1.65;
}
.param-table tr:last-child td { border-bottom: none; }
.param-table td:first-child {
  font-family: 'SF Mono','Fira Code',monospace;
  font-size: .83rem; color: var(--brand);
  font-weight: 600; white-space: nowrap;
}
.param-table td:nth-child(2) {
  font-family: 'SF Mono','Fira Code',monospace;
  font-size: .81rem; color: var(--dev);
  white-space: nowrap;
}
.param-table td:nth-child(4) {
  font-family: 'SF Mono','Fira Code',monospace;
  font-size: .81rem; color: var(--text-mid);
  white-space: nowrap;
}
.param-table th:last-child, .param-table td:last-child { min-width: 280px; }
.req { display: inline-block; font-size: 10px; font-weight: 700;
  padding: 1px 7px; border-radius: 20px;
  background: rgba(255,95,0,.1); color: var(--brand); white-space: nowrap; }
.opt-badge { display: inline-block; font-size: 10px; font-weight: 700;
  padding: 1px 7px; border-radius: 20px;
  background: var(--bg); color: var(--text-light);
  border: 1px solid var(--border); white-space: nowrap; }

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
  border: 1px solid rgba(239,68,68,.2);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-warn strong,.note-limit strong { color: var(--red); }
.note-limit { border-left: 3px solid var(--red); }

/* ── 코드 블록 ── */
.code-block {
  background: var(--code-bg);
  border-radius: 10px;
  overflow: hidden;
  margin-top: 16px;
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
.c   { color: #64748b; font-style: italic; }
.s   { color: #86efac; }
.k   { color: #93c5fd; }
.v   { color: #fca5a5; }
.fn  { color: #fde68a; }

.divider { height: 1px; background: var(--border); margin: 36px 0; }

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

@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
  .compare-table { display: block; overflow-x: auto; -webkit-overflow-scrolling: touch; }
  .call-order { gap: 6px; }
  .fn-header { flex-direction: column; }
  .fn-link { align-self: flex-start; margin-top: 8px; }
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

/* ===== 다크 모드 컴포넌트 보정 (세션18) ===== */
[data-color-mode="dark"] .sl-wrap .toc{ background:var(--surface); }
@media (prefers-color-scheme: dark){
  [data-color-mode="system"] .sl-wrap .toc{ background:var(--surface); }
}


/* ── ReadMe .markdown-body ul/ol/li+li 오버라이드 방어 (R23) ── */
.sl-wrap.sl-wrap .toc-list{
  list-style: none !important;
  padding-left: 0 !important;
  margin: 0 !important;
}
.sl-wrap.sl-wrap .toc-list > li + li{ margin-top: 0 !important; }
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
/* flex item 은 기본 min-width:auto 라 긴 함수명이 컨테이너를 밀어낸다 (세션 37 렌더 감사) */
.sl-wrap.sl-wrap .fn-name-wrap{ min-width: 0; }
.sl-wrap.sl-wrap .fn-name{ overflow-wrap: anywhere; }
/* -- 긴 인라인 code 줄바꿈 (세션 37 렌더 감사) -- */
/* URL 이나 긴 API 이름이 든 인라인 code 가 안 쪼개져 본문이 가로로 밀리던 문제.
   코드 블록 안은 자체 가로 스크롤이 정본이므로 제외한다.
   ⚠ 이 주석에 꺾쇠 태그 토큰을 넣지 말 것 — 린터가 실제 마크업으로 오인한다 (세션 37 실측) */
.sl-wrap.sl-wrap code{ overflow-wrap: anywhere; word-break: break-word; }
.sl-wrap.sl-wrap pre code{ overflow-wrap: normal; word-break: normal; }

/* 문장 칸이 있는 표 (에러 가이드와 같은 diag-table · var()로 다크 자동 대응) */
.sl-wrap .diag-scroll{ overflow-x:auto; -webkit-overflow-scrolling:touch; margin:0 0 34px; }
.sl-wrap .diag-table{ width:100%; border-collapse:collapse; font-size:.9rem; min-width:560px; }
.sl-wrap .diag-table th, .sl-wrap .diag-table td{ border:1px solid var(--border); padding:11px 13px; text-align:left; vertical-align:top; line-height:1.5; }
.sl-wrap .diag-table thead th{ background:var(--bg); font-weight:700; color:var(--text-dark); }
.sl-wrap .diag-table td:first-child{ font-weight:600; color:var(--text-dark); }
.sl-wrap .diag-table a{ color:var(--brand); font-weight:600; white-space:nowrap; }
.sl-wrap.sl-wrap .diag-table{ display: table !important; width: 100% !important; }
/* 오류 코드 표의 첫 열 코드는 한 줄로 둔다 — 위 긴 인라인 code 규칙이 코드 이름을 음절 단위로 끊었다 */
.sl-wrap.sl-wrap .diag-table td:first-child code{ white-space: nowrap; overflow-wrap: normal; word-break: normal; }
</style>
</head>
<body>
<div class="sl-wrap" onclick="(function(e){if(e.button!==0)return;if(e.metaKey)return;if(e.ctrlKey)return;if(e.shiftKey)return;if(e.altKey)return;if(e.defaultPrevented)return;var t=e.target;if(!t)return;if(!t.closest)return;var a=t.closest('a');if(!a)return;var h=a.getAttribute('href');if(!h)return;if(h.indexOf('/docs/')!==0)return;if(h.indexOf('#')!==-1)return;if(a.target){if(a.target!=='_self')return}var ls=document.querySelectorAll('a.rm-Sidebar-link');for(var i=0;i!==ls.length;i++){if(ls[i].getAttribute('href')===h){var p=location.pathname;e.preventDefault();ls[i].click();setTimeout(function(){if(location.pathname===p){location.href=h}},400);return}}})(event)">
<div class="page-meta">
    <span class="meta-chip"><span class="icon">📖</span> 참조 문서</span>
    <span class="meta-chip"><span class="icon">✅</span> 사전조건: 라이브러리 설치 완료</span>
  </div>

<!-- 호출 순서 callout -->
<div class="call-order">
  <span class="call-order-label">호출 순서</span>
  <span class="call-step">
    <span class="call-step-name init">init</span>
  </span>
  <span class="call-arrow">→</span>
  <span class="call-step">
    <span class="call-step-name auth">on</span>
    <span class="call-step-opt">선택</span>
  </span>
  <span class="call-arrow">→</span>
  <span class="call-step">
    <span class="call-step-name float">open · logIn …</span>
    <span class="call-step-opt">선택</span>
  </span>
</div>

<!-- 목차 (그룹형) -->
<div class="toc">
  <div class="toc-title">목차</div>
  <div class="toc-groups">
    <div class="toc-group">
      <div class="toc-group-label">시작</div>
      <ul class="toc-list">
        <li class="toc-item"><a href="#sl-call">호출 꼴</a></li>
        <li class="toc-item"><a href="#sl-options">시작 옵션</a></li>
        <li class="toc-item"><a href="#sl-floating">floating 옵션</a></li>
        <li class="toc-item"><a href="#sl-auth">인증 — 로그인 사용자에게만 필요</a></li>
      </ul>
    </div>
    <div class="toc-group">
      <div class="toc-group-label">명령과 이벤트</div>
      <ul class="toc-list">
        <li class="toc-item dev"><a href="#sl-commands">명령</a></li>
        <li class="toc-item dev"><a href="#sl-events">이벤트</a></li>
        <li class="toc-item dev"><a href="#sl-default-actions">클릭 기본 동작</a></li>
      </ul>
    </div>
    <div class="toc-group">
      <div class="toc-group-label">오류와 속성</div>
      <ul class="toc-list">
        <li class="toc-item green"><a href="#sl-errors">오류 코드</a></li>
        <li class="toc-item green"><a href="#sl-csp">CSP 설정</a></li>
          <li class="toc-item green"><a href="#sl-attributes">선언형 속성</a></li>
      </ul>
    </div>
  </div>
</div>

<!-- ① 호출 꼴 -->
<div class="section-title">시작</div>

<div class="fn-section" id="sl-call">
  <div class="fn-header">
    <div class="fn-name-wrap">
      <div class="fn-name"><span>SauceLive.Player</span>('이름', 인자)</div>
      <div class="fn-desc">소스라이브 플레이어 웹 SDK의 모든 호출은 이 꼴입니다. 이름 다음 인자는 하나이고, <code>on</code>만 셋을 받습니다. 설치 코드의 <code>saucelive-player.min.js</code>가 웹 SDK를 내려받아 시작하며, 다 내려받기 전에 호출한 것은 대기열에 쌓았다가 차례로 실행합니다. 명령은 <code>saucelive-player.min.js</code> 스크립트가 실행된 뒤에 호출하면 다 내려받기 전에도 Promise를 돌려주고, 그 전에 호출하면 돌려주지 않습니다. <code>getState</code> 값과 <code>on</code>이 돌려준 해제 함수는 <code>ready</code> 이벤트 뒤에 받은 것을 쓰세요.</div>
    </div>
    <a href="/docs/saucelive-player-web-library-installation" class="fn-link">사용 예시 →</a>
  </div>

  <table class="param-table">
    <thead>
      <tr><th>호출</th><th>돌려받는 것</th><th>설명</th></tr>
    </thead>
    <tbody>
      <tr><td>명령</td><td>Promise</td><td>실패하면 <code>code</code> 가 든 오류로 거절됩니다</td></tr>
      <tr><td>getState</td><td>값</td><td>곧바로 돌려줍니다. 읽지 못하면 <code>null</code></td></tr>
      <tr><td>on</td><td>함수</td><td>호출하면 등록이 풀립니다</td></tr>
    </tbody>
  </table>
</div>

<!-- 시작 옵션 -->
<div class="fn-section" id="sl-options">
  <div class="fn-header">
    <div class="fn-name-wrap">
      <div class="fn-name"><span>SauceLive.Player</span>('init', 옵션)</div>
      <div class="fn-desc">웹 SDK 초기화 옵션입니다. 설치 코드의 <code>init</code>에 전달합니다. 틀린 값은 넣지 않은 것과 같게 보고 콘솔에 경고를 남깁니다. <code>partnerId</code> · <code>broadcastId</code>와 <code>auth.member</code>의 <code>memberId</code> · <code>nickname</code>이 틀리면 <code>INVALID_OPTIONS</code>로 시작하지 않습니다.</div>
    </div>
    <a href="/docs/saucelive-player-web-library-installation" class="fn-link">사용 예시 →</a>
  </div>

  <table class="param-table">
    <thead>
      <tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr>
    </thead>
    <tbody>
      <tr>
        <td>partnerId</td>
        <td>String</td>
        <td><span class="req">필수</span></td>
        <td>-</td>
        <td>계약 후 발급받은 파트너 ID. 영문 · 숫자 · <code>_</code> · <code>-</code> 로 64자까지입니다.</td>
      </tr>
      <tr>
        <td>broadcastId</td>
        <td>String</td>
        <td><span class="opt-badge">선택</span></td>
        <td>-</td>
        <td>띄울 방송의 라이브 ID. <code>lk</code> · <code>vc</code> · <code>vk</code> 로 시작하고 <code>-</code> 가 든 128자까지의 값입니다. 없으면 라이브 중인 방송 가운데 가장 늦게 시작한 방송을 고릅니다. 라이브 중인 방송이 없으면 아무것도 표시되지 않습니다(오류가 아닙니다). 페이지가 화면에 보이는 동안 1분마다 다시 확인합니다.</td>
      </tr>
      <tr>
        <td>container</td>
        <td>String | Element</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>#saucelive-player</code></td>
        <td>플레이어를 표시할 컨테이너(CSS 선택자 또는 요소). 컨테이너가 아직 없으면 생길 때까지 기다립니다. 높이를 주지 않으면 컨테이너 너비에 맞춘 세로 9:16 높이를 창 높이 안에서 넣습니다. 컨테이너는 비워 두세요. 안에 내용이 있으면 플레이어가 덮습니다. 방송을 표시하는 동안 컨테이너 요소를 지우면 플레이어가 닫히고 <code>close</code> 이벤트가 발생합니다.</td>
      </tr>
      <tr>
        <td>env</td>
        <td>String</td>
        <td><span class="opt-badge">선택</span></td>
        <td>-</td>
        <td><code>'production'</code> · <code>'stage'</code> · <code>'dev'</code>. 넣지 않으면 설치 코드의 <code>saucelive-player.min.js</code> 주소가 가리키는 환경을 따릅니다. 운영 주소면 <code>'production'</code>, 스테이지 주소면 <code>'stage'</code>입니다.</td>
      </tr>
      <tr>
        <td>platform</td>
        <td>String</td>
        <td><span class="opt-badge">선택</span></td>
        <td>-</td>
        <td>웹빌더 몰 식별값 <code>'cafe24'</code> · <code>'makeshop'</code>. 직접 구축한 자사몰은 설정하지 않습니다.</td>
      </tr>
      <tr>
        <td>isSeamlessFloatingEnabled</td>
        <td>Boolean</td>
        <td><span class="opt-badge">선택</span></td>
        <td>웹빌더 몰 <code>true</code></td>
        <td>끊기지 않는 플로팅. 카페24 · 메이크샵 몰은 기본으로 켜져 있고 <code>false</code> 면 끕니다. 자사몰에서는 켜지지 않습니다.</td>
      </tr>
      <tr>
        <td>floating</td>
        <td>Object</td>
        <td><span class="opt-badge">선택</span></td>
        <td>-</td>
        <td>플로팅 모드와 플로팅 플레이어 모양. 아래 <a class="sl-link" href="#sl-floating">floating 옵션</a> 표에 있습니다.</td>
      </tr>
      <tr>
        <td>auth</td>
        <td>Object</td>
        <td><span class="opt-badge">선택</span></td>
        <td>-</td>
        <td>자사몰 회원 연동. <code>{ token }</code> · <code>{ member: { memberId, nickname, age?, gender? } }</code> · <code>{ isGuest: true }</code> 가운데 하나입니다. 없으면 게스트로 입장합니다. 아래 <a class="sl-link" href="#sl-auth">인증</a>에 있습니다.</td>
      </tr>
      <tr>
        <td>appSchemeList</td>
        <td>String[]</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>[]</code></td>
        <td>열어도 되는 앱스킴 이름. 예: <code>['myshopapp']</code></td>
      </tr>
      <tr>
        <td>isDebugEnabled</td>
        <td>Boolean</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>false</code></td>
        <td>콘솔에 <code>[SauceLive Player]</code> 로 시작하는 debug 로그를 남깁니다.</td>
      </tr>
      <tr>
        <td>share</td>
        <td>{ path, target }</td>
        <td><span class="opt-badge">선택</span></td>
        <td>-</td>
        <td>공유 경로. 시청자가 공유를 누르면 몰 안 경로 <code>path</code>(<code>/</code> 로 시작)에 지금 보는 방송의 쿼리를 붙여 공유합니다. <code>target</code> 은 <code>'player'</code> 나 <code>'showroom'</code> 이고, 두 값 모두 방송 쿼리(<code>slpBid</code>, 큐레이션이면 <code>slpVcid</code>)를 붙입니다. 받은 페이지에서는 웹 SDK가 방송을 엽니다(컨테이너가 있으면 컨테이너에, 없으면 모달로). 옛 쇼룸 쿼리(<code>ssBid</code> · <code>ssVcid</code>)가 든 주소는 열리지 않습니다. 둘 다 넣어야 하고, 틀리면 경고를 남기고 무시합니다.</td>
      </tr>
      <tr>
        <td>noFloatingPathList</td>
        <td>String[]</td>
        <td><span class="opt-badge">선택</span></td>
        <td>-</td>
        <td>플로팅으로 띄우지 않을 페이지 경로. 예: <code>['/event/*', '/board/notice.html']</code>. 끝이 <code>*</code> 면 그 앞으로 시작하는 모든 경로입니다. 대소문자와 쿼리는 보지 않습니다. 이 페이지에 컨테이너가 있으면 라이브를 컨테이너에 표시하고, 없으면 표시하지 않습니다. <code>broadcastId</code>를 준 방송은 컨테이너가 없으면 플로팅 플레이어로 표시합니다.</td>
      </tr>
      <tr>
        <td>reopenClosedPathList</td>
        <td>String[]</td>
        <td><span class="opt-badge">선택</span></td>
        <td>-</td>
        <td>닫은 방송을 다시 띄우는 페이지 경로. 예: <code>['/live/index.html']</code>. 방송이 페이지 본문인 페이지에만 넣습니다. 이 페이지에서는 시청자가 같은 탭에서 닫은 방송도 다시 뜹니다. 컨테이너의 방송을 닫고 나가면 주소창의 방송 쿼리를 남겨, 뒤로 가기로 돌아올 때 닫은 방송이 컨테이너에 다시 뜹니다. 닫은 뒤 메뉴로 다시 오거나 새로고침하면 라이브 중인 방송이 뜹니다. 브라우저가 뒤로 가기 때 저장해 둔 화면을 그대로 보여 주면(뒤로 가기 캐시) 다시 띄우지 않습니다. 경로를 맞추는 규칙은 <code>noFloatingPathList</code>와 같습니다. 다른 페이지는 닫은 방송을 다시 띄우지 않습니다.</td>
      </tr>
    </tbody>
  </table>
</div>

<!-- floating 옵션 -->
<div class="fn-section" id="sl-floating">
  <div class="fn-header">
    <div class="fn-name-wrap">
      <div class="fn-name"><span>floating</span> 옵션</div>
      <div class="fn-desc">시작 옵션 <code>floating</code> 의 하위 항목입니다. 모두 생략할 수 있고, 띄운 뒤에는 <code>updateOptions</code> 로 바꿉니다.</div>
    </div>
    <a href="/docs/saucelive-player-web-library-floating" class="fn-link">플로팅 플레이어 →</a>
  </div>

  <table class="param-table">
    <thead>
      <tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr>
    </thead>
    <tbody>
      <tr>
        <td>type</td>
        <td>String</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>'none'</code></td>
        <td>플로팅 모드. <code>'none'</code>: 컨테이너에 표시하고 자동으로 플로팅 플레이어로 바꾸지 않음. 컨테이너가 없으면 <code>broadcastId</code>로 정한 방송과 이어 보던 방송만 플로팅 플레이어로 표시합니다. <code>'basic'</code>: 처음부터 플로팅. <code>'scroll'</code>: 컨테이너가 화면 밖으로 나가면 플로팅, 다시 보이면 컨테이너로 돌아갑니다.</td>
      </tr>
      <tr>
        <td>layout</td>
        <td>Object</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>{ type: 'control' }</code></td>
        <td><code>type</code>: <code>'control'</code> · <code>'badge'</code>. <code>buttonList</code>: <code>'exit'</code> · <code>'fullscreen'</code> · <code>'mute'</code> 의 배열로, 주지 않으면 셋 모두 보이고 빈 배열이면 버튼이 없습니다. <code>badgeImageUrl</code>: <code>'badge'</code> 레이아웃의 뱃지 이미지 주소.</td>
      </tr>
      <tr>
        <td>position</td>
        <td>Object</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>{ position: 'bottom right' }</code></td>
        <td>표시 위치와 간격. 화면 가장자리에서 20px 띄우고 <code>offsetX</code> · <code>offsetY</code> 를 그 간격에 더합니다. 예: <code>{ offsetX: 16, offsetY: 80, position: 'bottom right' }</code></td>
      </tr>
      <tr>
        <td>size</td>
        <td>Object</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>{ width: '140px' }</code></td>
        <td>플로팅 플레이어 크기(CSS 길이 문자열). <code>height</code> 를 주지 않으면 <code>width</code> 의 16/9배 높이입니다.</td>
      </tr>
      <tr>
        <td>restrictionArea</td>
        <td>Object</td>
        <td><span class="opt-badge">선택</span></td>
        <td>-</td>
        <td>끌어 옮길 수 있는 영역. <code>{ element }</code> 또는 <code>{ elementId }</code>. 플로팅 플레이어는 <code>type</code>과 상관없이 끌어 옮길 수 있습니다.</td>
      </tr>
      <tr>
        <td>isPauseOnClickEnabled</td>
        <td>Boolean</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>false</code></td>
        <td><code>true</code>면 플로팅 플레이어를 누를 때마다 재생 · 정지를 바꿉니다. <code>'badge'</code> 레이아웃과 <code>'scroll'</code> 모드에서는 바꾸지 않습니다.</td>
      </tr>
    </tbody>
  </table>
</div>

<!-- 인증 -->
<div class="fn-section" id="sl-auth">
  <div class="fn-header">
    <div class="fn-name-wrap">
      <div class="fn-name"><span>auth</span> 옵션 · 로그인 명령</div>
      <div class="fn-desc">로그인 사용자 정보를 플레이어에 전달합니다. 페이지를 열 때 로그인 상태면 시작 옵션 <code>auth</code>로, 페이지를 연 뒤 로그인 · 로그아웃하면 명령으로 전달합니다.</div>
    </div>
    <a href="/docs/saucelive-player-web-library-authentication" class="fn-link">인증 선택 가이드 →</a>
  </div>

  <table class="param-table">
    <thead>
      <tr><th>방식</th><th>시작 옵션 auth</th><th>시작한 뒤 명령</th></tr>
    </thead>
    <tbody>
      <tr><td>JWT 인증</td><td>{ token }</td><td>logIn(토큰)</td></tr>
      <tr><td>간편 인증</td><td>{ member: { memberId, nickname, age?, gender? } }</td><td>logInMember({ memberId, nickname, age?, gender? })</td></tr>
      <tr><td>게스트</td><td>{ isGuest: true }</td><td>enterAsGuest</td></tr>
      <tr><td>로그아웃</td><td>-</td><td>logOut</td></tr>
    </tbody>
  </table>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre>SauceLive.<span class="fn">Player</span>(<span class="s">'init'</span>, {
  <span class="k">partnerId</span>: <span class="s">'파트너 ID'</span>,
  <span class="k">auth</span>: { <span class="k">token</span>: <span class="s">'서버에서 발급한 JWT 토큰'</span> },
});

<span class="c">// 페이지를 연 뒤 로그아웃했을 때</span>
SauceLive.<span class="fn">Player</span>(<span class="s">'logOut'</span>);</pre>
  </div>

  <div class="note-warn">
    ⚠️ <span><strong>보안 주의</strong> — 간편 인증(<code>auth.member</code> · <code>logInMember</code>)은 클라이언트에서 회원 ID를 직접 전달하므로 위변조 방지가 되지 않습니다. 보안이 중요한 서비스라면 JWT 인증(<code>auth.token</code> · <code>logIn</code>)을 사용하세요. <a class="sl-link" href="/docs/saucelive-player-web-library-authentication">인증 방식 비교 →</a></span>
  </div>
  <div class="note" style="margin-top:16px;">
    📌 <span><strong>PEM 키(RS256 개인키) 사전 발급 필요</strong> — JWT 토큰 서명에는 소스라이브가 발급한 RS256 개인키가 필요합니다. 아직 발급받지 않았다면 <strong>고객성공팀에 문의</strong>하세요. 발급받은 키는 반드시 서버에서만 보관하세요.</span>
  </div>
  <div class="note-info" style="margin-top:8px;">
    📘 <span>JWT 토큰 생성 방법(필수 payload 필드, 헤더 규격 등)은 API 문서에 있습니다. → <a class="sl-link" href="https://docs.sauce.im/reference/saucelive-auth-create-jwt">JWT Token 생성</a></span>
  </div>
</div>

<div class="divider"></div>

<!-- ② 명령 -->
<div class="section-title">명령과 이벤트</div>

<div class="fn-section" id="sl-commands">
  <div class="fn-header">
    <div class="fn-name-wrap">
      <div class="fn-name"><span>SauceLive.Player</span>('명령', 인자)</div>
      <div class="fn-desc">이름은 20개입니다. <code>getState</code> 는 값을, <code>on</code> 은 등록을 푸는 함수를 곧바로 돌려주고 나머지 18개는 Promise를 돌려줍니다. 없는 이름을 호출하면 <code>UNKNOWN_METHOD</code>로 거절됩니다.</div>
    </div>
  </div>

  <table class="param-table">
    <thead>
      <tr><th>명령</th><th>인자</th><th>하는 일</th></tr>
    </thead>
    <tbody>
      <tr><td>init</td><td>시작 옵션</td><td>웹 SDK를 시작합니다. 두 번 호출하면 <code>ALREADY_INITIALIZED</code>로 거절됩니다</td></tr>
      <tr><td>destroy</td><td>없음</td><td>웹 SDK를 정리합니다. 그 뒤에 호출한 명령은 <code>DESTROYED</code>로 거절됩니다</td></tr>
      <tr><td>open</td><td>{ broadcastId?, vodCurationId? }</td><td><code>broadcastId</code> 를 주면 그 방송을 모달로 엽니다. 없으면 닫은 플레이어를 다시 엽니다. <code>vodCurationId</code> 는 <code>broadcastId</code> 와 함께 줄 때만 쓰고, 그 VOD 큐레이션을 넘겨 볼 수 있게 엽니다</td></tr>
      <tr><td>close</td><td>없음</td><td>플레이어를 닫습니다</td></tr>
      <tr><td>getState</td><td>없음</td><td><code>broadcastId</code> · <code>currentTime</code> · <code>isMuted</code> · <code>lifecycle</code> · <code>memberType</code> · <code>position</code> 을 곧바로 돌려줍니다</td></tr>
      <tr><td>setPosition</td><td>'inline' · 'modal' ·<br>'floating' · 'fullscreen'</td><td>플레이어 위치를 바꿉니다. 컨테이너 없이 <code>'inline'</code>으로 바꾸면 <code>INVALID_POSITION</code>으로 거절됩니다. <code>open</code> 바로 뒤에 부르면 플레이어 연결을 기다리지 않고 위치를 바꿔, 컨테이너가 있는 페이지에서 <code>setPosition('inline')</code>을 부르면 모달이 먼저 보이지 않습니다. 조건은 <code>open</code> 앞과 <code>open</code> · <code>setPosition</code> 사이에 다른 명령이 없는 것입니다(<code>on</code>은 세지 않습니다). 위치는 먼저 바뀌어도 명령의 성공 · 실패는 연결이 끝난 뒤에 정해집니다</td></tr>
      <tr><td>updateOptions</td><td>{ floating }</td><td>띄운 뒤 플로팅 설정을 바꿉니다</td></tr>
      <tr><td>play · pause · playLive</td><td>없음</td><td>재생하거나 정지하거나 라이브 지점으로 옮깁니다. 닫힌 동안 호출하면 <code>NOT_OPEN</code>으로 거절됩니다</td></tr>
      <tr><td>mute · unmute</td><td>없음</td><td>소리 끄기 · 켜기</td></tr>
      <tr><td>restoreFocus</td><td>{ delayMs?, elementId? }</td><td>포커스를 돌려놓습니다</td></tr>
      <tr><td>logIn</td><td>회원 토큰</td><td>JWT 인증. 회원으로 입장합니다. 로그인 상태가 바뀌면 <code>memberStateChange</code> 이벤트가 발생합니다</td></tr>
      <tr><td>logInMember</td><td>{ memberId, nickname,<br>age?, gender? }</td><td>간편 인증. 회원 토큰을 받지 못하면 게스트로 입장하고 <code>MEMBER_TOKEN_FAILED</code>로 거절됩니다</td></tr>
      <tr><td>logOut · enterAsGuest</td><td>없음</td><td>로그아웃 · 게스트로 입장. <a class="sl-link" href="/docs/saucelive-player-web-library-authentication-logout">로그아웃 처리</a></td></tr>
      <tr><td>respondToNotification</td><td>{ requestId, result }</td><td>알림 켜기 · 끄기 결과를 돌려줍니다. <code>result</code> 는 <code>'success'</code> · <code>'fail'</code> · <code>'cancel'</code></td></tr>
      <tr><td>showToast</td><td>문구</td><td>플레이어 안에 알림 문구를 띄웁니다</td></tr>
      <tr><td>on</td><td>(이벤트, 처리 함수,<br>{ signal? })</td><td>이벤트를 받습니다. 등록을 풀 일이 있으면 <code>ready</code> 이벤트가 발생한 뒤에 호출하세요. 그 전에 받은 함수로는 등록이 풀리지 않습니다</td></tr>
    </tbody>
  </table>

  <div class="note-info">
    📘 <span>모달 · 전체화면이 표시된 동안 웹 SDK가 몰 문서 스크롤을 막습니다. 아이폰 · 아이패드에서는 플레이어를 크게 띄운 동안 몰 viewport의 <code>maximum-scale</code> 을 1.0으로 두고, 작은 창으로 줄이거나 닫으면 원래 값으로 돌립니다.</span>
  </div>
</div>

<!-- 이벤트 -->
<div class="fn-section" id="sl-events">
  <div class="fn-header">
    <div class="fn-name-wrap">
      <div class="fn-name"><span>SauceLive.Player</span>('on', 이벤트, 처리 함수)</div>
      <div class="fn-desc">이벤트는 28개입니다. 클릭 이벤트(<code>notificationRequest</code> 와 <code>productClick</code> 부터 <code>floatingFullscreenClick</code> 까지)의 값에는 <code>broadcastId</code> 가 들고, 등록하면 그 클릭은 몰 코드가 처리합니다.</div>
    </div>
    <a href="/docs/saucelive-player-web-bridge" class="fn-link">브릿지 이벤트 연동 →</a>
  </div>

  <table class="param-table">
    <thead>
      <tr><th>이벤트</th><th>값</th><th>언제</th></tr>
    </thead>
    <tbody>
      <tr><td>ready</td><td>protocol</td><td>플레이어와 연결이 끝났을 때</td></tr>
      <tr><td>error</td><td>오류(code)</td><td>명령 밖에서 실패했을 때</td></tr>
      <tr><td>positionChange</td><td>from · to</td><td>위치(<code>inline</code> · <code>modal</code> · <code>floating</code> · <code>fullscreen</code>)가 바뀌었을 때. <code>open</code> 바로 뒤에 <code>setPosition</code>을 부르면 <code>open</code> · <code>ready</code>보다 먼저 올 수 있습니다</td></tr>
      <tr><td>open · close</td><td>없음</td><td>열림 · 닫힘. <code>open</code> 은 처음 연결이 끝났을 때(10초 안에 연결하지 못한 때 포함), 닫은 뒤 다시 열 때, 열린 채 <code>open</code> 명령으로 모달을 열 때 발생합니다. 플레이어를 띄우려고 처음 부른 <code>open</code> 명령에는 연결이 끝났을 때 한 번만 발생합니다(<code>open</code> 앞에 다른 명령을 부르지 않았을 때, <code>on</code>은 세지 않습니다). 창이 실제로 보인 때는 <code>firstPlay</code> 로 받습니다</td></tr>
      <tr><td>broadcastStatusChange</td><td>broadcastId ·<br>broadcastStateCode</td><td>방송 상태가 바뀌었을 때</td></tr>
      <tr><td>broadcastChange</td><td>broadcastId</td><td>시청자가 넘겨 방송이 바뀌었을 때</td></tr>
      <tr><td>firstPlay</td><td>없음</td><td>처음 재생했을 때. 로딩 화면이 사라진 뒤에 발생합니다</td></tr>
      <tr><td>pvCountChange</td><td>pvCount</td><td>누적 조회 수가 바뀌었을 때</td></tr>
      <tr><td>timeUpdate</td><td>currentTime</td><td>재생 위치(영상 처음부터 센 초)가 바뀌었을 때</td></tr>
      <tr><td>muteChange</td><td>isMuted</td><td>소리를 켜거나 껐을 때</td></tr>
      <tr><td>memberStateChange</td><td>memberType</td><td>로그인 상태(<code>'member'</code> · <code>'guest'</code>)가 정해지거나 바뀌었을 때</td></tr>
      <tr><td>notificationRequest</td><td>broadcastId · requestId ·<br>state · programmingStartDt ·<br>programmingEndDt</td><td>알림 켜기 · 끄기를 눌렀을 때. <code>state</code> 는 <code>'on'</code> · <code>'off'</code> 이고, 결과는 <code>respondToNotification</code> 으로 돌려줍니다</td></tr>
      <tr><td>rewardCouponIssue</td><td>couponList</td><td>커스텀 쿠폰 리워드를 달성했을 때</td></tr>
      <tr><td>productClick</td><td>broadcastId · externalProductId ·<br>isSoldout · linkUrl · price ·<br>scheme?</td><td>상품을 눌렀을 때</td></tr>
      <tr><td>productLayerClick</td><td>broadcastId · externalProductId</td><td>상품 레이어를 눌렀을 때</td></tr>
      <tr><td>cartClick</td><td>broadcastId · externalProductId</td><td>장바구니를 눌렀을 때</td></tr>
      <tr><td>bannerClick</td><td>bannerId · broadcastId ·<br>linkUrl · scheme?</td><td>배너를 눌렀을 때</td></tr>
      <tr><td>slotBannerClick</td><td>broadcastId · slotBannerId ·<br>target · url · scheme?</td><td>슬롯 배너를 눌렀을 때. <code>target</code> 은 <code>'SELF'</code> · <code>'BLANK'</code></td></tr>
      <tr><td>couponClick</td><td>broadcastId · couponCode ·<br>couponId · couponName ·<br>couponType · linkUrl ·<br>metaData · scheme?</td><td>쿠폰을 눌렀을 때</td></tr>
      <tr><td>rewardClick</td><td>broadcastId · linkUrl</td><td>리워드를 눌렀을 때</td></tr>
      <tr><td>shareClick</td><td>broadcastId · broadcastName ·<br>broadcastThumbnailUrl ·<br>linkUrl · shortUrl</td><td>공유를 눌렀을 때. <code>shortUrl</code> 은 방송 짧은 주소입니다</td></tr>
      <tr><td>loginClick</td><td>broadcastId · shopId ·<br>shopName</td><td>게스트가 채팅처럼 로그인이 필요한 동작을 골랐을 때</td></tr>
      <tr><td>closeClick</td><td>broadcastId</td><td>플레이어 닫기 버튼을 눌렀을 때</td></tr>
      <tr><td>pipClick</td><td>broadcastId</td><td>PIP 버튼을 눌렀을 때. 버튼은 앱 웹뷰에서 어드민 PIP 설정을 켠 방송에만 보입니다</td></tr>
      <tr><td>floatingClick ·<br>floatingCloseClick ·<br>floatingFullscreenClick</td><td>broadcastId</td><td>플로팅 플레이어 누름 · 닫기 · 확대를 눌렀을 때</td></tr>
    </tbody>
  </table>

  <div class="note-info">
    📘 <span><code>scheme</code> 은 앱스킴이 있는 클릭에만 들어 있으며 <code>{ url, webUrl }</code> 꼴입니다.</span>
  </div>
</div>

<!-- 클릭 기본 동작 -->
<div class="fn-section" id="sl-default-actions">
  <div class="fn-header">
    <div class="fn-name-wrap">
      <div class="fn-name">클릭 기본 동작</div>
      <div class="fn-desc">클릭 이벤트를 <code>on</code> 으로 등록하지 않은 클릭은 아래처럼 처리합니다. 등록하면 아래 기본 동작은 실행되지 않습니다. 한 번만 막는 방법(<code>preventDefault()</code> 같은 것)은 없습니다. 방송마다 다르게 하려면 처리 함수 안에서 <code>broadcastId</code> 로 가릅니다.</div>
    </div>
  </div>

  <div class="diag-scroll">
    <table class="diag-table">
      <thead><tr><th>클릭</th><th>등록하지 않았을 때</th></tr></thead>
      <tbody>
        <tr><td>상품 · 배너 · 리워드 · 슬롯 배너(같은 창) · 링크형 쿠폰</td><td>그 주소로 옮깁니다. 같은 몰 주소이고 라이브 전 예정 방송이 아니면, 휴대폰과 PC 모달 · 전체화면에서는 플레이어를 플로팅 플레이어로 줄이고 새 페이지에서 보던 지점부터 잇습니다. 링크가 <code>appSchemeList</code> 에 넣은 앱스킴이면 그 앱스킴으로 옮깁니다</td></tr>
        <tr><td>슬롯 배너(새 창) · 새 창형 쿠폰</td><td>새 창으로 엽니다. 카카오톡 안에서는 바깥 브라우저로 엽니다</td></tr>
        <tr><td>전화 배너(<code>tel:</code>)</td><td>휴대폰에서 전화를 겁니다</td></tr>
        <tr><td>앱스킴</td><td>앱을 엽니다. 열지 못하거나 웹뷰 · iframe 안이면 웹 주소로 갑니다</td></tr>
        <tr><td>공유</td><td>플레이어를 연 몰 페이지 주소에 지금 보는 방송 쿼리(<code>slpBid</code>, 큐레이션이면 <code>slpVcid</code>)를 붙여 복사하거나 기기 공유 창을 띄웁니다. 회원 · 세션 · 결제 · 연락처로 보이는 쿼리는 뗍니다. 주소에 옛 쇼룸 쿼리(<code>ssBid</code> · <code>ssVcid</code>)가 남아 있으면 뗍니다</td></tr>
        <tr><td>닫기</td><td>플레이어를 닫습니다. 인라인에서는 확인 창 뒤에 닫고 같은 몰의 앞 페이지(없으면 몰 첫 화면 <code>/</code>)로 갑니다. 그 밖의 위치에서는 페이지를 옮기지 않습니다</td></tr>
        <tr><td>플로팅 플레이어 닫기 · 확대 · 누름</td><td>닫기는 플레이어를 닫고(<code>'scroll'</code> 모드는 컨테이너로 돌아감), 확대는 모달로 엽니다(<code>'scroll'</code> 모드는 컨테이너로 스크롤). 누름은 <code>isPauseOnClickEnabled</code> 가 <code>true</code> 일 때만 재생 · 정지를 바꿉니다</td></tr>
        <tr><td>로그인 · 다운로드형 쿠폰 · 커스텀 쿠폰</td><td>자사몰에서는 이벤트만 보냅니다</td></tr>
        <tr><td>장바구니 · 상품 레이어</td><td>플레이어가 처리합니다. 장바구니는 상품 시트를 닫습니다</td></tr>
        <tr><td>알림 켜기 · 끄기</td><td><code>notificationRequest</code> 이벤트만 보냅니다. 몰이 <code>respondToNotification</code> 으로 결과를 돌려줍니다</td></tr>
      </tbody>
    </table>
  </div>

  <div class="note-warn">
    ⚠️ <span>옮길 주소는 http · https · tel과 <code>appSchemeList</code> 에 넣은 앱스킴만 씁니다. 그 밖의 주소는 옮기지 않고 <code>error</code> 이벤트(<code>BLOCKED_URL</code>)로 알립니다.</span>
  </div>
</div>

<div class="divider"></div>

<!-- ③ 오류 코드 -->
<div class="section-title">오류와 속성</div>

<div class="fn-section" id="sl-errors">
  <div class="fn-header">
    <div class="fn-name-wrap">
      <div class="fn-name"><span>err.</span>code</div>
      <div class="fn-desc">명령의 Promise 거절과 <code>error</code> 이벤트로 받는 코드 19개입니다.</div>
    </div>
    <a href="/docs/saucelive-player-web-advanced-errors" class="fn-link">에러 가이드 →</a>
  </div>

  <div class="diag-scroll">
    <table class="diag-table" style="min-width:760px;">
      <thead><tr><th>코드</th><th style="min-width:12em;">언제</th><th>받는 곳</th><th style="min-width:12em;">할 일</th></tr></thead>
      <tbody>
        <tr id="sl-err-already_initialized"><td><code>ALREADY_INITIALIZED</code></td><td><code>init</code> 을 두 번 호출함</td><td>명령 Promise</td><td>설치 코드가 한 페이지에 두 번 들어갔는지 봅니다</td></tr>
        <tr id="sl-err-destroyed"><td><code>DESTROYED</code></td><td><code>destroy</code> 뒤에 명령을 호출함</td><td>명령 Promise</td><td><code>destroy</code> 뒤에는 명령을 호출하지 않습니다</td></tr>
        <tr id="sl-err-paused"><td><code>PAUSED</code></td><td>소스라이브가 웹 SDK를 멈춰 둠</td><td>명령 Promise</td><td>모비두 담당자에게 확인합니다</td></tr>
        <tr id="sl-err-invalid_options"><td><code>INVALID_OPTIONS</code></td><td>파트너 ID가 없거나 틀림, 라이브 ID 꼴이 틀림, 간편 인증의 회원 ID · 닉네임이 비었음, <code>open</code> 의 <code>vodCurationId</code> 꼴이 틀림</td><td>명령 Promise</td><td><code>partnerId</code> 는 영문 · 숫자 · <code>_</code> · <code>-</code> 64자까지, <code>broadcastId</code> 는 <code>lk</code> · <code>vc</code> · <code>vk</code> 로 시작합니다</td></tr>
        <tr id="sl-err-unsupported_browser"><td><code>UNSUPPORTED_BROWSER</code></td><td>지원하지 않는 브라우저(<code>structuredClone</code> · <code>HTMLDialogElement</code>가 없음)</td><td>명령 Promise</td><td>최신 브라우저에서 다시 확인합니다</td></tr>
        <tr id="sl-err-legacy_module_present"><td><code>LEGACY_MODULE_PRESENT</code></td><td>구형 라이브러리(<code>SauceLiveLib.js</code>)가 함께 있어 웹 SDK가 플레이어를 띄우지 않고 멈춤. <code>close</code> 이벤트는 발생하지 않음</td><td><code>error</code> 이벤트(한 번) · 명령 Promise</td><td>구형 코드를 모든 페이지에서 지웁니다<br><a class="sl-link" href="/docs/saucelive-player-web-library-installation#sl-legacy-migration">구형 라이브러리에서 옮기기 →</a></td></tr>
        <tr id="sl-err-manifest_failed"><td><code>MANIFEST_FAILED</code></td><td>배포 목록을 받지 못함</td><td>명령 Promise</td><td>CSP <code>script-src</code> 에 <code>https://player.sauceflex.com</code> 을 더합니다</td></tr>
        <tr id="sl-err-core_load_failed"><td><code>CORE_LOAD_FAILED</code></td><td>웹 SDK 코어를 받지 못함</td><td>명령 Promise</td><td><a class="sl-link" href="#sl-err-manifest_failed"><code>MANIFEST_FAILED</code></a>와 같습니다</td></tr>
        <tr id="sl-err-start_failed"><td><code>START_FAILED</code></td><td>코어를 로드한 뒤 시작 중 예외로 플레이어를 표시하지 못함</td><td><code>error</code> 이벤트 · <code>init</code> Promise</td><td><code>isDebugEnabled: true</code> 로 콘솔 로그를 모아 문의합니다</td></tr>
        <tr id="sl-err-platform_load_failed"><td><code>PLATFORM_LOAD_FAILED</code></td><td>웹빌더 몰용 부품을 받지 못함</td><td>명령 Promise · <code>error</code> 이벤트</td><td>웹빌더 가이드에서 그 웹빌더의 웹 SDK 설치를 따릅니다(예: <a class="sl-link" href="https://docs.sauce.im/docs/cafe24-saucelive-web-sdk">카페24 웹빌더 가이드의 플레이어와 쇼룸 설치</a>)</td></tr>
        <tr id="sl-err-handshake_failed"><td><code>HANDSHAKE_FAILED</code></td><td>플레이어와 10초 안에 연결하지 못함</td><td><code>error</code> 이벤트 · 명령 Promise</td><td>CSP <code>frame-src</code> 에 <code>https://player.sauceflex.com</code> 을 더합니다</td></tr>
        <tr id="sl-err-bridge_timeout"><td><code>BRIDGE_TIMEOUT</code></td><td>플레이어가 10초 안에 답하지 않음. <code>logIn</code> · <code>logInMember</code> · <code>logOut</code> · <code>enterAsGuest</code> 는 실패한 뒤에도 나중에 반영될 수 있음</td><td>명령 Promise</td><td>세션 명령의 결과는 <code>memberStateChange</code> 로 확인합니다. 이 실패 뒤에는 토큰이 거절돼도 오류가 전달되지 않습니다</td></tr>
        <tr id="sl-err-player_reloaded"><td><code>PLAYER_RELOADED</code></td><td>플레이어가 다시 로드되어 기다리던 명령이 끊김</td><td>명령 Promise</td><td>명령을 다시 호출합니다</td></tr>
        <tr id="sl-err-not_supported_by_player"><td><code>NOT_SUPPORTED_BY_PLAYER</code></td><td>옛 플레이어가 지원하지 않는 명령</td><td>명령 Promise</td><td>모비두 담당자에게 확인합니다</td></tr>
        <tr id="sl-err-not_open"><td><code>NOT_OPEN</code></td><td>닫힌 동안 재생 명령(<code>play</code> · <code>pause</code> · <code>playLive</code> · <code>mute</code> · <code>unmute</code>)을 호출함</td><td>명령 Promise</td><td><code>open</code> 명령으로 다시 연 뒤 호출합니다</td></tr>
        <tr id="sl-err-member_token_failed"><td><code>MEMBER_TOKEN_FAILED</code></td><td>회원 토큰을 받지 못했거나 플레이어가 받아들이지 않아 게스트로 들어감</td><td><code>error</code> 이벤트(시작 옵션 <code>auth</code>) · 명령 Promise(<code>logIn</code> · <code>logInMember</code>)</td><td>토큰을 <a class="sl-link" href="/docs/saucelive-player-web-library-authentication-jwt">JWT 인증</a> · <a class="sl-link" href="/docs/saucelive-player-web-library-authentication-simple">간편 인증</a>대로 만들었는지 봅니다<br>간편 인증은 CSP <code>connect-src</code> 에 <code>https://api.sauceflex.com</code> 이 있어야 합니다</td></tr>
        <tr id="sl-err-invalid_position"><td><code>INVALID_POSITION</code></td><td>컨테이너 없이 <code>'inline'</code>으로 바꾸려 함</td><td>명령 Promise</td><td><code>id="saucelive-player"</code> 컨테이너나 <code>container</code> 옵션을 둡니다</td></tr>
        <tr id="sl-err-blocked_url"><td><code>BLOCKED_URL</code></td><td>허용하지 않는 주소로 옮기려 함</td><td><code>error</code> 이벤트</td><td>앱스킴은 시작 옵션 <code>appSchemeList</code> 에 이름을 넣습니다(예: <code>['myshopapp']</code>). 옮기는 주소는 <a class="sl-link" href="#sl-default-actions">클릭 기본 동작</a>에 있습니다</td></tr>
        <tr id="sl-err-unknown_method"><td><code>UNKNOWN_METHOD</code></td><td>없는 이름을 호출함</td><td>명령 Promise</td><td>이름을 <a class="sl-link" href="#sl-commands">명령</a> 표와 대조합니다</td></tr>
      </tbody>
    </table>
  </div>

  <div class="note-info">
    📘 <span><code>UNSUPPORTED_BROWSER</code> · <code>MANIFEST_FAILED</code> · <code>PAUSED</code> · <code>CORE_LOAD_FAILED</code> 와, 시작 옵션을 처음 검사해 나는 <code>INVALID_OPTIONS</code>는 웹 SDK를 다 내려받기 전의 실패라 <code>error</code> 이벤트로 전달되지 않습니다. 그 뒤 호출한 명령의 Promise 거절로 받습니다.</span>
  </div>
</div>

<!-- CSP 설정 -->
<div class="fn-section" id="sl-csp">
  <div class="fn-header">
    <div class="fn-name-wrap">
      <div class="fn-name">CSP 설정</div>
      <div class="fn-desc">엄격한 CSP를 쓰는 몰은 설치 코드의 세 <code>&lt;script&gt;</code>에 페이지 nonce를 붙이고, 정책에 아래 출처를 더하세요. 출처가 빠지면 <a class="sl-link" href="#sl-err-manifest_failed"><code>MANIFEST_FAILED</code></a> · <a class="sl-link" href="#sl-err-handshake_failed"><code>HANDSHAKE_FAILED</code></a>로 실패합니다.</div>
    </div>
  </div>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">HTML</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre><span class="t">&lt;script</span> <span class="k">nonce</span><span class="p">=</span><span class="s">"{페이지 nonce}"</span><span class="t">&gt;</span>(function(w,n){var s=w[n]=w[n]||{};s.Player=s.Player||function(){(s.Player.q=s.Player.q||[]).push(arguments)}})(window,<span class="s">'SauceLive'</span>);<span class="t">&lt;/script&gt;</span>
<span class="t">&lt;script</span> <span class="k">async</span> <span class="k">nonce</span><span class="p">=</span><span class="s">"{페이지 nonce}"</span> <span class="k">src</span><span class="p">=</span><span class="s">"https://player.sauceflex.com/static/web-sdk/saucelive-player.min.js"</span><span class="t">&gt;&lt;/script&gt;</span>
<span class="t">&lt;script</span> <span class="k">nonce</span><span class="p">=</span><span class="s">"{페이지 nonce}"</span><span class="t">&gt;</span>SauceLive.<span class="fn">Player</span>(<span class="s">'init'</span>, { <span class="k">partnerId</span>: <span class="s">'파트너 ID'</span> });<span class="t">&lt;/script&gt;</span></pre>
  </div>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">CSP</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre><span class="k">script-src</span> 'nonce-{페이지 nonce}' https://player.sauceflex.com
<span class="k">connect-src</span> https://cache-broadcast.sauceflex.com https://api.sauceflex.com https://dl27gtzv7mq2q.cloudfront.net
<span class="k">frame-src</span> https://player.sauceflex.com</pre>
  </div>
</div>

<!-- 선언형 속성 -->
<div class="fn-section" id="sl-attributes">
  <div class="fn-header">
    <div class="fn-name-wrap">
      <div class="fn-name">선언형 속성</div>
      <div class="fn-desc">코드 대신 HTML 속성으로 웹 SDK에 알리는 값입니다.</div>
    </div>
  </div>

  <div class="diag-scroll">
    <table class="diag-table">
      <thead><tr><th>속성</th><th style="min-width:8em;">붙이는 곳</th><th style="min-width:14em;">뜻</th></tr></thead>
      <tbody>
        <tr><td><code>id="saucelive-player"</code></td><td>빈 <code>&lt;div&gt;</code></td><td>플레이어를 표시할 기본 컨테이너. 높이를 주지 않으면 컨테이너 너비에 맞춘 세로 9:16 높이를 창 높이 안에서 넣습니다</td></tr>
        <tr><td><code>data-slp="member"</code><br><code>data-slp-field</code></td><td>카페24 몰 로그인 상자</td><td>로그인한 시청자를 알아봅니다. <a class="sl-link" href="https://docs.sauce.im/docs/cafe24-saucelive-web-sdk">카페24 웹빌더 가이드의 플레이어와 쇼룸 설치</a>에 있습니다</td></tr>
      </tbody>
    </table>
  </div>
</div>

<!-- 다음 페이지 -->
<a href="/docs/saucelive-player-web-url" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🔗 URL 연동 가이드 — 스크립트 없이 라이브 URL로 실행하기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
