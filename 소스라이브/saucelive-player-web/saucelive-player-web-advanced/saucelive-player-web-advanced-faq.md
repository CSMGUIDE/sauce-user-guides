---
title: 자주 묻는 질문 (FAQ)
excerpt: '소스라이브 플레이어 연동 중 자주 묻는 질문과 답변을 카테고리별로 모았습니다. 질문을 클릭하면 답변이 펼쳐집니다.'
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
  <div class="filter-tab active" onclick="(function(b){var d=document;var c='all';d.querySelectorAll('.filter-tab').forEach(function(t){t.classList.remove('active')});b.classList.add('active');d.querySelectorAll('.faq-group').forEach(function(g){g.style.display=(c==='all'||g.dataset.group===c)?'':'none'});d.querySelectorAll('.faq-item').forEach(function(i){i.style.display=(c==='all'||i.dataset.category===c)?'':'none'})})(this)">전체 <span class="count">17</span></div>
  <div class="filter-tab" onclick="(function(b){var d=document;var c='install';d.querySelectorAll('.filter-tab').forEach(function(t){t.classList.remove('active')});b.classList.add('active');d.querySelectorAll('.faq-group').forEach(function(g){g.style.display=(c==='all'||g.dataset.group===c)?'':'none'});d.querySelectorAll('.faq-item').forEach(function(i){i.style.display=(c==='all'||i.dataset.category===c)?'':'none'})})(this)">🔧 설치 및 설정 <span class="count">5</span></div>
  <div class="filter-tab" onclick="(function(b){var d=document;var c='auth';d.querySelectorAll('.filter-tab').forEach(function(t){t.classList.remove('active')});b.classList.add('active');d.querySelectorAll('.faq-group').forEach(function(g){g.style.display=(c==='all'||g.dataset.group===c)?'':'none'});d.querySelectorAll('.faq-item').forEach(function(i){i.style.display=(c==='all'||i.dataset.category===c)?'':'none'})})(this)">🔐 인증 <span class="count">5</span></div>
  <div class="filter-tab" onclick="(function(b){var d=document;var c='bridge';d.querySelectorAll('.filter-tab').forEach(function(t){t.classList.remove('active')});b.classList.add('active');d.querySelectorAll('.faq-group').forEach(function(g){g.style.display=(c==='all'||g.dataset.group===c)?'':'none'});d.querySelectorAll('.faq-item').forEach(function(i){i.style.display=(c==='all'||i.dataset.category===c)?'':'none'})})(this)">🔗 브릿지 이벤트 <span class="count">4</span></div>
  <div class="filter-tab" onclick="(function(b){var d=document;var c='general';d.querySelectorAll('.filter-tab').forEach(function(t){t.classList.remove('active')});b.classList.add('active');d.querySelectorAll('.faq-group').forEach(function(g){g.style.display=(c==='all'||g.dataset.group===c)?'':'none'});d.querySelectorAll('.faq-item').forEach(function(i){i.style.display=(c==='all'||i.dataset.category===c)?'':'none'})})(this)">💡 일반 <span class="count">3</span></div>
</div>

<!-- ══ 설치 및 설정 ══ -->
<div class="faq-group" data-group="install">
  <div class="faq-group-title install">🔧 설치 및 설정</div>

  <div class="faq-item" data-category="install">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text">스크립트는 <code>&lt;head&gt;</code>와 <code>&lt;body&gt;</code> 중 어디에 넣어야 하나요?</span>
      <span class="faq-badge install">설치</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p>둘 다 가능합니다. <strong><code>&lt;head&gt;</code>에 넣으면 페이지 로드 시점에 라이브러리가 미리 준비</strong>되어 더 안정적입니다. <code>&lt;body&gt;</code> 하단에 넣어도 동작하지만, 스크립트 실행 전에 <code>SauceLiveLib</code>을 호출하면 오류가 발생할 수 있습니다.</p>
      <div class="faq-code"><pre><span class="c">&lt;!-- 권장: head에 삽입 --&gt;</span>
