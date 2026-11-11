---
title: 3. 사용자 인증하기
excerpt: '`getInstance` 에 사용자 토큰을 넘기면 회원으로, 넘기지 않으면 게스트로 시청합니다. 토큰이 거부되어도 재생은 멈추지 않으므로 확인 방법을 함께 다룹니다.'
icon: 🔐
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
<title>3. 사용자 인증하기 — 소스라이브 플레이어 iOS SDK</title>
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

.note-warn {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--red-light);
  border: 1px solid rgba(239,68,68,.2);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-warn strong { color: var(--red); }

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
/* ── 2열 비교표 (saucelive-player/web2-03 .fl-cmp 패턴 · var() 로 다크 자동 대응) ── */
.sl-wrap .cmp-scroll{ overflow-x:auto; -webkit-overflow-scrolling:touch; margin:0 0 16px; }
.sl-wrap .cmp-table{ width:100%; border-collapse:collapse; font-size:.9rem; min-width:520px; }
.sl-wrap .cmp-table th, .sl-wrap .cmp-table td{ border:1px solid var(--border); padding:11px 13px; text-align:left; vertical-align:top; line-height:1.55; }
.sl-wrap .cmp-table thead th{ background:var(--bg); font-weight:700; color:var(--text-dark); }
.sl-wrap .cmp-table thead th.rec{ color:var(--brand); }
.sl-wrap .cmp-table td:first-child, .sl-wrap .cmp-table th:first-child{ font-weight:600; color:var(--text-dark); min-width:104px; background:var(--bg); }
.sl-wrap .cmp-rec{ display:inline-block; margin-left:6px; padding:1px 7px; border-radius:10px; font-size:.7rem; font-weight:800; background:var(--brand-light); color:var(--brand); vertical-align:middle; }
/* ── 섹션 구분선 ── */
.divider { height: 1px; background: var(--border); margin: 36px 0; }

/* ── 빠른 진단 표 (saucelive-player/web5-02 패턴 · var() 로 다크 자동 대응) ── */
.sl-wrap .diag-scroll{ overflow-x:auto; -webkit-overflow-scrolling:touch; margin:0 0 34px; }
.sl-wrap .diag-table{ width:100%; border-collapse:collapse; font-size:.9rem; min-width:560px; }
.sl-wrap .diag-table th, .sl-wrap .diag-table td{ border:1px solid var(--border); padding:11px 13px; text-align:left; vertical-align:top; line-height:1.5; }
.sl-wrap .diag-table thead th{ background:var(--bg); font-weight:700; color:var(--text-dark); }
.sl-wrap .diag-table td:first-child{ font-weight:600; color:var(--text-dark); min-width:150px; }
.sl-wrap .diag-table code{ white-space:nowrap; }

/* ── 동작 흐름 단계 ── */
.step-list { list-style: none; display: flex; flex-direction: column; gap: 0; }
.step-item { display: flex; align-items: flex-start; gap: 16px; padding: 16px 0; border-bottom: 1px solid var(--border); }
.step-item:last-child { border-bottom: none; }
.step-num {
  flex-shrink: 0; width: 26px; height: 26px; border-radius: 50%;
  background: var(--brand-light); color: var(--brand);
  font-size: .82rem; font-weight: 800; line-height: 26px; text-align: center;
}
.step-body { flex: 1; font-size: .93rem; color: var(--text-mid); line-height: 1.65; }
.step-body strong { color: var(--text-dark); font-weight: 700; }

/* ── ReadMe.io 리스트 룰 방어 (R23) ── */
.sl-wrap.sl-wrap .step-list{ list-style: none !important; padding-left: 0 !important; margin: 0 !important; }
.sl-wrap.sl-wrap .step-list > li + li{ margin-top: 0 !important; }
/* ── R29 방어: ReadMe .markdown-body table { display:block } 무력화 ──
   main.css 가 모든 <table> 을 display:block 으로 만든다. 그러면 내부에
   anonymous table box 가 생겨 **셀이 내용 크기로 축소**되고, width:100% 는
   block 인 <table> 에만 적용돼 표가 좁게 그려진다.
   내용이 긴 표는 우연히 넓어 보여 눈에 안 띄지만, 셀이 짧은 표에서 바로 드러난다.
   ReadMe 자신도 .rdmd-table table { display:table } 로 되돌린다. */
.sl-wrap.sl-wrap .param-table{ display: table !important; width: 100% !important; }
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

/* 긴 API 이름이 든 인라인 code 가 안 쪼개져 본문을 가로로 미는 것을 막는다.
   .note 계열은 flex 라 안쪽 span 래퍼까지 줄어들 수 있어야 한다.
   코드 블록 안은 자체 가로 스크롤이 정본이므로 제외한다. */
