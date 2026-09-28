---
title: Error codes
excerpt: '오류는 `onError` 콜백으로 전달되고 로그에도 남습니다. 코드는 만 단위 그룹으로 나뉘며, 각 코드마다 플레이어가 어떻게 되는지와 앱이 할 일을 함께 다룹니다.'
icon: 🚨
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
<title>Error codes — 소스라이브 플레이어 iOS SDK</title>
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
.sl-wrap .diag-table{ width:100%; border-collapse:collapse; font-size:.9rem; min-width:560px; }
.sl-wrap .diag-table th, .sl-wrap .diag-table td{ border:1px solid var(--border); padding:11px 13px; text-align:left; vertical-align:top; line-height:1.5; }
.sl-wrap .diag-table thead th{ background:var(--bg); font-weight:700; color:var(--text-dark); }
.sl-wrap .diag-table td:first-child{ font-weight:600; color:var(--text-dark); min-width:150px; }
.sl-wrap .diag-table code{ white-space:nowrap; }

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
/* ── 레퍼런스·진단 표 ── */
.sl-wrap .ref-scroll{ overflow-x:auto; -webkit-overflow-scrolling:touch; margin:0 0 20px; }
.sl-wrap .ref-table{ width:100%; border-collapse:collapse; font-size:.88rem; min-width:600px; }
.sl-wrap .ref-table th, .sl-wrap .ref-table td{ border:1px solid var(--border); padding:11px 13px; text-align:left; vertical-align:top; line-height:1.6; }
.sl-wrap .ref-table thead th{ background:var(--bg); font-weight:700; color:var(--text-dark); }
.sl-wrap .ref-table td:first-child{ background:var(--bg); font-weight:600; color:var(--text-dark); }
.sl-wrap .ref-table code{ white-space:nowrap; }
.ref-group { font-size:.82rem; font-weight:800; color:var(--brand); letter-spacing:.03em; margin:26px 0 10px; }
.ref-group:first-of-type { margin-top:0; }
.sl-wrap.sl-wrap .step-list{ list-style: none !important; padding-left: 0 !important; margin: 0 !important; }
.sl-wrap.sl-wrap .step-list > li + li{ margin-top: 0 !important; }
/* ── R29 방어: ReadMe .markdown-body table { display:block } 무력화 ──
   main.css 가 모든 <table> 을 display:block 으로 만든다. 그러면 내부에
   anonymous table box 가 생겨 **셀이 내용 크기로 축소**되고, width:100% 는
   block 인 <table> 에만 적용돼 표가 좁게 그려진다.
   내용이 긴 표는 우연히 넓어 보여 눈에 안 띄지만, 셀이 짧은 표에서 바로 드러난다.
   ReadMe 자신도 .rdmd-table table { display:table } 로 되돌린다. */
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

/* 오류 코드 표의 그룹 구분 행 */
.err-grp td {
  background: var(--bg); color: var(--brand);
  font-weight: 800; font-size: .8rem; letter-spacing: .02em;
}
/* 긴 API 이름이 든 인라인 code 가 본문을 가로로 미는 것을 막는다.
   코드 블록 안은 자체 가로 스크롤이 정본이므로 제외한다. */
.sl-wrap.sl-wrap code{ overflow-wrap: anywhere; word-break: break-word; }
.sl-wrap.sl-wrap pre code{ overflow-wrap: normal; word-break: normal; }
.sl-wrap.sl-wrap .note > span, .sl-wrap.sl-wrap .note-info > span,
.sl-wrap.sl-wrap .note-green > span, .sl-wrap.sl-wrap .note-warn > span{ min-width: 0; }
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
    <div class="meta-chip"><span>📘</span> 레퍼런스</div>
    <div class="meta-chip"><span>📡</span> <code>onError</code> 로 전달</div>
</div>

<div class="section" id="sl-where">
  <div class="section-title">오류가 오는 곳</div>
  <p class="section-sub">오류는 <code>onError</code> 콜백으로 전달되고, 로그에도 남습니다.<br>
  콜백을 등록하지 않으면 로그만 남습니다.</p>

  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>항목</th><th>내용</th></tr></thead>
      <tbody>
        <tr><td>전달값</td><td><code>error.code</code> — 숫자<br><code>error.message</code> — 원인 설명</td></tr>
        <tr><td>로그 위치</td><td>Xcode 콘솔의 <code>[SauceLive]</code> 태그</td></tr>
      </tbody>
    </table>
  </div>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">Swift</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="k">func</span> <span class="fn">onError</span>(error: SdkError) {
    <span class="fn">print</span>(<span class="s">"SauceLive error \(error.code): \(error.message)"</span>)
}

<span class="c">// 인스턴스별 클로저로 받을 수도 있습니다</span>
player.onError = { error <span class="k">in</span> … }</pre>
  </div>

  <div class="note-info">
    📘 <span><strong>등록 방법은 다른 콜백과 같습니다.</strong> 전체 목록은 <a class="sl-link" href="/docs/saucelive-player-ios-reference-events">Event handler</a> 에 있습니다.</span>
  </div>
</div>