<span class="t">&lt;head&gt;</span>
  <span class="t">&lt;script</span> <span class="k">src</span>=<span class="s">"https://player.sauceflex.com/static/js/SauceLiveLib.js"</span><span class="t">&gt;&lt;/script&gt;</span>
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
      <p><strong>소스라이브 어드민 → 라이브 편성 → 해당 라이브의 송출 정보</strong>에서 확인할 수 있습니다. 테스트 라이브는 stage 환경에서 생성하고, <code>env: 'stage'</code> 옵션을 함께 전달하세요.</p>
      <div class="faq-code"><pre>window.SauceLiveLib.<span class="fn">setInit</span>({
  <span class="k">broadcastId</span>: <span class="s">'라이브ID를 입력해주세요'</span>,
  <span class="k">env</span>: <span class="s">'stage'</span>  <span class="c">// 테스트 환경에서만 사용</span>
})</pre></div>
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
        <li><strong>라이브러리 방식</strong> — 플로팅 기능, 브릿지 이벤트 제어, 사용자 인증 등 고급 기능이 필요할 때. 스크립트 한 줄 삽입 후 JS로 제어합니다.</li>
        <li><strong>URL 방식</strong> — 설치 없이 라이브 URL만으로 빠르게 연동할 때. 단, 고급 기능 사용 불가.</li>
      </ul>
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
      <p><code>id="sauce_live"</code>인 컨테이너 요소에 CSS로 직접 지정합니다. 플레이어는 컨테이너 크기에 맞게 자동으로 채워집니다. 전체 화면으로 사용하려면 <code>width: 100%; height: 100vh;</code>를 적용하세요.</p>
      <div class="faq-code"><pre><span class="c">/* CSS */</span>
<span class="k">#sauce_live</span> {
  width: <span class="v">100%</span>;
  height: <span class="v">100vh</span>;
  position: <span class="v">fixed</span>;
  top: <span class="v">0</span>; left: <span class="v">0</span>;
  z-index: <span class="v">9999</span>;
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
      <p>SPA 환경에서는 페이지 전환 시 컨테이너 DOM이 사라질 수 있어 플레이어가 비정상 종료될 수 있습니다. 다음 사항을 확인하세요.</p>
      <ul>
        <li>컴포넌트 마운트 이후(<code>useEffect</code>, <code>mounted</code>)에 <code>load()</code>를 호출하세요.</li>
        <li>컴포넌트 언마운트 시 컨테이너를 DOM에서 제거하기 전 플레이어를 정리하세요.</li>
        <li>브릿지 이벤트 <code>message</code> 리스너는 컴포넌트 언마운트 시 <code>removeEventListener</code>로 반드시 해제하세요.</li>
      </ul>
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
      <p>플레이어는 인증에 성공한 회원 토큰을 <strong>플레이어 도메인의 쿠키</strong>에 저장합니다. 자사몰과 도메인이 다르므로 자사몰에서 로그아웃해도 이 쿠키는 남고, 토큰 없이 다시 진입하면 남아 있는 쿠키가 사용됩니다.</p>
      <p>로그아웃 시 예약값 <code>guest</code> 를 전달하면 저장된 회원 토큰을 폐기합니다.</p>
      <ul>
        <li><strong>라이브러리 방식</strong> — <code>setMemberToken('guest')</code></li>
        <li><strong>URL 방식</strong> — <code>?accessToken=guest</code></li>
        <li><strong>브릿지</strong> — <code>sauceflexEnterAsGuest</code></li>
      </ul>
      <p><code>setMemberToken(' ')</code> 처럼 빈 값을 전달하면 플레이어가 토큰으로 해석하지 못해 저장된 쿠키를 그대로 사용합니다.</p>
      <div class="faq-links">
        <a href="/docs/saucelive-player-web-library-authentication-logout" class="faq-link-chip">🚪 로그아웃 처리 →</a>
      </div>
    </div>
  </div>

  <div class="faq-item" data-category="auth">
    <div class="faq-q" onclick="(function(q){var i=q.closest('.faq-item');var b=i.querySelector('.faq-body');var o=!b.hidden;i.classList.toggle('open',!o);b.hidden=o})(this)">
      <span class="faq-q-text"><code>setMemberObject</code>와 <code>setMemberToken</code>의 차이는 무엇인가요?</span>
      <span class="faq-badge auth">인증</span>
      <span class="faq-chevron">▾</span>
    </div>
    <div class="faq-body" hidden>
      <p>두 함수 모두 사용자 정보를 플레이어에 전달하지만 보안 수준이 다릅니다.</p>
      <ul>
        <li><strong>setMemberObject</strong> — 사용자 정보를 JS 객체로 직접 전달. 빠르고 간편하지만 클라이언트 측 위변조 가능성이 있습니다.</li>
        <li><strong>setMemberToken</strong> — 서버에서 RS256 개인키로 서명한 JWT를 전달. 위변조 방지가 적용된 <strong>권장 방식</strong>입니다.</li>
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
window.SauceLiveLib.<span class="fn">setMemberToken</span>(token)</pre></div>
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
        <li><code>setInit()</code> 호출 이후에 <code>setMemberToken()</code>을 호출했나요?</li>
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
      <p>네. 인증 없이 시청 가능합니다. <code>setMemberObject()</code>나 <code>setMemberToken()</code>을 호출하지 않으면 자동으로 로그인 하지 않은 상태로 동작합니다. 단, 채팅·쿠폰 등 로그인이 필요한 기능은 사용할 수 없습니다.</p>
      <div class="faq-code"><pre><span class="c">// 게스트 모드 — 인증 함수 없이 바로 load()</span>
