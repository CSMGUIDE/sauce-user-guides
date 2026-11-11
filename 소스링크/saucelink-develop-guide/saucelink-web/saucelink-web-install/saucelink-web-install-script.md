---
title: 스크립트로 설치
excerpt: '웹사이트 템플릿에 웹 SDK 로더 스크립트를 넣고 `init` 으로 초기화한 뒤 동작을 확인하는 방법을 다룹니다.'
deprecated: false
hidden: true
icon: 📄
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>스크립트로 설치 — 소스링크</title>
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
.t  { color: #f9a8d4; }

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

/* ══════════ ReadMe 오버라이드 방어 — 지우지 말 것 ══════════
   ReadMe 의 .markdown-body 규칙이 우리 규칙을 specificity 로 이긴다.
   클래스를 두 번 써서(.sl-wrap.sl-wrap) 되받는다. 각 규칙의 근거는
   CLAUDE.md 「ReadMe 임베딩 추가 체크리스트」의 R16·R23·R29 항목 참조. */
.sl-wrap.sl-wrap pre{                                    /* R16 — 코드 텍스트가 배경에 묻힘 */
  background: transparent !important;
  color: var(--code-text) !important;
}
.sl-wrap.sl-wrap .param-table{                           /* R29 — 표가 내용 크기로 축소됨 */
  display: table !important;
  width: 100% !important;
}
/* 긴 URL·API 이름이 본문을 가로로 밀지 않게 (2026-08-16 세션 37-5).
   ⚠️ span·code 까지 포함해야 한다 — .note* 는 flex 라 안쪽 <span> 래퍼가 줄어들지 않으면
   그 안의 긴 <code> 가 본문을 밀어낸다(2026-08-17 쇼룸 착수 시 렌더 감사에서 실측). */
.sl-wrap.sl-wrap p, .sl-wrap.sl-wrap li, .sl-wrap.sl-wrap td,
.sl-wrap.sl-wrap span, .sl-wrap.sl-wrap code{
  overflow-wrap: anywhere;
}
.sl-wrap.sl-wrap .note > span, .sl-wrap.sl-wrap .note-info > span,
.sl-wrap.sl-wrap .note-green > span, .sl-wrap.sl-wrap .note-warn > span{
  min-width: 0;
}
.sl-wrap.sl-wrap pre span, .sl-wrap.sl-wrap pre code{
  overflow-wrap: normal;                                 /* 코드 블록은 자체 가로 스크롤이 정상 */
}

/* 표의 코드 토큰 열은 단어 중간에서 끊지 않는다 (2026-08-30 세션 46).
   위의 overflow-wrap:anywhere 가 셀 최소 폭을 한 글자로 만들어
   파라미터·타입·기본값 열이 'wid/th'·'Num/ber' 로 쪼개지던 것을 막는다.
   마지막 열(설명)은 산문이라 제외한다 — 그쪽은 계속 끊겨야 표가 넓어지지 않는다. */
.sl-wrap.sl-wrap .param-table td:first-child,
.sl-wrap.sl-wrap .param-table td:first-child code,
.sl-wrap.sl-wrap .param-table td:nth-child(2),
.sl-wrap.sl-wrap .param-table td:nth-child(2) code,
.sl-wrap.sl-wrap .param-table td:nth-child(4):not(:last-child),
.sl-wrap.sl-wrap .param-table td:nth-child(4):not(:last-child) code{
  overflow-wrap: normal;
}

/* ── 한글 라벨 표 (2026-08-30 세션 46) ──
   .param-table 은 첫 열이 mono + 브랜드색이라 파라미터·필드명 전용이다.
   한글 라벨을 그 컴포넌트로 그리면 자간이 벌어지고 코드처럼 보인다.
   판정은 「첫 열 셀이 통째로 <code> 인가」 — 절반 이하면 .info-table.
   ⚠️ first-child 에 white-space:nowrap 을 두지 않는다 — 문장 라벨이 표를 가로로 민다. */
.info-table {
  width: 100%; border-collapse: collapse;
  border: 1.5px solid var(--border);
  border-radius: 10px; overflow: hidden;
  font-size: .88rem; margin-bottom: 0;
  min-width: 480px;
}
.info-table thead tr { background: var(--bg); }
.info-table th {
  padding: 10px 14px; text-align: left;
  font-size: .78rem; font-weight: 700; letter-spacing: .4px;
  text-transform: uppercase; color: var(--text-light);
  border-bottom: 1.5px solid var(--border);
}
.info-table td {
  padding: 11px 14px;
  border-bottom: 1px solid var(--border);
  color: var(--text-mid); vertical-align: top; line-height: 1.6;
}
.info-table tr:last-child td { border-bottom: none; }
.info-table td:first-child { color: var(--text-dark); font-weight: 700; }
.info-table td strong { color: var(--text-dark); }
.sl-wrap.sl-wrap .info-table{                            /* R29 — 표가 내용 크기로 축소됨 */
  display: table !important;
  width: 100% !important;
}
.sl-wrap.sl-wrap .info-table td:not(:last-child) code{   /* 코드 토큰은 단어 중간에서 끊지 않는다 */
  overflow-wrap: normal;
}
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

/* ── 번호 절차 ── */
.step-list {
  list-style: none;
  counter-reset: sl-step;
  margin-bottom: 16px;
}
.step-list > li {
  counter-increment: sl-step;
  position: relative;
  padding-left: 34px;
  margin-bottom: 12px;
  font-size: .92rem; color: var(--text-mid); line-height: 1.7;
}
.step-list > li::before {
  content: counter(sl-step);
  position: absolute; left: 0; top: 1px;
  width: 22px; height: 22px;
  border-radius: 50%;
  background: var(--brand-light);
  border: 1px solid var(--brand-border);
  color: var(--brand);
  font-size: .75rem; font-weight: 800;
  text-align: center; line-height: 20px;
}
.step-list > li strong { color: var(--text-dark); }
.sl-wrap.sl-wrap .step-list{                             /* R23 — 불릿 노출·2em 들여쓰기 */
  list-style: none !important; padding-left: 0 !important; margin-left: 0 !important;
}
.sl-wrap.sl-wrap .step-list > li + li{ margin-top: 0 !important; }
</style>
</head>
<body>
<div class="sl-wrap" onclick="(function(e){if(e.button!==0)return;if(e.metaKey)return;if(e.ctrlKey)return;if(e.shiftKey)return;if(e.altKey)return;if(e.defaultPrevented)return;var t=e.target;if(!t)return;if(!t.closest)return;var a=t.closest('a');if(!a)return;var h=a.getAttribute('href');if(!h)return;if(h.indexOf('/docs/')!==0)return;if(h.indexOf('#')!==-1)return;if(a.target){if(a.target!=='_self')return}var ls=document.querySelectorAll('a.rm-Sidebar-link');for(var i=0;i!==ls.length;i++){if(ls[i].getAttribute('href')===h){var p=location.pathname;e.preventDefault();ls[i].click();setTimeout(function(){if(location.pathname===p){location.href=h}},400);return}}})(event)">
<div class="page-meta">
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 15분</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: 파트너 고유 ID · 웹 토큰</div>
</div>

<div class="section">
  <div class="section-title">스크립트 넣기</div>
  <p class="section-sub">모든 페이지의 <code>&lt;head&gt;</code> 영역 가장 아래에 스크립트를 추가합니다.<br>
  크리에이터 링크는 상품 상세뿐 아니라 기획전·카테고리·메인 페이지에도 생성할 수 있으므로, 일부 페이지에만 설치하면 방문자 정보가 유실될 수 있습니다.</p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">HTML</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="t">&lt;script</span><span class="t">&gt;</span>
<span class="p">(</span><span class="k">function</span><span class="p">(</span>w<span class="p">,</span> d<span class="p">,</span> s<span class="p">,</span> g<span class="p">,</span> u<span class="p">,</span> m<span class="p">) {</span>
  <span class="k">if</span> <span class="p">(</span>w<span class="p">[</span>g<span class="p">])</span> <span class="k">return</span><span class="p">;</span>
  <span class="k">var</span> slink <span class="p">=</span> w<span class="p">[</span>g<span class="p">] = {</span> <span class="k">queue</span><span class="p">: []</span> <span class="p">};</span>
  m<span class="p">.</span><span class="fn">split</span><span class="p">(</span><span class="s">','</span><span class="p">).</span><span class="fn">forEach</span><span class="p">(</span><span class="k">function</span><span class="p">(</span>method<span class="p">) {</span>
    slink<span class="p">[</span>method<span class="p">] = </span><span class="k">function</span><span class="p">() {</span> slink<span class="p">.</span>queue<span class="p">.</span><span class="fn">push</span><span class="p">([</span>method<span class="p">, </span>arguments<span class="p">]); };</span>
  <span class="p">});</span>
  <span class="k">var</span> tag <span class="p">=</span> d<span class="p">.</span><span class="fn">createElement</span><span class="p">(</span>s<span class="p">);</span> tag<span class="p">.</span>async <span class="p">=</span> <span class="v">1</span><span class="p">;</span> tag<span class="p">.</span>src <span class="p">=</span> u<span class="p">;</span>
  <span class="k">var</span> first <span class="p">=</span> d<span class="p">.</span><span class="fn">getElementsByTagName</span><span class="p">(</span>s<span class="p">)[</span><span class="v">0</span><span class="p">];</span>
  first<span class="p">.</span>parentNode<span class="p">.</span><span class="fn">insertBefore</span><span class="p">(</span>tag<span class="p">, </span>first<span class="p">);</span>
<span class="p">})(</span>
  window<span class="p">,</span> document<span class="p">,</span> <span class="s">'script'</span><span class="p">,</span> <span class="s">'saucelink'</span><span class="p">,</span>
  <span class="s">'https://sdk.saucelink.im/web/latest/saucelink.js'</span><span class="p">,</span>
  <span class="s">'init,sendEvent'</span>
<span class="p">);</span>

<span class="fn">saucelink</span><span class="p">.</span><span class="fn">init</span><span class="p">({</span>
  <span class="k">partnerUniqueId</span><span class="p">:</span> <span class="s">'파트너 고유 ID'</span><span class="p">,</span>
  <span class="k">webToken</span><span class="p">:</span> <span class="s">'웹 토큰'</span><span class="p">,</span>
<span class="p">});</span>
<span class="t">&lt;/script</span><span class="t">&gt;</span></pre>
  </div>
</div>
<div class="section">
  <div class="section-title">환경별 주소</div>
  <p class="section-sub">테스트는 스테이지 주소를 쓰고, 웹 토큰도 환경별로 따로 발급받습니다.</p>

  <div class="table-scroll">
    <table class="info-table">
      <thead><tr><th>환경</th><th>스크립트 주소</th></tr></thead>
      <tbody>
        <tr><td>운영</td><td><code>https://sdk.saucelink.im/web/latest/saucelink.js</code></td></tr>
        <tr><td>스테이지</td><td><code>https://stage.sdk.saucelink.im/web/latest/saucelink.js</code></td></tr>
      </tbody>
    </table>
  </div>

  <div class="note-warn">
    ⚠️ <span><strong>웹 토큰은 환경마다 다릅니다.</strong> 주소와 토큰의 환경이 어긋나면 인증에 실패합니다.</span>
  </div>
</div>

<div class="section">
  <div class="section-title">초기화 옵션</div>
  <p class="section-sub">두 값은 모두 필수입니다. 하나라도 입력하지 않으면 초기화가 중단되고 콘솔에 경고가 표시됩니다.</p>

  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>타입</th><th>필수</th><th>설명</th></tr></thead>
      <tbody>
        <tr>
          <td>partnerUniqueId</td><td>string</td><td>필수</td>
          <td>발급받은 파트너 고유 ID 입니다.<br>전송되는 모든 이벤트에 함께 담깁니다.</td>
        </tr>
        <tr>
          <td>webToken</td><td>string</td><td>필수</td>
          <td>발급받은 웹 SDK 토큰입니다.<br>운영·스테이지 환경별로 다릅니다.</td>
        </tr>
      </tbody>
    </table>
  </div>

</div>

<div class="section">
  <div class="section-title">초기화 과정</div>
  <p class="section-sub"><code>init</code>을 호출하면 SDK가 다음 순서로 동작합니다.</p>

  <ol class="step-list">
    <li><strong>토큰 검증</strong> — <code>/sauce-link/v1/sdk/auth</code> 로 파트너 고유 ID 와 웹 토큰을 확인합니다.</li>
    <li><strong>클릭 정보 저장</strong> — 주소의 소스링크 코드와 클릭 ID 를 읽어 쿠키에 저장합니다.</li>
    <li><strong>대기 이벤트 전송</strong> — 초기화 전에 호출된 이벤트를 순서대로 전송합니다.</li>
  </ol>

  <div class="note-info">
    📘 <span><strong>2단계는 초기화의 일부입니다.</strong> <code>init</code> 을 호출하지 않으면 크리에이터 링크로 들어온 방문자여도 소스링크 코드가 저장되지 않습니다.</span>
  </div>
</div>

<div class="section">
  <div class="section-title">설치 확인</div>
  <p class="section-sub">브라우저 개발자 도구에서 다음 두 항목을 확인합니다.</p>

  <div class="table-scroll">
    <table class="info-table">
      <thead><tr><th>확인할 것</th><th>어디서</th><th>정상</th></tr></thead>
      <tbody>
        <tr>
          <td>SDK 로드</td>
          <td>콘솔에 <code>window.saucelink</code> 입력</td>
          <td><code>init</code>·<code>sendEvent</code> 함수가 있습니다</td>
        </tr>
        <tr>
          <td>초기화</td>
          <td>네트워크 탭에서 <code>sdk/auth</code> 검색</td>
          <td>요청이 <code>200</code> 으로 끝납니다</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

<hr class="divider">

<a href="/docs/saucelink-web-install-gtm" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">GTM 으로 설치 — 소스 수정 없이 태그로 관리하기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
