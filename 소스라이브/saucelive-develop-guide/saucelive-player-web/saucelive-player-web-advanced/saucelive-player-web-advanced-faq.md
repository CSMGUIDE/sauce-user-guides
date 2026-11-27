---
title: 자주 묻는 질문 (FAQ)
excerpt: '소스라이브 플레이어 웹 SDK 연동 중 자주 묻는 질문과 답변을 카테고리별로 모았습니다. 질문을 클릭하면 답변이 펼쳐집니다.'
icon: ❓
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
<title>자주 묻는 질문 (FAQ) — 소스라이브 플레이어</title>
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


/* ── 카테고리 필터 탭 ── */
.filter-tabs {
  display: flex; gap: 8px; flex-wrap: wrap;
  margin-bottom: 32px;
}
.filter-tab {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 7px 16px; border-radius: 20px; cursor: pointer;
  font-size: .84rem; font-weight: 700;
  border: 1.5px solid var(--border);
  background: var(--surface); color: var(--text-mid);
  transition: all .15s;
  user-select: none;
}
.filter-tab:hover { border-color: var(--brand); color: var(--brand); }
.filter-tab.active {
  background: var(--brand); color: #fff;
  border-color: var(--brand);
}
.filter-tab .count {
  font-size: .72rem; font-weight: 700;
  background: rgba(255,255,255,.25);
  border-radius: 20px; padding: 1px 6px;
}
.filter-tab:not(.active) .count {
  background: var(--bg); color: var(--text-light);
}

/* ── FAQ 그룹 ── */
.faq-group { margin-bottom: 36px; }
.faq-group-title {
  font-size: .78rem; font-weight: 700; letter-spacing: .5px;
  text-transform: uppercase;
  padding: 5px 12px; border-radius: 6px;
  display: inline-flex; align-items: center; gap: 6px;
  margin-bottom: 12px;
}
.faq-group-title.install { background: var(--brand-light); color: var(--brand); }
.faq-group-title.auth    { background: var(--dev-light);   color: var(--dev);   }
.faq-group-title.bridge  { background: var(--amber-light); color: var(--amber); }
.faq-group-title.general { background: var(--green-light); color: var(--green); }

/* ── 아코디언 ── */
.faq-item {
  border: 1.5px solid var(--border);
  border-radius: 10px;
  overflow: hidden;
  margin-bottom: 8px;
  transition: border-color .15s;
}
.faq-item.open {
  border-color: var(--brand);
}
.faq-q {
  display: flex; align-items: center; justify-content: space-between;
  gap: 12px;
  padding: 14px 18px;
  background: var(--surface); cursor: pointer;
  font-size: .93rem; font-weight: 700; color: var(--text-dark);
  user-select: none;
  transition: background .15s;
}
.faq-q:hover { background: var(--bg); }
.faq-q-text { flex: 1; line-height: 1.4; }
.faq-badge {
  flex-shrink: 0;
  font-size: .68rem; font-weight: 700; letter-spacing: .3px;
  padding: 2px 8px; border-radius: 20px;
}
.faq-badge.install { background: var(--brand-light); color: var(--brand); border: 1px solid var(--brand-border); }
.faq-badge.auth    { background: var(--dev-light);   color: var(--dev);   border: 1px solid rgba(99,102,241,.18); }
.faq-badge.bridge  { background: var(--amber-light); color: var(--amber); border: 1px solid rgba(245,158,11,.2); }
.faq-badge.general { background: var(--green-light); color: var(--green); border: 1px solid rgba(16,185,129,.2); }

.faq-chevron {
  flex-shrink: 0;
  width: 20px; height: 20px;
  border-radius: 50%;
  background: var(--bg);
  display: flex; align-items: center; justify-content: center;
  font-size: 11px; color: var(--text-light);
  transition: transform .2s, background .15s;
}
.faq-item.open .faq-chevron {
  transform: rotate(180deg);
  background: var(--brand-light);
  color: var(--brand);
}

