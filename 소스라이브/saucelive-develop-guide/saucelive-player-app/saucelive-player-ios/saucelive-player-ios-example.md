---
title: Example
excerpt: '플레이어를 띄우고 이벤트를 처리하는 가장 작은 예제입니다. `AppDelegate` 초기화와 플레이어를 담을 화면 하나로 구성됩니다.'
icon: 🧪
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
<title>Example — 소스라이브 플레이어 iOS SDK</title>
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
.step-list { list-style: none; display: flex; flex-direction: column; gap: 0; }
.order-list { list-style: none; display: flex; flex-direction: column; gap: 8px; }
.order-item {
  display: flex; align-items: flex-start; gap: 14px;
  padding: 16px 18px; border: 1.5px solid var(--border); border-radius: 10px;
  background: var(--surface); transition: border-color .18s, box-shadow .18s;
}
.order-item:hover { border-color: var(--brand); box-shadow: 0 4px 18px rgba(255,95,0,.08); }
.order-num {
  flex-shrink: 0; margin-top: 2px; width: 28px; height: 28px; border-radius: 50%;
  background: var(--brand); color: #fff; font-size: .8rem; font-weight: 800;
  display: flex; align-items: center; justify-content: center; line-height: 1;}
.order-text { flex: 1; min-width: 0; }
.order-text strong { font-weight: 700; display: block; margin-bottom: 3px; font-size: .98rem; color: var(--text-dark); }
.order-text span { color: var(--text-mid); font-size: .88rem; }
.order-arrow { margin-left: auto; font-size: 16px; color: var(--brand); flex-shrink: 0; align-self: center; }
.step-item { display: flex; align-items: flex-start; gap: 16px; padding: 16px 0; border-bottom: 1px solid var(--border); }
.step-item:last-child { border-bottom: none; }
.step-num {
  flex-shrink: 0; width: 26px; height: 26px; border-radius: 50%;
  background: var(--brand-light); color: var(--brand);
  font-size: .82rem; font-weight: 800; line-height: 26px; text-align: center;
}
.step-body { flex: 1; font-size: .93rem; color: var(--text-mid); line-height: 1.65; }
.step-body strong { color: var(--text-dark); font-weight: 700; }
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
.sl-wrap .ref-scroll{ overflow-x:auto; -webkit-overflow-scrolling:touch; margin:0 0 18px; }
.sl-wrap .ref-table{ width:100%; border-collapse:collapse; font-size:.88rem; min-width:520px; }
.sl-wrap .ref-table th, .sl-wrap .ref-table td{ border:1px solid var(--border); padding:11px 13px; text-align:left; vertical-align:top; line-height:1.6; }
.sl-wrap .ref-table thead th{ background:var(--bg); font-weight:700; color:var(--text-dark); }
.sl-wrap .ref-table td:first-child{ background:var(--bg); font-weight:600; color:var(--text-dark); }
.file-label { font-size:.78rem; font-weight:800; color:var(--brand); letter-spacing:.03em; margin:22px 0 8px; }
.file-label:first-of-type { margin-top:0; }
.sl-wrap.sl-wrap .step-list{ list-style: none !important; padding-left: 0 !important; margin: 0 !important; }
.sl-wrap.sl-wrap .step-list > li + li{ margin-top: 0 !important; }
.sl-wrap.sl-wrap .order-list{ list-style: none !important; padding-left: 0 !important; margin: 0 !important; }
.sl-wrap.sl-wrap .order-list > li + li{ margin-top: 0 !important; }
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
    <div class="meta-chip"><span>📄</span> 복사해서 바로 쓸 수 있는 최소 예제</div>
    <div class="meta-chip"><span>📋</span> 필요한 값: appKey · 라이브 ID</div>
</div>