<div class="section" id="sl-codes">
  <div class="section-title">코드 목록</div>
  <p class="section-sub">만 단위가 그룹입니다.<br>
  개별 원인을 특정할 수 없으면 그룹 번호(<code>10000</code> · <code>20000</code> …)로 옵니다.</p>

  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>코드</th><th>언제 발생하나</th><th>플레이어</th><th>앱이 할 일</th></tr></thead>
      <tbody>
        <tr class="err-grp"><td colspan="4">10000 — 초기화 · appKey</td></tr>
        <tr><td><code>10001</code></td><td>appKey 가 비어 있거나 형식이 잘못됨</td><td>실행되지 않음</td><td>초기화 코드의 appKey 값 확인</td></tr>
        <tr><td><code>10002</code></td><td>appKey 를 사용할 수 없음 — 발급되지 않았거나 해지됨.<br>다른 환경(테스트/운영)의 키를 넣은 경우도 포함</td><td>실행되지 않음<br>사용 중 해지되면 닫힘</td><td>환경에 맞는 키인지 확인 후 담당자 문의</td></tr>
        <tr><td><code>10003</code></td><td>appKey 에 라이브 기능 권한이 없음</td><td>실행되지 않음</td><td>담당자 문의</td></tr>
        <tr><td><code>10004</code></td><td>초기화 전에 플레이어를 실행함</td><td>실행되지 않음</td><td><code>initInstance()</code> 를 먼저 호출</td></tr>
        <tr class="err-grp"><td colspan="4">20000 — 방송</td></tr>
        <tr><td><code>20001</code></td><td>방송 정보를 받지 못함 (네트워크·서버 오류)</td><td>닫힘</td><td>네트워크 확인 후 다시 실행</td></tr>
        <tr><td><code>20002</code></td><td>존재하지 않는 라이브 ID</td><td>닫힘</td><td>어드민에서 라이브 ID 확인</td></tr>
        <tr><td><code>20003</code></td><td>방송 설정을 받지 못함</td><td>닫힘</td><td>네트워크 확인 후 다시 실행</td></tr>
        <tr><td><code>20004</code></td><td>비밀번호 방송 — 취소했거나 비밀번호가 맞지 않음</td><td>닫힘</td><td>없음 (시청자 동작)</td></tr>
        <tr class="err-grp"><td colspan="4">30000 — 사용자</td></tr>
        <tr><td><code>30001</code></td><td>사용자 토큰 검증 실패 — 게스트로 진행됨</td><td>유지</td><td>토큰 발급 시점·대상 파트너 확인.<br>회원으로 바꾸려면 <code>updateAccessToken</code></td></tr>
        <tr><td><code>30002</code></td><td>게스트 계정을 발급받지 못함</td><td>닫힘</td><td>네트워크 확인 후 다시 실행</td></tr>
        <tr class="err-grp"><td colspan="4">40000 — 재생</td></tr>
        <tr><td><code>40001</code></td><td>영상 재생 오류</td><td>유지 — 자동 재시도</td><td>없음</td></tr>
        <tr><td><code>40002</code></td><td>네트워크 끊김</td><td>유지 — 자동 재연결</td><td>없음</td></tr>
        <tr class="err-grp"><td colspan="4">50000 — 채팅</td></tr>
        <tr><td><code>50001</code></td><td>채팅 서버 연결 실패</td><td>유지 — 자동 재연결</td><td>없음</td></tr>
        <tr><td><code>50002</code></td><td>채팅 입장 실패 (닉네임 중복 등)</td><td>유지</td><td>없음 (플레이어가 안내 표시)</td></tr>
        <tr class="err-grp"><td colspan="4">60000 — 기능</td></tr>
        <tr><td><code>60001</code></td><td>쿠폰 발급 실패 (<code>apiDownload</code> 타입)</td><td>유지</td><td>자사 발급 API 응답 확인</td></tr>
        <tr><td><code>60002</code></td><td>이벤트 참여 실패</td><td>유지</td><td>없음 (플레이어가 안내 표시)</td></tr>
        <tr><td><code>60003</code></td><td>알림 신청·해제 실패</td><td>유지</td><td>없음 (플레이어가 안내 표시)</td></tr>
      </tbody>
    </table>
  </div>

  <div class="note-info">
    📘 <span><strong>「플레이어」 열이 「닫힘」인 오류는 <code>onError</code> 뒤에 <code>onClose</code> 가 이어서 호출됩니다.</strong> 닫힘 사유는 <code>.unavailable</code> 입니다.</span>
  </div>
</div>

<div class="section" id="sl-contact">
  <div class="section-title">목록에 없는 오류라면</div>
  <p class="section-sub">아래를 정리해 전달해 주시면 원인 확인이 빠릅니다.</p>

  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>항목</th><th>왜 필요한가</th></tr></thead>
      <tbody>
        <tr><td>오류 코드 · 메시지</td><td><code>onError</code> 로 받은 값 그대로</td></tr>
        <tr><td>라이브 ID</td><td>어느 방송인지 특정합니다</td></tr>
        <tr><td>Xcode 콘솔 로그</td><td>SDK 가 남긴 메시지를 확인합니다</td></tr>
        <tr><td>발생 시각 · 기기 · iOS 버전</td><td>서버 로그와 대조합니다</td></tr>
      </tbody>
    </table>
  </div>

  <div class="note-info">
    📘 <span><strong>문의 경로</strong> — <a class="sl-link" href="mailto:csm@mobidoo.co.kr" target="_blank" rel="noopener noreferrer">모비두 담당자</a> 또는 <a class="sl-link" href="https://pf.kakao.com/_CKxeSG" target="_blank" rel="noopener noreferrer">카카오톡 채널</a></span>
  </div>
</div>

<hr class="divider">

<a href="/docs/saucelive-player-ios" class="nav-next">
  <div>
    <div class="nav-next-label">처음으로</div>
    <div class="nav-next-title">🍎 iOS — 연동 전체 과정 다시 보기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