.faq-body {
  padding: 16px 18px 18px;
  background: var(--bg);
  border-top: 1px solid var(--border);
  font-size: .9rem; color: var(--text-mid); line-height: 1.75;
}
.faq-body strong { color: var(--text-dark); }
.faq-body p + p { margin-top: 10px; }
.faq-body ul + p { margin-top: 10px; }
.faq-body ul {
  margin: 8px 0 0 18px;
  display: flex; flex-direction: column; gap: 4px;
}
.faq-body li { line-height: 1.65; }

/* ── 인라인 코드 블록 ── */
.faq-code {
  background: var(--code-bg);
  border-radius: 8px;
  overflow: hidden;
  margin: 12px 0;
}
.faq-code pre {
  padding: 14px 16px;
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .82rem; line-height: 1.7; color: var(--code-text);
  overflow-x: auto;
}
.c  { color: var(--code-comment); font-style: italic; }
.s  { color: var(--code-string); }
.k  { color: var(--code-key); }
.v  { color: var(--code-val); }
.fn { color: #fde68a; }
.t  { color: #f0abfc; }

/* ── 관련 링크 칩 ── */
.faq-links {
  display: flex; gap: 6px; flex-wrap: wrap; margin-top: 12px;
}
.faq-link-chip {
  display: inline-flex; align-items: center; gap: 4px;
  font-size: .78rem; font-weight: 600;
  background: var(--surface); border: 1px solid var(--border);
  border-radius: 6px; padding: 4px 10px; color: var(--brand);
  transition: border-color .15s;
}
.faq-link-chip:hover { border-color: var(--brand); }

/* ── 문의 배너 ── */
.contact-banner {
  margin-top: 48px;
  border: 1.5px solid var(--border);
  border-radius: 12px;
  padding: 24px 24px;
  background: var(--surface);
  display: flex; align-items: center; justify-content: space-between; gap: 16px;
}
.contact-text h3 { font-size: 1rem; font-weight: 800; margin-bottom: 4px; }
.contact-text p  { font-size: .88rem; color: var(--text-mid); line-height: 1.6; }
.contact-btns { display: flex; gap: 8px; flex-shrink: 0; }
.contact-btn {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 9px 18px; border-radius: 8px;
  font-size: .85rem; font-weight: 700;
  cursor: pointer; transition: all .15s;
}
.contact-btn.primary {
  background: var(--brand); color: #fff; border: none;
}
.contact-btn.primary:hover { background: #e05500; }
.contact-btn.secondary {
  background: var(--surface); color: var(--text-dark);
  border: 1.5px solid var(--border);
}
.contact-btn.secondary:hover { border-color: var(--brand); color: var(--brand); }

@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
  .contact-banner { flex-direction: column; align-items: flex-start; }
  .contact-btns { flex-direction: column; width: 100%; }
  .contact-btn { justify-content: center; }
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

<!-- 카테고리 필터 -->
<div class="filter-tabs">
  <div class="filter-tab active" onclick="(function(b){var d=document;var c='all';d.querySelectorAll('.filter-tab').forEach(function(t){t.classList.remove('active')});b.classList.add('active');d.querySelectorAll('.faq-group').forEach(function(g){g.style.display=(c==='all'||g.dataset.group===c)?'':'none'});d.querySelectorAll('.faq-item').forEach(function(i){i.style.display=(c==='all'||i.dataset.category===c)?'':'none'})})(this)">전체 <span class="count">18</span></div>
  <div class="filter-tab" onclick="(function(b){var d=document;var c='install';d.querySelectorAll('.filter-tab').forEach(function(t){t.classList.remove('active')});b.classList.add('active');d.querySelectorAll('.faq-group').forEach(function(g){g.style.display=(c==='all'||g.dataset.group===c)?'':'none'});d.querySelectorAll('.faq-item').forEach(function(i){i.style.display=(c==='all'||i.dataset.category===c)?'':'none'})})(this)">🔧 설치 및 설정 <span class="count">6</span></div>
  <div class="filter-tab" onclick="(function(b){var d=document;var c='auth';d.querySelectorAll('.filter-tab').forEach(function(t){t.classList.remove('active')});b.classList.add('active');d.querySelectorAll('.faq-group').forEach(function(g){g.style.display=(c==='all'||g.dataset.group===c)?'':'none'});d.querySelectorAll('.faq-item').forEach(function(i){i.style.display=(c==='all'||i.dataset.category===c)?'':'none'})})(this)">🔐 인증 <span class="count">5</span></div>
  <div class="filter-tab" onclick="(function(b){var d=document;var c='bridge';d.querySelectorAll('.filter-tab').forEach(function(t){t.classList.remove('active')});b.classList.add('active');d.querySelectorAll('.faq-group').forEach(function(g){g.style.display=(c==='all'||g.dataset.group===c)?'':'none'});d.querySelectorAll('.faq-item').forEach(function(i){i.style.display=(c==='all'||i.dataset.category===c)?'':'none'})})(this)">🔗 브릿지 이벤트 <span class="count">4</span></div>
  <div class="filter-tab" onclick="(function(b){var d=document;var c='general';d.querySelectorAll('.filter-tab').forEach(function(t){t.classList.remove('active')});b.classList.add('active');d.querySelectorAll('.faq-group').forEach(function(g){g.style.display=(c==='all'||g.dataset.group===c)?'':'none'});d.querySelectorAll('.faq-item').forEach(function(i){i.style.display=(c==='all'||i.dataset.category===c)?'':'none'})})(this)">💡 일반 <span class="count">3</span></div>
</div>

<!-- ══ 설치 및 설정 ══ -->
<div class="faq-group" data-group="install">
  <div class="faq-group-title install">🔧 설치 및 설정</div>

  <div class="faq-item" data-category="install">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">설치 코드는 <code>&lt;head&gt;</code>와 <code>&lt;body&gt;</code> 중 어디에 넣어야 하나요?</span>
      <span class="faq-badge install">설치</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p>플레이어를 표시할 <strong>모든 페이지의 <code>&lt;head&gt;</code> 안</strong>에 넣으세요. <code>saucelive-player.min.js</code> 스크립트는 <code>async</code>라 페이지 로딩을 늦추지 않습니다. 웹 SDK를 다 내려받기 전에 호출한 명령은 대기열에 쌓였다가 차례로 실행됩니다.</p>
      <div class="faq-code"><pre><span class="c">&lt;!-- 권장: head에 삽입 --&gt;</span>
<span class="t">&lt;head&gt;</span>
  <span class="t">&lt;script&gt;</span>(function(w,n){var s=w[n]=w[n]||{};s.Player=s.Player||function(){(s.Player.q=s.Player.q||[]).push(arguments)}})(window,<span class="s">'SauceLive'</span>);<span class="t">&lt;/script&gt;</span>
  <span class="t">&lt;script</span> <span class="k">async</span> <span class="k">src</span>=<span class="s">"https://player.sauceflex.com/static/web-sdk/saucelive-player.min.js"</span><span class="t">&gt;&lt;/script&gt;</span>
  <span class="t">&lt;script&gt;</span>SauceLive.<span class="fn">Player</span>(<span class="s">'init'</span>, { <span class="k">partnerId</span>: <span class="s">'파트너 ID'</span> });<span class="t">&lt;/script&gt;</span>
<span class="t">&lt;/head&gt;</span></pre></div>
      <div class="faq-links">
        <a href="/docs/saucelive-player-web-library-installation" class="faq-link-chip">📦 라이브러리 설치 →</a>
      </div>
    </div>
  </div>

  <div class="faq-item" data-category="install">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">broadcastId는 어디서 확인하나요?</span>
      <span class="faq-badge install">설치</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p><strong>소스라이브 어드민 → 라이브 편성 → 해당 라이브의 송출 정보</strong>에서 확인할 수 있습니다. <code>broadcastId</code>는 선택 옵션입니다. 넣지 않으면 라이브 중인 방송 가운데 가장 최근에 시작한 방송이 표시되고, 정해 둔 방송을 띄울 때만 <code>init</code> 옵션에 넣습니다. 테스트 라이브는 stage 환경에서 생성하고, 설치 코드의 <code>saucelive-player.min.js</code> 주소를 스테이지 주소(<code>https://stage.player.sauceflex.com/static/web-sdk/saucelive-player.min.js</code>)로 바꾸세요.</p>
      <div class="faq-code"><pre>SauceLive.<span class="fn">Player</span>(<span class="s">'init'</span>, {
  <span class="k">partnerId</span>: <span class="s">'파트너 ID'</span>,
  <span class="k">broadcastId</span>: <span class="s">'라이브 ID'</span>  <span class="c">// 정해 둔 방송을 띄울 때만</span>
});</pre></div>
    </div>
  </div>

  <div class="faq-item" data-category="install">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">라이브러리 방식과 URL 방식 중 어떤 것을 선택해야 하나요?</span>
      <span class="faq-badge install">설치</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p>연동 방식은 필요한 기능에 따라 선택하세요.</p>
      <ul>
        <li><strong>라이브러리 방식</strong> — 플로팅 기능, 브릿지 이벤트 제어, 사용자 인증 등 고급 기능이 필요할 때. 소스라이브 플레이어 웹 SDK 설치 코드를 넣은 뒤 JS로 제어합니다.</li>
        <li><strong>URL 방식</strong> — 설치 없이 라이브 URL만으로 빠르게 연동할 때. 단, 고급 기능 사용 불가.</li>
      </ul>
      <p>앱이 플레이어 주소를 웹뷰로 바로 열면 <a class="sl-link" href="/docs/saucelive-player-web-bridge-webview">앱 웹뷰 브릿지</a>를 확인하세요.</p>
      <div class="faq-links">
        <a href="/docs/saucelive-player-web" class="faq-link-chip">📋 WEB 개발 가이드 →</a>
      </div>
    </div>
  </div>

  <div class="faq-item" data-category="install">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">플레이어 컨테이너 크기를 어떻게 지정하나요?</span>
      <span class="faq-badge install">설치</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p><code>id="saucelive-player"</code>인 컨테이너 요소에 CSS로 직접 지정합니다. 높이를 지정하지 않으면 웹 SDK가 컨테이너 너비에 맞춘 세로 9:16 높이(창 높이 이하)를 넣습니다. 컨테이너는 비워 두세요. 전체 화면으로 사용하려면 <code>setPosition</code> 명령에 <code>'fullscreen'</code>을 넘기세요.</p>
      <div class="faq-code"><pre><span class="c">/* CSS — 높이를 직접 정할 때 */</span>
<span class="k">#saucelive-player</span> {
  width: <span class="v">100%</span>;
  height: <span class="v">640px</span>;
}</pre></div>
      <div class="faq-links">
        <a href="/docs/saucelive-player-web-library-installation" class="faq-link-chip">⚙️ 라이브러리 설치 →</a>
      </div>
    </div>
  </div>

  <div class="faq-item" data-category="install">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">SPA(React, Vue 등) 환경에서 플레이어를 연동할 때 주의사항이 있나요?</span>
      <span class="faq-badge install">설치</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p>SPA 환경에서는 페이지 전환 시 컨테이너 DOM이 사라질 수 있습니다. 다음 사항을 확인하세요.</p>
      <ul>
        <li>설치 코드는 페이지 전환과 무관한 <code>&lt;head&gt;</code>에 한 번만 넣으세요. <code>init</code>을 두 번 호출하면 <code>ALREADY_INITIALIZED</code>로 실패합니다.</li>
        <li>컨테이너가 아직 없으면 웹 SDK가 생길 때까지 기다립니다. 방송을 표시하는 동안 컨테이너를 지우면 플레이어가 닫히고 <code>close</code> 이벤트가 발생합니다.</li>
        <li>이벤트 등록은 컴포넌트 언마운트 시 <code>on</code>이 돌려준 함수로 반드시 해제하세요. 이 함수는 <code>ready</code> 이벤트 뒤에 <code>on</code>을 호출해야 받습니다.</li>
      </ul>
    </div>
  </div>

  <div class="faq-item" data-category="install">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">구형 라이브러리(<code>SauceLiveLib.js</code>)를 쓰던 몰은 어떻게 옮기나요?</span>
      <span class="faq-badge install">설치</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p>구형 코드(<code>SauceLiveLib.js</code>를 부르는 <code>&lt;script&gt;</code>와 <code>SauceLiveLib.</code>으로 시작하는 호출)를 <strong>모든 페이지에서 지운 뒤</strong> 웹 SDK 설치 코드를 넣으세요. 구형 코드가 남은 페이지에서는 웹 SDK가 플레이어를 띄우지 않고 멈추며, <code>error</code> 이벤트로 <code>LEGACY_MODULE_PRESENT</code>를 한 번 보냅니다.</p>
      <div class="faq-links">
        <a href="/docs/saucelive-player-web-library-installation#sl-legacy-migration" class="faq-link-chip">📦 구형 라이브러리에서 옮기기 →</a>
      </div>
    </div>
  </div>
</div>

<!-- ══ 인증 ══ -->
<div class="faq-group" data-group="auth">
  <div class="faq-group-title auth">🔐 인증</div>

  <div class="faq-item" data-category="auth">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">자사몰에서 로그아웃했는데 플레이어는 이전 회원 상태로 진입합니다.</span>
      <span class="faq-badge auth">인증</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p>URL · 브릿지 방식으로 띄운 플레이어는 인증에 성공한 회원 토큰을 <strong>플레이어 도메인의 쿠키</strong>에 저장합니다(라이브러리 방식은 쿠키에 남기지 않습니다). 자사몰과 도메인이 다르므로 자사몰에서 로그아웃해도 이 쿠키는 남고, 토큰 없이 다시 진입하면 남아 있는 쿠키가 사용됩니다.</p>
      <p>로그아웃 시 아래 방법으로 저장된 회원 토큰을 폐기하세요.</p>
      <ul>
        <li><strong>라이브러리 방식</strong> — <code>SauceLive.Player('logOut')</code></li>
        <li><strong>URL 방식</strong> — <code>?accessToken=guest</code></li>
        <li><strong>브릿지</strong> — <code>sauceflexEnterAsGuest</code></li>
      </ul>
      <div class="faq-links">
        <a href="/docs/saucelive-player-web-library-authentication-logout" class="faq-link-chip">🚪 로그아웃 처리 →</a>
      </div>
    </div>
  </div>

  <div class="faq-item" data-category="auth">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">간편 인증과 JWT 인증의 차이는 무엇인가요?</span>
      <span class="faq-badge auth">인증</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p>두 방식 모두 사용자 정보를 플레이어에 전달하지만 보안 수준이 다릅니다.</p>
      <ul>
        <li><strong>간편 인증</strong>(<code>auth: { member }</code> · <code>logInMember</code>) — 사용자 정보를 JS 객체로 직접 전달. 빠르고 간편하지만 클라이언트 측 위변조 가능성이 있습니다.</li>
        <li><strong>JWT 인증</strong>(<code>auth: { token }</code> · <code>logIn</code>) — 서버에서 RS256 개인키로 서명한 JWT를 전달. 위변조 방지가 적용된 <strong>권장 방식</strong>입니다.</li>
      </ul>
      <div class="faq-links">
        <a href="/docs/saucelive-player-web-library-authentication" class="faq-link-chip">🔐 사용자 인증 가이드 →</a>
      </div>
    </div>
  </div>

  <div class="faq-item" data-category="auth">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">JWT 토큰은 클라이언트에서 생성해도 되나요?</span>
      <span class="faq-badge auth">인증</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p><strong>반드시 서버에서 생성해야 합니다.</strong> JWT 서명에 사용하는 RS256 개인키(PEM)가 클라이언트에 노출되면 누구나 임의의 사용자로 위장할 수 있습니다. 토큰은 서버에서 생성해 클라이언트로 전달합니다.</p>
      <div class="faq-code"><pre><span class="c">// ❌ 클라이언트에서 직접 PEM 키 사용 — 절대 금지</span>
<span class="c">// ✅ 서버 API를 호출하여 토큰을 받아옴</span>
<span class="k">const</span> { token } = <span class="k">await</span> <span class="fn">fetch</span>(<span class="s">'/api/live-token'</span>).<span class="fn">then</span>(r => r.<span class="fn">json</span>())
SauceLive.<span class="fn">Player</span>(<span class="s">'logIn'</span>, token)</pre></div>
    </div>
  </div>

  <div class="faq-item" data-category="auth">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">JWT를 설정했는데도 게스트 모드로 처리됩니다</span>
      <span class="faq-badge auth">인증</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p>아래 항목을 순서대로 확인하세요.</p>
      <ul>
        <li>JWT Header에 <code>"typ": "JWT"</code>와 <code>"alg": "RS256"</code>이 모두 포함되어 있나요?</li>
        <li>소스라이브 어드민에서 발급받은 PEM 키로 서명했나요?</li>
        <li>Payload의 필수 필드(<code>partnerId</code>, <code>memberId</code>, <code>nickName</code>, <code>memberType</code>)가 모두 있나요?</li>
        <li>토큰을 시작 옵션 <code>auth: { token }</code>이나 <code>logIn</code> 명령으로 넘겼나요? 토큰이 거절되면 <code>MEMBER_TOKEN_FAILED</code> 오류가 전달됩니다.</li>
      </ul>
      <div class="faq-links">
        <a href="/docs/saucelive-player-web-advanced-errors" class="faq-link-chip">🔍 에러 가이드 →</a>
      </div>
    </div>
  </div>

  <div class="faq-item" data-category="auth">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">게스트도 라이브를 시청할 수 있나요?</span>
      <span class="faq-badge auth">인증</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p>네. 인증 없이 시청 가능합니다. 시작 옵션 <code>auth</code>를 넣지 않으면 자동으로 로그인 하지 않은 상태로 동작합니다. 단, 채팅·쿠폰 등 로그인이 필요한 기능은 사용할 수 없습니다.</p>
      <div class="faq-code"><pre><span class="c">// 게스트 모드 — auth 옵션 없이 설치 코드만</span>
SauceLive.<span class="fn">Player</span>(<span class="s">'init'</span>, { <span class="k">partnerId</span>: <span class="s">'파트너 ID'</span> })</pre></div>
    </div>
  </div>
</div>

<!-- ══ 브릿지 이벤트 ══ -->
<div class="faq-group" data-group="bridge">
  <div class="faq-group-title bridge">🔗 브릿지 이벤트</div>

  <div class="faq-item" data-category="bridge">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">상품을 클릭해도 아무 반응이 없어요</span>
      <span class="faq-badge bridge">브릿지 이벤트</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p>웹 SDK는 <code>productClick</code>을 등록하지 않으면 상품의 <code>linkUrl</code>로 이동합니다. 이동하지 않으면 다음을 확인하세요.</p>
      <ul>
        <li><code>productClick</code>을 등록했다면 기본 동작이 실행되지 않습니다. 처리 함수 안에서 직접 이동하세요.</li>
        <li>주소가 http · https · tel이나 <code>appSchemeList</code>에 넣은 앱스킴이 아니면 이동하지 않고 <code>BLOCKED_URL</code> 오류로 알립니다.</li>
      </ul>
      <div class="faq-code"><pre>SauceLive.<span class="fn">Player</span>(<span class="s">'on'</span>, <span class="s">'productClick'</span>, (e) => {
  window.location.href = e.linkUrl
})</pre></div>
      <div class="faq-links">
        <a href="/docs/saucelive-player-web-bridge-product-click" class="faq-link-chip">🛍️ 상품 클릭 연동 →</a>
        <a href="/docs/saucelive-player-web-bridge" class="faq-link-chip">🔗 브릿지 이벤트 연동 →</a>
      </div>
    </div>
  </div>

  <div class="faq-item" data-category="bridge">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">브릿지 이벤트가 수신되지 않아요</span>
      <span class="faq-badge bridge">브릿지 이벤트</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p>다음 원인을 확인하세요.</p>
      <ul>
        <li><strong>웹 SDK 시작 실패</strong> — 플레이어가 표시되지 않았으면 이벤트도 발생하지 않습니다. 에러 가이드에서 오류 코드를 확인하세요.</li>
        <li><strong>이벤트 이름</strong> — <code>SauceLive.Player('on', 이벤트 이름, 처리 함수)</code>의 이름을 브릿지 이벤트 레퍼런스와 대조하세요.</li>
        <li><strong>디버그 로그</strong> — <code>init</code> 옵션에 <code>isDebugEnabled: true</code>를 더하면 콘솔에 <code>[SauceLive Player]</code>로 시작하는 로그가 남습니다.</li>
      </ul>
      <div class="faq-links">
        <a href="/docs/saucelive-player-web-advanced-errors" class="faq-link-chip">🔍 에러 가이드 →</a>
        <a href="/docs/saucelive-player-web-bridge-payload" class="faq-link-chip">📚 브릿지 이벤트 레퍼런스 →</a>
      </div>
    </div>
  </div>

  <div class="faq-item" data-category="bridge">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">쿠폰 버튼을 클릭해도 동작하지 않아요</span>
      <span class="faq-badge bridge">브릿지 이벤트</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p>쿠폰 클릭 이벤트 유형(<code>couponType</code>)에 따라 브릿지 이벤트 구현 여부가 달라집니다.</p>
      <ul>
        <li><code>link</code> / <code>newWindow</code> — 브릿지 이벤트 없이 그 주소로 이동하거나 새 창으로 엽니다. 자사몰에서 직접 처리하려면 <code>couponClick</code>을 등록하세요.</li>
        <li><code>download</code> / <code>custom</code> — 브릿지 이벤트가 없으면 동작하지 않습니다. <code>couponClick</code> 구현이 반드시 필요합니다.</li>
        <li><code>apiDownload</code> — 어드민에 API URL이 등록된 경우 브릿지 이벤트 없이 자동 처리됩니다.</li>
      </ul>
      <div class="faq-links">
        <a href="/docs/saucelive-player-web-bridge-coupon" class="faq-link-chip">🎟️ 쿠폰 연동 가이드 →</a>
      </div>
    </div>
  </div>

  <div class="faq-item" data-category="bridge">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">플로팅 모드에서 전체 화면으로 전환이 안 돼요</span>
      <span class="faq-badge bridge">브릿지 이벤트</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p>웹 SDK는 플로팅 플레이어의 확대 버튼을 누르면 방송을 모달로 크게 엽니다(<code>floating.type</code>이 <code>'scroll'</code>이면 컨테이너로 스크롤). 전역 콜백 함수는 필요하지 않습니다. <code>floatingFullscreenClick</code>을 등록했다면 기본 동작이 실행되지 않으므로, 처리 함수 안에서 위치를 바꾸세요.</p>
      <div class="faq-code"><pre>SauceLive.<span class="fn">Player</span>(<span class="s">'on'</span>, <span class="s">'floatingFullscreenClick'</span>, () => {
  SauceLive.<span class="fn">Player</span>(<span class="s">'setPosition'</span>, <span class="s">'modal'</span>)
})</pre></div>
      <div class="faq-links">
        <a href="/docs/saucelive-player-web-library-floating" class="faq-link-chip">🪄 플로팅 플레이어 가이드 →</a>
      </div>
    </div>
  </div>
</div>

<!-- ══ 일반 ══ -->
<div class="faq-group" data-group="general">
  <div class="faq-group-title general">💡 일반</div>

  <div class="faq-item" data-category="general">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">방송이 종료된 후 VOD로 다시 볼 수 있나요?</span>
      <span class="faq-badge general">일반</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p>네. 소스라이브는 방송 종료 후 자동으로 VOD를 제공합니다. 동일한 <code>broadcastId</code>를 <code>init</code> 옵션이나 <code>open</code> 명령에 넣으면 녹화된 영상이 재생됩니다. VOD 제공 여부는 어드민에서 방송별로 설정할 수 있습니다.</p>
    </div>
  </div>

  <div class="faq-item" data-category="general">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">iOS/Android WebView에서 플로팅 기능을 사용하려면 별도 설정이 필요한가요?</span>
      <span class="faq-badge general">일반</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p>네. 네이티브 앱의 WebView에서 플로팅 기능을 사용하려면 각 플랫폼별 사전 설정이 필요합니다.</p>
      <ul>
        <li><strong>iOS</strong> — <code>WKWebView</code>에서 <code>allowsInlineMediaPlayback = true</code> 설정 필요</li>
        <li><strong>Android</strong> — <code>WebSettings</code>에서 <code>javaScriptEnabled</code>, <code>mediaPlaybackRequiresUserGesture</code> 등 설정 필요</li>
      </ul>
      <div class="faq-links">
        <a href="/docs/saucelive-player-web-library-floating" class="faq-link-chip">🪄 플로팅 플레이어 가이드 →</a>
      </div>
    </div>
  </div>

  <div class="faq-item" data-category="general">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">모바일에서 전체 화면 전환이 되지 않아요</span>
      <span class="faq-badge general">일반</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p>iframe으로 연동한 경우 <code>allow</code> 속성에 <code>fullscreen</code>이 포함되어 있는지 확인하세요. 라이브러리 방식에서는 <code>setPosition</code> 명령에 <code>'fullscreen'</code>을 넘기면 전체 화면으로 전환됩니다.</p>
      <div class="faq-code"><pre><span class="c">&lt;!-- iframe 방식: allow 속성 확인 --&gt;</span>
<span class="t">&lt;iframe</span> <span class="k">allow</span>=<span class="s">"autoplay; fullscreen; picture-in-picture"</span> ...<span class="t">&gt;&lt;/iframe&gt;</span>

<span class="c">// 라이브러리 방식</span>
SauceLive.<span class="fn">Player</span>(<span class="s">'setPosition'</span>, <span class="s">'fullscreen'</span>)</pre></div>
      <div class="faq-links">
        <a href="/docs/saucelive-player-web-advanced-iframe" class="faq-link-chip">📋 iframe 연동 가이드 →</a>
      </div>
    </div>
  </div>
</div>

<!-- 문의 배너 -->
<div class="contact-banner">
  <div class="contact-text">
    <h3>여전히 해결이 안 되셨나요?</h3>
    <p>위 FAQ에서 해결하지 못한 문제는 고객성공팀으로 문의하세요.<br>문의 시 오류 메시지, 사용 환경, 재현 단계를 함께 전달해 주세요.</p>
  </div>
  <div class="contact-btns">
    <a href="mailto:csm@mobidoo.co.kr" class="contact-btn primary" target="_blank" rel="noopener noreferrer">📧 이메일 문의</a>
    <a href="https://pf.kakao.com/_CKxeSG" class="contact-btn secondary" target="_blank" rel="noopener noreferrer">💬 카카오 채널</a>
  </div>
</div>

<!-- 다음 페이지 -->
<a href="/docs/saucelive-player-web-advanced-release-notes" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">📝 릴리즈 노트 — 버전별 변경 이력</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