<div class="section" id="sl-minimal">
  <div class="section-title">최소 통합 예제</div>
  <p class="section-sub">플레이어를 띄우고 이벤트를 처리하는 <strong>가장 작은 예제</strong>입니다.<br>
  구성은 파일 두 개입니다 — 초기화용 <code>AppDelegate</code> 와 플레이어를 담을 화면 하나.</p>

  <div class="note-info">
    📘 <span><strong>이 예제는 게스트 시청 기준</strong>입니다. 회원으로 시청하려면 <code>token</code> 에 사용자 토큰을 넣으세요. → <a class="sl-link" href="/docs/saucelive-player-ios-quickstart-auth">3. 사용자 인증하기</a></span>
  </div>
</div>

<div class="section" id="sl-appdelegate">
  <div class="section-title">① AppDelegate 초기화</div>
  <p class="section-sub">앱이 시작될 때 한 번만 호출합니다.</p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">Swift</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="k">import</span> UIKit
<span class="k">import</span> SauceSDK

@main
<span class="k">class</span> AppDelegate: UIResponder, UIApplicationDelegate {

    <span class="k">func</span> <span class="fn">application</span>(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: <span class="k">Any</span>]?
    ) -&gt; <span class="k">Bool</span> {
        <span class="fn">SauceClient</span>.<span class="fn">initInstance</span>(
            appKey: <span class="s">"발급받은 appKey"</span>,
            apiHost: <span class="v">.stage</span>
        )
        <span class="fn">SauceClient</span>.<span class="fn">setLivePlayerCallback</span>(<span class="k">self</span>)
        <span class="k">return true</span>
    }
}</pre>
  </div>
  <div class="note-limit">
    ❗ <span><strong>appKey 를 소스 코드에 그대로 적지 마세요</strong> — 저장소에 올라가면 유출됩니다. 빌드 설정이나 서버에서 주입하는 방식을 쓰고, 위 예제의 문자열은 <strong>어디에 넣는지 보여 주기 위한 자리 표시</strong>입니다.</span>
  </div>
</div>

<div class="section" id="sl-vc">
  <div class="section-title">② 플레이어 화면 전체 코드</div>
  <p class="section-sub">이 화면을 모달이나 내비게이션으로 띄우면 플레이어가 실행됩니다.</p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">Swift</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="k">import</span> UIKit
<span class="k">import</span> SauceSDK

<span class="k">class</span> LivePlayerVC: UIViewController {

    <span class="k">private let</span> broadcastID: <span class="k">String</span>
    <span class="k">private let</span> userToken: <span class="k">String</span>?
    <span class="k">private var</span> player: SauceLivePlayerClient?

    <span class="k">init</span>(broadcastID: <span class="k">String</span>, userToken: <span class="k">String</span>? = <span class="k">nil</span>) {
        <span class="k">self</span>.broadcastID = broadcastID
        <span class="k">self</span>.userToken = userToken
        <span class="k">super</span>.<span class="fn">init</span>(nibName: <span class="k">nil</span>, bundle: <span class="k">nil</span>)
    }

    <span class="k">required init</span>?(coder: NSCoder) { <span class="fn">fatalError</span>() }

    <span class="k">override func</span> <span class="fn">viewDidLoad</span>() {
        <span class="k">super</span>.<span class="fn">viewDidLoad</span>()
        view.backgroundColor = .black

        <span class="c">// 초기화 · appKey 거부 확인 — 초기화 없이 getInstance 를 부르면 앱이 종료됩니다</span>
        <span class="k">guard</span> <span class="fn">SauceClient</span>.isInitialized,
              <span class="fn">SauceClient</span>.<span class="fn">isLiveEnabled</span>() <span class="k">else</span> {
            <span class="fn">dismiss</span>(animated: <span class="k">true</span>)
            <span class="k">return</span>
        }

        <span class="c">// 콜백은 AppDelegate 에 한 번 등록해 두었습니다</span>
        player = <span class="fn">SauceClient</span>.<span class="fn">startLivePlayer</span>(broadcastID: broadcastID, token: userToken, from: <span class="k">self</span>)
    }
}</pre>
  </div>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">Swift — 앱 전체 콜백</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="k">extension</span> AppDelegate: LivePlayerCallback {
    <span class="k">func</span> <span class="fn">onLoginRequest</span>() {}   <span class="c">// 필수 선언. context 판을 구현하면 호출되지 않습니다</span>
    <span class="k">func</span> <span class="fn">onLoginRequest</span>(context: LoginRequestContext) {
        <span class="fn">presentLoginScreen</span> { <span class="fn">SauceClient</span>.<span class="fn">updateAccessToken</span>($0) }
    }
    <span class="k">func</span> <span class="fn">onClose</span>(reason: PlayerCloseReason) {
        topViewController?.<span class="fn">dismiss</span>(animated: <span class="k">true</span>)
    }
    <span class="k">func</span> <span class="fn">onProductClick</span>(info: ProductClickInfo) -&gt; <span class="k">Bool</span> {
        <span class="fn">openProductScreen</span>(info.url); <span class="k">return true</span>
    }
    <span class="k">func</span> <span class="fn">onCouponDownload</span>(couponCode: String) { <span class="fn">issueCoupon</span>(couponCode) }
}</pre>
  </div>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">Swift — 띄우는 쪽</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="k">let</span> vc = <span class="fn">LivePlayerVC</span>(broadcastID: <span class="s">"어드민에서 확인한 라이브 ID"</span>)
