---
title: 라이브러리 파라미터 레퍼런스
excerpt: '소스라이브 플레이어 라이브러리 함수의 파라미터 정의를 한 곳에서 확인할 수 있습니다. 실제 구현 예시는 각 기능별 연동 가이드에 있습니다.'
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
    <span class="call-step-name init">setInit()</span>
  </span>
  <span class="call-arrow">→</span>
  <span class="call-step">
    <span class="call-step-name auth">setMemberObject()</span>
    <span class="call-step-opt">선택</span>
  </span>
  <span class="call-arrow">/</span>
  <span class="call-step">
    <span class="call-step-name auth">setMemberToken()</span>
    <span class="call-step-opt">선택</span>
  </span>
  <span class="call-arrow">→</span>
  <span class="call-step">
    <span class="call-step-name float">setFloatingType()</span>
    <span class="call-step-opt">선택</span>
  </span>
  <span class="call-arrow">→</span>
  <span class="call-step">
    <span class="call-step-name load">load()</span>
  </span>
</div>

<!-- 목차 (그룹형) -->
<div class="toc">
  <div class="toc-title">목차</div>
  <div class="toc-groups">
    <div class="toc-group">
      <div class="toc-group-label">초기화</div>
      <ul class="toc-list">
        <li class="toc-item"><a href="#setInit">setInit()</a></li>
      </ul>
    </div>
    <div class="toc-group">
      <div class="toc-group-label">인증 — 로그인 사용자에게만 필요</div>
      <ul class="toc-list">
        <li class="toc-item dev"><a href="#setMemberObject">setMemberObject()</a></li>
        <li class="toc-item dev"><a href="#setMemberToken">setMemberToken()</a></li>
      </ul>
    </div>
    <div class="toc-group">
      <div class="toc-group-label">플로팅 플레이어</div>
      <ul class="toc-list">
        <li class="toc-item green"><a href="#setFloatingType">setFloatingType()</a></li>
      </ul>
    </div>
  </div>
</div>

<!-- ① 초기화 -->
<div class="section-title">초기화</div>

<!-- setInit -->
<div class="fn-section" id="setInit">
  <div class="fn-header">
    <div class="fn-name-wrap">
      <div class="fn-name"><span>SauceLiveLib.</span>setInit()</div>
      <div class="fn-desc">플레이어 초기화 함수입니다. 라이브 ID 등 필수 설정값을 전달합니다. <code>load()</code> 호출 이전에 실행해야 합니다.</div>
    </div>
    <a href="/docs/saucelive-player-web-library-installation" class="fn-link">사용 예시 →</a>
  </div>

  <table class="param-table">
    <thead>
      <tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr>
    </thead>
    <tbody>
      <tr>
        <td>broadcastId</td>
        <td>String</td>
        <td><span class="req">필수</span></td>
        <td>—</td>
        <td>어드민에서 확인한 라이브 ID</td>
      </tr>
      <tr>
        <td>id</td>
        <td>String</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>sauce_live</code></td>
        <td>플레이어를 표시할 컨테이너 요소의 ID. 미설정 시 <code>sauce_live</code>로 자동 지정됩니다.</td>
      </tr>
      <tr>
        <td>env</td>
        <td>String</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>'production'</code></td>
        <td>테스트 환경 설정. <code>'stage'</code>로 설정 시 stage 라이브에 접근합니다. 미설정 시 운영 환경으로 처리됩니다.</td>
      </tr>
      <tr>
        <td>platform</td>
        <td>String</td>
        <td><span class="opt-badge">선택</span></td>
        <td>—</td>
        <td>웹빌더 식별값. 카페24·메이크샵 등 웹빌더 연동 시 사용합니다. <code>'CAFE24'</code> · <code>'MAKESHOP'</code> · <code>'SHOPBY'</code> · <code>'GODOMALL'</code> · <code>'IMWEB'</code> 중 선택하며, 직접 구축한 자사몰은 설정하지 않습니다.</td>
      </tr>
    </tbody>
  </table>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre>window.SauceLiveLib.<span class="fn">setInit</span>({
  <span class="k">broadcastId</span>: <span class="s">'라이브ID를 입력해주세요'</span>,         <span class="c">// 필수</span>
  <span class="k">id</span>: <span class="s">'sauce_live'</span>,            <span class="c">// 선택 — 컨테이너 ID (기본값: 'sauce_live')</span>
  <span class="k">env</span>: <span class="s">'stage'</span>,               <span class="c">// 선택 — stage 테스트 시 사용</span>
});</pre>
  </div>
</div>

