---
title: 3. 사용자 인증하기
excerpt: '`startLivePlayer()` 에 사용자 토큰을 넘기면 회원으로, 넘기지 않으면 게스트로 시청합니다. 게스트도 SDK 가 임시 계정을 자동 발급받지만, 채팅 참여 여부는 방송 설정이 정하고 회원 전용 기능은 제한됩니다.'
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
<title>3. 사용자 인증하기 — 소스라이브 플레이어 Android SDK</title>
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
.sl-wrap.sl-wrap .cmp-table{ display: table !important; width: 100% !important; }
.sl-wrap.sl-wrap .diag-table{ display: table !important; width: 100% !important; }
.sl-wrap.sl-wrap .param-table{ display: table !important; width: 100% !important; }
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
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 10~30분 (토큰 발급 방식에 따라 상이)</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: <a class="sl-link" href="/docs/saucelive-player-android-quickstart-player">2. 플레이어 실행하기</a> 완료</div>
</div>

<!-- ══════════ 1. 두 가지 상태 ══════════ -->
<div class="section" id="sl-modes">
  <div class="section-title">게스트와 회원, 두 가지 상태</div>
  <p class="section-sub">인증은 <strong>토큰을 넘기는지 여부</strong> 하나로 갈립니다.<br>
  토큰을 넘기지 않으면 게스트 모드로 실행되며, 회원 전용 기능만 제한됩니다.<br>
  단, 방송 설정에서 회원 로그인을 막아 두면 넘긴 토큰을 쓰지 않고 게스트로 실행됩니다(기본은 허용).</p>

  <div class="cmp-scroll">
    <table class="cmp-table">
      <thead>
        <tr><th></th><th>게스트</th><th class="rec">회원<span class="cmp-rec">실제 서비스 권장</span></th></tr>
      </thead>
      <tbody>
        <tr>
          <td>호출</td>
          <td><code>token = null</code></td>
          <td><code>token = "발급받은 사용자 토큰"</code></td>
        </tr>
        <tr>
          <td>계정</td>
          <td><strong>SDK 가 임시 계정을 자동 발급</strong></td>
          <td>자사 회원 계정</td>
        </tr>
        <tr>
          <td>닉네임</td>
          <td><code>GUEST</code> + 최대 10자리 숫자<br>(설정에 따라 시청자가 직접 입력)</td>
          <td>토큰 발급 시 지정한 닉네임</td>
        </tr>
        <tr>
          <td>회원 구분값</td>
          <td><code>memberType: "0"</code> (비회원)</td>
          <td><code>memberType: "1"</code> (회원)</td>
        </tr>
        <tr>
          <td>채팅</td>
          <td><strong>방송 설정에 따라 갈립니다</strong><br>
              게스트 참여를 허용하면 닉네임을 입력받아 채팅<br>
              허용하지 않으면 로그인 안내가 뜨고 <code>onLoginRequest</code> 가 호출됩니다<br>
              <strong>플레이어는 닫히지 않습니다</strong></td>
          <td>바로 가능</td>
        </tr>
        <tr>
          <td>회원 전용 기능</td>
          <td>제한 — 찜한 상품 등 <code>memberType</code> 이 회원일 때만 노출되는 기능이 있습니다</td>
          <td>전체 사용</td>
        </tr>
        <tr>
          <td>준비물</td>
          <td>없음</td>
          <td>토큰 발급 경로 1개 (<a class="sl-link" href="#sl-token">아래</a>)</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="note-info">
    📘 <span><strong>게스트 모드 우선 확인</strong> — 토큰 없이 플레이어 실행을 확인한 뒤 회원 연동을 붙이면, 문제가 생겼을 때 원인이 인증인지 아닌지 구분됩니다.</span>
  </div>
</div>

