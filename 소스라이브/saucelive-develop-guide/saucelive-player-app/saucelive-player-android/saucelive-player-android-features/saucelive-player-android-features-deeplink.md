---
title: F. 딥링크 연동하기
excerpt: '링크를 눌러 앱이 열렸을 때 해당 방송으로 바로 들어가게 합니다. SDK 전용 기능은 없고, 앱이 링크에서 라이브 ID 를 꺼내 `startLivePlayer()` 를 호출하는 흐름입니다.'
icon: 🧭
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
<title>F. 딥링크 연동하기 — 소스라이브 플레이어 Android SDK</title>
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
.t  { color: #6ee7b7; }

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

/* ── R29 방어: ReadMe .markdown-body table { display:block } 무력화 ── */
.sl-wrap.sl-wrap .param-table{ display: table !important; width: 100% !important; }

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
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 15분</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: <a class="sl-link" href="/docs/saucelive-player-android-quickstart-player">2. 플레이어 실행하기</a></div>
</div>

<div class="section" id="sl-what">
  <div class="section-title">앱이 하는 일과 SDK 가 하는 일</div>
  <p class="section-sub">딥링크로 방송에 바로 들어오게 하려면 두 가지가 필요합니다.<br>
  <strong>SDK 가 제공하는 딥링크 전용 기능은 없습니다.</strong> 앱이 링크를 받아 라이브 ID 를 꺼낸 뒤, <a class="sl-link" href="/docs/saucelive-player-android-quickstart-player">2. 플레이어 실행하기</a> 와 같은 방법으로 <code>startLivePlayer()</code> 를 호출합니다.</p>
</div>

<div class="section" id="sl-uri">
  <div class="section-title">1. 링크 주소 정하기</div>
  <p class="section-sub">고객사 앱의 App Scheme 또는 App Link 를 등록해 특정 링크로 플레이어를 실행합니다.<br>
  예를 들어 이런 형태를 쓸 수 있습니다.</p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">URI</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre>myapp://live?broadcastId=123456</pre>
  </div>

  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>구성</th><th>역할</th></tr></thead>
      <tbody>
        <tr><td><code>myapp</code></td><td>고객사에서 사용하는 App Scheme. <strong>앱 환경에 맞게 정의합니다</strong></td></tr>
        <tr><td><code>live</code></td><td>라이브 방송 진입을 구분하기 위한 Host</td></tr>
        <tr><td><code>broadcastId</code></td><td>실행할 라이브 ID</td></tr>
      </tbody>
    </table>
  </div>

  <div class="note">
    📌 <span><strong>배포용 링크 주소 체계는 먼저 확인하세요</strong> — 어떤 도메인·경로로 방송 링크를 내보낼지는 서비스마다 다릅니다. <a class="sl-link" href="mailto:csm@mobidoo.co.kr" target="_blank" rel="noopener noreferrer">담당자</a>에게 확인한 뒤 등록하세요.</span>
  </div>
</div>

<div class="section" id="sl-manifest">
  <div class="section-title">2. AndroidManifest.xml 에 등록하기</div>
  <p class="section-sub">딥링크를 전달받을 Activity 에 <code>intent-filter</code> 를 추가합니다.</p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">XML</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="t">&lt;activity</span>
    <span class="k">android:name</span>=<span class="s">".DeepLinkActivity"</span>
    <span class="k">android:exported</span>=<span class="s">"true"</span><span class="t">&gt;</span>

    <span class="t">&lt;intent-filter&gt;</span>
        <span class="t">&lt;action</span> <span class="k">android:name</span>=<span class="s">"android.intent.action.VIEW"</span> <span class="t">/&gt;</span>

        <span class="t">&lt;category</span> <span class="k">android:name</span>=<span class="s">"android.intent.category.DEFAULT"</span> <span class="t">/&gt;</span>
        <span class="t">&lt;category</span> <span class="k">android:name</span>=<span class="s">"android.intent.category.BROWSABLE"</span> <span class="t">/&gt;</span>

        <span class="t">&lt;data</span>
            <span class="k">android:scheme</span>=<span class="s">"myapp"</span>
            <span class="k">android:host</span>=<span class="s">"live"</span> <span class="t">/&gt;</span>
    <span class="t">&lt;/intent-filter&gt;</span>

<span class="t">&lt;/activity&gt;</span></pre>
  </div>

  <div class="note-info">
    📘 <span><strong>이것은 앱 자신의 Activity 설정입니다.</strong> SDK 를 쓰기 위한 선언이 아닙니다. SDK 가 필요로 하는 Manifest 선언은 <a class="sl-link" href="/docs/saucelive-player-android-quickstart-player#sl-manifest">이미 SDK 안에 포함</a>돼 있어 따로 추가할 것이 없습니다.</span>
  </div>
</div>

<div class="section" id="sl-code">
  <div class="section-title">3. 라이브 ID 를 꺼내 실행하기</div>
  <p class="section-sub">등록한 Activity 에서 전달받은 URI 의 <code>broadcastId</code> 를 추출한 뒤 <code>startLivePlayer()</code> 를 호출합니다.</p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">Kotlin</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="k">class</span> <span class="fn">DeepLinkActivity</span> : AppCompatActivity() {

    <span class="k">override fun</span> <span class="fn">onCreate</span>(savedInstanceState: Bundle?) {
        <span class="k">super</span>.<span class="fn">onCreate</span>(savedInstanceState)
        <span class="fn">handleDeepLink</span>(intent)
    }

    <span class="k">private fun</span> <span class="fn">handleDeepLink</span>(intent: Intent?) {
        <span class="k">val</span> uri = intent?.data
        <span class="k">val</span> broadcastId = uri?.<span class="fn">getQueryParameter</span>(<span class="s">"broadcastId"</span>)

        <span class="k">if</span> (broadcastId.<span class="fn">isNullOrBlank</span>()) {
            <span class="fn">finish</span>()
            <span class="k">return</span>
        }

        <span class="fn">SauceClient</span>.<span class="fn">startLivePlayer</span>(
            context     = <span class="k">this</span>,
            broadcastId = broadcastId,
            token       = <span class="k">null</span>
        )

        <span class="fn">finish</span>()
    }
}</pre>
  </div>

  <div class="note-info">
    📘 <span><strong>회원으로 진입시키려면</strong> — 앱에서 로그인한 사용자의 토큰을 조회해 <code>token</code> 에 함께 전달하세요. <code>null</code> 이면 게스트로 시청합니다. → <a class="sl-link" href="/docs/saucelive-player-android-quickstart-auth">3. 사용자 인증하기</a></span>
  </div>
</div>

<hr class="divider">

<a href="/docs/saucelive-player-android-advanced" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">⚙️ 고급 설정 — 세부 동작 조정하기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