<!-- setOnAirInit -->
<div class="fn-section" id="setOnAirInit">
  <div class="fn-header">
    <div class="fn-name-wrap">
      <div class="fn-name"><span>SauceLiveLib.</span>setOnAirInit()</div>
      <div class="fn-desc">라이브 ID 대신 <strong>파트너 ID</strong>로 초기화합니다. 진행 중인 라이브 중 가장 최근에 시작한 라이브를 자동으로 선택합니다. 홈·목록처럼 띄울 라이브가 정해져 있지 않은 화면(홈 플로팅)에 사용합니다. <code>setInit()</code>과 <strong>둘 중 하나만</strong> 호출합니다.</div>
    </div>
    <a href="/docs/saucelive-player-web-library-floating" class="fn-link">사용 예시 →</a>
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
        <td>—</td>
        <td>계약 완료 후 발급받은 파트너 ID. 라이브마다 바뀌지 않는 고정값입니다.</td>
      </tr>
      <tr>
        <td>id</td>
        <td>String</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>sauce_live</code></td>
        <td>플레이어를 표시할 컨테이너 요소의 ID. 미설정 시 <code>sauce_live</code>로 자동 지정됩니다.</td>
      </tr>
      <tr>
        <td>env</td>
        <td>String</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>'production'</code></td>
        <td>테스트 환경 설정. <code>'stage'</code>로 설정 시 stage 라이브에 접근합니다. 미설정 시 운영 환경으로 처리됩니다.</td>
      </tr>
      <tr>
        <td>platform</td>
        <td>String</td>
        <td><span class="opt-badge">선택</span></td>
        <td>—</td>
        <td><code>setInit()</code>과 동일합니다.</td>
      </tr>
    </tbody>
  </table>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre>window.SauceLiveLib.<span class="fn">setOnAirInit</span>({
  <span class="k">partnerId</span>: <span class="s">'파트너ID를 입력해주세요'</span>,          <span class="c">// 필수</span>
  <span class="k">id</span>: <span class="s">'sauce_live'</span>,            <span class="c">// 선택 — 컨테이너 ID (기본값: 'sauce_live')</span>
  <span class="k">env</span>: <span class="s">'stage'</span>,               <span class="c">// 선택 — stage 테스트 시 사용</span>
});</pre>
  </div>

  <div class="note-info">
    📘 <span><strong>진행 중인 라이브가 없으면 아무것도 표시되지 않습니다</strong>(오류가 아닙니다). 또한 방송은 <code>load()</code> 시점에 한 번만 선택되므로, 페이지를 열어둔 상태에서 새 라이브가 시작되어도 자동으로 바뀌지 않습니다.</span>
  </div>
</div>

<div class="divider"></div>

<!-- ② 인증 -->
<div class="section-title">인증</div>

<!-- setMemberObject -->
<div class="fn-section" id="setMemberObject">
  <div class="fn-header">
    <div class="fn-name-wrap">
      <div class="fn-name"><span>SauceLiveLib.</span>setMemberObject()</div>
      <div class="fn-desc">간편 인증 방식으로 사용자 정보를 플레이어에 전달합니다. <code>load()</code> 호출 이전에 실행해야 합니다.</div>
    </div>
    <a href="/docs/saucelive-player-web-library-authentication" class="fn-link">인증 선택 가이드 →</a>
  </div>

  <table class="param-table">
    <thead>
      <tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr>
    </thead>
    <tbody>
      <tr>
        <td>memberId</td>
        <td>String</td>
        <td><span class="req">필수</span></td>
        <td>—</td>
        <td>고객사 고유 회원 ID</td>
      </tr>
      <tr>
        <td>nickName</td>
        <td>String</td>
        <td><span class="req">필수</span></td>
        <td>—</td>
        <td>채팅창에 표시되는 닉네임</td>
      </tr>
      <tr>
        <td>memberType</td>
        <td>"0" | "1"</td>
        <td><span class="opt-badge">선택</span></td>
        <td>—</td>
        <td>회원 구분. <code>"1"</code> = 회원, <code>"0"</code> = 비회원</td>
      </tr>
      <tr>
        <td>age</td>
        <td>String</td>
        <td><span class="opt-badge">선택</span></td>
        <td>—</td>
        <td>통계 데이터 수집용 나이대. (예: <code>'10'</code>, <code>'20'</code>, <code>'30'</code> …)</td>
      </tr>
      <tr>
        <td>gender</td>
        <td>String</td>
        <td><span class="opt-badge">선택</span></td>
        <td>—</td>
        <td>통계 데이터 수집용 성별. <code>'m'</code> 남성, <code>'w'</code> 여성</td>
      </tr>
    </tbody>
  </table>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre>window.SauceLiveLib.<span class="fn">setMemberObject</span>({
  <span class="k">memberId</span>: <span class="s">'user_001'</span>,   <span class="c">// 필수</span>
  <span class="k">nickName</span>: <span class="s">'홍길동'</span>,     <span class="c">// 필수</span>
  <span class="k">memberType</span>: <span class="s">'1'</span>,       <span class="c">// 선택 — 회원</span>
  <span class="k">age</span>: <span class="s">'20'</span>,             <span class="c">// 선택 — 통계용</span>
  <span class="k">gender</span>: <span class="s">'m'</span>,          <span class="c">// 선택 — 통계용</span>
});</pre>
  </div>

  <div class="note-warn">
    ⚠️ <span><strong>보안 주의</strong> — <code>setMemberObject()</code>는 클라이언트에서 회원 ID를 직접 전달하므로 위변조 방지가 되지 않습니다. 보안이 중요한 서비스라면 <code>setMemberToken()</code>(JWT 인증)을 사용하세요. <a class="sl-link" href="/docs/saucelive-player-web-library-authentication">인증 방식 비교 →</a></span>
  </div>
