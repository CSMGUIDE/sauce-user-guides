---
title: Event handler
excerpt: '플레이어가 앱에 알려 주는 콜백의 전체 목록입니다. 각 콜백이 언제 호출되고 어떤 값이 오는지, 호출 뒤 플레이어가 유지되는지 닫히는지를 함께 다룹니다.'
icon: 📡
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
<title>Event handler — 소스라이브 플레이어 Android SDK</title>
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
</style>
</head>
<body>
<div class="sl-wrap" onclick="(function(e){if(e.button!==0)return;if(e.metaKey)return;if(e.ctrlKey)return;if(e.shiftKey)return;if(e.altKey)return;if(e.defaultPrevented)return;var t=e.target;if(!t)return;if(!t.closest)return;var a=t.closest('a');if(!a)return;var h=a.getAttribute('href');if(!h)return;if(h.indexOf('/docs/')!==0)return;if(h.indexOf('#')!==-1)return;if(a.target){if(a.target!=='_self')return}var ls=document.querySelectorAll('a.rm-Sidebar-link');for(var i=0;i!==ls.length;i++){if(ls[i].getAttribute('href')===h){var p=location.pathname;e.preventDefault();ls[i].click();setTimeout(function(){if(location.pathname===p){location.href=h}},400);return}}})(event)">

<div class="page-meta">
    <div class="meta-chip"><span>📡</span> 콜백 4개</div>
</div>

<div class="section" id="sl-list">
  <div class="section-title">콜백 전체</div>
  <p class="section-sub">플레이어가 앱에 알려 주는 이벤트입니다.</p>

  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>콜백</th><th>전달값</th><th>언제 호출되나</th><th>플레이어</th></tr></thead>
      <tbody>
        <tr>
          <td><code>onLoginRequest</code></td>
          <td>없음</td>
          <td>게스트 참여가 허용되지 않은 방송에서 <strong>게스트가 채팅을 시도</strong>하고 로그인 안내를 확인했을 때<br>
              → <a class="sl-link" href="/docs/saucelive-player-android-quickstart-auth#sl-login-request">로그인이 필요한 순간 처리하기</a></td>
          <td><strong>닫힘</strong><br>로그인 후 다시 실행해야 합니다</td>
        </tr>
        <tr>
          <td><code>onCouponDownload</code></td>
          <td><code>couponCode: String</code><br>어드민에 등록한 쿠폰 코드</td>
          <td><code>download</code> 타입 쿠폰을 시청자가 받았을 때<br>
              → <a class="sl-link" href="/docs/saucelive-player-android-features-coupon">A. 쿠폰 사용하기</a></td>
          <td>유지</td>
        </tr>
        <tr>
          <td><code>onCouponCustom</code></td>
          <td><code>couponData: String</code><br>어드민에 등록한 데이터. <strong>형식이 정해져 있지 않습니다</strong></td>
          <td><code>custom</code> 타입 쿠폰을 시청자가 받았을 때</td>
          <td>유지</td>
        </tr>
        <tr>
          <td><code>onCart</code></td>
          <td><code>productId: String</code><br>어드민에 등록한 상품 ID. <strong>비어 있을 수 있습니다</strong></td>
          <td>시청자가 <strong>장바구니 담기</strong>를 눌렀을 때<br>
              → <a class="sl-link" href="/docs/saucelive-player-android-quickstart-product">5. 상품 클릭 관리</a></td>
          <td>유지</td>
        </tr>
        <tr>
          <td><code>onProductClick</code></td>
          <td>이동할 <strong>구매 페이지 주소</strong></td>
          <td>시청자가 <strong>상품·배너를 눌러 구매 페이지로 이동</strong>할 때<br>
              등록하지 않으면 플레이어가 외부 브라우저로 엽니다<br>
              → <a class="sl-link" href="/docs/saucelive-player-android-quickstart-product">5. 상품 클릭 관리</a></td>
          <td>유지</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

<div class="section" id="sl-code">
  <div class="section-title">등록 방법</div>
  <p class="section-sub">플레이어를 실행하기 전에 등록합니다.</p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">Kotlin</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="fn">SauceClient</span>.<span class="fn">setLivePlayerCallbackListener</span>(<span class="k">object</span> : LivePlayerCallbackListener {
    <span class="k">override</span> <span class="k">fun</span> <span class="fn">onLoginRequest</span>() { }
    <span class="k">override</span> <span class="k">fun</span> <span class="fn">onCouponDownload</span>(couponCode: String) { }
    <span class="k">override</span> <span class="k">fun</span> <span class="fn">onCouponCustom</span>(couponData: String) { }
    <span class="k">override</span> <span class="k">fun</span> <span class="fn">onCart</span>(productId: String) { }
})</pre>
  </div>

  <div class="note-warn">
    ⚠️ <span><strong>인터페이스라 선언한 콜백을 모두 구현해야 합니다.</strong> 쓰지 않는 것도 빈 본문으로 둡니다. <code>onProductClick</code> 을 쓴다면 이 목록에 함께 넣으세요.</span>
  </div>
</div>

<div class="section" id="sl-none">
  <div class="section-title">콜백으로 오지 않는 것</div>
  <p class="section-sub">아래는 콜백 자체가 없습니다. 플레이어가 자체 처리하거나 앱이 개입할 수 없습니다.</p>

  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>이벤트</th><th>현재 동작</th></tr></thead>
      <tbody>
        <tr><td>플레이어 종료·닫기</td><td>플레이어가 스스로 정리합니다. 앱에 알리지 않습니다</td></tr>
        <tr><td>오류 발생</td><td>로그에 남습니다 → <a class="sl-link" href="/docs/saucelive-player-android-reference-errors">Error codes</a></td></tr>
        <tr><td>채팅 메시지</td><td>플레이어가 자체 처리. 송·수신 모두 불가 → <a class="sl-link" href="/docs/saucelive-player-android-quickstart-chat">4. 채팅 사용하기</a></td></tr>
        <tr><td>쿠폰 (download·custom 외)</td><td>플레이어가 자체 처리 → <a class="sl-link" href="/docs/saucelive-player-android-features-coupon">A. 쿠폰 사용하기</a></td></tr>
        <tr><td>닉네임 변경</td><td>플레이어가 자체 처리</td></tr>
      </tbody>
    </table>
  </div>

  <div class="note-info">
    💡 <span><strong>iOS 와 다릅니다</strong> — 상품·쿠폰 콜백은 양쪽 모두 제공하지만, <strong>iOS 는 오류·닫기 콜백을 더 제공</strong>합니다. 플랫폼 차이는 <a class="sl-link" href="/docs/saucelive-player-app">APP 개발 가이드 (SDK)</a>에서 확인하세요.</span>
  </div>
</div>

<hr class="divider">

<a href="/docs/saucelive-player-android-reference-errors" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🚨 Error codes — 오류를 확인하는 방법</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
