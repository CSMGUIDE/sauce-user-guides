---
title: 상품 페이지 연동 플로팅
excerpt: 상품 클릭 브릿지 이벤트 안에서 플로팅으로 전환하고, 상품 페이지를 플레이어 뒤에 띄우는 구성입니다. 영상을 보면서 상품을 볼 수 있습니다.
deprecated: false
hidden: false
icon: 🛍
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>상품 페이지 연동 플로팅 — 소스클립 플레이어</title>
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
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 20분</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: 라이브러리 설치 · 상품 페이지가 같은 도메인</div>
</div>

<div class="section">
  <div class="section-title">이 기능이 만드는 화면</div>
  <p class="section-sub">시청자가 클립을 보다가 상품을 누르면 <strong>영상이 작은 창으로 줄어 계속 재생되고, 그 뒤로 상품 페이지가 뜹니다.</strong><br>영상을 끊지 않고 상품을 보게 하는 구성입니다.</p>

  <div class="fig-frame">
  <svg viewBox="0 0 700 320" xmlns="http://www.w3.org/2000/svg" style="display:block;width:100%;height:auto;" font-family="'Pretendard', -apple-system, sans-serif" role="img" aria-label="상품을 클릭하면 전체 화면 클립이 작은 창으로 줄고 그 뒤에 상품 페이지가 깔리는 화면 변화">
    <!-- ① 전체 화면 재생 -->
    <rect x="46" y="26" width="150" height="248" rx="14" fill="var(--code-bg)" stroke="var(--border)" stroke-width="1.5"/>
    <circle cx="121" cy="128" r="20" fill="rgba(255,255,255,0.16)"/>
    <path d="M115 118 L115 138 L132 128 Z" fill="#ffffff"/>
    <rect x="60" y="214" width="122" height="34" rx="7" fill="rgba(255,255,255,0.14)"/>
    <rect x="68" y="222" width="18" height="18" rx="4" fill="rgba(255,255,255,0.30)"/>
    <rect x="94" y="225" width="58" height="5" rx="2.5" fill="rgba(255,255,255,0.42)"/>
    <rect x="94" y="235" width="34" height="5" rx="2.5" fill="rgba(255,255,255,0.26)"/>
    <text x="121" y="296" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text-dark)">전체 화면 재생</text>

    <!-- 화살표 -->
    <path d="M224 150 L286 150" stroke="var(--text-light)" stroke-width="1.6" fill="none"/>
    <path d="M286 150 L278 145 L278 155 Z" fill="var(--text-light)"/>
    <text x="255" y="140" text-anchor="middle" font-size="11.5" font-weight="700" fill="var(--brand)">상품 클릭</text>

    <!-- ② 상품 페이지 + 작은 창 -->
    <rect x="314" y="26" width="150" height="248" rx="14" fill="var(--surface)" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="314" y="26" width="150" height="96" rx="14" fill="var(--bg)"/>
    <rect x="314" y="100" width="150" height="22" fill="var(--bg)"/>
    <rect x="330" y="136" width="96" height="9" rx="4.5" fill="var(--border)"/>
    <rect x="330" y="154" width="70" height="8" rx="4" fill="var(--border)"/>
    <rect x="330" y="172" width="112" height="8" rx="4" fill="var(--border)"/>
    <rect x="386" y="186" width="64" height="76" rx="9" fill="var(--code-bg)" stroke="var(--brand)" stroke-width="2"/>
    <circle cx="418" cy="224" r="10" fill="rgba(255,255,255,0.18)"/>
    <path d="M415 219 L415 229 L423 224 Z" fill="#ffffff"/>
    <text x="389" y="296" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text-dark)">상품 페이지 + 작은 창 재생</text>

    <!-- 지시선 — 서로 교차하지 않도록 위 라벨은 위 요소, 아래 라벨은 아래 요소에 잇는다 -->
    <path d="M466 112 C 505 112, 505 142, 540 142" stroke="var(--text-mid)" stroke-width="1.2" fill="none"/>
    <text x="548" y="139" font-size="12" font-weight="700" fill="var(--text-dark)">상품 페이지</text>
    <text x="548" y="155" font-size="10.5" font-weight="500" fill="var(--text-mid)">화면 전체 iframe · z-index 50</text>

    <path d="M452 224 C 495 224, 500 248, 540 248" stroke="var(--text-mid)" stroke-width="1.2" fill="none"/>
    <text x="548" y="245" font-size="12" font-weight="700" fill="var(--text-dark)">플로팅 플레이어</text>
    <text x="548" y="261" font-size="10.5" font-weight="500" fill="var(--text-mid)">z-index 9999 · 재생 계속</text>
  </svg>
  </div>

  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>구성</th><th>시청자가 상품을 클릭하면</th></tr></thead>
      <tbody>
        <tr><td>기본 동작</td><td>창이 상품 페이지로 이동하고 <strong>재생이 멈춥니다</strong></td></tr>
        <tr><td>이 구성</td><td>플레이어가 작은 창으로 줄고 그 뒤에 상품 페이지가 깔립니다. <strong>재생은 이어집니다</strong></td></tr>
      </tbody>
    </table>
  </div>

  <div class="note-info">
    📘 <span><code>setFloatingProductLinkUrl</code> 은 <strong>상품 페이지를 띄우는 함수</strong>이고, <code>setFloatingType</code> 은 <strong>플레이어를 작은 창으로 바꾸는 함수</strong>입니다. 위 화면은 둘을 함께 호출해야 나옵니다 — 하나만 호출하면 작은 창만 남거나 상품 페이지만 깔립니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">동작 순서</div>
  <p class="section-sub">상품 클릭을 브릿지 이벤트로 가로채 플로팅 전환과 상품 페이지 표시를 직접 처리합니다.</p>
  <div class="flow"><span class="flow-item">전체 화면 재생</span><span class="flow-arrow">→</span><span class="flow-item">상품 클릭</span><span class="flow-arrow">→</span><span class="flow-item">sauceclipMoveProduct</span><span class="flow-arrow">→</span><span class="flow-item">플로팅 전환 + 상품 페이지</span></div>
  <ol class="step-list">
    <li>클립을 전체 화면으로 재생합니다.</li>
    <li>시청자가 상품을 클릭하면 <code>sauceclipMoveProduct</code> 가 전송되고 <strong>기본 이동은 일어나지 않습니다</strong>.</li>
    <li>핸들러에서 <code>setFloatingType</code> 으로 플레이어를 축소합니다.</li>
    <li><code>setFloatingProductLinkUrl</code> 에 상품 링크를 넘기면 그 페이지가 전체 화면 <code>iframe</code> 으로 깔립니다.</li>
  </ol>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">전체 코드</div>
  <p class="section-sub">브릿지 이벤트 함수는 <code>setInit</code> 보다 먼저 정의해도, 뒤에 정의해도 동작합니다.</p>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">html</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="t">&lt;div</span> id=<span class="s">"sauce_clip_player"</span><span class="t">&gt;&lt;/div&gt;</span>

