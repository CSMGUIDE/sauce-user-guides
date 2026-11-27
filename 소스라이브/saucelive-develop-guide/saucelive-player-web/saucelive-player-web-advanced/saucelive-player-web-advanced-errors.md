---
title: 에러 가이드
excerpt: '소스라이브 플레이어 웹 SDK 연동 중 자주 발생하는 이슈와 해결 방법입니다. 증상에 맞는 항목을 확인하세요.'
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
<title>에러 가이드 — 소스라이브 플레이어</title>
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
  --red-light: rgba(239,68,68,0.06);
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


/* ── 에러 카드 ── */
.error-card {
  border: 1.5px solid var(--border);
  border-radius: 12px;
  overflow: hidden;
  margin-bottom: 24px;
  scroll-margin-top: 16px;
}
.error-card-header {
  display: flex; align-items: flex-start; gap: 14px;
  padding: 16px 20px;
  background: var(--bg);
  border-bottom: 1px solid var(--border);
}
.error-icon {
  flex-shrink: 0;
  width: 36px; height: 36px;
  border-radius: 8px;
  display: flex; align-items: center; justify-content: center;
  font-size: 17px;
  margin-top: 1px;
}
.error-icon.ios    { background: var(--dev-light); }
.error-icon.jwt    { background: var(--red-light); }
.error-icon.bridge { background: var(--amber-light); }

.error-meta { flex: 1; }
.error-tag {
  display: inline-block;
  font-size: .7rem; font-weight: 700; letter-spacing: .4px;
  text-transform: uppercase;
  padding: 2px 9px; border-radius: 20px;
  margin-bottom: 6px;
}
.error-tag.ios    { background: var(--dev-light);    color: var(--dev);    border: 1px solid rgba(99,102,241,.18); }
.error-tag.jwt    { background: var(--red-light);    color: var(--red);    border: 1px solid rgba(239,68,68,.15); }
.error-tag.bridge { background: var(--amber-light);  color: var(--amber);  border: 1px solid rgba(245,158,11,.2); }

.error-title {
  font-size: 1rem; font-weight: 800; color: var(--text-dark); line-height: 1.3;
}
.error-desc-bar {
  font-size: .82rem; color: var(--text-light); margin-top: 3px;
}

.error-body { padding: 20px; background: var(--surface); }
.error-section { margin-bottom: 18px; }
.error-section:last-child { margin-bottom: 0; }
.error-section-label {
  font-size: .75rem; font-weight: 700; letter-spacing: .5px;
  text-transform: uppercase; color: var(--text-light);
  margin-bottom: 8px;
}

/* ── 원인/해결 박스 ── */
.cause-box {
  background: var(--red-light);
  border: 1px solid rgba(239,68,68,.15);
  border-radius: 8px;
  padding: 12px 14px;
  font-size: .87rem; color: var(--text-mid); line-height: 1.65;
  margin-bottom: 12px;
}
.cause-box strong { color: var(--red); }

.fix-box {
  background: var(--green-light);
  border: 1px solid rgba(16,185,129,.18);
  border-radius: 8px;
  padding: 12px 14px;
  font-size: .87rem; color: var(--text-mid); line-height: 1.65;
  margin-bottom: 12px;
}
.fix-box strong { color: var(--green); }

