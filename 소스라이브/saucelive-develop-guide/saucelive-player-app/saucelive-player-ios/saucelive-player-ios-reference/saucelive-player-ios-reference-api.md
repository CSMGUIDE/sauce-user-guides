---
title: API
excerpt: '앱에서 호출하는 메서드입니다. 대부분의 연동은 초기화·콜백 등록·플레이어 실행 세 개로 끝나며, PIP 제어는 필요할 때만 씁니다.'
icon: 🔧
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
<title>API — 소스라이브 플레이어 iOS SDK</title>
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
/* ── 섹션 구분선 ── */
.divider { height: 1px; background: var(--border); margin: 36px 0; }
/* ── 레퍼런스 표 ── */
.sl-wrap .ref-scroll{ overflow-x:auto; -webkit-overflow-scrolling:touch; margin:0 0 20px; }
.sl-wrap .ref-table{ width:100%; border-collapse:collapse; font-size:.88rem; min-width:620px; }
.sl-wrap .ref-table th, .sl-wrap .ref-table td{ border:1px solid var(--border); padding:11px 13px; text-align:left; vertical-align:top; line-height:1.6; }
.sl-wrap .ref-table thead th{ background:var(--bg); font-weight:700; color:var(--text-dark); }
.sl-wrap .ref-table td:first-child{ white-space:nowrap; background:var(--bg); }
.sl-wrap .ref-table code{ white-space:nowrap; }
.ref-group { font-size:.82rem; font-weight:800; color:var(--brand); letter-spacing:.03em; margin:26px 0 10px; }
.ref-group:first-of-type { margin-top:0; }
.tag-req { display:inline-block; padding:1px 7px; border-radius:9px; font-size:.68rem; font-weight:800; background:var(--brand-light); color:var(--brand); }
.tag-opt { display:inline-block; padding:1px 7px; border-radius:9px; font-size:.68rem; font-weight:800; background:var(--bg); color:var(--text-light); border:1px solid var(--border); }
/* ── R29 방어: ReadMe .markdown-body table { display:block } 무력화 ──
   main.css 가 모든 <table> 을 display:block 으로 만든다. 그러면 내부에
   anonymous table box 가 생겨 **셀이 내용 크기로 축소**되고, width:100% 는
   block 인 <table> 에만 적용돼 표가 좁게 그려진다.
   내용이 긴 표는 우연히 넓어 보여 눈에 안 띄지만, 셀이 짧은 표에서 바로 드러난다.
   ReadMe 자신도 .rdmd-table table { display:table } 로 되돌린다. */
.sl-wrap.sl-wrap .ref-table{ display: table !important; width: 100% !important; }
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
    <div class="meta-chip"><span>📘</span> 레퍼런스
    </div>
    <div class="meta-chip"><span>📋</span> 연동 방법은 <a class="sl-link" href="/docs/saucelive-player-ios-quickstart">Quickstart</a> 참고</div>
</div>

