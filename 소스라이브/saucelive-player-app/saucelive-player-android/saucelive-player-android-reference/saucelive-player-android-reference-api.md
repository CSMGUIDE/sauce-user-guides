---
title: API
excerpt: '앱에서 호출하는 메서드입니다. 대부분의 연동은 초기화·플레이어 실행·콜백 등록 세 개로 끝납니다.'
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
<title>API — 소스라이브 플레이어 Android SDK</title>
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

/* 긴 API 이름이 든 인라인 code 가 본문을 가로로 미는 것을 막는다.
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
    <div class="meta-chip"><span>📘</span> 레퍼런스
    </div>
    <div class="meta-chip"><span>📋</span> 연동 방법은 <a class="sl-link" href="/docs/saucelive-player-android-quickstart">Quickstart</a> 참고</div>
</div>

<div class="section">
  <p class="section-sub">앱에서 호출하는 메서드입니다.<br>
  <strong>대부분의 연동은 아래 세 개로 끝납니다</strong> — 초기화, 플레이어 실행, 콜백 등록.</p>

  <div class="note-limit">
    ❗ <span><strong>화면 구성과 기능 노출은 앱 코드로 설정하지 않습니다.</strong> 색상·로고·기능 노출과 <strong>편성표·방송 예고 화면이 방송 설정으로 제어</strong>되며, 플레이어가 실행될 때 서버에서 받아 적용합니다. 변경이 필요하면 <a class="sl-link" href="/docs/saucelive-player-android-advanced">고급 설정</a>을 참고해 담당자에게 요청하세요.</span>
  </div>

  <div class="ref-group">PLAY — 초기화와 실행</div>
  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>메서드</th><th>파라미터</th><th>설명</th></tr></thead>
      <tbody>
        <tr>
          <td><code>init</code></td>
          <td><code>context</code> <span class="tag-req">필수</span><br>
              <code>appKey</code> <span class="tag-req">필수</span><br>
              <code>environment</code> <span class="tag-opt">선택</span></td>
          <td>SDK 를 초기화합니다. <strong><code>Application</code> 의 <code>onCreate()</code> 에서 한 번만</strong> 호출하세요.<br>
              <code>environment</code> 는 <code>"stage"</code> 또는 <code>"prod"</code>, 생략하면 운영입니다.<br>
              → <a class="sl-link" href="/docs/saucelive-player-android-quickstart-install">1. SDK 설치하기</a></td>
        </tr>
        <tr>
          <td><code>startLivePlayer</code></td>
          <td><code>context</code> <span class="tag-req">필수</span><br>
              <code>broadcastId</code> <span class="tag-req">필수</span><br>
              <code>token</code> <span class="tag-opt">선택</span></td>
          <td>플레이어를 실행합니다. <code>token</code> 이 <code>null</code> 이면 게스트로 시청합니다.<br>
              VOD 를 재생할 때도 <code>broadcastId</code> 자리에 VOD ID 를 전달합니다.<br>
              → <a class="sl-link" href="/docs/saucelive-player-android-quickstart-player">2. 플레이어 실행하기</a></td>
        </tr>
        <tr>
          <td><code>updateAccessToken</code></td>
          <td><code>token</code> <span class="tag-req">필수</span></td>
          <td>로그인 후 발급받은 사용자 토큰을 <strong>실행 중인 플레이어에 반영</strong>합니다.<br>
              플레이어가 없으면 다음 실행에 사용됩니다.<br>
              → <a class="sl-link" href="/docs/saucelive-player-android-quickstart-auth">3. 사용자 인증하기</a></td>
        </tr>
        <tr>
          <td><code>setLivePlayerCallbackListener</code></td>
          <td><code>callback</code> <span class="tag-req">필수</span></td>
          <td>플레이어에서 발생하는 이벤트를 받을 리스너를 등록합니다.<br>
              <strong>플레이어를 실행하기 전에</strong> 등록하세요.<br>
              → <a class="sl-link" href="/docs/saucelive-player-android-reference-events">Event handler</a></td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="ref-group" id="sl-onair">ONAIR — 진행 중인 방송 띄우기</div>
  <p class="section-sub"><code>SauceLivePlayerClient.setOnAirInit</code> — 파트너의 LIVE 방송 중 가장 최근에 시작한 방송 하나를 골라 작은 창으로 띄웁니다.<br>이 그룹의 메서드는 모두 <code>SauceLivePlayerClient</code> 에 있습니다(<code>import com.mobidoo.saucelive.player.SauceLivePlayerClient</code>). <code>Sauce</code> 의존성에 함께 들어 있어 따로 설치하지 않습니다. → <a class="sl-link" href="/docs/saucelive-player-android-features-pip-direct#sl-onair">E. PIP로 바로 시작하기</a></p>
  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td><code>context</code> <span class="tag-req">필수</span></td><td><code>Context</code></td><td>가능하면 현재 화면 Activity. 해당 화면에 작은 창을 바로 붙입니다</td></tr>
        <tr><td><code>partnerId</code> <span class="tag-req">필수</span></td><td><code>String</code></td><td>비어 있으면 호출이 무시됩니다</td></tr>
        <tr><td><code>env</code> <span class="tag-opt">선택</span></td><td><code>String</code></td><td><code>"production"</code>(기본) 또는 <code>"stage"</code>.<br>LIVE 방송 목록의 조회 환경만 정합니다. 초기화의 <code>environment</code> 와 별개이며, 생략하면 항상 운영입니다</td></tr>
        <tr><td><code>options</code> <span class="tag-opt">선택</span></td><td><code>OnAirFloatingOptions</code></td><td>작은 창 옵션 (아래 표)</td></tr>
        <tr><td><code>token</code> <span class="tag-opt">선택</span></td><td><code>String?</code></td><td>사용자 토큰. 전체 플레이어로 전환할 때 전달합니다</td></tr>
        <tr><td><code>onResult</code> <span class="tag-opt">선택</span></td><td><code>((OnAirResult) -&gt; Unit)?</code></td><td>방송 선택 결과 (아래 표)</td></tr>
      </tbody>
    </table>
  </div>
  <p class="section-sub"><code>OnAirFloatingOptions</code></p>
  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>속성</th><th>타입</th><th>기본값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td><code>widthDp</code></td><td><code>Int</code></td><td><code>150</code></td><td>창 너비(dp). 높이는 9:16 으로 정해집니다</td></tr>
        <tr><td><code>position</code></td><td><code>OnAirFloatingPosition</code></td><td><code>BOTTOM_RIGHT</code></td><td>처음 뜨는 모서리.<br><code>TOP_LEFT</code> · <code>TOP_RIGHT</code> · <code>BOTTOM_LEFT</code> · <code>BOTTOM_RIGHT</code></td></tr>
        <tr><td><code>offsetXDp</code></td><td><code>Int</code></td><td><code>0</code></td><td>기본 여백 20dp 에 더하는 가로 여백</td></tr>
        <tr><td><code>offsetYDp</code></td><td><code>Int</code></td><td><code>0</code></td><td>기본 여백 20dp 에 더하는 세로 여백</td></tr>
        <tr><td><code>badgeImageUrl</code></td><td><code>String?</code></td><td><code>null</code></td><td>뱃지 이미지(PNG·SVG). 없으면 기본 LIVE 뱃지</td></tr>
        <tr><td><code>activityFilter</code></td><td><code>((Activity) -&gt; Boolean)?</code></td><td><code>null</code></td><td><code>false</code> 를 반환한 화면에는 작은 창을 붙이지 않습니다</td></tr>
      </tbody>
    </table>
  </div>
  <p class="section-sub"><code>OnAirResult</code></p>
  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>값</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td><code>Selected(broadcastId, broadcastStateCode)</code></td><td>방송을 골라 띄웠습니다</td></tr>
        <tr><td><code>None</code></td><td>LIVE 방송이 없거나 조회에 실패해 아무것도 띄우지 않았습니다</td></tr>
      </tbody>
    </table>
  </div>
  <p class="section-sub">제어·조회</p>
  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>메서드</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td><code>setOnAirFloatingListener(listener: OnAirFloatingListener?)</code></td><td>상태·닫힘 통지와 닫기·전체화면 가로채기를 등록합니다. <code>null</code> 이면 해제합니다 → <a class="sl-link" href="/docs/saucelive-player-android-reference-events#sl-onair">Event handler</a></td></tr>
        <tr><td><code>getOnAirFloatingState(): OnAirFloatingState</code></td><td>현재 플로팅 상태</td></tr>
        <tr><td><code>startPIPMode()</code></td><td>전체 플레이어 → 작은 창.<br>Android 13 미만이거나 작은 창으로 옮길 수 없으면 OS PIP 로 전환합니다</td></tr>
        <tr><td><code>stopPIPMode()</code></td><td>작은 창·OS PIP → 전체 플레이어.<br>백그라운드의 OS PIP 는 앱이 전면일 때만 확대됩니다</td></tr>
        <tr><td><code>closeOnAirFloating()</code></td><td><code>setOnAirInit</code> 으로 띄운 창(작은 창·전체 플레이어·OS PIP)만 완전히 닫습니다. 떠 있지 않으면 아무 동작도 하지 않습니다.<br>닫힘 원인은 <code>HOST</code>. 전체 플레이어로 되돌리는 <code>stopPIPMode()</code> 와 다릅니다</td></tr>
      </tbody>
    </table>
  </div>

  <div class="ref-group">ETC — 조회</div>
  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>메서드</th><th>반환</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td><code>getBroadcastId</code></td><td><code>String?</code></td><td>현재 재생 중인 라이브 ID</td></tr>
        <tr><td><code>getPartnerId</code></td><td><code>String?</code></td><td>초기화에 사용한 파트너 식별자</td></tr>
        <tr><td><code>getMember</code></td><td><code>Member?</code></td><td>현재 시청자 정보(닉네임·회원 식별자 등). 게스트일 때도 자동 발급된 정보가 들어 있습니다 → <a class="sl-link" href="/docs/saucelive-player-android-quickstart-auth#sl-guest">게스트도 계정이 발급됩니다</a></td></tr>
        <tr><td><code>getSessionId</code></td><td><code>String?</code></td><td>기기 단위로 유지되는 세션 식별자</td></tr>
      </tbody>
    </table>
  </div>

  <div class="note-warn">
    ⚠️ <span><strong>조회 메서드는 플레이어가 실행된 뒤에만 값이 있습니다.</strong> 초기화 전이나 실행 전에 호출하면 <code>null</code> 입니다. 화면 상태에 따라 값이 없을 수 있으므로 항상 <strong>null 검사</strong>를 하세요.</span>
  </div>
</div>

<hr class="divider">

<a href="/docs/saucelive-player-android-reference-events" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">📡 Event handler — 앱이 받을 수 있는 콜백 전체</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
