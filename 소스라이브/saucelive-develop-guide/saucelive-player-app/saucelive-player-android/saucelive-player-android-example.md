---
title: Example
excerpt: '플레이어를 띄우고 이벤트를 처리하는 가장 작은 예제입니다. 초기화용 `Application` 과 플레이어를 실행할 화면, 파일 두 개로 구성됩니다.'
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
<title>Example — 소스라이브 플레이어 Android SDK</title>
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
.sl-wrap .ref-scroll{ overflow-x:auto; -webkit-overflow-scrolling:touch; margin:0 0 18px; }
.sl-wrap .ref-table{ width:100%; border-collapse:collapse; font-size:.88rem; min-width:520px; }
.sl-wrap .ref-table th, .sl-wrap .ref-table td{ border:1px solid var(--border); padding:11px 13px; text-align:left; vertical-align:top; line-height:1.6; }
.sl-wrap .ref-table thead th{ background:var(--bg); font-weight:700; color:var(--text-dark); }
.sl-wrap .ref-table td:first-child{ background:var(--bg); font-weight:600; color:var(--text-dark); }
.file-label { font-size:.78rem; font-weight:800; color:var(--brand); letter-spacing:.03em; margin:22px 0 8px; }
.file-label:first-of-type { margin-top:0; }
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
    <div class="meta-chip"><span>📄</span> 파일 2개로 끝나는 최소 예제</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: appKey · 라이브 ID</div>
</div>

<div class="section" id="sl-intro">
  <div class="section-title">최소 통합 예제</div>
  <p class="section-sub">플레이어를 띄우고 앱이 받아야 할 이벤트를 처리하는 <strong>가장 작은 형태</strong>입니다.<br>
  구성은 파일 두 개입니다 — 초기화용 <code>Application</code> 과 플레이어를 실행할 화면 하나.</p>

  <div class="note-info">
    📘 <span><strong>단계별 설명이 필요하면</strong> — 이 예제는 전체 그림을 보기 위한 것입니다. 각 부분의 이유와 선택지는 <a class="sl-link" href="/docs/saucelive-player-android-quickstart">Quickstart</a> 에서 다룹니다.</span>
  </div>
</div>

<div class="section" id="sl-code">
  <div class="section-title">전체 코드</div>

  <div class="file-label">① MyApplication.kt — 앱 시작 시 한 번</div>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">Kotlin</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="k">import</span> android.app.Application
<span class="k">import</span> com.mobidoo.sauce.SauceClient

<span class="k">class</span> MyApplication : Application() {
    <span class="k">override</span> <span class="k">fun</span> <span class="fn">onCreate</span>() {
        <span class="k">super</span>.<span class="fn">onCreate</span>()

        <span class="fn">SauceClient</span>.<span class="fn">init</span>(
            context     = <span class="k">this</span>,
            appKey      = <span class="s">"발급받은 appKey"</span>,
            environment = <span class="s">"stage"</span>    <span class="c">// 테스트 환경. 실제 서비스에서는 "prod"</span>
        )
    }
}</pre>
  </div>
  <div class="note-limit">
    ❗ <span><strong>appKey 를 소스 코드에 그대로 적지 마세요</strong> — 저장소에 올라가면 유출됩니다. 빌드 설정이나 서버에서 주입하는 방식을 쓰고, 위 예제의 문자열은 <strong>어디에 넣는지 보여 주기 위한 자리 표시</strong>입니다.</span>
  </div>

  <div class="file-label">② LiveActivity.kt — 플레이어 실행 + 이벤트 처리</div>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">Kotlin</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="k">import</span> androidx.appcompat.app.AppCompatActivity
<span class="k">import</span> android.os.Bundle
<span class="k">import</span> com.mobidoo.sauce.SauceClient
<span class="k">import</span> com.mobidoo.saucecore.callbacklistener.LivePlayerCallbackListener