<!-- ══════════ 2. 게스트의 실체 ══════════ -->
<div class="section" id="sl-guest">
  <div class="section-title">게스트 계정 자동 발급</div>
  <p class="section-sub">토큰을 넘기지 않으면 SDK 가 임시 계정을 <strong>서버에서 발급받아</strong> 사용합니다.<br>
  발급된 토큰은 파트너별로 기기에 저장되어, 만료 전까지 다음 실행에 다시 씁니다.</p>

  <ul class="step-list">
    <li class="step-item">
      <div class="step-num">1</div>
      <div class="step-body">토큰을 넘기지 않은 상태로 플레이어를 실행하면, 기기에 저장된 게스트 토큰이 있는지 확인합니다.</div>
    </li>
    <li class="step-item">
      <div class="step-num">2</div>
      <div class="step-body">없으면 <strong><code>GUEST</code> + 최대 10자리 숫자</strong> 닉네임으로 임시 계정을 발급받습니다.</div>
    </li>
    <li class="step-item">
      <div class="step-num">3</div>
      <div class="step-body">발급된 토큰을 기기에 저장합니다. <strong>다음 실행에서는 같은 게스트로 인식</strong>됩니다. 저장한 토큰은 다음 날 0시(기기 시간대)에 만료돼 새로 발급받습니다. 채팅 참여 정보를 입력해 받은 토큰은 방송 편성이 끝나고 1시간 뒤까지 씁니다.</div>
    </li>
  </ul>


  <div class="note-info">
    📘 <span><strong>게스트가 무엇을 할 수 있는지는 방송 설정이 정합니다.</strong> 게스트 채팅 참여를 허용할지, 닉네임을 직접 입력받을지, 약관 동의·추가 정보를 수집할지가 <strong>서버 설정</strong>으로 제어됩니다. 코드로 바꾸는 값이 아니므로, 필요한 동작이 있으면 <a class="sl-link" href="mailto:csm@mobidoo.co.kr" target="_blank" rel="noopener noreferrer">모비두 담당자</a> 또는 <a class="sl-link" href="https://pf.kakao.com/_CKxeSG" target="_blank" rel="noopener noreferrer">카카오톡 채널</a>로 문의하세요.</span>
  </div>
</div>

<!-- ══════════ 3. 회원으로 연결 ══════════ -->
<div class="section" id="sl-member">
  <div class="section-title">회원으로 연결하기</div>
  <p class="section-sub">앞 단계에서 <code>null</code> 로 두었던 <code>token</code> 자리에 발급받은 토큰을 넣습니다.</p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">Kotlin</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="fn">SauceClient</span>.<span class="fn">startLivePlayer</span>(
    context     = <span class="k">this</span>,
    broadcastId = <span class="s">"라이브 ID"</span>,
    token       = userAccessToken   <span class="c">// 자사 로그인 사용자의 토큰</span>
)</pre>
  </div>

</div>

<!-- ══════════ 4. 토큰 얻기 ══════════ -->
<div class="section" id="sl-token">
  <div class="section-title">토큰 발급 위치</div>
  <p class="section-sub">앱이 소스라이브에 직접 토큰을 요청하는 방법은 <strong>제공되지 않습니다.</strong><br>
  자사 백엔드가 토큰을 만들어 앱에 내려 주는 구조가 유일한 경로입니다.</p>

  <ul class="step-list">
    <li class="step-item">
      <div class="step-num">1</div>
      <div class="step-body">사용자가 <strong>앱에 로그인</strong>하면 자사 서버가 회원을 확인합니다.</div>
    </li>
    <li class="step-item">
      <div class="step-num">2</div>
      <div class="step-body">자사 서버가 <strong>소스라이브 규격으로 토큰을 만들어</strong> 앱에 응답합니다.<br>
      닉네임·회원 식별자·회원 구분 같은 정보를 토큰 안에 담습니다.</div>
    </li>
    <li class="step-item">
      <div class="step-num">3</div>
      <div class="step-body">앱은 받은 토큰을 <code>startLivePlayer()</code> 의 <code>token</code> 에 그대로 전달합니다.<br>
      <strong>앱의 역할은 전달까지입니다.</strong> 토큰을 해석하거나 가공하지 않습니다.</div>
    </li>
  </ul>

  <div class="note-info">
    📘 <span><strong>비밀키가 서버에만 있어 안전합니다.</strong> 앱을 분석해도 토큰을 위조할 수 없습니다. 그래서 앱에서 직접 발급받는 경로를 두지 않습니다.</span>
  </div>

  <div class="note-info">
    📘 <span><strong>토큰 생성 규격</strong> — 서버에서 어떤 형식으로 만들어야 하는지는 <a class="sl-link" href="https://docs.sauce.im/reference/saucelive-auth-create-jwt">JWT 토큰 생성 가이드</a>에 정리되어 있습니다.</span>
  </div>
