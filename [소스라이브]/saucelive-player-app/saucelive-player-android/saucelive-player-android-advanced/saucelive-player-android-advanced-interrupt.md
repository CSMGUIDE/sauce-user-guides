---
title: 재생 중 인터럽트 옵션
excerpt: '통화나 이어폰 빠짐으로 재생이 멈춘 뒤, 다시 이어 재생할지 멈춘 채 둘지 정하는 옵션입니다. 지정 방법은 확정 대기 중입니다.'
icon: ⏸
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
<title>재생 중 인터럽트 옵션 — 소스라이브 플레이어 Android SDK</title>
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
.sl-wrap .cmp-scroll{ overflow-x:auto; -webkit-overflow-scrolling:touch; margin:0 0 16px; }
.sl-wrap .cmp-table{ width:100%; border-collapse:collapse; font-size:.9rem; min-width:520px; }
.sl-wrap .cmp-table th, .sl-wrap .cmp-table td{ border:1px solid var(--border); padding:11px 13px; text-align:left; vertical-align:top; line-height:1.55; }
.sl-wrap .cmp-table thead th{ background:var(--bg); font-weight:700; color:var(--text-dark); }
.sl-wrap .cmp-table thead th.rec{ color:var(--brand); }
.sl-wrap .cmp-table td:first-child, .sl-wrap .cmp-table th:first-child{ font-weight:600; color:var(--text-dark); min-width:104px; background:var(--bg); }
.sl-wrap .cmp-rec{ display:inline-block; margin-left:6px; padding:1px 7px; border-radius:10px; font-size:.7rem; font-weight:800; background:var(--brand-light); color:var(--brand); vertical-align:middle; }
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
.sl-wrap.sl-wrap .cmp-table{ display: table !important; width: 100% !important; }
/* ── R29 방어: ReadMe .markdown-body table { display:block } 무력화 ── */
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
</style>
</head>
<body>
<div class="sl-wrap" onclick="(function(e){if(e.button!==0)return;if(e.metaKey)return;if(e.ctrlKey)return;if(e.shiftKey)return;if(e.altKey)return;if(e.defaultPrevented)return;var t=e.target;if(!t)return;if(!t.closest)return;var a=t.closest('a');if(!a)return;var h=a.getAttribute('href');if(!h)return;if(h.indexOf('/docs/')!==0)return;if(h.indexOf('#')!==-1)return;if(a.target){if(a.target!=='_self')return}var ls=document.querySelectorAll('a.rm-Sidebar-link');for(var i=0;i!==ls.length;i++){if(ls[i].getAttribute('href')===h){var p=location.pathname;e.preventDefault();ls[i].click();setTimeout(function(){if(location.pathname===p){location.href=h}},400);return}}})(event)">

<div class="page-meta">
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 5분 (읽기만)</div>
</div>

<div class="section" id="sl-what">
  <div class="section-title">다루는 상황</div>
  <p class="section-sub">시청 중에 <strong>플레이어 밖에서 끼어드는 일</strong>이 생기면 재생이 멈춥니다.<br>
  그 일이 끝난 뒤 <strong>다시 재생할지, 멈춘 채 둘지</strong>를 정하는 것이 인터럽트 옵션입니다.</p>

  <div class="table-scroll">
    <table class="cmp-table">
      <thead><tr><th>상황</th><th>재생이 멈추는 이유</th><th>끝난 뒤 시청자가 겪는 일</th></tr></thead>
      <tbody>
        <tr>
          <td><strong>이어폰·헤드셋이 빠짐</strong></td>
          <td>소리가 갑자기 스피커로 나가는 것을 막기 위해 멈춥니다</td>
          <td>다시 꽂아도 <strong>멈춘 상태</strong>입니다. 직접 재생을 눌러야 합니다</td>
        </tr>
        <tr>
          <td><strong>전화 수신·통화</strong></td>
          <td>통화 음성과 겹치지 않도록 멈춥니다</td>
          <td>통화가 끝나도 <strong>멈춘 상태</strong>입니다</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="note">
    💡 <span><strong>라이브 방송에서는 체감이 큽니다</strong> — 다시 재생을 누르는 사이에도 방송은 진행되므로, 시청자는 그 구간을 놓칩니다. 이탈로 이어지기 쉬운 지점입니다.</span>
  </div>