.sl-wrap.sl-wrap code{ overflow-wrap: anywhere; word-break: break-word; }
.sl-wrap.sl-wrap pre code{ overflow-wrap: normal; word-break: normal; }
.sl-wrap.sl-wrap .note > span, .sl-wrap.sl-wrap .note-info > span,
.sl-wrap.sl-wrap .note-green > span, .sl-wrap.sl-wrap .note-warn > span,
.sl-wrap.sl-wrap .note-limit > span{ min-width: 0; }
/* 표의 코드 토큰 열은 단어 중간에서 끊지 않는다 (2026-08-30 세션 46).
   위의 overflow-wrap:anywhere 가 셀 최소 폭을 한 글자로 만들어
   파라미터·타입·기본값 열이 'wid/th'·'Num/ber' 로 쪼개지던 것을 막는다.
   마지막 열(설명)은 산문이라 제외한다. */
.sl-wrap.sl-wrap .param-table td:first-child,
.sl-wrap.sl-wrap .param-table td:first-child code,
.sl-wrap.sl-wrap .param-table td:nth-child(2),
.sl-wrap.sl-wrap .param-table td:nth-child(2) code,
.sl-wrap.sl-wrap .param-table td:nth-child(4):not(:last-child),
.sl-wrap.sl-wrap .param-table td:nth-child(4):not(:last-child) code{
  overflow-wrap: normal;
}
</style>
</head>
<body>
<div class="sl-wrap" onclick="(function(e){if(e.button!==0)return;if(e.metaKey)return;if(e.ctrlKey)return;if(e.shiftKey)return;if(e.altKey)return;if(e.defaultPrevented)return;var t=e.target;if(!t)return;if(!t.closest)return;var a=t.closest('a');if(!a)return;var h=a.getAttribute('href');if(!h)return;if(h.indexOf('/docs/')!==0)return;if(h.indexOf('#')!==-1)return;if(a.target){if(a.target!=='_self')return}var ls=document.querySelectorAll('a.rm-Sidebar-link');for(var i=0;i!==ls.length;i++){if(ls[i].getAttribute('href')===h){var p=location.pathname;e.preventDefault();ls[i].click();setTimeout(function(){if(location.pathname===p){location.href=h}},400);return}}})(event)">

<div class="page-meta">
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 10~30분</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: <a class="sl-link" href="/docs/saucelive-player-ios-quickstart-player">2. 플레이어 실행하기</a></div>
</div>

<div class="section" id="sl-two-states">
  <div class="section-title">게스트와 회원, 두 가지 상태</div>
  <p class="section-sub">인증 방식은 한 가지로, <strong><code>getInstance</code> 에 <code>token</code> 을 넘기는지 여부</strong>로 결정됩니다.<br>
  판단할 것은 회원 기능 필요 여부 하나입니다.<br>
  단, 방송 설정에서 회원 로그인을 막아 두면 넘긴 토큰을 쓰지 않고 게스트로 실행됩니다(기본은 허용).</p>

  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th></th><th>게스트</th><th>회원</th></tr></thead>
      <tbody>
        <tr><td><code>token</code></td><td><code>nil</code> 로 두거나 생략</td><td>발급받은 사용자 토큰 전달</td></tr>
        <tr><td>시청</td><td>가능</td><td>가능</td></tr>
        <tr><td>채팅</td><td>닉네임을 입력하면 가능<br>→ <a class="sl-link" href="/docs/saucelive-player-ios-quickstart-chat">4. 채팅 사용하기</a></td><td>회원 닉네임으로 바로 가능</td></tr>
        <tr><td>쿠폰·이벤트 참여</td><td>제한됩니다</td><td>가능</td></tr>
        <tr><td>시청 이력·통계</td><td>단말 기준으로만 남습니다</td><td>회원 기준으로 남습니다</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="section" id="sl-guest">
  <div class="section-title">게스트 계정 자동 발급</div>
  <p class="section-sub"><code>token</code> 을 넘기지 않아도 <strong>아무 인증 없이 동작하는 것이 아닙니다.</strong><br>
  SDK 가 임시 계정을 자동으로 발급받아 단말에 보관합니다.</p>

  <ul class="step-list">
    <li class="step-item">
      <div class="step-num">1</div>
      <div class="step-body">SDK 가 <strong>임시 닉네임을 만들어</strong> 게스트 토큰을 발급받습니다.</div>
    </li>
    <li class="step-item">
      <div class="step-num">2</div>
      <div class="step-body">발급된 토큰을 파트너별로 <strong>단말에 저장</strong>합니다. 같은 앱에서 다시 시청하면 그 계정을 재사용합니다. 저장한 토큰은 다음 날 0시(기기 시간대)에 만료돼 새로 발급받습니다. 채팅 참여 정보를 입력해 받은 토큰은 방송 편성이 끝나고 1시간 뒤까지 씁니다.</div>
    </li>
    <li class="step-item">
      <div class="step-num">3</div>
      <div class="step-body">앱이 할 일은 <strong>없습니다.</strong> 발급·보관·재사용이 모두 SDK 안에서 일어납니다.</div>
    </li>
  </ul>

  <div class="note-info">
    📘 <span><strong>게스트도 임시 계정을 발급받습니다.</strong> 채팅 참여는 이 계정을 쓰며, 방송 설정에서 게스트 채팅을 허용한 경우에만 동작합니다.</span>
  </div>