</div>

<!-- ══════════ 5. 토큰이 거부되면 ══════════ -->
<div class="section" id="sl-fallback">
  <div class="section-title">토큰 거부 시 동작</div>
  <p class="section-sub">전달한 토큰이 유효하지 않으면 <strong>시청자에게 오류를 보여 주지 않고 게스트 계정으로 대체</strong>합니다.<br>
  플레이어는 정상적으로 재생되므로, 로그인했는데 게스트로 보이는 상황이 생길 수 있습니다.</p>

  <div class="diag-scroll">
    <table class="diag-table">
      <thead><tr><th>증상</th><th>가장 흔한 원인</th><th>확인 방법</th></tr></thead>
      <tbody>
        <tr>
          <td>로그인했는데 닉네임이 <code>GUEST…</code> 로 보임</td>
          <td>토큰이 만료·위조·형식 오류로 검증에 실패해 게스트로 대체됨</td>
          <td>SDK 는 알리지 않습니다. 토큰 발급 시점과 대상 파트너를 확인</td>
        </tr>
        <tr>
          <td>회원 전용 기능이 보이지 않음</td>
          <td>토큰이 회원(<code>memberType: "1"</code>)으로 발급되지 않음</td>
          <td>토큰 발급 시 회원 구분값을 확인</td>
        </tr>
        <tr>
          <td>이전 시청자의 게스트 닉네임이 계속 유지됨</td>
          <td>기기에 저장된 게스트 토큰을 재사용하기 때문</td>
          <td>정상 동작입니다. 회원으로 전환하려면 토큰을 전달하세요</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="note-warn">
    ⚠️ <span><strong>토큰 오류는 예외를 던지지 않습니다.</strong> 검증에 실패하면 <strong>알림 없이 게스트로 진행</strong>됩니다. 재생이 멈추지 않아 놓치기 쉬우므로, 실제 서비스 배포 전에 <strong>회원 닉네임이 플레이어에 제대로 표시되는지</strong> 함께 확인하세요.</span>
  </div>
</div>

<!-- ══════════ 6. 로그인 요청 처리 ══════════ -->
<div class="section" id="sl-login-request">
  <div class="section-title">로그인이 필요한 순간 처리하기</div>
  <p class="section-sub">게스트 참여가 허용되지 않은 방송에서 게스트가 회원 기능을 시도하면, 플레이어가 로그인 안내를 표시한 뒤 앱에 알려 줍니다.<br>
  이때 앱의 로그인 화면으로 보내고, 완료 후 <code>updateAccessToken()</code> 으로 토큰을 전달합니다.</p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">Kotlin</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="fn">SauceClient</span>.<span class="fn">setLivePlayerCallbackListener</span>(<span class="k">object</span> : LivePlayerCallbackListener {
    <span class="k">override</span> <span class="k">fun</span> <span class="fn">onLoginRequest</span>() {}   <span class="c">// 필수 선언. context 판을 구현하면 호출되지 않습니다</span>
    <span class="k">override</span> <span class="k">fun</span> <span class="fn">onLoginRequest</span>(context: LoginRequestContext) {
        <span class="c">// context.feature  = 로그인을 요구한 기능 (CHAT, COUPON, REWARD, QUIZ, EVENT, WISH, NOTIFICATION, UNKNOWN)</span>
        <span class="c">// context.resumeId = 로그인 후 이어서 처리할 대상 ID (쿠폰 ID 등). 없으면 null</span>

        <span class="c">// 앱의 로그인 화면으로 이동. 로그인이 끝나면 아래 한 줄로 플레이어를 회원으로 전환합니다</span>
        <span class="c">// SauceClient.updateAccessToken(newToken)</span>
    }
})</pre>
  </div>

  <div class="note-info">
    📘 <span><strong>플레이어는 열린 채로 유지됩니다.</strong> 로그인이 끝나면 <code>SauceClient.updateAccessToken(token)</code> 을 호출하세요. 다시 실행하지 않아도 회원으로 전환됩니다.</span>
  </div>

</div>

<hr class="divider">

<!-- 다음 단계 -->
<a href="/docs/saucelive-player-android-quickstart-chat" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">💬 4. 채팅 사용하기 — 시청자 채팅 동작과 설정 확인하기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
