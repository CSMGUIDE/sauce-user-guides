---
title: 로그인 연동
icon: 👤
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
<title>로그인 연동 — 소스라이브 플레이어</title>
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

/* ── 인트로 ── */
.intro {
  padding: 0 0 28px;
  border-bottom: 1px solid var(--border);
  margin-bottom: 36px;
}
.intro-eyebrow {
  font-size: 11px; font-weight: 700; letter-spacing: .8px;
  text-transform: uppercase; color: var(--brand); margin-bottom: 10px;
}
.intro h1 { font-size: 1.75rem; font-weight: 800; line-height: 1.25; margin-bottom: 10px; }
.intro p  { font-size: 1.05rem; color: #3d4a60; max-width: 560px; line-height: 1.7; }

.intro-meta {
  display: flex; gap: 8px; flex-wrap: wrap;
  margin-top: 14px;
}
.meta-chip {
  display: inline-flex; align-items: center; gap: 5px;
  font-size: .75rem; font-weight: 600;
  background: var(--bg); border: 1px solid var(--border);
  border-radius: 20px; padding: 4px 10px; color: var(--text-mid);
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
  content: '';
  display: inline-block;
  width: 3px; height: 18px;
  background: var(--brand);
  border-radius: 2px; flex-shrink: 0;
}
.section-sub {
  font-size: .92rem; color: var(--text-mid);
  margin-bottom: 16px; line-height: 1.7;
  padding-left: 11px;
}

/* ── 코드 블록 ── */
.code-block {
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
  padding: 18px 20px;
  overflow-x: auto;
  font-family: 'SF Mono', 'Fira Code', 'Cascadia Code', monospace;
  font-size: .84rem; line-height: 1.75;
  color: var(--code-text);
}
.c  { color: var(--code-comment); font-style: italic; }
.s  { color: var(--code-string); }
.k  { color: var(--code-key); }
.v  { color: var(--code-val); }
.fn { color: #fde68a; }
.p  { color: #94a3b8; }

/* ── 동작 흐름 시각화 ── */
.flow-visual {
  display: flex; align-items: center; flex-wrap: wrap;
  gap: 0; margin: 16px 0;
}
.fv-step {
  display: flex; align-items: center; gap: 8px;
  background: var(--bg);
  border: 1.5px solid var(--border);
  border-radius: 8px; padding: 8px 14px;
  font-size: .84rem; font-weight: 600; color: var(--text-dark);
}
.fv-step.trigger {
  border-color: var(--brand);
  background: var(--brand-light);
  color: var(--brand);
}
.fv-step.dev {
  border-color: var(--dev);
  background: var(--dev-light);
  color: var(--dev);
}
.fv-step span { font-size: 15px; }
.fv-arrow { font-size: 16px; color: var(--text-light); margin: 0 6px; }


/* ── 콜아웃 ── */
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

.note-green {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--green-light);
  border: 1px solid rgba(16,185,129,.2);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-green strong { color: var(--green); }

/* ── 파라미터 테이블 ── */
.table-scroll {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  margin-bottom: 16px;
}
.param-table {
  width: 100%; border-collapse: collapse;
  border: 1.5px solid var(--border);
  border-radius: 10px; overflow: hidden;
  font-size: .88rem; margin-bottom: 0;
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
  padding: 11px 14px;
  border-bottom: 1px solid var(--border);
  color: var(--text-mid); vertical-align: top; line-height: 1.6;
}
.param-table tr:last-child td { border-bottom: none; }
.param-table td:first-child {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .82rem; color: var(--brand); font-weight: 600;
  white-space: nowrap;
}
.param-table td:nth-child(2) {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .8rem; color: var(--dev); white-space: nowrap;
}

/* ── nav-next ── */
.nav-next {
  display: flex; align-items: center; justify-content: space-between; gap: 16px;
  padding: 16px 20px;
  border-radius: 10px;
  border: 1.5px solid var(--border);
  background: var(--surface);
  margin-top: 48px;
  transition: border-color .18s, box-shadow .18s;
}
.nav-next:hover { border-color: var(--brand); box-shadow: 0 4px 18px rgba(255,95,0,.08); }
.nav-next-label { font-size: .82rem; color: var(--text-light); margin-bottom: 3px; }
.nav-next-title { font-size: 1rem; font-weight: 800; color: var(--text-dark); }
.nav-next-arrow { font-size: 20px; color: var(--brand); flex-shrink: 0; }

/* ── 플레이어 모달 재현 ── */
.player-modal-wrap {
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0,0,0,.45);
  border-radius: 12px;
  padding: 40px 24px;
  margin: 16px 0;
  backdrop-filter: blur(2px);
}
.player-modal {
  background: #fff;
  border-radius: 14px;
  width: 260px;
  overflow: hidden;
  box-shadow: 0 8px 32px rgba(0,0,0,.22);
}
.player-modal-title {
  padding: 24px 20px 20px;
  text-align: center;
  font-size: 1rem;
  font-weight: 700;
  color: #1a2332;
  line-height: 1.4;
}
.player-modal-divider {
  height: 1px;
  background: #e5e5ea;
}
.player-modal-actions {
  display: flex;
}
.player-modal-btn {
  flex: 1;
  padding: 14px 8px;
  text-align: center;
  font-size: .93rem;
  font-weight: 500;
  cursor: default;
}
.player-modal-btn.cancel {
  color: #3a3a3c;
  border-right: 1px solid #e5e5ea;
}
.player-modal-btn.confirm {
  color: var(--dev);
  font-weight: 700;
}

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
#lenv-web:checked ~ .env-tab-nav .env-tab-label[for="lenv-web"], #lenv-aos:checked ~ .env-tab-nav .env-tab-label[for="lenv-aos"], #lenv-ios:checked ~ .env-tab-nav .env-tab-label[for="lenv-ios"]{
  background: var(--surface); color: var(--brand);
  border-bottom: 2px solid var(--brand);
}
#lenv-web:checked ~ #lpanel-web, #lenv-aos:checked ~ #lpanel-aos, #lenv-ios:checked ~ #lpanel-ios{ display: block; }
@media (max-width: 640px) {
  .env-tab-label { font-size: .75rem; padding: 9px 8px; }
}
@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
  .flow-visual { flex-direction: column; align-items: flex-start; gap: 4px; }
  .fv-arrow { transform: rotate(90deg); margin: 2px 0; margin-left: 60px; }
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
[data-color-mode="dark"] .sl-wrap .intro p{ color:#c4d2e0; }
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
  [data-color-mode="system"] .sl-wrap .intro p{ color:#c4d2e0; }
}
</style>
</head>
<body>
<div class="sl-wrap">
<!-- 인트로 -->
<div class="intro">
  <p>게스트가 채팅·쿠폰 등 로그인이 필요한 기능에 접근할 때, 플레이어가 전송하는 <code>sauceflexMoveLogin</code> 이벤트를 수신하여 자사몰의 로그인 흐름으로 연결합니다.</p>
  <div class="intro-meta">
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 15분</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: <a href="/docs/saucelive-player-web-bridge" style="color:var(--brand);font-weight:700;" target="_blank" rel="noopener noreferrer">브릿지 이벤트 연동</a> 완료</div>
  </div>
</div>

<!-- 언제 발생하는가 -->
<div class="section">
  <div class="section-title">언제 이벤트가 발생하나요?</div>
  <p class="section-sub">소스라이브 플레이어에서 아래 기능은 로그인한 회원만 사용할 수 있습니다. 게스트가 접근 시 로그인 유도 UI가 표시되고, <code>sauceflexMoveLogin</code> 이벤트가 자사몰로 전송됩니다.</p>

  <!-- 플레이어 모달 재현 -->
  <div class="player-modal-wrap">
    <div class="player-modal">
      <div class="player-modal-title">로그인 하시겠습니까?</div>
      <div class="player-modal-divider"></div>
      <div class="player-modal-actions">
        <div class="player-modal-btn cancel">취소</div>
        <div class="player-modal-btn confirm">로그인</div>
      </div>
    </div>
  </div>
  <p style="font-size:.8rem;color:var(--text-light);text-align:center;margin-top:-8px;margin-bottom:8px;">▲ 게스트가 로그인 필요 기능 클릭 시 표시되는 플레이어 UI</p>

  <p style="font-size:.88rem;color:var(--text-mid);line-height:1.7;padding-left:11px;margin-top:4px;">로그인이 필요한 기능: <strong style="color:var(--text-dark);">채팅 참여</strong>, <strong style="color:var(--text-dark);">쿠폰 다운로드</strong>, <strong style="color:var(--text-dark);">리워드 신청</strong> 등</p>
</div>

<!-- 동작 흐름 -->
<div class="section">
  <div class="section-title">동작 흐름</div>
  <p class="section-sub">이벤트 수신 후 자사몰의 로그인 페이지로 이동시키고, 로그인 완료 후 <code>returnUrl</code>을 통해 플레이어로 다시 돌아오게 합니다.</p>

  <div class="flow-visual">
    <div class="fv-step trigger"><span>🔐</span> 로그인 버튼 클릭</div>
    <div class="fv-arrow">→</div>
    <div class="fv-step"><span>📨</span> sauceflexMoveLogin 수신</div>
    <div class="fv-arrow">→</div>
    <div class="fv-step dev"><span>🔀</span> 로그인 페이지 이동</div>
    <div class="fv-arrow">→</div>
    <div class="fv-step dev"><span>✅</span> returnUrl로 복귀</div>
  </div>
</div>

<div class="divider"></div>

<!-- 구현 방법 -->
<div class="section">
  <div class="section-title">구현 방법</div>
  <p class="section-sub">실행 환경에 맞는 탭을 선택하세요. <code>sauceflexMoveLogin</code>은 params 없이 이벤트 수신 자체가 트리거입니다.</p>

  <input type="radio" name="login-env" id="lenv-web" checked hidden>
  <input type="radio" name="login-env" id="lenv-aos" hidden>
  <input type="radio" name="login-env" id="lenv-ios" hidden>
  <div class="env-tab-nav">
    <label for="lenv-web" class="env-tab-label is-active" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">웹 (JavaScript)</label>
    <label for="lenv-aos" class="env-tab-label" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">Android (Kotlin)</label>
    <label for="lenv-ios" class="env-tab-label" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">iOS (Swift)</label>
  </div>

  <div class="env-panel" id="lpanel-web" style="display:block;">
    <div class="code-block">
      <div class="code-header">
        <span class="code-lang">JavaScript — 리다이렉트 방식</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre>window.<span class="fn">addEventListener</span>(<span class="s">'message'</span>, (e) => {
  <span class="k">if</span> (<span class="k">typeof</span> e.data !== <span class="s">'string'</span>) <span class="k">return</span>
  <span class="k">const</span> { key } = JSON.<span class="fn">parse</span>(e.data)

  <span class="k">switch</span> (key) {
    <span class="k">case</span> <span class="s">'sauceflexMoveLogin'</span>: {
      <span class="c">// 현재 플레이어 URL을 returnUrl로 저장 후 로그인 페이지로 이동</span>
      <span class="k">const</span> returnUrl = window.location.href
      window.location.href = <span class="s">\`/signin?returnUrl=<span class="v">${returnUrl}</span>\`</span>
      <span class="k">break</span>
    }
  }
})</pre>
    </div>
    <div class="note-info">
      ⚡ <span><strong>returnUrl 활용:</strong> 로그인 완료 후 <code>returnUrl</code>에 담긴 플레이어 페이지로 리다이렉트하면 사용자가 라이브를 끊김 없이 이어서 시청할 수 있습니다.</span>
    </div>
  </div>

  <div class="env-panel" id="lpanel-aos">
    <div class="code-block">
      <div class="code-header">
        <span class="code-lang">Kotlin — @JavascriptInterface</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="c">// params 없는 이벤트 — 인자 없이 호출됨</span>
@JavascriptInterface
<span class="k">fun</span> <span class="fn">sauceflexMoveLogin</span>() {
    <span class="k">val</span> returnUrl = webView.url ?: <span class="s">""</span>
    activity?.<span class="fn">runOnUiThread</span> {
        <span class="c">// 로그인 액티비티로 이동, returnUrl 전달</span>
        <span class="k">val</span> intent = <span class="fn">Intent</span>(context, LoginActivity::<span class="k">class</span>.java)
        intent.<span class="fn">putExtra</span>(<span class="s">"returnUrl"</span>, returnUrl)
        context.<span class="fn">startActivity</span>(intent)
    }
}</pre>
    </div>
    <div class="note-info">
      💡 <span>params 없는 이벤트는 인자가 없는 메서드로 정의합니다. WebView의 현재 URL(<code>webView.url</code>)을 <code>returnUrl</code>로 활용하세요.</span>
    </div>
  </div>

  <div class="env-panel" id="lpanel-ios">
    <div class="code-block">
      <div class="code-header">
        <span class="code-lang">Swift — WKScriptMessageHandler</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="c">// 1. handler 등록 (WKWebView 설정 시)</span>
contentController.<span class="fn">add</span>(self, name: <span class="s">"sauceflexMoveLogin"</span>)

<span class="c">// 2. 이벤트 수신 — params 없음, message.body는 null</span>
<span class="k">func</span> <span class="fn">userContentController</span>(
    _ userContentController: WKUserContentController,
    didReceive message: WKScriptMessage
) {
    <span class="k">switch</span> message.name {
    <span class="k">case</span> <span class="s">"sauceflexMoveLogin"</span>:
        <span class="k">let</span> returnUrl = webView.url?.absoluteString ?? <span class="s">""</span>
        DispatchQueue.main.<span class="fn">async</span> {
            <span class="c">// 로그인 화면으로 이동, returnUrl 전달</span>
            <span class="k">let</span> loginVC = <span class="fn">LoginViewController</span>()
            loginVC.returnUrl = returnUrl
            self.navigationController?.<span class="fn">pushViewController</span>(loginVC, animated: <span class="k">true</span>)
        }
    <span class="k">default</span>: <span class="k">break</span>
    }
}</pre>
    </div>
    <div class="note-info">
      💡 <span>params 없는 이벤트는 <code>message.body</code>가 <code>null</code>입니다. <code>message.name</code>으로 이벤트를 구분하고, <code>webView.url</code>을 <code>returnUrl</code>로 활용하세요.</span>
    </div>
  </div>
</div>

<!-- 이벤트 데이터 -->
<div class="section">
  <div class="section-title">이벤트 데이터</div>
  <p class="section-sub"><code>sauceflexMoveLogin</code>는 별도의 데이터를 전송하지 않습니다. 이벤트 수신 자체가 트리거입니다.</p>

  <div class="table-scroll">
  <table class="param-table">
    <thead>
      <tr>
        <th>필드</th>
        <th>타입</th>
        <th>설명</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>key</td>
        <td>String</td>
        <td><code>"sauceflexMoveLogin"</code> 고정값</td>
      </tr>
      <tr>
        <td>params</td>
        <td>null</td>
        <td>전달되는 파라미터 없음 (Void)</td>
      </tr>
    </tbody>
  </table>
  </div>

  <div class="note">
    💡 <span>로그인 완료 후 회원 정보를 플레이어에 전달하는 방법은 연동 방식에 따라 다릅니다.<br><br>
    <strong>라이브러리 방식</strong> — <a href="/docs/saucelive-player-web-library-authentication" style="color:var(--brand);font-weight:600;" target="_blank" rel="noopener noreferrer">사용자 인증 가이드</a>를 참고하여 <code>setMemberObject()</code> 또는 <code>setMemberToken()</code>을 호출하세요.<br>
    <strong>URL 방식</strong> — 로그인 완료 후 <code>accessToken</code> 쿼리 파라미터를 포함한 플레이어 URL로 리다이렉트하세요. (<a href="/docs/saucelive-player-web-url" style="color:var(--brand);font-weight:600;" target="_blank" rel="noopener noreferrer">URL 연동 가이드</a> 참고)</span>
  </div>
</div>

<!-- 다음 단계 -->
<a href="/docs/saucelive-player-web-bridge-product-click" class="nav-next" target="_blank" rel="noopener noreferrer">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🛍️ 상품 클릭 연동 — 플레이어 상품 클릭 시 자사몰 이동 방식 설정하기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