window.SauceLiveLib.<span class="fn">setInit</span>({ <span class="k">broadcastId</span>: <span class="s">'라이브ID를 입력해주세요'</span> })
window.SauceLiveLib.<span class="fn">load</span>()</pre></div>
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
      <p>상품 클릭은 자사몰에서 <strong>브릿지 이벤트 리스너를 직접 구현</strong>해야 동작합니다. 소스라이브 플레이어는 이벤트를 전송할 뿐, 페이지 이동 등의 처리는 고객사 코드에서 수행합니다.</p>
      <div class="faq-code"><pre>window.<span class="fn">addEventListener</span>(<span class="s">'message'</span>, (e) => {
  <span class="k">if</span> (<span class="k">typeof</span> e.data !== <span class="s">'string'</span>) <span class="k">return</span>
  <span class="k">const</span> { key, params } = JSON.<span class="fn">parse</span>(e.data)
  <span class="k">if</span> (key === <span class="s">'sauceflexMoveProduct'</span>) {
    window.location.href = params.linkUrl
  }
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
        <li><strong>중첩 iframe 구조</strong> — 플레이어가 다른 iframe 내부에 삽입된 경우 이벤트가 누락될 수 있습니다. 최상위 페이지에서 직접 삽입하세요.</li>
        <li><strong>리스너 등록 위치</strong> — <code>load()</code> 호출 이전에 리스너를 등록했는지 확인하세요.</li>
        <li><strong>메시지 검증 조건</strong> — <code>typeof e.data === 'string'</code> 조건이 잘못 설정된 경우 모든 메시지를 걸러낼 수 있습니다.</li>
      </ul>
      <div class="faq-links">
        <a href="/docs/saucelive-player-web-advanced-iframe" class="faq-link-chip">📋 iframe 연동 가이드 →</a>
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
        <li><code>link</code> / <code>newWindow</code> — 브릿지 이벤트에서 <code>sauceflexMoveCoupon</code> case를 구현해야 합니다.</li>
        <li><code>download</code> / <code>custom</code> — 브릿지 이벤트가 없으면 동작하지 않습니다. 반드시 구현이 필요합니다.</li>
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
      <p>플로팅 모드에서 전체 화면 전환은 브릿지 이벤트 콜백 함수를 통해 처리합니다. 전역에 아래 두 함수를 정의하지 않으면 동작하지 않습니다.</p>
      <div class="faq-code"><pre><span class="c">// 플로팅 → 전체 화면 전환</span>
window.<span class="fn">sauceflexFloatingModeFullscreen</span> = () => {
  document.getElementById(<span class="s">'sauce_live'</span>).style.display = <span class="s">'block'</span>
}
<span class="c">// 전체 화면 → 플로팅 축소</span>
window.<span class="fn">sauceflexFloatingModeExit</span> = () => {
  document.getElementById(<span class="s">'sauce_live'</span>).style.display = <span class="s">'none'</span>
}</pre></div>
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
      <p>네. 소스라이브는 방송 종료 후 자동으로 VOD를 제공합니다. 동일한 <code>broadcastId</code>로 접속하면 녹화된 영상이 재생됩니다. VOD 제공 여부는 어드민에서 방송별로 설정할 수 있습니다.</p>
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
      <p>iframe으로 연동한 경우 <code>allow</code> 속성에 <code>fullscreen</code>이 포함되어 있는지 확인하세요. 라이브러리 방식에서는 컨테이너에 <code>position: fixed; width: 100%; height: 100%;</code>를 설정하면 전체 화면처럼 동작합니다.</p>
      <div class="faq-code"><pre><span class="c">&lt;!-- iframe 방식: allow 속성 확인 --&gt;</span>
<span class="t">&lt;iframe</span> <span class="k">allow</span>=<span class="s">"autoplay; fullscreen; picture-in-picture"</span> ...<span class="t">&gt;&lt;/iframe&gt;</span></pre></div>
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
    <p>위 FAQ에서 해결하지 못한 문제는 고객성공팀으로 문의해 주세요.<br>문의 시 오류 메시지, 사용 환경, 재현 단계를 함께 전달해 주세요.</p>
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