vc.modalPresentationStyle = .fullScreen
<span class="fn">present</span>(vc, animated: <span class="k">true</span>)</pre>
  </div>
</div>

<div class="section" id="sl-notes">
  <div class="section-title">예제에서 짚어둘 것</div>

  <ul class="step-list">
    <li class="step-item">
      <div class="step-num">1</div>
      <div class="step-body"><strong>콜백을 <code>AppDelegate</code> 에 한 번 등록</strong>했습니다. 앱 전체 콜백이므로 플레이어마다 다시 붙이지 않습니다.</div>
    </li>
    <li class="step-item">
      <div class="step-num">2</div>
      <div class="step-body"><strong><code>apiHost: .stage</code> 로 두었습니다</strong> — 연동·테스트 단계라 테스트 서버를 씁니다. <strong>실제 방송을 보려면 <code>.prod</code> 로 바꿉니다.</strong></div>
    </li>
    <li class="step-item">
      <div class="step-num">3</div>
      <div class="step-body"><strong>초기화와 appKey 거부 여부를 <code>guard</code> 로 확인</strong>했습니다. 초기화하지 않고 <code>getInstance</code> 를 부르면 앱이 종료됩니다.</div>
    </li>
  </ul>
</div>

<div class="section" id="sl-next">
  <div class="section-title">여기서 더 나아가려면</div>

  <ul class="order-list">
    <li><a href="/docs/saucelive-player-ios-features-coupon" class="order-item">
      <div class="order-num">🎟</div>
      <div class="order-text"><strong>쿠폰 연동</strong><span>쿠폰 타입별로 앱에서 처리하기</span></div>
      <span class="order-arrow">→</span>
    </a></li>
    <li><a href="/docs/saucelive-player-ios-features-pip-switch" class="order-item">
      <div class="order-num">📱</div>
      <div class="order-text"><strong>PIP</strong><span>작은 창으로 시청 이어가기 · 바로 시작하기</span></div>
      <span class="order-arrow">→</span>
    </a></li>
    <li><a href="/docs/saucelive-player-ios-reference" class="order-item">
      <div class="order-num">📘</div>
      <div class="order-text"><strong>API Reference</strong><span>메서드·콜백 전체 목록</span></div>
      <span class="order-arrow">→</span>
    </a></li>
  </ul>
</div>

<hr class="divider">

<a href="/docs/saucelive-player-ios-quickstart" class="nav-next">
  <div>
    <div class="nav-next-label">단계별로 보려면</div>
    <div class="nav-next-title">🚀 Quickstart — 필수 5단계</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