<div class="section">
  <p class="section-sub">앱에서 호출하는 메서드입니다.<br>
  <strong>대부분의 연동은 아래 세 개로 끝납니다</strong> — 초기화, 콜백 등록, 플레이어 실행.</p>

  <div class="ref-group">PLAY — 초기화와 실행</div>
  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>메서드</th><th>파라미터</th><th>설명</th></tr></thead>
      <tbody>
        <tr>
          <td><code>SauceClient.initInstance</code></td>
          <td><code>appKey</code> <span class="tag-req">필수</span><br>
              <code>apiHost</code> <span class="tag-opt">선택</span></td>
          <td>SDK 를 초기화합니다. <strong><code>AppDelegate</code> 에서 한 번만</strong> 호출하세요.<br>
              <code>apiHost</code> 는 <code>.stage</code>(테스트) 또는 <code>.prod</code>(운영). 생략하면 <code>.prod</code> 입니다<br>
              → <a class="sl-link" href="/docs/saucelive-player-ios-quickstart-install">1. SDK 설치하기</a></td>
        </tr>
        <tr>
          <td><code>SauceClient.setLivePlayerCallback</code></td>
          <td><code>callback</code> <span class="tag-req">필수</span><br>(<code>nil</code> 가능)</td>
          <td>앱 전체 콜백을 등록합니다. <code>nil</code> 로 해제합니다.<br>
              → <a class="sl-link" href="/docs/saucelive-player-ios-reference-events">Event handler</a></td>
        </tr>
        <tr>
          <td><code>SauceClient.startLivePlayer</code></td>
          <td><code>broadcastID</code> <span class="tag-req">필수</span><br>
              <code>token</code> <span class="tag-opt">선택</span><br>
              <code>from</code> <span class="tag-req">필수</span></td>
          <td>인스턴스 생성과 실행을 한 번에 합니다. 인스턴스를 반환합니다.<br>
              → <a class="sl-link" href="/docs/saucelive-player-ios-quickstart-player">2. 플레이어 실행하기</a></td>
        </tr>
        <tr>
          <td><code>SauceClient.updateAccessToken</code></td>
          <td><code>token</code> <span class="tag-req">필수</span></td>
          <td>로그인 후 발급받은 토큰을 <strong>실행 중인 플레이어에 반영</strong>합니다.<br>
              플레이어가 없을 때 부르면 반영되지 않습니다. 다음 실행 때 <code>getInstance</code> · <code>startLivePlayer</code> 의 <code>token</code> 으로 넘깁니다.<br>
              → <a class="sl-link" href="/docs/saucelive-player-ios-quickstart-auth">3. 사용자 인증하기</a></td>
        </tr>
        <tr>
          <td><code>SauceLivePlayerClient.getInstance</code></td>
          <td><code>broadcastID</code> <span class="tag-req">필수</span><br>
              <code>token</code> <span class="tag-opt">선택</span><br>
              <code>viewController</code> <span class="tag-req">필수</span></td>
          <td>플레이어 인스턴스를 만듭니다. <code>viewController</code> 는 <strong>플레이어를 담을 컨테이너</strong>입니다.<br>
              <code>token</code> 을 생략하면 게스트로 시청합니다<br>
              → <a class="sl-link" href="/docs/saucelive-player-ios-quickstart-player">2. 플레이어 실행하기</a></td>
        </tr>
        <tr>
          <td><code>startPlayer()</code></td>
          <td>없음</td>
          <td>플레이어를 컨테이너의 <strong>자식 화면으로 추가</strong>하고 재생을 시작합니다.<br>
              <strong>콜백을 모두 등록한 뒤</strong> 호출하세요</td>
        </tr>
        <tr>
          <td><code>closePlayer()</code></td>
          <td>없음</td>
          <td>플레이어를 정리하고 컨테이너에서 제거합니다.<br>
              시청자가 닫은 경우는 <code>onClose</code> 로 옵니다</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="ref-group">PIP — 작은 창</div>
  <p class="section-sub">앱 화면 위에 작은 창으로 방송을 띄우고 닫습니다. → <a class="sl-link" href="/docs/saucelive-player-ios-features-pip-switch">D. PIP로 전환하기</a> · <a class="sl-link" href="/docs/saucelive-player-ios-features-pip-direct">E. PIP로 바로 시작하기</a></p>
  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>메서드</th><th>파라미터</th><th>설명</th></tr></thead>
      <tbody>
        <tr>
          <td><code>SauceClient.showFloatingPlayer</code></td>
          <td><code>broadcastID</code> <span class="tag-req">필수</span><br>
              <code>token</code> <span class="tag-opt">선택</span><br>
              <code>options</code> <span class="tag-opt">선택</span></td>
          <td>정한 방송을 작은 창으로 바로 띄웁니다. 떠 있던 창은 닫고 새 창만 남깁니다.<br>
              <code>options</code> 를 생략하면 <code>setPipOptions</code> 로 정한 값을 씁니다.</td>
        </tr>
        <tr>
          <td><code>SauceClient.setPipOptions</code></td>
          <td><code>_ options</code> <span class="tag-req">필수</span></td>
          <td>작은 창 기본 옵션을 정합니다. 플레이어의 PIP 버튼 · <code>startPIPMode()</code> · <code>options</code> 없이 부른 <code>showFloatingPlayer</code> 가 씁니다.<br>
              이미 떠 있는 창에는 적용되지 않습니다. <code>nil</code> 이면 SDK 기본값으로 돌아갑니다.</td>
        </tr>
        <tr>
          <td><code>SauceClient.getPipOptions</code></td>
          <td>-</td>
          <td><code>setPipOptions</code> 로 정한 값. 정하지 않았으면 <code>nil</code></td>
        </tr>
        <tr>
          <td><code>SauceClient.closePIPMode</code></td>
          <td>-</td>
          <td>작은 창이나 시스템 PIP 를 닫습니다. 닫힘 원인은 <code>.host</code> 입니다.<br>
              전체 화면이거나 화면이 바뀌는 중이면 무시합니다.</td>
        </tr>
        <tr>
          <td><code>SauceClient.setFloatingListener</code></td>
          <td><code>_ listener</code> <span class="tag-req">필수</span></td>
          <td>작은 창의 상태 · 닫힘 통지와 닫기 · 전체 화면 가로채기를 등록합니다. <code>nil</code> 이면 해제합니다.<br>
              어떤 방법으로 띄운 작은 창이든 적용됩니다. → <a class="sl-link" href="/docs/saucelive-player-ios-reference-events#sl-onair">Event handler</a></td>
        </tr>
        <tr>
          <td><code>SauceClient.getFloatingState</code></td>
          <td>-</td>
          <td>지금 상태(<code>SauceFloatingState</code>). 떠 있지 않으면 <code>.closed</code></td>
        </tr>
        <tr>
          <td><code>PIPKit.show</code></td>
          <td><code>with</code> <span class="tag-req">필수</span><br>
              <code>completion</code> <span class="tag-opt">선택</span></td>
          <td>만든 플레이어를 <strong>앱 화면 위에 떠 있는 창</strong>으로 표시합니다. 전체 화면으로 시작합니다.</td>
        </tr>
        <tr>
          <td><code>PIPKit.dismiss</code></td>
          <td><code>animated</code> <span class="tag-req">필수</span><br>
              <code>completion</code> <span class="tag-opt">선택</span></td>
          <td>떠 있는 창을 닫습니다</td>
        </tr>
        <tr>
          <td><code>startPIPMode()</code></td>
          <td><code>options</code> <span class="tag-opt">선택</span></td>
          <td>플레이어 인스턴스 메서드. 전체 화면 → <strong>작은 창</strong>으로 전환합니다.<br>
              모양은 <code>setPipOptions</code> 값을 쓰고, <code>startPIPMode(options:)</code> 로 넘기면 이번 창에만 씁니다.</td>
        </tr>
        <tr>
          <td><code>stopPIPMode()</code></td>
          <td>-</td>
          <td>플레이어 인스턴스 메서드. 작은 창 → <strong>전체 화면</strong>으로 돌아갑니다</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="ref-group" id="sl-onair">ONAIR — 진행 중인 방송 띄우기</div>
  <p class="section-sub"><code>SauceClient.setOnAirInit</code> — 파트너의 LIVE 방송 중 가장 최근에 시작한 방송 하나를 골라 작은 창으로 띄웁니다. 파트너 ID 와 환경은 초기화 값을 씁니다. → <a class="sl-link" href="/docs/saucelive-player-ios-features-pip-direct#sl-onair">E. PIP로 바로 시작하기</a></p>
  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td><code>options</code> <span class="tag-opt">선택</span></td><td><code>SaucePipOptions?</code></td><td>작은 창 옵션 (아래 표)</td></tr>
        <tr><td><code>token</code> <span class="tag-opt">선택</span></td><td><code>String?</code></td><td>사용자 토큰. 전체 플레이어로 키울 때 씁니다</td></tr>
        <tr><td><code>completion</code> <span class="tag-opt">선택</span></td><td><code>((SauceOnAirResult) -&gt; Void)?</code></td><td>방송 선택 결과 (아래 표). 연달아 부르면 앞 호출의 결과는 오지 않습니다</td></tr>
      </tbody>
    </table>
  </div>
  <p class="section-sub">파트너 ID 와 조회 환경을 직접 넘기는 <code>SauceLivePlayerClient.setOnAirInit(partnerID:env:options:token:completion:)</code> 도 있습니다. 이 형태의 <code>env</code> 는 초기화와 별개이며, 생략하면 운영(<code>.production</code>) 목록을 조회합니다.</p>
  <p class="section-sub" id="sl-pip-options"><code>SaucePipOptions</code> — 모든 항목이 선택입니다. 「진입별」은 <code>setOnAirInit</code> 과 그 밖의 경우(<code>showFloatingPlayer</code> · PIP 버튼 · <code>startPIPMode()</code>)의 기본값이 다르다는 뜻입니다.</p>
  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>속성</th><th>타입</th><th>기본값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td><code>width</code><br><code>height</code></td><td><code>CGFloat?</code></td><td>진입별</td><td>창 크기(pt). 하나만 주면 나머지는 비율로 맞춥니다.<br><code>setOnAirInit</code> 은 너비 150 · 9:16, 그 밖에는 화면 너비 45%(최대 220) · 영상 비율입니다</td></tr>
        <tr><td><code>position</code></td><td><code>SaucePipPosition?</code></td><td><code>.bottomRight</code></td><td>처음 뜨는 모서리.<br><code>.topLeft</code> · <code>.topRight</code> · <code>.bottomLeft</code> · <code>.bottomRight</code></td></tr>
        <tr><td><code>marginHorizontal</code><br><code>marginVertical</code></td><td><code>CGFloat?</code></td><td>진입별</td><td>처음 뜰 때 safe area 가장자리와의 여백(pt). <code>setOnAirInit</code> 은 20, 그 밖에는 15입니다</td></tr>
        <tr><td><code>layout</code></td><td><code>SaucePipLayout?</code></td><td>진입별</td><td><code>.badge</code>: LIVE 뱃지와 닫기 버튼. 영상을 누르면 전체 화면이 됩니다.<br><code>.control</code>: 확대 · 음소거 · 닫기 버튼. 영상을 누르면 재생과 일시정지가 바뀝니다.<br><code>setOnAirInit</code> 은 <code>.badge</code>, 그 밖에는 <code>.control</code> 입니다</td></tr>
        <tr><td><code>buttonList</code></td><td><code>[SaucePipButton]?</code></td><td>세 버튼 모두</td><td><code>.control</code> 에 보일 버튼. <code>.exit</code> · <code>.fullscreen</code> · <code>.mute</code></td></tr>
        <tr><td><code>badge</code></td><td><code>SaucePipBadge?</code></td><td>기본 LIVE 뱃지</td><td><code>.badge</code> 의 뱃지. <code>.hidden</code> 은 숨김, <code>.imageUrl(_:)</code> 은 내 이미지입니다.<br>뱃지는 LIVE 방송에만 보입니다</td></tr>
        <tr><td><code>badgeMargin</code></td><td><code>CGFloat</code></td><td><code>8</code></td><td>창 왼쪽 위 모서리에서 뱃지까지 여백(pt)</td></tr>
        <tr><td><code>badgeWidth</code><br><code>badgeHeight</code></td><td><code>CGFloat?</code></td><td><code>nil</code></td><td>뱃지 크기(pt). 정하지 않으면 높이 24, 너비는 글자나 이미지 비율에 맞춥니다</td></tr>
        <tr><td><code>muted</code></td><td><code>Bool?</code></td><td>진입별</td><td>음소거로 시작할지. <code>setOnAirInit</code> 은 <code>true</code>, 그 밖에는 <code>false</code> 입니다</td></tr>
        <tr><td><code>closeOnBackground</code></td><td><code>Bool</code></td><td><code>true</code></td><td><code>true</code> 면 작은 창 상태에서 앱이 백그라운드로 갈 때 닫습니다(닫힘 원인 <code>.host</code>). 제어 센터나 알림 센터를 내리는 정도로는 닫지 않습니다.<br><code>false</code> 면 멈췄다가 앱으로 돌아오면 이어서 재생합니다</td></tr>
        <tr><td><code>closeIcon</code></td><td><code>String?</code></td><td><code>nil</code></td><td>닫기 아이콘 이미지의 URL 이나 파일 경로. 크기는 24pt 입니다</td></tr>
        <tr><td><code>cornerRadius</code></td><td><code>CGFloat?</code></td><td><code>nil</code></td><td>창 모서리 반경(pt). <code>0</code> 이면 각진 사각형, <code>nil</code> 이면 SDK 기본값입니다</td></tr>
        <tr><td><code>borderWidth</code><br><code>borderColor</code></td><td><code>CGFloat</code><br><code>String?</code></td><td><code>0</code><br><code>nil</code></td><td>테두리 두께(pt)와 색. 색은 <code>"#RRGGBB"</code> 꼴이고 없으면 검정입니다</td></tr>
        <tr><td><code>shadow</code></td><td><code>SaucePipShadow?</code></td><td><code>nil</code></td><td>그림자. <code>isEnabled</code> · <code>color</code> · <code>radius</code>(기본 10)를 정합니다</td></tr>
      </tbody>
    </table>
  </div>
  <p class="section-sub"><code>SauceOnAirResult</code></p>
  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td><code>.selected(broadcastID:state:)</code></td><td>방송을 골라 띄웠습니다</td></tr>
        <tr><td><code>.none</code></td><td>아무것도 띄우지 않았습니다.<br>LIVE 방송 없음 · 조회 실패 · 잘못된 입력(파트너 ID 없음, <code>SauceClient</code> 미초기화 등)</td></tr>
      </tbody>
    </table>
  </div>

  <div class="ref-group">ETC — 조회와 설정</div>
  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>메서드 · 프로퍼티</th><th>반환</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td><code>SauceClient.isInitialized</code></td><td><code>Bool</code></td><td>초기화 여부. 플레이어를 만들기 전에 확인하면 안전합니다</td></tr>
        <tr><td><code>SauceClient.isLiveEnabled()</code></td><td><code>Bool</code></td><td>초기화됐고 appKey 검증이 거부되지 않았는지. 검증 중이거나 네트워크 오류로 확인하지 못했어도 <code>true</code></td></tr>
        <tr><td><code>SauceClient.partnerID</code></td><td><code>String?</code></td><td>appKey 에서 확인된 파트너 ID</td></tr>
        <tr><td><code>SauceClient.setAccessToken(_:)</code></td><td>—</td><td>토큰을 저장만 합니다. 다음 실행의 회원 판단에는 쓰이지 않으므로, 회원으로 보려면 실행할 때 <code>token</code> 으로 넘깁니다</td></tr>
        <tr><td><code>PIPKit.isActive</code></td><td><code>Bool</code></td><td>떠 있는 창이 표시 중인지. <strong>중복 실행 방지에 사용</strong>합니다</td></tr>
        <tr><td><code>PIPKit.isPIP</code></td><td><code>Bool</code></td><td>현재 작은 창 상태인지</td></tr>
        <tr><td><code>setAPIHost(_:)</code> · <code>getAPIHost()</code></td><td>—</td><td>인스턴스별 서버 환경. 보통 초기화에서 정하므로 쓰지 않습니다</td></tr>
      </tbody>
    </table>
  </div>

  <div class="note-limit">
    ❗ <span><strong>초기화 없이 <code>getInstance</code> 를 부르면 앱이 종료됩니다</strong> — 초기화 여부를 내부에서 검사하고, 하지 않았으면 실행을 중단합니다. <code>SauceClient.isInitialized</code> 로 먼저 확인하세요.</span>
  </div>

  <div class="note-limit">
    ❗ <span><strong>쓰지 말아야 할 것</strong> — <code>SauceLivePlayerClient.initInstance(partnerID:apiHost:)</code> 는 <strong>부를 필요가 없습니다.</strong> 경고 없이 컴파일되지만, <code>SauceClient.initInstance</code> 를 먼저 부르지 않았으면 아무것도 하지 않습니다. 초기화는 <code>SauceClient.initInstance</code> 하나로 합니다.</span>
  </div>
</div>

<hr class="divider">

<a href="/docs/saucelive-player-ios-reference-events" class="nav-next">
  <div>
    <div class="nav-next-label">이어서 볼 것</div>
    <div class="nav-next-title">📡 Event handler — 플레이어가 앱에 알려 주는 것</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
