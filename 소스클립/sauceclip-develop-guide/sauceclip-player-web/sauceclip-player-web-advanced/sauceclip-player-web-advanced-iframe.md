---
title: iframe 연동 가이드
excerpt: '기존에 iframe 으로 구현된 환경에서 알아 둘 제약과 주의사항입니다. 신규 연동에는 라이브러리 또는 URL 연동을 권장합니다.'
deprecated: false
hidden: false
icon: 🖼
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>iframe 연동 가이드 — 소스클립 플레이어</title>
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
  --purple: #8b5cf6;
  --purple-light: rgba(139,92,246,0.07);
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
@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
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

/* ── 페이지 메타 바 ──
   타이틀과 리드 문단은 ReadMe 네이티브(frontmatter title / excerpt)가 담당한다. */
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
.meta-chip code { font-size: .95em; padding: 0 3px; }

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
.t  { color: #f9a8d4; }
.p  { color: #94a3b8; }

/* ── 콜아웃 ── */
.note, .note-info, .note-green, .note-warn, .note-limit {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note { background: var(--amber-light); border: 1px solid rgba(245,158,11,.2); }
.note strong { color: var(--text-dark); }
.note-info { background: var(--dev-light); border: 1px solid rgba(99,102,241,.18); }
.note-info strong { color: var(--dev); }
.note-green { background: var(--green-light); border: 1px solid rgba(16,185,129,.2); }
.note-green strong { color: var(--green); }
.note-warn,.note-limit { background: var(--red-light); border: 1px solid rgba(239,68,68,.2); }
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
}
.param-table td strong { color: var(--text-dark); }

/* ── 비교표 헤더 — 방식 이름 + 함수명 ──
   ⚠️ .param-table th 는 한글 라벨용으로 text-transform: uppercase 다.
   헤더에 함수명을 넣으면 SETMEMBERTOKEN 으로 변환되므로 이 셀만 예외로 둔다.
   (주석에 백틱을 쓰지 않는다 — HTMLBlock 템플릿 리터럴 안에서 escape 대상이 된다) */
.param-table th.th-method { text-transform: none; letter-spacing: 0; }
.th-method .th-name {
  display: block;
  font-size: .92rem; font-weight: 800; color: var(--text-dark);
}
.th-method .th-fn {
  display: block; margin-top: 3px;
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .78rem; font-weight: 600; color: var(--brand);
}

/* ── 필수·선택·폐기 뱃지 ── */
.req {
  display: inline-block; font-size: .72rem; font-weight: 700;
  color: var(--red); background: var(--red-light);
  border: 1px solid rgba(239,68,68,.25);
  border-radius: 4px; padding: 1px 6px; white-space: nowrap;
}
.opt-badge {
  display: inline-block; font-size: .72rem; font-weight: 700;
  color: var(--text-light); background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 4px; padding: 1px 6px; white-space: nowrap;
}
.dep-badge {
  display: inline-block; font-size: .72rem; font-weight: 700;
  color: var(--amber); background: var(--amber-light);
  border: 1px solid rgba(245,158,11,.25);
  border-radius: 4px; padding: 1px 6px; white-space: nowrap;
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

/* ── 호출 순서 칩 ── */
.flow {
  display: flex; flex-wrap: wrap; align-items: center;
  gap: 10px 0;
  margin-bottom: 16px;
}
.flow-item {
  font-size: .82rem; font-weight: 700;
  background: var(--bg); border: 1px solid var(--border);
  border-radius: 6px; padding: 6px 11px; color: var(--text-dark);
}
.flow-arrow { color: var(--text-light); margin: 0 8px; font-size: .82rem; }

/* ── 하위 가이드 카드 ── */
.guide-card-grid {
  display: grid; grid-template-columns: repeat(2, 1fr);
  gap: 12px; margin-bottom: 16px;
}
@media (max-width: 640px) {
  .guide-card-grid { grid-template-columns: 1fr; }
}
.guide-card {
  display: flex; gap: 12px; align-items: flex-start;
  padding: 16px;
  border: 1.5px solid var(--border); border-radius: 10px;
  background: var(--surface);
  transition: border-color .18s, box-shadow .18s;
}
.guide-card:hover { border-color: var(--brand); box-shadow: 0 4px 18px rgba(255,95,0,.08); }
.guide-card-icon { font-size: 20px; flex-shrink: 0; line-height: 1.3; }
.guide-card-title { font-size: .95rem; font-weight: 800; color: var(--text-dark); margin-bottom: 3px; }
.guide-card-desc { font-size: .84rem; color: var(--text-mid); line-height: 1.6; }

/* ── 레퍼런스 함수명 헤더 ── */
.fn-name {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .95rem; font-weight: 700;
  color: var(--text-dark);
  background: var(--bg);
  border: 1px solid var(--border);
  border-left: 3px solid var(--brand);
  border-radius: 6px;
  padding: 9px 13px;
  margin-bottom: 12px;
  min-width: 0;
  overflow-wrap: anywhere;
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

/* ── 섹션 구분선 ── */
.divider { height: 1px; background: var(--border); margin: 36px 0; }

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

/* ══════════ ReadMe 오버라이드 방어 — 지우지 말 것 ══════════
   ReadMe 의 .markdown-body 규칙이 우리 규칙을 specificity 로 이긴다.
   클래스를 두 번 써서(.sl-wrap.sl-wrap) 되받는다. 근거는 CLAUDE.md
   「ReadMe 임베딩 추가 체크리스트」의 R16·R23·R24·R29 항목. */
.sl-wrap.sl-wrap pre{                                    /* R16 — 코드 텍스트가 배경에 묻힘 */
  background: transparent !important;
  color: var(--code-text) !important;
}
.sl-wrap.sl-wrap .param-table{                           /* R29 — 표가 내용 크기로 축소됨 */
  display: table !important;
  width: 100% !important;
}
.sl-wrap.sl-wrap .step-list{                             /* R23 — 불릿 노출·2em 들여쓰기 */
  list-style: none !important; padding-left: 0 !important; margin-left: 0 !important;
}
.sl-wrap.sl-wrap .step-list > li + li{ margin-top: 0 !important; }
/* 긴 URL·API 이름이 본문을 가로로 밀지 않게 (2026-08-16 세션 37-5).
   ⚠️ span·code 까지 포함해야 한다 — .note* 는 flex 라 안쪽 <span> 래퍼가 줄어들지 않으면
   그 안의 긴 <code> 가 본문을 밀어낸다(쇼룸 착수 시 렌더 감사에서 실측). */
.sl-wrap.sl-wrap p, .sl-wrap.sl-wrap li, .sl-wrap.sl-wrap td,
.sl-wrap.sl-wrap span, .sl-wrap.sl-wrap code{
  overflow-wrap: anywhere;
}
.sl-wrap.sl-wrap .note > span, .sl-wrap.sl-wrap .note-info > span,
.sl-wrap.sl-wrap .note-green > span, .sl-wrap.sl-wrap .note-warn > span, .sl-wrap.sl-wrap .note-limit > span{
  min-width: 0;
}
.sl-wrap.sl-wrap pre span, .sl-wrap.sl-wrap pre code{
  overflow-wrap: normal;                                 /* 코드 블록은 자체 가로 스크롤이 정상 */
}
</style>
</head>
<body>
<div class="sl-wrap" onclick="(function(e){if(e.button!==0)return;if(e.metaKey)return;if(e.ctrlKey)return;if(e.shiftKey)return;if(e.altKey)return;if(e.defaultPrevented)return;var t=e.target;if(!t)return;if(!t.closest)return;var a=t.closest('a');if(!a)return;var h=a.getAttribute('href');if(!h)return;if(h.indexOf('/docs/')!==0)return;if(h.indexOf('#')!==-1)return;if(a.target){if(a.target!=='_self')return}var ls=document.querySelectorAll('a.rm-Sidebar-link');for(var i=0;i!==ls.length;i++){if(ls[i].getAttribute('href')===h){var p=location.pathname;e.preventDefault();ls[i].click();setTimeout(function(){if(location.pathname===p){location.href=h}},400);return}}})(event)">

<div class="page-meta">
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 10분</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: 플레이어 주소 확보</div>
</div>

<div class="section">
  <div class="section-title">이 페이지의 위치</div>
  <div class="note-limit">
    ❗ <span><strong>신규 연동을 시작한다면 이 페이지는 적합하지 않습니다.</strong> 소스클립은 <a href="/docs/sauceclip-player-web-library" class="sl-link">라이브러리 연동</a> 또는 <a href="/docs/sauceclip-player-web-url" class="sl-link">URL 연동</a>을 권장합니다. 이 가이드는 기존에 <code>iframe</code> 방식으로 구현된 환경에서 제약과 주의사항을 안내하는 참고 문서입니다.</span>
  </div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th></th><th>라이브러리</th><th>URL 연동</th><th><code>iframe</code></th></tr></thead>
      <tbody>
        <tr><td>플로팅</td><td>지원</td><td>미지원</td><td>미지원</td></tr>
        <tr><td>브릿지 이벤트 페이로드</td><td>객체</td><td>JSON 문자열</td><td>JSON 문자열</td></tr>
        <tr><td>브릿지 이벤트 수신부</td><td>동일 페이지 함수</td><td>앱 웹뷰</td><td>부모 창 <code>message</code></td></tr>
        <tr><td>신규 연동</td><td>권장</td><td>권장</td><td>비권장</td></tr>
      </tbody>
    </table>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">기본 삽입</div>
  <p class="section-sub">플레이어 주소를 <code>src</code> 로 넣습니다. 쓸 수 있는 쿼리 파라미터는 <a href="/docs/sauceclip-player-web-url" class="sl-link">URL 연동</a>과 같습니다.</p>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">html</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="t">&lt;iframe</span>
  src=<span class="s">"https://player.sauceclip.com/player?partnerUniqueId=파트너 ID&amp;clipId=클립 ID"</span>
  allow=<span class="s">"autoplay; fullscreen; picture-in-picture"</span>
  style=<span class="s">"width: 100%; height: 100%; border: none;"</span>
<span class="t">&gt;&lt;/iframe&gt;</span></pre>
  </div>
  <div class="note">
    📌 <span><code>allow</code> 속성에 <code>autoplay; fullscreen; picture-in-picture</code> 를 넣지 않으면 자동 재생이 차단되거나 전체 화면 전환이 동작하지 않을 수 있습니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">브릿지 이벤트 받기</div>
  <p class="section-sub">플레이어는 부모 창으로 <code>message</code> 를 보냅니다. 데이터는 <code>{ key, params }</code> 형태의 JSON 문자열입니다.</p>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">javascript</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="k">window</span>.<span class="fn">addEventListener</span>(<span class="s">'message'</span>, (e) =&gt; {
  <span class="k">if</span> (<span class="k">typeof</span> e.data !== <span class="s">'string'</span>) <span class="k">return</span>

  <span class="k">let</span> key
  <span class="k">let</span> params

  <span class="k">try</span> {
    <span class="k">const</span> data = <span class="k">JSON</span>.<span class="fn">parse</span>(e.data)
    key = data.key
    params = data.params
  } <span class="k">catch</span> (_error) {
    <span class="k">return</span>
  }

  <span class="k">switch</span> (key) {
    <span class="k">case</span> <span class="s">'sauceclipMoveProduct'</span>:
      <span class="k">window</span>.location.href = params.linkUrl
      <span class="k">break</span>
    <span class="k">case</span> <span class="s">'sauceclipMoveExit'</span>:
      <span class="k">window</span>.history.<span class="fn">back</span>()
      <span class="k">break</span>
    <span class="k">default</span>:
  }
})</pre>
  </div>
  <div class="note-info">
    📘 <span><code>params</code> 는 이미 파싱된 객체입니다. 값이 없는 이벤트에서는 <code>null</code> 입니다.</span>
  </div>
  <div class="note-warn">
    ⚠️ <span><code>message</code> 는 다른 스크립트도 보냅니다. <code>e.data</code> 가 문자열인지 확인하고 파싱을 <code>try</code> 로 감싸 다른 메시지에서 예외가 나지 않게 합니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">제약</div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>항목</th><th>내용</th></tr></thead>
      <tbody>
        <tr><td>중첩 <code>iframe</code></td><td>지원하지 않습니다. 플레이어는 최상위 창의 자식 <code>iframe</code> 한 겹 안에 두어야 합니다.<br>중첩하면 표시가 지연되고 브릿지 이벤트가 누락될 수 있습니다.</td></tr>
        <tr><td>플로팅</td><td>쓸 수 없습니다. 플로팅은 라이브러리 함수라 <code>iframe</code> 밖에서 호출할 수 없습니다.</td></tr>
        <tr><td>단축 URL</td><td>리다이렉트가 한 번 더 일어나 대기 시간이 늘어납니다. <code>src</code> 에는 최종 주소를 직접 넣습니다.</td></tr>
        <tr><td>링크 버튼</td><td><code>sauceclipMoveLinkButton</code> 이 부모 창으로 전달되지 않습니다. 어드민에 설정한 방식대로 플레이어가 <code>iframe</code> 안에서 링크를 엽니다.<br>현재 창 이동으로 설정하면 <code>iframe</code> 안이 링크 페이지로 바뀝니다.</td></tr>
      </tbody>
    </table>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">이벤트 목록</div>
  <p class="section-sub"><code>iframe</code> 구성에서 받을 수 있는 브릿지 이벤트입니다.</p>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>이벤트</th><th>전송 시점</th></tr></thead>
      <tbody>
        <tr><td><code>sauceclipEnter</code></td><td>플레이어 진입</td></tr>
        <tr><td><code>sauceclipMoveProduct</code></td><td>상품 클릭</td></tr>
        <tr><td><code>sauceclipOnShare</code></td><td>공유 클릭</td></tr>
        <tr><td><code>sauceclipMoveExit</code></td><td>닫기 클릭</td></tr>
        <tr><td><code>sauceclipMoveChannel</code></td><td>채널 클릭</td></tr>
        <tr><td><code>sauceclipPlayerError</code></td><td>에러 발생</td></tr>
      </tbody>
    </table>
  </div>
  <div class="note-info">
    📘 <span>각 이벤트의 페이로드는 <a href="/docs/sauceclip-player-web-bridge-payload" class="sl-link">브릿지 이벤트 레퍼런스</a>에 있습니다.</span>
  </div>
</div>

<a href="/docs/sauceclip-player-web" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">WEB 개발 가이드 — 개요로 돌아가기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>