</div>

<div class="divider"></div>

<!-- setMemberToken -->
<div class="fn-section" id="setMemberToken">
  <div class="fn-header">
    <div class="fn-name-wrap">
      <div class="fn-name"><span>SauceLiveLib.</span>setMemberToken()</div>
      <div class="fn-desc">JWT 인증 방식으로 서버에서 발급한 토큰을 플레이어에 전달합니다. ID 위변조를 방지합니다. <code>load()</code> 호출 이전에 실행해야 합니다.</div>
    </div>
    <a href="/docs/saucelive-player-web-library-authentication" class="fn-link">인증 선택 가이드 →</a>
  </div>

  <table class="param-table">
    <thead>
      <tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr>
    </thead>
    <tbody>
      <tr>
        <td>token</td>
        <td>String</td>
        <td><span class="req">필수</span></td>
        <td>—</td>
        <td>서버에서 RSA Private Key로 서명한 JWT 토큰 (Base64 인코딩). 생성 방법은 <a class="sl-link" href="/docs/saucelive-player-web-library-authentication-jwt">JWT 토큰 생성 가이드</a>에 있습니다.<br>
            예약값 <code>'guest'</code> 를 전달하면 저장된 회원 토큰을 폐기하고 게스트로 진입합니다 — <a class="sl-link" href="/docs/saucelive-player-web-library-authentication-logout">로그아웃 처리</a></td>
      </tr>
    </tbody>
  </table>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre>window.SauceLiveLib.<span class="fn">setMemberToken</span>(<span class="s">'서버에서 발급한 JWT 토큰'</span>);

<span class="c">// 로그아웃 상태 — 저장된 회원 토큰 폐기</span>
window.SauceLiveLib.<span class="fn">setMemberToken</span>(<span class="s">'guest'</span>);</pre>
  </div>

  <div class="note" style="margin-top:16px;">
    📌 <span><strong>PEM 키(RS256 개인키) 사전 발급 필요</strong> — JWT 토큰 서명에는 소스라이브가 발급한 RS256 개인키가 필요합니다. 아직 발급받지 않았다면 <strong>고객성공팀에 문의</strong>하세요. 발급받은 키는 반드시 서버에서만 보관하세요.</span>
  </div>
  <div class="note-info" style="margin-top:8px;">
    📘 <span>JWT 토큰 생성 방법(필수 payload 필드, 헤더 규격 등)은 API 문서에 있습니다. → <a class="sl-link" href="https://docs.sauce.im/reference/saucelive-auth-create-jwt">JWT Token 생성</a></span>
  </div>
</div>

<div class="divider"></div>

<!-- ③ 플로팅 플레이어 -->
<div class="section-title">플로팅 플레이어</div>