<span class="t">&lt;script</span> src=<span class="s">"https://player.sauceclip.com/static/js/SauceClipPlayerLib.js"</span><span class="t">&gt;&lt;/script&gt;</span>
<span class="t">&lt;script&gt;</span>
  <span class="c">// 상품 클릭 — 기본 이동 대신 플로팅으로 전환한다</span>
  <span class="k">window</span>.sauceclipMoveProduct = <span class="k">function</span> (params) {
    <span class="k">window</span>.SauceClipPlayerLib.<span class="fn">setFloatingType</span>({ type: <span class="s">'basic'</span> })
    <span class="k">window</span>.SauceClipPlayerLib.<span class="fn">setFloatingProductLinkUrl</span>(params.linkUrl)
  }

  <span class="c">// 플로팅 플레이어 탭 — 플로팅을 해제한다</span>
  <span class="k">window</span>.sauceclipTogglePlay = <span class="k">function</span> () {
    <span class="k">window</span>.SauceClipPlayerLib.<span class="fn">resetFloatingType</span>()
  }

  <span class="k">window</span>.SauceClipPlayerLib.<span class="fn">setInit</span>({
    partnerUniqueId: <span class="s">'파트너 ID'</span>,
    clipId: <span class="s">'클립 ID'</span>
  })
  <span class="k">window</span>.SauceClipPlayerLib.<span class="fn">load</span>()
<span class="t">&lt;/script&gt;</span></pre>
  </div>
  <div class="note-info">
    📘 <span><code>sauceclipMoveProduct</code> 의 페이로드 필드는 <a href="/docs/sauceclip-player-web-bridge-product-click" class="sl-link">상품 클릭 연동</a>에 있습니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">상품 페이지가 뜨는 방식</div>
  <p class="section-sub"><code>setFloatingProductLinkUrl</code> 은 상품 페이지를 화면 전체를 덮는 <code>iframe</code> 으로 깝니다. 플로팅 플레이어는 그 위에 남습니다.</p>
  <div class="table-scroll">
    <table class="param-table">
      <thead><tr><th>요소</th><th>겹침 순서</th></tr></thead>
      <tbody>
        <tr><td>플로팅 플레이어</td><td><code>z-index: 9999</code></td></tr>
        <tr><td>상품 페이지 <code>iframe</code></td><td><code>z-index: 50</code></td></tr>
        <tr><td>자사몰 페이지</td><td>그 아래</td></tr>
      </tbody>
    </table>
  </div>
  <div class="note-warn">
    ⚠️ <span><strong>상품 페이지는 라이브러리를 넣은 페이지와 같은 도메인이어야 합니다.</strong> 다른 도메인이면 브라우저가 <code>iframe</code> 내부에 접근할 수 없어, 겹쳐 띄우는 대신 그 주소로 페이지가 이동합니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">상품 페이지 안에서의 이동</div>
  <p class="section-sub"><code>iframe</code> 안의 상품 페이지를 <strong>클릭하면</strong> 창 전체가 그 상품 페이지 주소로 이동합니다.<br>링크뿐 아니라 <strong>페이지 안의 어느 곳을 눌러도</strong> 같습니다. 플로팅 플레이어는 이 시점에 사라집니다.</p>
  <div class="note-warn">
    ⚠️ <span><code>linkUrl</code> 이 PC용 주소면 플로팅 뒤에 PC 화면이 깔립니다. 어드민에 등록하는 상품 링크를 모바일 주소로 맞춥니다.</span>
  </div>
</div>

<a href="/docs/sauceclip-player-web-library-floating-options" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">위치·크기·이동 영역 — size · floatingPosition · restrictionArea</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>