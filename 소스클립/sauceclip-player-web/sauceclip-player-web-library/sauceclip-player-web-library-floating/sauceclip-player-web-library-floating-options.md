---
title: 위치·크기·이동 영역
excerpt: 플로팅 플레이어의 크기 배율, 화면 안 노출 위치, 드래그로 움직일 수 있는 범위를 지정하는 세 옵션을 다룹니다.
deprecated: false
hidden: false
icon: 📐
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>위치·크기·이동 영역 — 소스클립 플레이어</title>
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
.note, .note-info, .note-green, .note-warn {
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
.note-warn { background: var(--red-light); border: 1px solid rgba(239,68,68,.2); }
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

/* ── 도해 프레임 ── */
.fig-frame {
  margin: 8px 0 18px;
  border: 1px solid var(--border);
  border-radius: 10px;
  overflow: hidden;
  background: var(--surface);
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
.sl-wrap.sl-wrap .note-green > span, .sl-wrap.sl-wrap .note-warn > span{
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
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 15분</div>
    <div class="meta-chip"><span>🔧</span> 필수/선택: 선택 — 생략하면 오른쪽 아래 0.25 배율</div>
</div>

<div class="section">
  <div class="section-title">세 옵션</div>
  <p class="section-sub">모두 <code>setFloatingType</code> 의 인자입니다.</p>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>옵션</th><th>정하는 것</th><th>기본값</th></tr></thead>
      <tbody>
        <tr><td><code>size</code></td><td>크기 배율</td><td><code>0.25</code></td></tr>
        <tr><td><code>floatingPosition</code></td><td>화면 안 노출 위치</td><td><code>bottom right</code>, 여백 20px</td></tr>
        <tr><td><code>restrictionArea</code></td><td>드래그로 움직일 수 있는 범위</td><td>화면 전체</td></tr>
      </tbody>
    </table>
  </div>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">javascript</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="k">window</span>.SauceClipPlayerLib.<span class="fn">setFloatingType</span>({
  type: <span class="s">'basic'</span>,
  size: <span class="v">0.3</span>,
  floatingPosition: { position: <span class="s">'bottom left'</span>, offsetX: <span class="v">12</span> },
  restrictionArea: { elementId: <span class="s">'content'</span> }
})</pre>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">크기</div>
  <p class="section-sub"><code>size</code> 는 원래 크기에 대한 배율입니다. 세로 비율은 9:16으로 고정이라 가로만 따로 정할 수는 없습니다.</p>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>값</th><th>결과</th></tr></thead>
      <tbody>
        <tr><td><code>0.25</code></td><td>기본값</td></tr>
        <tr><td><code>0.3</code></td><td>기본보다 조금 큼</td></tr>
        <tr><td><code>1</code></td><td>원래 크기</td></tr>
      </tbody>
    </table>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">노출 위치</div>
  <p class="section-sub"><code>position</code> 은 세로와 가로를 공백으로 구분한 문자열입니다. 네 모서리 중 하나를 고릅니다.</p>

  <div class="fig-frame">
  <svg viewBox="0 0 700 470" xmlns="http://www.w3.org/2000/svg" style="display:block;width:100%;height:auto;" font-family="'Pretendard', -apple-system, sans-serif" role="img" aria-label="자사몰 페이지 네 모서리의 플로팅 노출 위치 슬롯과 기본값 bottom right">
    <rect x="30" y="30" width="640" height="400" rx="12" fill="var(--surface)" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M30 42 a12 12 0 0 1 12 -12 h616 a12 12 0 0 1 12 12 v24 h-640 z" fill="var(--bg)"/>
    <circle cx="50" cy="48" r="4" fill="var(--border)"/><circle cx="64" cy="48" r="4" fill="var(--border)"/><circle cx="78" cy="48" r="4" fill="var(--border)"/>
    <text x="350" y="52" text-anchor="middle" font-size="11" font-weight="600" fill="var(--text-light)">자사몰 페이지</text>

    <rect x="180" y="100" width="260" height="12" rx="6" fill="var(--bg)"/>
    <rect x="180" y="126" width="200" height="9" rx="4.5" fill="var(--bg)"/>
    <rect x="180" y="366" width="170" height="9" rx="4.5" fill="var(--bg)"/>
    <rect x="180" y="386" width="230" height="9" rx="4.5" fill="var(--bg)"/>

    <!-- 네 슬롯은 같은 position 값을 나타내므로 폭·높이·여백이 모두 같아야 한다 (세션 37-9) -->
    <rect x="54" y="90" width="96" height="132" rx="10" fill="none" stroke="var(--border)" stroke-width="1.3" stroke-dasharray="5 5"/>
    <text x="102" y="160" text-anchor="middle" font-size="11" font-weight="700" fill="var(--text-light)">top left</text>
    <rect x="550" y="90" width="96" height="132" rx="10" fill="none" stroke="var(--border)" stroke-width="1.3" stroke-dasharray="5 5"/>
    <text x="598" y="160" text-anchor="middle" font-size="11" font-weight="700" fill="var(--text-light)">top right</text>
    <rect x="54" y="274" width="96" height="132" rx="10" fill="none" stroke="var(--border)" stroke-width="1.3" stroke-dasharray="5 5"/>
    <text x="102" y="344" text-anchor="middle" font-size="11" font-weight="700" fill="var(--text-light)">bottom left</text>

    <rect x="533" y="240" width="130" height="22" rx="11" fill="var(--brand-light)"/>
    <text x="598" y="255" text-anchor="middle" font-size="11" font-weight="800" fill="var(--brand)">기본값 · bottom right</text>

    <rect x="550" y="274" width="96" height="132" rx="10" fill="var(--code-bg)" stroke="var(--brand)" stroke-width="2"/>
    <circle cx="598" cy="340" r="16" fill="rgba(255,255,255,0.16)"/>
    <path d="M593 332 L593 348 L607 340 Z" fill="#ffffff"/>

    <path d="M544 320 C 500 320, 490 300, 448 300" stroke="var(--text-mid)" stroke-width="1.2" fill="none"/>
    <text x="440" y="297" text-anchor="end" font-size="12" font-weight="700" fill="var(--text-dark)">size</text>
    <text x="440" y="313" text-anchor="end" font-size="10.5" font-weight="500" fill="var(--text-mid)">원래 크기의 0.25 배 (기본값)</text>

    <text x="350" y="452" text-anchor="middle" font-size="11" font-weight="600" fill="var(--text-mid)">네 모서리 모두 화면 가장자리에서 20px 떨어집니다</text>
  </svg>
  </div>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>값</th><th>위치</th></tr></thead>
      <tbody>
        <tr><td><code>'bottom right'</code></td><td>오른쪽 아래 (기본값)</td></tr>
        <tr><td><code>'bottom left'</code></td><td>왼쪽 아래</td></tr>
        <tr><td><code>'top right'</code></td><td>오른쪽 위</td></tr>
        <tr><td><code>'top left'</code></td><td>왼쪽 위</td></tr>
      </tbody>
    </table>
  </div>
  <div class="note-info">
    📘 <span>네 모서리 모두 화면 가장자리에서 20px 떨어집니다. <code>offsetX</code> · <code>offsetY</code> 값은 이 여백에 더해집니다.</span>
  </div>
  <div class="note-warn">
    ⚠️ <span><code>position</code> 에 <code>top</code> · <code>bottom</code> · <code>left</code> · <code>right</code> 외의 값을 넣으면 그 방향의 위치가 지정되지 않아 플레이어가 의도한 모서리에 붙지 않습니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">이동 영역</div>
  <p class="section-sub">시청자는 플로팅 플레이어를 드래그해 옮길 수 있습니다. <code>restrictionArea</code> 로 그 범위를 특정 요소 안으로 제한합니다.</p>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>파라미터</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td><code>element</code></td><td>범위가 될 요소를 직접 넘김. <code>elementId</code> 보다 우선</td></tr>
        <tr><td><code>elementId</code></td><td>범위가 될 요소의 ID</td></tr>
      </tbody>
    </table>
  </div>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">javascript</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="k">window</span>.SauceClipPlayerLib.<span class="fn">setFloatingType</span>({
  type: <span class="s">'basic'</span>,
  restrictionArea: { element: <span class="k">document</span>.<span class="fn">getElementById</span>(<span class="s">'content'</span>) }
})</pre>
  </div>
  <div class="note-info">
    📘 <span>지정한 ID의 요소를 찾지 못하면 범위 제한 없이 화면 전체에서 움직입니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">가장자리 붙기</div>
  <p class="section-sub">드래그를 놓은 지점이 화면 가장자리에서 100px 안이면 플레이어가 그 가장자리에 붙습니다. 범위를 제한한 경우에도 같습니다.</p>
</div>

<a href="/docs/sauceclip-player-web-library-payload" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">라이브러리 파라미터 레퍼런스 — 함수 7종의 파라미터와 기본값</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>