/* ── 코드 블록 ── */
.code-block {
  background: var(--code-bg); border-radius: 10px;
  overflow: hidden; margin-bottom: 12px;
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
  color: var(--text-light); background: rgba(255,255,255,.06);
  border: 1px solid rgba(255,255,255,.1); border-radius: 6px;
  padding: 3px 10px; cursor: pointer;
  transition: background .15s, color .15s; font-family: inherit;
}
.copy-btn:hover { background: rgba(255,255,255,.12); color: #fff; }
.copy-btn.copied { color: var(--green); border-color: var(--green); }
.sl-wrap pre{
  padding: 18px 20px; overflow-x: auto;
  font-family: 'SF Mono', 'Fira Code', 'Cascadia Code', monospace;
  font-size: .84rem; line-height: 1.75; color: var(--code-text);
}
.c  { color: var(--code-comment); font-style: italic; }
.s  { color: var(--code-string); }
.k  { color: var(--code-key); }
.v  { color: var(--code-val); }
.fn { color: #fde68a; }
.t  { color: #f0abfc; }
.p  { color: #94a3b8; }

/* ── JWT 체크리스트 ── */
.jwt-checklist {
  border: 1.5px solid var(--border);
  border-radius: 10px;
  overflow: hidden;
}
.jwt-check-item {
  display: flex; align-items: flex-start; gap: 12px;
  padding: 12px 16px;
  border-bottom: 1px solid var(--border);
  background: var(--surface);
  transition: background .15s;
}
.jwt-check-item:last-child { border-bottom: none; }
.jwt-check-item:hover { background: var(--bg); }
.jci-num {
  flex-shrink: 0;
  width: 22px; height: 22px;
  background: var(--bg); border: 1.5px solid var(--border);
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-size: .72rem; font-weight: 800; color: var(--text-light);
  margin-top: 1px;
}
.jci-text { flex: 1; min-width: 0; font-size: .87rem; color: var(--text-mid); line-height: 1.6; }
.jci-text strong { color: var(--text-dark); }
.jci-text code { font-size: .82em; }

/* ── JWT 파라미터 테이블 ── */
.table-scroll {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  margin-bottom: 16px;
}
.param-table {
  width: 100%; border-collapse: collapse;
  border: 1.5px solid var(--border); border-radius: 10px;
  overflow: hidden; font-size: .87rem;
  min-width: 480px;
}
.param-table thead tr { background: var(--bg); }
.param-table th {
  padding: 9px 14px; text-align: left;
  font-size: .75rem; font-weight: 700; letter-spacing: .4px;
  text-transform: uppercase; color: var(--text-light);
  border-bottom: 1.5px solid var(--border);
}
.param-table td {
  padding: 10px 14px; border-bottom: 1px solid var(--border);
  color: var(--text-mid); vertical-align: top; line-height: 1.55;
}
.param-table tr:last-child td { border-bottom: none; }
.param-table tr:hover td { background: var(--bg); }
.param-table td:first-child {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .82rem; color: var(--brand); font-weight: 600; white-space: nowrap;
}
.param-table td:nth-child(2) {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .78rem; color: var(--dev); white-space: nowrap;
}
.badge-req {
  display: inline-block; font-size: .68rem; font-weight: 700;
  padding: 1px 7px; border-radius: 20px;
  background: var(--brand-light); border: 1px solid var(--brand-border); color: var(--brand);
  white-space: nowrap;
}
.badge-opt {
  display: inline-block; font-size: .68rem; font-weight: 700;
  padding: 1px 7px; border-radius: 20px;
  background: var(--bg); border: 1px solid var(--border); color: var(--text-light);
}

/* ── 콜아웃 ── */
.note-info {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--dev-light); border: 1px solid rgba(99,102,241,.18);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 12px; line-height: 1.65;
}
.note-info strong { color: var(--dev); }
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

/* ── nav-next ── */
.nav-next {
  display: flex; align-items: center; justify-content: space-between; gap: 16px;
  padding: 16px 20px; border: 1.5px solid var(--border); border-radius: 10px;
  background: var(--surface); margin-top: 48px;
  cursor: pointer; transition: border-color .18s, box-shadow .18s;
}
.nav-next:hover { border-color: var(--brand); box-shadow: 0 4px 18px rgba(0,0,0,.07); }
.nav-next-label {
  font-size: .82rem; font-weight: 700; letter-spacing: .5px;
  text-transform: uppercase; color: var(--text-light); margin-bottom: 4px;
}
.nav-next-title { font-size: 1rem; font-weight: 800; color: var(--text-dark); }
.nav-next-arrow { font-size: 20px; color: var(--brand); }
@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
}

/* ── TOC ── */
.toc {
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 18px 22px;
  margin: 24px 0 32px;
}
.toc-title {
  font-size: .8rem; font-weight: 700;
  color: var(--text-light); letter-spacing: .5px;
  text-transform: uppercase; margin-bottom: 14px;
}
.toc-group { margin-bottom: 12px; }
.toc-group-label {
  font-size: .78rem; font-weight: 700;
  color: var(--text-light); margin-bottom: 6px;
}
.toc-chips { display: flex; flex-wrap: wrap; gap: 6px; }
.toc-chip {
  font-size: .82rem; font-weight: 600;
  padding: 4px 12px; border-radius: 20px;
  text-decoration: none; transition: background .15s;
}
.toc-chip.ios {
  background: rgba(99,102,241,.07); color: var(--dev);
  border: 1px solid rgba(99,102,241,.2);
}
.toc-chip.ios:hover { background: rgba(99,102,241,.15); }
.toc-chip.auth {
  background: var(--red-light); color: var(--red);
  border: 1px solid rgba(239,68,68,.15);
}
.toc-chip.auth:hover { background: rgba(239,68,68,.14); }
.toc-chip.bridge {
  background: var(--amber-light); color: var(--amber);
  border: 1px solid rgba(245,158,11,.2);
}
.toc-chip.bridge:hover { background: rgba(245,158,11,.18); }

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

/* ===== 다크 모드 컴포넌트 보정 (세션18) ===== */
[data-color-mode="dark"] .sl-wrap .toc{ background:var(--surface); }
[data-color-mode="dark"] .sl-wrap .toc-chip.ios{ background:rgba(129,140,248,.18); border-color:rgba(129,140,248,.42); }
@media (prefers-color-scheme: dark){
  [data-color-mode="system"] .sl-wrap .toc{ background:var(--surface); }
  [data-color-mode="system"] .sl-wrap .toc-chip.ios{ background:rgba(129,140,248,.18); border-color:rgba(129,140,248,.42); }
}

/* 빠른 진단 triage 표 (scoped, var()로 다크 자동 대응) */
.sl-wrap .diag-scroll{ overflow-x:auto; -webkit-overflow-scrolling:touch; margin:0 0 34px; }
.sl-wrap .diag-table{ width:100%; border-collapse:collapse; font-size:.9rem; min-width:560px; }
.sl-wrap .diag-table th, .sl-wrap .diag-table td{ border:1px solid var(--border); padding:11px 13px; text-align:left; vertical-align:top; line-height:1.5; }
.sl-wrap .diag-table thead th{ background:var(--bg); font-weight:700; color:var(--text-dark); }
.sl-wrap .diag-table td:first-child{ font-weight:600; color:var(--text-dark); }
.sl-wrap .diag-table a{ color:var(--brand); font-weight:600; white-space:nowrap; }
.sl-wrap .diag-title{ font-size:1.05rem; font-weight:700; color:var(--text-dark); margin:0 0 12px; }
/* ── R29 방어: ReadMe .markdown-body table { display:block } 무력화 ──
   main.css 가 모든 <table> 을 display:block 으로 만든다. 그러면 내부에
   anonymous table box 가 생겨 **셀이 내용 크기로 축소**되고, width:100% 는
   block 인 <table> 에만 적용돼 표가 좁게 그려진다.
   내용이 긴 표는 우연히 넓어 보여 눈에 안 띄지만, 셀이 짧은 표에서 바로 드러난다.
   ReadMe 자신도 .rdmd-table table { display:table } 로 되돌린다. */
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
/* -- 긴 인라인 code 줄바꿈 (세션 37 렌더 감사) -- */
/* URL 이나 긴 API 이름이 든 인라인 code 가 안 쪼개져 본문이 가로로 밀리던 문제.
   코드 블록 안은 자체 가로 스크롤이 정본이므로 제외한다.
   ⚠ 이 주석에 꺾쇠 태그 토큰을 넣지 말 것 — 린터가 실제 마크업으로 오인한다 (세션 37 실측) */
.sl-wrap.sl-wrap code{ overflow-wrap: anywhere; word-break: break-word; }
.sl-wrap.sl-wrap pre code{ overflow-wrap: normal; word-break: normal; }
</style>
</head>
<body>
<div class="sl-wrap" onclick="(function(e){if(e.button!==0)return;if(e.metaKey)return;if(e.ctrlKey)return;if(e.shiftKey)return;if(e.altKey)return;if(e.defaultPrevented)return;var t=e.target;if(!t)return;if(!t.closest)return;var a=t.closest('a');if(!a)return;var h=a.getAttribute('href');if(!h)return;if(h.indexOf('/docs/')!==0)return;if(h.indexOf('#')!==-1)return;if(a.target){if(a.target!=='_self')return}var ls=document.querySelectorAll('a.rm-Sidebar-link');for(var i=0;i!==ls.length;i++){if(ls[i].getAttribute('href')===h){var p=location.pathname;e.preventDefault();ls[i].click();setTimeout(function(){if(location.pathname===p){location.href=h}},400);return}}})(event)">

<!-- 빠른 진단 -->
<div class="diag-title">증상으로 찾는 빠른 진단</div>
<div class="diag-scroll">
  <table class="diag-table">
    <thead><tr><th>증상</th><th>가장 흔한 원인</th><th>바로가기</th></tr></thead>
    <tbody>
      <tr><td>플레이어가 표시되지 않음</td><td>구형 코드가 남음 · 파트너 ID 오류 · CSP 차단</td><td><a class="sl-link" href="#sl-err-receive">오류 코드 확인 →</a></td></tr>
      <tr><td>채팅 입력 시 UI가 잘리거나 밀림 (iOS)</td><td>viewport 메타 태그 누락</td><td><a class="sl-link" href="#ios-ui">iOS · UI 해결 →</a></td></tr>
      <tr><td>JWT를 설정했는데 게스트로 표시됨</td><td>토큰 payload 필드 누락 또는 형식 오류(<code>MEMBER_TOKEN_FAILED</code>)</td><td><a class="sl-link" href="#jwt-guest">JWT · 인증 해결 →</a></td></tr>
      <tr><td>로그아웃했는데 이전 회원으로 진입함</td><td>몰에서 로그아웃할 때 <code>logOut</code> 명령을 호출하지 않음</td><td><a class="sl-link" href="/docs/saucelive-player-web-library-authentication-logout">로그아웃 처리 →</a></td></tr>
      <tr><td>상품 클릭·쿠폰·로그인 버튼이 무반응</td><td>로그인 · 쿠폰 이벤트 미등록 또는 허용하지 않는 이동 주소</td><td><a class="sl-link" href="#bridge-missing">브릿지 이벤트 해결 →</a></td></tr>
      <tr><td>브릿지 이벤트가 전혀 수신되지 않음</td><td>웹 SDK가 시작하지 못함</td><td><a class="sl-link" href="#sl-err-receive">오류 코드 확인 →</a></td></tr>
      <tr><td>플로팅에서 전체 화면 전환이 안 됨</td><td>확대 클릭 이벤트를 등록하고 처리하지 않음</td><td><a class="sl-link" href="/docs/saucelive-player-web-advanced-faq">FAQ에서 확인 →</a></td></tr>
    </tbody>
  </table>
</div>

<!-- 에러 1: iOS UI 잘림 -->
<div class="error-card" id="ios-ui">
  <div class="error-card-header">
    <div class="error-icon ios">📱</div>
    <div class="error-meta">
      <span class="error-tag ios">iOS · UI</span>
      <div class="error-title">채팅 입력 시 UI가 잘리거나 밀리는 현상</div>
      <div class="error-desc-bar">iOS Safari / WebView에서 키보드 등장 시 레이아웃 깨짐</div>
    </div>
  </div>
  <div class="error-body">

    <div class="error-section">
      <div class="error-section-label">원인</div>
      <div class="cause-box">
        <strong>viewport 메타 태그가 없는 경우</strong> 발생합니다. 웹 SDK는 플레이어를 크게 표시하는 동안 이 태그의 <code>maximum-scale</code>을 1.0으로 두어 입력칸 확대를 막고, 태그가 없으면 새로 만들지 않습니다.
      </div>
    </div>

    <div class="error-section">
      <div class="error-section-label">해결 방법</div>
      <div class="fix-box">
        플레이어를 넣는 페이지의 <code>&lt;head&gt;</code>에 아래 메타 태그를 추가하세요.
      </div>

      <div class="code-block">
        <div class="code-header">
          <span class="code-lang">HTML — &lt;head&gt;에 추가</span>
          <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
        </div>
        <pre><span class="t">&lt;meta</span> <span class="k">name</span><span class="p">=</span><span class="s">"viewport"</span>
      <span class="k">content</span><span class="p">=</span><span class="s">"width=device-width, initial-scale=1.0"</span><span class="t">&gt;</span></pre>
      </div>
    </div>

  </div>
</div>

<!-- 에러 2: JWT 게스트 모드 처리 -->
<div class="error-card" id="jwt-guest">
  <div class="error-card-header">
    <div class="error-icon jwt">🔐</div>
    <div class="error-meta">
      <span class="error-tag jwt">JWT · 인증</span>
      <div class="error-title">JWT 토큰을 설정했는데 게스트로 로그인됨</div>
      <div class="error-desc-bar"><code>auth: { token }</code> · <code>logIn</code> 적용 후에도 로그인 하지 않은 상태로 표시되는 경우</div>
    </div>
  </div>
  <div class="error-body">

    <div class="error-section">
      <div class="error-section-label">원인</div>
      <div class="cause-box">
        JWT 토큰 생성 과정에서 <strong>Header 설정 오류, 잘못된 서명 키, 필수 payload 누락</strong> 등이 있으면 서버에서 토큰 검증에 실패해 게스트로 처리됩니다.
      </div>
    </div>

    <div class="error-section">
      <div class="error-section-label">적용 코드 확인</div>
      <div class="code-block">
        <div class="code-header">
          <span class="code-lang">JavaScript — 올바른 적용 방법</span>
          <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
        </div>
        <pre><span class="c">// 페이지를 열 때 로그인 상태면 시작 옵션으로</span>
SauceLive.<span class="fn">Player</span>(<span class="s">'init'</span>, { <span class="k">partnerId</span>: <span class="s">'파트너 ID'</span>, <span class="k">auth</span>: { <span class="k">token</span>: jwt } });

<span class="c">// 페이지를 연 뒤 로그인했으면 명령으로</span>
SauceLive.<span class="fn">Player</span>(<span class="s">'logIn'</span>, jwt);</pre>
      </div>
    </div>

    <div class="error-section">
      <div class="error-section-label">체크리스트 — 아래 항목을 순서대로 확인하세요</div>
      <div class="jwt-checklist">
        <div class="jwt-check-item">
          <div class="jci-num">1</div>
          <div class="jci-text">
            <strong>JWT Header에 알고리즘 정보를 정확히 설정했나요?</strong><br>
            <code>"typ": "JWT"</code>와 <code>"alg": "RS256"</code> 두 필드가 모두 포함되어야 합니다.
            <div style="margin-top:8px;">
              <div class="code-block" style="margin-bottom:0;">
                <div class="code-header" style="padding:8px 14px;">
                  <span class="code-lang">JWT Header</span>
                  <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
                </div>
                <pre style="padding:12px 16px;">{ <span class="s">"typ"</span>: <span class="s">"JWT"</span>, <span class="s">"alg"</span>: <span class="s">"RS256"</span> }</pre>
              </div>
            </div>
          </div>
        </div>
        <div class="jwt-check-item">
          <div class="jci-num">2</div>
          <div class="jci-text">
            <strong>모비두에서 받은 PEM 키로 서명했나요?</strong><br>
            직접 만든 키가 아니라 모비두에서 받은 RS256 개인키(PEM)여야 합니다.
          </div>
        </div>
        <div class="jwt-check-item">
          <div class="jci-num">3</div>
          <div class="jci-text">
            <strong>토큰을 Base64로 인코딩했나요?</strong><br>
            JWT는 Header · Payload · Signature 각각을 Base64URL로 인코딩해 <code>.</code>으로 이어 붙여야 합니다.
          </div>
        </div>
        <div class="jwt-check-item">
          <div class="jci-num">4</div>
          <div class="jci-text">
            <strong>필수 payload 필드가 모두 포함되어 있나요?</strong><br>
            <code>partnerId</code> · <code>memberId</code> · <code>nickName</code> · <code>memberType</code>이 모두 있어야 합니다. 닉네임 필드는 <code>nickName</code>(N 대문자)이고, 실명이면 마스킹 처리를 권장합니다. 필드 규격은 API 문서의 <a class="sl-link" href="https://docs.sauce.im/reference/saucelive-auth-create-jwt">JWT Token 생성</a>에 있습니다.
          </div>
        </div>
      </div>
      <div class="note-info" style="margin-top:12px;">
        📘 <span>JWT 토큰 생성 전체 과정은 <a class="sl-link" href="/docs/saucelive-player-web-library-authentication">사용자 인증 가이드</a>에 있습니다.</span>
      </div>

    </div>
  </div>
</div>

<!-- 에러 3: 브릿지 이벤트 미설정 -->
<div class="error-card" id="bridge-missing">
  <div class="error-card-header">
    <div class="error-icon bridge">🔗</div>
    <div class="error-meta">
      <span class="error-tag bridge">브릿지 이벤트</span>
      <div class="error-title">상품 클릭 또는 일부 기능이 동작하지 않음</div>
      <div class="error-desc-bar">상품 링크 이동 불가, 쿠폰 다운로드 무반응, 로그인 버튼 미동작</div>
    </div>
  </div>
  <div class="error-body">

    <div class="error-section">
      <div class="error-section-label">원인</div>
      <div class="cause-box">
        로그인 · 쿠폰 다운로드는 자사몰에서 <strong>브릿지 이벤트를 직접 등록</strong>해야 동작합니다. 상품 · 배너는 허용하지 않는 주소면 이동하지 않고 <code>BLOCKED_URL</code> 오류로 알립니다.
      </div>
    </div>

    <div class="error-section">
      <div class="error-section-label">해결 방법</div>
      <div class="fix-box">
        <a class="sl-link" href="/docs/saucelive-player-web-bridge">브릿지 이벤트 연동</a>을 참고해 <code>SauceLive.Player('on', …)</code>으로 이벤트를 등록하세요.
      </div>

      <div class="code-block">
        <div class="code-header">
          <span class="code-lang">JavaScript — 최소 브릿지 이벤트 구현 예시</span>
          <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
        </div>
        <pre>SauceLive.<span class="fn">Player</span>(<span class="s">'on'</span>, <span class="s">'loginClick'</span>, () => {
  location.href = <span class="s">'/login?returnUrl='</span> + <span class="fn">encodeURIComponent</span>(location.href);
});
SauceLive.<span class="fn">Player</span>(<span class="s">'on'</span>, <span class="s">'couponClick'</span>, (e) => {
  <span class="c">// e.couponId · e.couponCode 로 몰 쿠폰을 발급합니다</span>
});
<span class="c">// 필요한 이벤트를 추가하세요</span></pre>
      </div>

      <div class="note-info">
        📘 <span>이벤트 값은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-payload">브릿지 이벤트 레퍼런스</a>에 있습니다.</span>
      </div>
    </div>

  </div>
</div>

<!-- 에러 4: 오류 코드 -->
<div class="error-card" id="sl-err-receive">
  <div class="error-card-header">
    <div class="error-icon bridge">📡</div>
    <div class="error-meta">
      <span class="error-tag bridge">오류 코드</span>
      <div class="error-title">플레이어가 표시되지 않거나 명령이 실패함</div>
      <div class="error-desc-bar">구형 코드가 남음 · 파트너 ID 오류 · CSP 차단</div>
    </div>
  </div>
  <div class="error-body">
    <div class="error-section">
      <div class="error-section-label">원인 확인</div>
      <div class="fix-box">
        <code>error</code> 이벤트와 명령의 Promise 거절에서 <code>err.code</code>를 받고, 레퍼런스의 <a class="sl-link" href="/docs/saucelive-player-web-library-payload#sl-errors">오류 코드</a> 표에서 할 일을 확인하세요.
      </div>
      <div class="code-block">
        <div class="code-header">
          <span class="code-lang">JavaScript — 두 곳에서 받기</span>
          <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
        </div>
        <pre>SauceLive.<span class="fn">Player</span>(<span class="s">'on'</span>, <span class="s">'error'</span>, (err) => {
  console.<span class="fn">warn</span>(<span class="s">'SauceLive'</span>, err.code);
});

document.<span class="fn">getElementById</span>(<span class="s">'live-open'</span>).<span class="fn">addEventListener</span>(<span class="s">'click'</span>, <span class="k">async</span> () => {
  <span class="k">try</span> {
    <span class="k">await</span> SauceLive.<span class="fn">Player</span>(<span class="s">'open'</span>, { <span class="k">broadcastId</span>: <span class="s">'라이브 ID'</span> });
  } <span class="k">catch</span> (err) {
    console.<span class="fn">warn</span>(<span class="s">'SauceLive'</span>, err.code);
  }
});</pre>
      </div>
      <div class="note-warn">
        ⚠️ <span><code>saucelive-player.min.js</code>가 실행되기 전에 호출한 명령은 Promise를 돌려주지 않아 실패를 못 받습니다. 결과를 받을 명령은 페이지 <code>load</code> 뒤(예: 버튼 클릭)에 호출하세요.</span>
      </div>
    </div>
  </div>
</div>

<!-- 다음 단계 -->
<a href="/docs/saucelive-player-web-advanced-faq" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">❓ 자주 묻는 질문 (FAQ) — 통합 연동 시 자주 겪는 문제 모음</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