<!-- setFloatingType -->
<div class="fn-section" id="setFloatingType">
  <div class="fn-header">
    <div class="fn-name-wrap">
      <div class="fn-name"><span>SauceLiveLib.</span>setFloatingType()</div>
      <div class="fn-desc">플로팅 플레이어 모드와 세부 옵션을 설정합니다. <code>load()</code> 호출 이전에 실행해야 합니다.</div>
    </div>
    <a href="/docs/saucelive-player-web-library-floating" class="fn-link">사용 예시 →</a>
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
        <td>플로팅 모드 선택. <code>'basic'</code>: 페이지 로드 시 즉시 플로팅 플레이어로 표시. <code>'scroll'</code>: 플레이어가 화면에서 벗어날 때 플로팅 플레이어로 전환.</td>
      </tr>
      <tr>
        <td>size</td>
        <td>{ width: String; height?: String }</td>
        <td><span class="opt-badge">선택</span></td>
        <td>—</td>
        <td>플로팅 플레이어 크기. CSS 값으로 지정합니다. (예: <code>{ width: '135px', height: '230px' }</code>)</td>
      </tr>
      <tr>
        <td>position</td>
        <td>{ position: String; offsetX?: number; offsetY?: number }</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>bottom right</code></td>
        <td>플로팅 노출 위치.<br>
        <code>position</code> — <code>'top left'</code> · <code>'top right'</code> · <code>'bottom left'</code> · <code>'bottom right'</code> 중 선택<br>
        기본 20px 여백이 적용되며, <code>offsetX</code>/<code>offsetY</code>로 미세 조정</td>
      </tr>
      <tr>
        <td>restrictionArea</td>
        <td>{ element?: Element; elementId?: String }</td>
        <td><span class="opt-badge">선택</span></td>
        <td>—</td>
        <td>플로팅 플레이어가 이동할 수 있는 영역을 특정 HTML 요소 안으로 제한합니다. <code>element</code>와 <code>elementId</code> 중 하나만 사용합니다. 이동은 <code>type: 'basic'</code>에서만 가능하므로 <code>'scroll'</code>에서는 의미가 없습니다.</td>
      </tr>
      <tr>
        <td>layout</td>
        <td>{ type: String; badgeImageUrl?: String; buttonList?: string[] }</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>{ type: 'control' }</code></td>
        <td>작은 창 위에 그릴 UI 구성. 아래 <strong>layout 하위 파라미터</strong> 표 참고.</td>
      </tr>
    </tbody>
  </table>

  <div class="sub-title">layout 하위 파라미터</div>
  <table class="param-table">
    <thead>
      <tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr>
    </thead>
    <tbody>
      <tr>
        <td>type</td>
        <td>'control' | 'badge'</td>
        <td><span class="req">필수</span></td>
        <td><code>'control'</code></td>
        <td><code>'control'</code> — 닫기·음소거·확대 버튼 표시. 영상을 탭하면 재생/일시정지<br>
        <code>'badge'</code> — LIVE 뱃지와 닫기(×) 버튼만 표시. 영상을 탭하면 전체화면으로 전환</td>
      </tr>
      <tr>
        <td>badgeImageUrl</td>
        <td>String</td>
        <td><span class="opt-badge">선택</span></td>
        <td>—</td>
        <td><code>'badge'</code> 전용. LIVE 뱃지 대신 사용할 이미지 주소.<br>
        <code>.png</code>·<code>.svg</code>만 지원 (<code>.jpg</code>/<code>.jpeg</code>는 투명 배경 불가로 거부)<br>
        높이 24px · 최대 폭 80px로 표시<br>
        로딩이 3초를 넘기거나 실패하면 기본 LIVE 뱃지로 대체</td>
      </tr>
      <tr>
        <td>buttonList</td>
        <td>string[]</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>['exit','mute','fullscreen']</code></td>
        <td><code>'control'</code> 전용. 노출할 버튼 목록. <strong>1개 또는 3개만 유효</strong>하며, 2개를 지정하면 기본 3개 구성으로 되돌아갑니다.</td>
      </tr>
    </tbody>
  </table>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre>window.SauceLiveLib.<span class="fn">setFloatingType</span>({
  <span class="k">type</span>: <span class="s">'basic'</span>,                          <span class="c">// 필수 — 'basic' | 'scroll'</span>
  <span class="k">size</span>: { <span class="k">width</span>: <span class="s">'135px'</span>, <span class="k">height</span>: <span class="s">'230px'</span> }, <span class="c">// 선택</span>
  <span class="k">position</span>: { <span class="k">position</span>: <span class="s">'bottom right'</span> },    <span class="c">// 선택 (기본: 'bottom right')</span>
  <span class="k">restrictionArea</span>: { <span class="k">element</span>: document.body }, <span class="c">// 선택</span>
  <span class="k">layout</span>: {                                <span class="c">// 선택 (기본: { type: 'control' })</span>
    <span class="k">type</span>: <span class="s">'control'</span>,
    <span class="k">buttonList</span>: [<span class="s">'exit'</span>],                    <span class="c">// 닫기 버튼만 노출</span>
  },
});</pre>
  </div>

  <div class="note-info">
    📘 <span>전달하지 않은 항목은 <strong>기존 값이 유지</strong>됩니다. 위치만 바꾸려면 <code>position</code>만 전달하면 되고, 버튼 구성·크기·제한 영역은 그대로 남습니다. 또한 레이아웃에 맞지 않는 값(<code>'badge'</code>에 <code>buttonList</code>, <code>'control'</code>에 <code>badgeImageUrl</code>)은 무시되고 브라우저 콘솔에 경고가 남습니다.</span>
  </div>
</div>

<!-- 다음 페이지 -->
<a href="/docs/saucelive-player-web-url" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🔗 URL 연동 가이드 — 스크립트 없이 라이브 URL 로 실행하기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>
`}</HTMLBlock>