</div>

<div class="section" id="sl-member">
  <div class="section-title">회원으로 연결하기</div>
  <p class="section-sub">앞 단계에서 <code>nil</code> 로 두었던 <code>token</code> 자리에 발급받은 사용자 토큰을 넣습니다.</p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">Swift</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="k">let</span> player = <span class="fn">SauceLivePlayerClient</span>.<span class="fn">getInstance</span>(
    broadcastID: <span class="s">"라이브 ID"</span>,
    token: <span class="s">"발급받은 사용자 토큰"</span>,   <span class="c">// ← 이 값만 추가하면 회원 시청</span>
    viewController: <span class="k">self</span>
)
player.<span class="fn">startPlayer</span>()</pre>
  </div>

  <div class="note-info">
    📘 <span><strong>토큰은 어디서 받나요</strong> — <strong>자사 백엔드가 소스라이브 규격으로 만들어 앱에 내려 줍니다.</strong> 앱이 직접 발급받는 경로는 제공되지 않습니다. 생성 규격은 <a class="sl-link" href="https://docs.sauce.im/reference/saucelive-auth-create-jwt">JWT 토큰 생성 가이드</a>에 있습니다.</span>
  </div>
</div>

<div class="section" id="sl-fallback">
  <div class="section-title">토큰 거부 시 동작</div>
  <p class="section-sub">가장 주의할 동작입니다.<br>
  <strong>토큰이 잘못되어도 플레이어는 그대로 실행됩니다.</strong> 시청자만 게스트가 됩니다.</p>

  <div class="note-warn">
    ⚠️ <span><strong>재생이 멈추지 않아 놓치기 쉽습니다.</strong> 토큰이 거부되면 <strong>알림 없이</strong> 게스트로 진행되고 플레이어는 유지됩니다. <strong>플레이어 안에 표시되는 닉네임</strong>으로 확인하세요. 회원 닉네임이 아니라 임시 닉네임이 보이면 토큰이 거부된 것입니다.</span>
  </div>

  <div class="diag-scroll">
    <table class="diag-table">
      <thead><tr><th>증상</th><th>확인할 것</th></tr></thead>
      <tbody>
        <tr><td>임시 닉네임이 보인다</td><td>토큰이 만료되었거나 다른 파트너의 토큰일 수 있습니다. 발급 시점과 대상 파트너를 확인하세요</td></tr>
        <tr><td>회원 기능이 제한된다</td><td>같은 원인입니다. 게스트로 시청 중이므로 쿠폰·이벤트 참여가 막힙니다</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="section" id="sl-login-request">
  <div class="section-title">로그인이 필요한 순간 처리하기</div>
  <p class="section-sub">게스트가 회원 전용 기능을 누르면 플레이어가 <strong>「로그인 하시겠습니까?」</strong> 를 띄웁니다.<br>
  시청자가 「로그인」 을 선택하면 <code>onLoginRequest</code> 가 호출됩니다 — <strong>이때 앱이 자기 로그인 화면을 열어야 합니다.</strong></p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">Swift</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="k">extension</span> AppDelegate: LivePlayerCallback {
    <span class="k">func</span> <span class="fn">onLoginRequest</span>() {}   <span class="c">// 필수 선언. context 판을 구현하면 호출되지 않습니다</span>
    <span class="k">func</span> <span class="fn">onLoginRequest</span>(context: LoginRequestContext) {
        <span class="c">// context.feature  = 로그인을 요구한 기능 (.chat .coupon .reward .quiz .event .wish .notification .unknown)</span>
        <span class="c">// context.resumeId = 로그인 후 이어서 처리할 대상 ID. 없으면 nil</span>
        <span class="fn">presentLoginScreen</span> { newToken <span class="k">in</span>
            <span class="fn">SauceClient</span>.<span class="fn">updateAccessToken</span>(newToken)   <span class="c">// 플레이어가 열린 채로 회원으로 전환됩니다</span>
        }
    }
}</pre>
  </div>

  <div class="note-info">
    📘 <span><strong>플레이어는 열린 채로 유지됩니다.</strong> 로그인이 끝나면 <code>SauceClient.updateAccessToken(token)</code> 을 호출하세요. 재생을 유지한 채 회원으로 전환됩니다.</span>
  </div>

  <div class="note-warn">
    ⚠️ <span><strong><code>onLoginRequest</code> 를 등록하지 않으면</strong> 시청자가 「로그인」 을 눌러도 아무 일도 일어나지 않습니다. 게스트 시청을 허용한다면 반드시 등록하세요.</span>
  </div>
</div>

<hr class="divider">

<a href="/docs/saucelive-player-ios-quickstart-chat" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">💬 4. 채팅 사용하기 — 자동으로 동작하는 범위 확인하기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
