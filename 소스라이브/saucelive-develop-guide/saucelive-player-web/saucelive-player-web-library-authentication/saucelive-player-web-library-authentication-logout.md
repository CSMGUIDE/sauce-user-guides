---
title: 로그아웃 처리
excerpt: '자사몰에서 로그아웃했을 때 플레이어에 남은 회원 토큰을 폐기하고 게스트로 진입시키는 방법입니다. 연동 방식에 맞게 `logOut` 명령이나 예약값 `guest` 를 전달합니다.'
icon: 🚪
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
<title>로그아웃 처리 — 소스라이브 플레이어</title>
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
  gap: 10px 0; margin: 16px 0;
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

/* ── 파라미터 테이블 ── */
.table-scroll {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  margin-bottom: 16px;
}
/* 첫 열이 한글 라벨이고 나머지가 문장인 표. 파라미터 표(.param-table)와 달리
   monospace·nowrap 을 쓰지 않는다 — 한글에 mono 를 씌우면 자간이 벌어지고,
   nowrap 은 문장 셀을 한 줄로 뻗어 표를 가로로 밀어낸다. */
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
.info-table td:first-child {
  color: var(--text-dark); font-weight: 700; white-space: nowrap;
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
.env-panel .note, .env-panel .note-info, .env-panel .note-warn, .env-panel .note-limit { margin-top: 12px; margin-bottom: 0; }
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
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 10분</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: <a class="sl-link" href="/docs/saucelive-player-web-library-authentication">사용자 인증</a> 연동 완료</div>
</div>

<!-- 왜 필요한가 -->
<div class="section" id="sl-why">
  <div class="section-title">로그아웃 처리가 필요한 이유</div>
  <p class="section-sub">URL · 브릿지 방식으로 띄운 플레이어는 인증에 성공한 회원 토큰을 <strong>플레이어 도메인의 쿠키</strong>에 저장합니다.<br>
  자사몰과 도메인이 다르므로, 자사몰에서 로그아웃해도 이 쿠키는 남아 있습니다.</p>

  <div class="flow-visual">
    <div class="fv-step">자사몰 로그아웃</div>
    <div class="fv-arrow">→</div>
    <div class="fv-step">토큰 없이 재진입</div>
    <div class="fv-arrow">→</div>
    <div class="fv-step trigger">이전 회원으로 진입</div>
  </div>

  <p class="section-sub">라이브러리 방식은 쿠키에 남기지 않지만, 실행 중인 플레이어는 <code>logOut</code> 을 호출해야 게스트가 됩니다.</p>

  <div class="note-warn">
    ⚠️ <span><strong>빈 값은 로그아웃이 아닙니다.</strong> URL의 <code>accessToken</code> 을 비워 두면 플레이어가 이를 토큰으로 해석하지 못해 <strong>저장된 쿠키를 그대로 사용</strong>합니다. 로그아웃에는 예약값 <code>guest</code> 를 사용합니다.</span>
  </div>
</div>

<div class="divider"></div>

<!-- 연동 방식별 호출 -->
<div class="section" id="sl-how">
  <div class="section-title">연동 방식별 호출</div>
  <p class="section-sub">사용 중인 연동 방식의 것 하나만 적용하세요.</p>

  <div class="table-scroll">
    <table class="info-table">
      <thead><tr><th>연동 방식</th><th>호출</th><th>적용 시점</th></tr></thead>
      <tbody>
        <tr>
          <td>라이브러리<br>(실행 중인 플레이어)</td>
          <td><code>logOut</code> 명령</td>
          <td>몰 로그아웃 직후</td>
        </tr>
        <tr>
          <td>라이브러리<br>(새로 연 페이지)</td>
          <td><code>auth</code> 생략</td>
          <td><code>init</code> 시</td>
        </tr>
        <tr>
          <td>URL</td>
          <td><code>?accessToken=guest</code></td>
          <td>플레이어 URL 생성 시</td>
        </tr>
        <tr>
          <td>브릿지<br>(iframe · 앱 웹뷰)</td>
          <td><code>sauceflexEnterAsGuest</code></td>
          <td><code>sauceflexEnter</code> 수신 직후</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="code-block">
    <div class="code-header"><span class="code-lang">JavaScript — 라이브러리 방식</span>
      <button class="copy-btn" onclick="(function(b){var c=b.parentElement.parentElement.querySelector('pre');if(!c)return;var t=c.innerText;var d=function(){b.textContent='복사됨 ✓';setTimeout(function(){b.textContent='복사'},2000)};if(navigator.clipboard){navigator.clipboard.writeText(t).then(d,function(){})}else{var a=document.createElement('textarea');a.value=t;document.body.appendChild(a);a.select();document.execCommand('copy');document.body.removeChild(a);d()}})(this)">복사</button>
    </div>
<pre><span class="c">// 로그아웃 뒤 연 페이지: 회원 토큰이 없으면 init 에 auth 를 넣지 않습니다</span>
<span class="k">const</span> memberToken = window.MALL_MEMBER_TOKEN ?? <span class="k">null</span>;  <span class="c">// 몰 서버가 페이지에 넣은 회원 JWT. 로그아웃 상태면 null</span>

SauceLive.<span class="fn">Player</span>(<span class="s">'init'</span>, {
  <span class="k">partnerId</span>: <span class="s">'파트너 ID'</span>,
  ...(memberToken ? { <span class="k">auth</span>: { <span class="k">token</span>: memberToken } } : {}),
});

<span class="c">// 플레이어를 이미 띄운 페이지: 몰의 로그아웃 처리를 마친 뒤 호출합니다</span>
SauceLive.<span class="fn">Player</span>(<span class="s">'logOut'</span>);</pre>
  </div>

  <div class="note-info">
    📘 <span><strong>간편 인증</strong>(<code>auth.member</code>)도 같은 방법으로 로그아웃합니다.</span>
  </div>

  <div class="code-block">
    <div class="code-header"><span class="code-lang">URL 방식</span>
      <button class="copy-btn" onclick="(function(b){var c=b.parentElement.parentElement.querySelector('pre');if(!c)return;var t=c.innerText;var d=function(){b.textContent='복사됨 ✓';setTimeout(function(){b.textContent='복사'},2000)};if(navigator.clipboard){navigator.clipboard.writeText(t).then(d,function(){})}else{var a=document.createElement('textarea');a.value=t;document.body.appendChild(a);a.select();document.execCommand('copy');document.body.removeChild(a);d()}})(this)">복사</button>
    </div>
<pre><span class="c">// 로그인 상태 — 서버에서 발급한 JWT 전달</span>
https://player.sauceflex.com/broadcast/<span class="v">{라이브 ID}</span>?accessToken=<span class="v">{JWT}</span>

<span class="c">// 로그아웃 상태 — 예약값 전달</span>
https://player.sauceflex.com/broadcast/<span class="v">{라이브 ID}</span>?accessToken=<span class="s">guest</span></pre>
  </div>
</div>

<div class="divider"></div>

<!-- 브릿지 방식 -->
<div class="section" id="sl-bridge">
  <div class="section-title">브릿지로 전송하기</div>
  <p class="section-sub">플레이어를 <code>iframe</code> 이나 앱 웹뷰로 띄워 URL·라이브러리 호출을 제어할 수 없을 때 사용합니다.<br>
  <code>sauceflexEnterAsGuest</code> 는 자사몰·앱이 <strong>플레이어로 보내는</strong> 이벤트입니다.</p>

  <div class="note-warn">
    ⚠️ <span><strong>전송 시점은 <code>sauceflexEnter</code> 수신 직후</strong>입니다. 플레이어는 <code>sauceflexEnter</code> 를 보낸 뒤 세션 처리를 시작하므로, 그 사이에 전송해야 반영됩니다.</span>
  </div>

  <div class="env-tab-nav" style="margin-top:16px;">
    <label class="env-tab-label is-active" for="genv-web" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">웹 (iframe)</label>
    <label class="env-tab-label" for="genv-aos" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">Android</label>
    <label class="env-tab-label" for="genv-ios" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">iOS</label>
  </div>

  <div class="env-panel" id="gpanel-web" style="display:block;">
    <div class="code-block">
      <div class="code-header"><span class="code-lang">JavaScript</span>
        <button class="copy-btn" onclick="(function(b){var c=b.parentElement.parentElement.querySelector('pre');if(!c)return;var t=c.innerText;var d=function(){b.textContent='복사됨 ✓';setTimeout(function(){b.textContent='복사'},2000)};if(navigator.clipboard){navigator.clipboard.writeText(t).then(d,function(){})}else{var a=document.createElement('textarea');a.value=t;document.body.appendChild(a);a.select();document.execCommand('copy');document.body.removeChild(a);d()}})(this)">복사</button>
      </div>
<pre><span class="k">const</span> iframe = document.<span class="fn">getElementById</span>(<span class="s">'sauce-player'</span>);

window.<span class="fn">addEventListener</span>(<span class="s">'message'</span>, (e) =&gt; {
  <span class="k">if</span> (<span class="k">typeof</span> e.data !== <span class="s">'string'</span>) <span class="k">return</span>;

  <span class="k">const</span> { key } = JSON.<span class="fn">parse</span>(e.data);
  <span class="k">if</span> (key !== <span class="s">'sauceflexEnter'</span>) <span class="k">return</span>;
  <span class="k">if</span> (isLoggedIn) <span class="k">return</span>;  <span class="c">// 로그인 상태이면 보내지 않습니다</span>

  iframe.contentWindow.<span class="fn">postMessage</span>(
    JSON.<span class="fn">stringify</span>({ <span class="v">key</span>: <span class="s">'sauceflexEnterAsGuest'</span> }),
    <span class="s">'*'</span>
  );
});</pre>
    </div>
  </div>

  <div class="env-panel" id="gpanel-aos">
    <div class="code-block">
      <div class="code-header"><span class="code-lang">Kotlin — SauceflexBridge.kt</span>
        <button class="copy-btn" onclick="(function(b){var c=b.parentElement.parentElement.querySelector('pre');if(!c)return;var t=c.innerText;var d=function(){b.textContent='복사됨 ✓';setTimeout(function(){b.textContent='복사'},2000)};if(navigator.clipboard){navigator.clipboard.writeText(t).then(d,function(){})}else{var a=document.createElement('textarea');a.value=t;document.body.appendChild(a);a.select();document.execCommand('copy');document.body.removeChild(a);d()}})(this)">복사</button>
      </div>
<pre><span class="p">@</span><span class="fn">JavascriptInterface</span>
<span class="k">fun</span> <span class="fn">sauceflexEnter</span>() {
    <span class="k">if</span> (isLoggedIn) <span class="k">return</span>  <span class="c">// 로그인 상태이면 보내지 않습니다</span>

    activity?.<span class="fn">runOnUiThread</span> {
        webView.<span class="fn">evaluateJavascript</span>(
            <span class="s">"window.postMessage(JSON.stringify({ key: 'sauceflexEnterAsGuest' }), '*')"</span>,
            <span class="k">null</span>
        )
    }
}</pre>
    </div>
  </div>

  <div class="env-panel" id="gpanel-ios">
    <div class="code-block">
      <div class="code-header"><span class="code-lang">Swift — WKScriptMessageHandler</span>
        <button class="copy-btn" onclick="(function(b){var c=b.parentElement.parentElement.querySelector('pre');if(!c)return;var t=c.innerText;var d=function(){b.textContent='복사됨 ✓';setTimeout(function(){b.textContent='복사'},2000)};if(navigator.clipboard){navigator.clipboard.writeText(t).then(d,function(){})}else{var a=document.createElement('textarea');a.value=t;document.body.appendChild(a);a.select();document.execCommand('copy');document.body.removeChild(a);d()}})(this)">복사</button>
      </div>
<pre><span class="k">case</span> <span class="s">"sauceflexEnter"</span>:
    <span class="k">guard</span> !isLoggedIn <span class="k">else</span> { <span class="k">break</span> }  <span class="c">// 로그인 상태이면 보내지 않습니다</span>

    webView.<span class="fn">evaluateJavaScript</span>(
        <span class="s">"window.postMessage(JSON.stringify({ key: 'sauceflexEnterAsGuest' }), '*')"</span>
    )</pre>
    </div>
  </div>

  <div class="note-info">
    📘 <span>이벤트 이름과 값은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-payload#sl-webview-names">브릿지 이벤트 레퍼런스 — 앱 웹뷰 이름</a>에서 확인하세요.</span>
  </div>
</div>

<div class="divider"></div>

<!-- 동작과 제약 -->
<div class="section" id="sl-behavior">
  <div class="section-title">동작과 제약</div>

  <div class="table-scroll">
    <table class="info-table">
      <thead><tr><th>항목</th><th>동작</th></tr></thead>
      <tbody>
        <tr>
          <td>회원 토큰</td>
          <td>저장된 회원 토큰을 폐기하고 게스트로 진입합니다.</td>
        </tr>
        <tr>
          <td>게스트 식별자</td>
          <td>이전에 사용하던 게스트 식별자는 유지됩니다.<br>회원 정보만 지워지므로, 이전 게스트 닉네임이 그대로 표시될 수 있습니다.</td>
        </tr>
        <tr>
          <td>적용 범위</td>
          <td>URL · 브릿지는 플레이어 <strong>진입 시점에 한 번</strong> 적용됩니다.<br>
          라이브러리의 <code>logOut</code> 은 실행 중인 플레이어에 바로 적용됩니다.</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="note-limit">
    ❗ <span>세션 처리가 끝난 뒤 도착한 <code>sauceflexEnterAsGuest</code> 는 무시됩니다. URL · 브릿지에서 시청 중 로그아웃을 반영하려면 <strong>플레이어를 다시 띄우세요.</strong></span>
  </div>
</div>

<!-- 다음 페이지 -->
<a href="/docs/saucelive-player-web-library-floating" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🪄 플로팅 플레이어 — 페이지를 이동해도 계속 시청하게 하기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