<span class="k">class</span> LiveActivity : AppCompatActivity() {

    <span class="k">override</span> <span class="k">fun</span> <span class="fn">onCreate</span>(savedInstanceState: Bundle?) {
        <span class="k">super</span>.<span class="fn">onCreate</span>(savedInstanceState)
        <span class="fn">setContentView</span>(R.layout.activity_live)

        <span class="c">// 1) 이벤트 리스너를 먼저 등록합니다</span>
        <span class="fn">registerCallbacks</span>()

        <span class="c">// 2) 플레이어를 실행합니다</span>
        findViewById&lt;Button&gt;(R.id.btn_watch).<span class="fn">setOnClickListener</span> {
            <span class="fn">SauceClient</span>.<span class="fn">startLivePlayer</span>(
                context     = <span class="k">this</span>,
                broadcastId = <span class="s">"어드민에서 확인한 라이브 ID"</span>,
                token       = <span class="s">"앱이 보관한 사용자 토큰"</span>   <span class="c">// 없으면 null → 게스트로 시청</span>
            )
        }
    }

    <span class="k">private</span> <span class="k">fun</span> <span class="fn">registerCallbacks</span>() {
        <span class="fn">SauceClient</span>.<span class="fn">setLivePlayerCallbackListener</span>(<span class="k">object</span> : LivePlayerCallbackListener {

            <span class="c">// 게스트가 회원 기능을 시도했을 때. 플레이어는 열린 채로 유지됩니다</span>
            <span class="k">override</span> <span class="k">fun</span> <span class="fn">onLoginRequest</span>() {}   <span class="c">// 필수 선언. context 판을 구현하면 호출되지 않습니다</span>
            <span class="k">override</span> <span class="k">fun</span> <span class="fn">onLoginRequest</span>(context: LoginRequestContext) {
                <span class="fn">startActivity</span>(Intent(<span class="k">this</span>@LiveActivity, LoginActivity::<span class="k">class</span>.java))
                <span class="c">// 로그인 후: SauceClient.updateAccessToken(newToken)</span>
            }

            <span class="c">// 상품을 눌러 구매 페이지로 갈 때. 등록하지 않으면 이동하지 않습니다</span>
            <span class="k">override</span> <span class="k">fun</span> <span class="fn">onProductClick</span>(info: ProductClickInfo): Boolean {
                <span class="fn">openProductScreen</span>(info.url)
                <span class="k">return</span> <span class="k">true</span>
            }

            <span class="k">override</span> <span class="k">fun</span> <span class="fn">onCart</span>(productId: String) {
                <span class="k">if</span> (productId.<span class="fn">isBlank</span>()) <span class="k">return</span>      <span class="c">// 어드민에 상품 ID 가 없으면 빈 값이 옵니다</span>
                cartRepository.<span class="fn">add</span>(productId)
            }

            <span class="k">override</span> <span class="k">fun</span> <span class="fn">onCouponDownload</span>(couponCode: String) {
                couponRepository.<span class="fn">issue</span>(couponCode)
            }
        })
    }
}</pre>
  </div>
</div>

<div class="section" id="sl-points">
  <div class="section-title">예제에서 짚어둘 것</div>

  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>지점</th><th>이유</th></tr></thead>
      <tbody>
        <tr>
          <td>appKey 를 소스에 직접 쓰지 않음</td>
          <td>appKey 는 <strong>빌드 설정이나 보안 저장소에서 주입</strong>하세요. 소스에 넣으면 앱을 분석해 꺼낼 수 있습니다</td>
        </tr>
        <tr>
          <td>리스너를 먼저 등록</td>
          <td>플레이어를 실행한 뒤 등록하면 <strong>초기 이벤트를 놓칠 수 있습니다</strong></td>
        </tr>
        <tr>
          <td><code>onLoginRequest</code> 에서 화면 이동</td>
          <td><strong>플레이어는 열린 채로 유지됩니다.</strong> 로그인 후 <code>updateAccessToken</code> 을 호출하세요</td>
        </tr>
        <tr>
          <td><code>productId</code> 빈 값 검사</td>
          <td>어드민에 상품 ID 를 입력하지 않았다면 <strong>빈 문자열</strong>이 전달됩니다</td>
        </tr>
        <tr>
          <td>디버그 빌드에서 테스트 환경</td>
          <td>연동·테스트 중에는 <code>environment = "stage"</code> 로 두어 테스트 데이터가 실제 집계에 섞이지 않게 하세요. <strong>실제 서비스 배포 전에 <code>"prod"</code> 로 바꿉니다</strong></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

<div class="section" id="sl-next">
  <div class="section-title">여기서 더 나아가려면</div>

  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>하고 싶은 것</th><th>참고</th></tr></thead>
      <tbody>
        <tr><td>회원으로 시청하게 하기</td><td><a class="sl-link" href="/docs/saucelive-player-android-quickstart-auth">3. 사용자 인증하기</a></td></tr>
        <tr><td>다른 화면으로 이동해도 시청 유지</td><td><a class="sl-link" href="/docs/saucelive-player-android-features-pip-switch">D. PIP로 전환하기</a></td></tr>
        <tr><td>콜백·메서드 전체 목록</td><td><a class="sl-link" href="/docs/saucelive-player-android-reference">API Reference</a></td></tr>
      </tbody>
    </table>
  </div>
</div>

<hr class="divider">

<a href="/docs/saucelive-player-android-quickstart" class="nav-next">
  <div>
    <div class="nav-next-label">단계별로 보려면</div>
    <div class="nav-next-title">🚀 Quickstart — 필수 5단계를 순서대로</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
