---
title: WEB 개발 가이드
excerpt: '소스링크 웹 SDK 로 크리에이터 링크 유입을 식별하고 상품 조회·주문·회원가입 성과를 수집하는 방법을 다룹니다.'
deprecated: false
hidden: true
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>WEB 개발 가이드 — 소스링크</title>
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

/* ── 가이드 카드 ── */
.guide-card-grid {
  display: grid; grid-template-columns: repeat(2, 1fr);
  gap: 12px; margin-top: 4px;
}
@media (max-width: 640px) {
  .guide-card-grid { grid-template-columns: 1fr; }
}
.guide-card {
  display: flex; gap: 12px; align-items: flex-start;
  padding: 16px 18px; border-radius: 10px;
  border: 1.5px solid var(--border); background: var(--surface);
  transition: border-color .18s, box-shadow .18s;
}
.guide-card:hover { border-color: var(--brand); box-shadow: 0 4px 18px rgba(255,95,0,.08); }
.guide-card-icon { font-size: 20px; flex-shrink: 0; line-height: 1.3; }
.guide-card-title { font-size: .95rem; font-weight: 800; color: var(--text-dark); margin-bottom: 3px; }
.guide-card-desc { font-size: .84rem; color: var(--text-mid); line-height: 1.6; }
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
    <div class="meta-chip"><span>⏱</span> 첫 연동까지: 30분</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: 파트너 고유 ID · 웹 토큰</div>
</div>

<div class="section">
  <div class="section-title">웹 SDK 가 하는 일</div>
  <p class="section-sub">웹 SDK의 역할은 클릭 정보 수집과 이벤트 전송으로 구분됩니다. 클릭 정보는 SDK가 수집하고, 이벤트는 파트너사가 직접 전송합니다.</p>

  <div class="table-scroll">
    <table class="info-table">
      <thead><tr><th>하는 일</th><th>누가</th><th>설명</th></tr></thead>
      <tbody>
        <tr>
          <td>클릭 정보 수집</td>
          <td>SDK</td>
          <td>크리에이터 링크로 들어온 방문자의 <strong>소스링크 코드</strong>를 주소에서 읽어 쿠키에 저장합니다.<br>
              초기화만 해 두면 자동으로 동작합니다.</td>
        </tr>
        <tr>
          <td>이벤트 전송</td>
          <td>파트너사</td>
          <td>상품 조회·장바구니·주문·회원가입 시점에 <code>sendEvent</code> 를 호출합니다.<br>
              웹 SDK 는 페이지 유형을 자동으로 판정하지 않습니다.</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="note-info">
    📘 <span><strong>수집된 이벤트는 소스링크 코드에 묶여 크리에이터 실적이 됩니다.</strong> 크리에이터 링크를 통해 유입되지 않은 방문자의 이벤트는 전송되지 않습니다.</span>
  </div>
</div>

<div class="section">
  <div class="section-title">가장 먼저 할 것</div>
  <p class="section-sub">모든 페이지의 <code>&lt;head&gt;</code> 안쪽 가장 아래에 아래 스크립트를 넣습니다.</p>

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

  <div class="note">
    📌 <span><strong>파트너 고유 ID 와 웹 토큰</strong> — 두 값은 <a href="mailto:csm_sol@mobidoo.co.kr" class="sl-link">모비두 담당자</a>에게 발급받습니다.</span>
  </div>
</div>

<div class="section">
  <div class="section-title">설치 방법 고르기</div>
  <p class="section-sub">웹사이트 운영 환경에 따라 연동 방법을 선택합니다.</p>

  <div class="table-scroll">
    <table class="info-table">
      <thead><tr><th>방법</th><th>이럴 때</th><th>이벤트 호출</th></tr></thead>
      <tbody>
        <tr>
          <td>스크립트로 설치</td>
          <td>웹사이트 소스를 직접 수정할 수 있습니다</td>
          <td>웹사이트 코드에서</td>
        </tr>
        <tr>
          <td>GTM 으로 설치</td>
          <td>소스를 수정하지 않고 태그로 관리합니다</td>
          <td>GTM 태그에서</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="note-info">
    📘 <span><strong>카페24·고도몰은 웹 SDK 를 설치하지 않습니다.</strong> 전용 앱이 설치와 이벤트 수집을 모두 처리합니다. 설치 방법은 <a href="https://docs.sauce.im/docs/saucelink-integration-guide" class="sl-link">외부 연동 가이드</a>에 있습니다.</span>
  </div>
</div>

<div class="section">
  <div class="section-title">가이드 구성</div>
  <div class="guide-card-grid">
    <a href="/docs/saucelink-web-install" class="guide-card">
      <div class="guide-card-icon">📦</div>
      <div>
        <div class="guide-card-title">SDK 설치</div>
        <div class="guide-card-desc">스크립트 · GTM · 초기화</div>
      </div>
    </a>
    <a href="/docs/saucelink-web-events" class="guide-card">
      <div class="guide-card-icon">📡</div>
      <div>
        <div class="guide-card-title">이벤트 전송</div>
        <div class="guide-card-desc">상품 조회 · 장바구니 · 주문 · 회원가입</div>
      </div>
    </a>
    <a href="/docs/saucelink-web-advanced" class="guide-card">
      <div class="guide-card-icon">🛠</div>
      <div>
        <div class="guide-card-title">고급·문제해결</div>
        <div class="guide-card-desc">자가 진단 · 에러 메시지</div>
      </div>
    </a>
  </div>
</div>

<hr class="divider">

<a href="/docs/saucelink-web-install" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">SDK 설치 — 두 가지 설치 방법과 지원 브라우저</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