</div>

<div class="section" id="sl-options">
  <div class="section-title">지정할 수 있게 되는 동작</div>
  <p class="section-sub">아래 두 가지를 앱이 정할 수 있도록 준비하고 있습니다.<br>
  <strong>기본값은 「멈춘 채 둔다」</strong> 이므로, 이어서 재생하려면 앱이 켜 주어야 합니다.</p>

  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>지정 항목</th><th>기본</th><th>켜면</th></tr></thead>
      <tbody>
        <tr>
          <td>이어폰 재연결 뒤 이어 재생</td>
          <td>멈춤 유지</td>
          <td>다시 연결하면 <strong>자동으로 이어 재생</strong>합니다</td>
        </tr>
        <tr>
          <td>통화 종료 뒤 이어 재생</td>
          <td>멈춤 유지</td>
          <td>통화가 끝나면 <strong>자동으로 이어 재생</strong>합니다</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="note-info">
    💡 <span><strong>이어 재생할 때 소리를 어떻게 할지도 함께 정할 수 있습니다.</strong> 갑자기 소리가 크게 나는 것을 피하려면 <strong>음소거로 이어 재생</strong>하는 선택이 있습니다. 시청자가 직접 소리를 켜게 됩니다.</span>
  </div>

  <div class="note">
    💡 <span><strong>어느 쪽이 좋은가</strong> — 라이브 방송은 <strong>이어 재생을 켜는 편</strong>이 일반적입니다. 다만 이어폰을 뽑는 것이 「그만 보겠다」는 뜻인 경우도 있어, 서비스 성격에 맞춰 정하세요.</span>
  </div>
</div>

<div class="section" id="sl-api">
  <div class="section-title">연동 코드</div>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">Kotlin</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="c">// Application.onCreate() — 초기화 직후에 한 번만</span>
<span class="fn">SauceClient</span>.<span class="fn">init</span>(context = <span class="k">this</span>, partnerToken = <span class="s">"발급받은 파트너 토큰"</span>)

<span class="c">// 이어폰을 다시 꽂으면 이어 재생 (음소거로 시작)</span>
<span class="fn">SauceClient</span>.<span class="fn">setResumeOnHeadphoneReconnected</span>(resume = <span class="k">true</span>, muted = <span class="k">true</span>)

<span class="c">// 통화가 끝나면 이어 재생</span>
<span class="fn">SauceClient</span>.<span class="fn">setResumeOnCallEnded</span>(resume = <span class="k">true</span>)</pre>
  </div>

  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>기본</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td><code>resume</code></td><td><code>Boolean</code></td><td><code>false</code></td><td><code>true</code> 면 방해가 끝난 뒤 자동으로 이어 재생합니다</td></tr>
        <tr><td><code>muted</code></td><td><code>Boolean</code></td><td><code>false</code></td><td><code>true</code> 면 <strong>음소거 상태로</strong> 이어 재생합니다.<br>갑자기 소리가 커지는 것을 피할 때 사용합니다</td></tr>
      </tbody>
    </table>
  </div>

  <div class="note-warn">
    ⚠️ <span><strong>통화 감지에는 권한이 필요할 수 있습니다.</strong> 통화 상태를 알아내려면 Android 에서 <code>READ_PHONE_STATE</code> 권한이 필요합니다. 현재 SDK 는 <a class="sl-link" href="/docs/saucelive-player-android-quickstart-install">별도 Manifest 작업이 없지만</a>, 이 기능이 들어오면 <strong>앱에 권한 선언과 사용자 동의가 추가될 수 있습니다.</strong> 확정 시 이 페이지에 반영됩니다.</span>
  </div>

  <div class="note-info">
    💡 <span><strong>먼저 적용해야 한다면</strong> — <a class="sl-link" href="mailto:csm@mobidoo.co.kr" target="_blank" rel="noopener noreferrer">담당자</a>에게 문의하면 현재 사용 가능한 방법을 안내받을 수 있습니다.</span>
  </div>
</div>

<hr class="divider">

<a href="/docs/saucelive-player-android-advanced-mute" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🔇 음소거 상태 유지</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
