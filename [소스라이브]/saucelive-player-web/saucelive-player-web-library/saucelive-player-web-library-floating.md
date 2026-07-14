---
title: 플로팅 플레이어
icon: 🪄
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
<title>플로팅 플레이어 — 소스라이브 플레이어</title>
<style>
@import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css');


html { scroll-behavior: smooth; }
body {
  --brand: #FF5F00;
  --brand-light: rgba(255,95,0,0.06);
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

/* ── 인트로 ── */
.intro {
  padding: 0 0 28px;
  border-bottom: 1px solid var(--border);
  margin-bottom: 36px;
}
.intro-eyebrow {
  font-size: 11px; font-weight: 700; letter-spacing: .8px;
  text-transform: uppercase; color: var(--brand); margin-bottom: 10px;
}
.intro h1 { font-size: 1.75rem; font-weight: 800; line-height: 1.25; margin-bottom: 10px; }
.intro p  { font-size: 1.05rem; color: #3d4a60; max-width: 600px; line-height: 1.7; }

/* ── 인트로 메타 ── */
.intro-meta {
  display: flex; gap: 16px; margin-top: 16px; flex-wrap: wrap;
}
.meta-chip span { font-size: 14px; }
.meta-chip {
  display: inline-flex; align-items: center; gap: 6px;
  font-size: .82rem; font-weight: 600; color: var(--text-mid);
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 20px;
  padding: 4px 12px;
}

/* ── 섹션 ── */
.section { margin-bottom: 48px; }
.section-title {
  font-size: 1.1rem; font-weight: 800;
  color: var(--text-dark);
  margin-bottom: 6px;
  display: flex; align-items: center; gap: 8px;
}
.section-title::before {
  content: '';
  display: inline-block;
  width: 3px; height: 18px;
  background: var(--brand);
  border-radius: 2px;
  flex-shrink: 0;
}
.section-sub {
  font-size: .92rem; color: var(--text-mid);
  margin-bottom: 16px; line-height: 1.7;
  padding-left: 11px;
}

/* ── 플로팅 모드 카드 ── */
.mode-cards {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 14px;
  margin-bottom: 20px;
}
.mode-card {
  padding: 20px 18px;
  border-radius: 12px;
  border: 1.5px solid var(--border);
  background: var(--surface);
}
.mode-card h3 {
  font-size: 1rem; font-weight: 800;
  margin-bottom: 6px;
  display: flex; align-items: center; gap: 8px;
}
.mode-card p {
  font-size: .87rem; color: var(--text-mid);
  line-height: 1.65; margin-bottom: 12px;
}
.mode-behavior { font-size: .84rem; color: var(--text-mid); }
.mode-behavior li {
  display: flex; gap: 6px; margin-bottom: 4px;
  padding-left: 4px;
}
.mode-behavior li::before {
  content: '•';
  color: var(--brand);
  flex-shrink: 0;
}

/* ── 코드 블록 ── */
.code-block {
  position: relative;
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
  padding: 18px 20px; overflow-x: auto;
  font-family: 'SF Mono','Fira Code','Cascadia Code',monospace;
  font-size: .84rem; line-height: 1.75; color: var(--code-text);
}
.c  { color: #64748b; font-style: italic; }
.s  { color: #86efac; }
.k  { color: #93c5fd; }
.v  { color: #fca5a5; }
.t  { color: #f0abfc; }
.p  { color: #94a3b8; }
.fn { color: #fde68a; }

/* ── 파라미터 테이블 ── */
.param-table {
  display: block;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  width: 100%;
  border-collapse: collapse;
  font-size: .87rem;
  margin: 16px 0;
  border-radius: 10px;
  border: 1.5px solid var(--border);
}
.param-table th:nth-child(2), .param-table td:nth-child(2) { min-width: 300px; }
.param-table th:nth-child(4), .param-table td:nth-child(4) { min-width: 120px; }
.param-table th:nth-child(5), .param-table td:nth-child(5) { min-width: 280px; }
.param-table th:last-child, .param-table td:last-child { min-width: 420px; }
.param-table th {
  padding: 10px 14px;
  background: var(--bg);
  font-weight: 700; color: var(--text-mid);
  text-align: left; border-bottom: 1.5px solid var(--border);
  font-size: .81rem; text-transform: uppercase; letter-spacing: .3px;
}
.param-table td {
  padding: 10px 14px;
  border-bottom: 1px solid var(--border);
  color: var(--text-mid); vertical-align: top; line-height: 1.6;
}
.param-table tr:last-child td { border-bottom: none; }
.param-table td:first-child {
  font-family: 'SF Mono','Fira Code',monospace;
  font-size: .82rem; color: var(--brand);
  font-weight: 600; white-space: nowrap;
}
.param-table td:nth-child(2) {
  font-family: 'SF Mono','Fira Code',monospace;
  font-size: .81rem; color: var(--dev);
}
.req { display: inline-block; font-size: 10px; font-weight: 700;
  padding: 1px 7px; border-radius: 20px;
  background: rgba(255,95,0,.1); color: var(--brand); white-space: nowrap; }
.opt-badge { display: inline-block; font-size: 10px; font-weight: 700;
  padding: 1px 7px; border-radius: 20px;
  background: var(--bg); color: var(--text-light);
  border: 1px solid var(--border); white-space: nowrap; }

/* ── data-action 테이블 ── */
.simple-table {
  display: block;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  width: 100%;
  border-collapse: collapse;
  font-size: .87rem;
  margin: 16px 0;
  border-radius: 10px;
  border: 1.5px solid var(--border);
}
.simple-table th {
  padding: 10px 14px; background: var(--bg);
  font-weight: 700; color: var(--text-mid);
  text-align: left; border-bottom: 1.5px solid var(--border);
  font-size: .81rem; text-transform: uppercase; letter-spacing: .3px;
}
.simple-table td {
  padding: 10px 14px; border-bottom: 1px solid var(--border);
  color: var(--text-mid); vertical-align: middle; line-height: 1.6;
}
.simple-table tr:last-child td { border-bottom: none; }
.simple-table td:last-child, .simple-table th:last-child { min-width: 280px; }
.simple-table td:first-child {
  min-width: 260px;
  font-family: 'SF Mono','Fira Code',monospace;
  font-size: .82rem; color: var(--brand); font-weight: 600;
}
.simple-table td:nth-child(2) {
  font-family: 'SF Mono','Fira Code',monospace;
  font-size: .81rem; color: var(--green);
  min-width: 260px;
}

/* ── note ── */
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
.note-warn {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--red-light);
  border: 1px solid rgba(239,68,68,.18);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-warn strong { color: var(--red); }

/* ── 서브 섹션 ── */
.sub-section { margin-bottom: 32px; }
.sub-title {
  font-size: .95rem; font-weight: 800;
  color: var(--text-dark); margin-bottom: 8px;
  padding-bottom: 8px;
  border-bottom: 1px solid var(--border);
}

/* ── 코드 탭 ── */
input[type="radio"] { display: none; }
.tab-wrap { margin-bottom: 8px; }
.tabs {
  display: flex; gap: 4px;
  border-bottom: 2px solid var(--border);
  margin-bottom: 20px;
}
.tab-label {
  padding: 8px 18px;
  font-size: .88rem; font-weight: 700;
  color: var(--text-light); cursor: pointer;
  border-bottom: 2.5px solid transparent;
  margin-bottom: -2px;
  transition: color .15s, border-color .15s;
}
.tab-label:hover { color: var(--brand); }
#tab-ios:checked ~ .tabs label[for="tab-ios"], #tab-aos:checked ~ .tabs label[for="tab-aos"]{
  color: var(--brand); border-bottom-color: var(--brand);
}
.panel { display: none; }
#tab-ios:checked ~ .panels #p-ios, #tab-aos:checked ~ .panels #p-aos{ display: block; }

/* ── 다음 페이지 네비 ── */
.nav-next {
  display: flex; align-items: center; justify-content: space-between; gap: 16px;
  padding: 16px 20px; border-radius: 10px;
  border: 1.5px solid var(--border);
  background: var(--surface); margin-top: 48px;
  transition: border-color .18s, box-shadow .18s;
}
.nav-next:hover { border-color: var(--brand); box-shadow: 0 4px 18px rgba(255,95,0,.08); }
.nav-next-label { font-size: .82rem; color: var(--text-light); margin-bottom: 3px; }
.nav-next-title { font-size: 1rem; font-weight: 800; color: var(--text-dark); }
.nav-next-arrow { font-size: 20px; color: var(--brand); flex-shrink: 0; }

.divider { height: 1px; background: var(--border); margin: 36px 0; }

/* 플로팅 모드 비교표 (scoped, var()로 다크 자동 대응) */
.sl-wrap .fl-cmp-scroll{ overflow-x:auto; -webkit-overflow-scrolling:touch; margin:4px 0 20px; }
.sl-wrap .fl-cmp{ width:100%; border-collapse:collapse; font-size:.9rem; min-width:520px; }
.sl-wrap .fl-cmp th, .sl-wrap .fl-cmp td{ border:1px solid var(--border); padding:10px 13px; text-align:left; vertical-align:top; line-height:1.5; }
.sl-wrap .fl-cmp thead th{ background:var(--bg); font-weight:700; color:var(--text-dark); }
.sl-wrap .fl-cmp tbody th, .sl-wrap .fl-cmp td:first-child{ background:var(--bg); font-weight:600; color:var(--text-mid); white-space:nowrap; }

@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
  .mode-cards { grid-template-columns: 1fr; }
  .param-table, .compare-table{ display: block; overflow-x: auto; -webkit-overflow-scrolling: touch; }
}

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
[data-color-mode="dark"] .sl-wrap .intro p{ color:#c4d2e0; }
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
  [data-color-mode="system"] .sl-wrap .intro p{ color:#c4d2e0; }
}
</style>
</head>
<body>
<div class="sl-wrap">
<!-- 인트로 -->
<div class="intro">
  <p>플로팅 기능을 사용하면 사용자가 상품 페이지나 다른 페이지로 이동하더라도 플레이어를 작은 화면으로 계속 시청할 수 있습니다. 두 가지 플로팅 모드를 제공합니다.</p>
  <div class="intro-meta">
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 15~20분</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: 라이브러리 설치 및 플레이어 실행 확인</div>
  </div>
</div>

<!-- 플로팅 모드 선택 -->
<div class="section">
  <div class="section-title">플로팅 모드 선택</div>
  <p class="section-sub"><code>setFloatingType()</code>의 <code>type</code> 값으로 모드를 선택합니다.</p>

  <div class="fl-cmp-scroll">
    <table class="fl-cmp">
      <thead><tr><th>비교 항목</th><th>📌 기본 플로팅 <code>basic</code></th><th>📜 스크롤 플로팅 <code>scroll</code></th></tr></thead>
      <tbody>
        <tr><td>등장 시점</td><td>페이지 로드 시 바로 플로팅 플레이어로 표시</td><td>임베드된 플레이어를 지나 스크롤할 때 플로팅으로 전환</td></tr>
        <tr><td>전제 조건</td><td>일반 플레이어 영역이 없어도 됨</td><td>페이지에 일반 플레이어가 임베드되어 있어야 자연스러움</td></tr>
        <tr><td>닫기 버튼</td><td>사라진 뒤 재접속 시 다시 노출</td><td>사라진 뒤 원래 위치로 스크롤하면 다시 생성</td></tr>
        <tr><td>확대 버튼</td><td>기본 플레이어 링크로 이동</td><td>플레이어 위치(최상단)로 스크롤</td></tr>
        <tr><td>추천 상황</td><td>플로팅을 단독으로 사용하거나, 라이브 링크를 공유해 바로 시청하게 할 때</td><td>상세페이지에 플레이어가 있고, 스크롤로 지나쳐도 시청을 유지하고 싶을 때</td></tr>
      </tbody>
    </table>
  </div>

  <div class="mode-cards">
    <div class="mode-card">
      <h3>📌 기본 플로팅 <code style="font-size:.78rem;">type: 'basic'</code></h3>
      <p>페이지 로드 시 바로 플로팅 플레이어 형태로 나타납니다.</p>
      <div class="mode-figure" style="margin:6px 0 14px;border:1px solid var(--border);border-radius:10px;overflow:hidden;background:var(--surface);">
      <svg viewBox="34 50 692 410" xmlns="http://www.w3.org/2000/svg" style="display:block;width:100%;height:auto;" font-family="'Pretendard', -apple-system, sans-serif" role="img" aria-label="기본 플로팅: 페이지 로드 시 우하단에 플로팅 플레이어가 바로 나타나는 모습">
        <rect x="40" y="56" width="680" height="398" rx="12" fill="#ffffff" stroke="#e8edf3" stroke-width="1.5"/>
        <rect x="40" y="56" width="680" height="26" rx="12" fill="#f8fafc"/>
        <rect x="40" y="74" width="680" height="10" fill="#f8fafc"/>
        <circle cx="58" cy="69" r="3.5" fill="#e8edf3"/><circle cx="70" cy="69" r="3.5" fill="#e8edf3"/><circle cx="82" cy="69" r="3.5" fill="#e8edf3"/>
        <rect x="72" y="104" width="300" height="16" rx="4" fill="#e8edf3"/>
        <rect x="72" y="130" width="210" height="10" rx="4" fill="#eef2f7"/>
        <rect x="72" y="160" width="556" height="150" rx="10" fill="#eef2f7"/>
        <text x="350" y="240" text-anchor="middle" font-size="12" font-weight="700" fill="#cdd6e0">상품 상세 이미지</text>
        <rect x="72" y="328" width="556" height="10" rx="4" fill="#eef2f7"/>
        <rect x="72" y="348" width="430" height="10" rx="4" fill="#eef2f7"/>
        <rect x="72" y="368" width="480" height="10" rx="4" fill="#eef2f7"/>
        <rect x="72" y="388" width="360" height="10" rx="4" fill="#eef2f7"/>
        <rect x="706" y="64" width="5" height="384" rx="2.5" fill="#f1f5f9"/>
        <rect x="706" y="64" width="5" height="120" rx="2.5" fill="#cdd6e0"/>
        <g>
          <animateTransform attributeName="transform" type="translate" values="620 342; 620 318; 620 318; 620 318; 620 342" keyTimes="0;0.13;0.5;0.88;1" dur="6s" repeatCount="indefinite"/>
          <animate attributeName="opacity" values="0;1;1;1;0" keyTimes="0;0.13;0.5;0.88;1" dur="6s" repeatCount="indefinite"/>
          <rect x="0" y="0" width="84" height="126" rx="9" fill="#ffffff" stroke="#FF5F00" stroke-width="2"/>
          <rect x="5" y="5" width="74" height="90" rx="4" fill="#1e2637"/>
          <rect x="10" y="9" width="26" height="11" rx="2" fill="#FF5F00"/>
          <text x="23" y="17.5" text-anchor="middle" font-size="6" font-weight="800" fill="#fff">LIVE</text>
          <circle cx="42" cy="46" r="9" fill="#3a465e"/>
          <path d="M28 74 a14 13 0 0 1 28 0 Z" fill="#3a465e"/>
          <circle cx="71" cy="13" r="5" fill="rgba(255,255,255,.9)"/>
          <text x="71" y="16" text-anchor="middle" font-size="7" font-weight="800" fill="#52627a">×</text>
          <rect x="6" y="100" width="48" height="6" rx="2" fill="#e8edf3"/>
          <rect x="6" y="111" width="72" height="11" rx="3" fill="#f8fafc" stroke="#e8edf3"/>
        </g>
        <text x="556" y="300" text-anchor="end" font-size="12" font-weight="700" fill="#52627a">⚡ 로드 시 바로 →</text>
      </svg>
      </div>
      <ul class="mode-behavior">
        <li>닫기 버튼: 플로팅 플레이어가 사라지며, 재접속 시 다시 노출됩니다.</li>
        <li>확대 버튼: 기본 플레이어 링크로 리다이렉트됩니다.</li>
      </ul>
      <div style="margin-top:12px;padding-top:12px;border-top:1px solid var(--border);font-size:.8rem;color:var(--text-light);font-weight:700;letter-spacing:.3px;text-transform:uppercase;">이런 상황에 적합</div>
      <ul class="mode-behavior" style="margin-top:6px;">
        <li>별도 일반 플레이어 영역 없이 플로팅만 단독으로 사용할 때</li>
        <li>라이브 링크를 공유해 바로 플로팅으로 시청하게 할 때</li>
      </ul>
    </div>
    <div class="mode-card">
      <h3>📜 스크롤 플로팅 <code style="font-size:.78rem;">type: 'scroll'</code></h3>
      <p>플레이어가 화면에서 보이지 않을 때 스크롤 이벤트에 따라 플로팅 형태로 전환됩니다.</p>
      <div class="mode-figure" style="margin:6px 0 14px;border:1px solid var(--border);border-radius:10px;overflow:hidden;background:var(--surface);">
      <svg viewBox="34 50 692 410" xmlns="http://www.w3.org/2000/svg" style="display:block;width:100%;height:auto;" font-family="'Pretendard', -apple-system, sans-serif" role="img" aria-label="스크롤 플로팅: 임베드된 플레이어를 지나 스크롤하면 우하단 플로팅으로 전환되는 모습">
        <defs>
          <clipPath id="sl-floatScrollClip"><rect x="48" y="62" width="664" height="386" rx="2"/></clipPath>
        </defs>
        <rect x="40" y="56" width="680" height="398" rx="12" fill="#ffffff" stroke="#e8edf3" stroke-width="1.5"/>
        <rect x="40" y="56" width="680" height="26" rx="12" fill="#f8fafc"/>
        <rect x="40" y="74" width="680" height="10" fill="#f8fafc"/>
        <circle cx="58" cy="69" r="3.5" fill="#e8edf3"/><circle cx="70" cy="69" r="3.5" fill="#e8edf3"/><circle cx="82" cy="69" r="3.5" fill="#e8edf3"/>
        <g clip-path="url(#sl-floatScrollClip)">
          <g>
            <animateTransform attributeName="transform" type="translate" values="0 0; 0 -300; 0 -300; 0 0" keyTimes="0;0.4;0.62;1" dur="6s" repeatCount="indefinite"/>
            <rect x="72" y="80" width="300" height="14" rx="4" fill="#e8edf3"/>
            <rect x="72" y="104" width="200" height="10" rx="4" fill="#eef2f7"/>
            <g transform="translate(72,132)">
              <rect x="0" y="0" width="170" height="252" rx="8" fill="#ffffff" stroke="#e8edf3" stroke-width="1.5"/>
              <rect x="8" y="8" width="154" height="182" rx="4" fill="#1e2637"/>
              <rect x="16" y="17" width="40" height="15" rx="3" fill="#FF5F00"/>
              <text x="36" y="28" text-anchor="middle" font-size="9" font-weight="800" fill="#fff">LIVE</text>
              <circle cx="85" cy="92" r="15" fill="#3a465e"/>
              <path d="M62 145 a23 22 0 0 1 46 0 Z" fill="#3a465e"/>
              <circle cx="148" cy="150" r="6" fill="rgba(255,255,255,.18)"/>
              <rect x="10" y="198" width="120" height="9" rx="3" fill="#e8edf3"/>
              <rect x="10" y="213" width="86" height="8" rx="3" fill="#eef2f7"/>
              <rect x="10" y="228" width="152" height="18" rx="4" fill="#f8fafc" stroke="#e8edf3"/>
              <rect x="14" y="231" width="12" height="12" rx="2" fill="#d6dee8"/>
              <text x="31" y="241" font-size="8" font-weight="800" fill="#FF5F00">63% 43,070원</text>
            </g>
            <rect x="72" y="400" width="300" height="118" rx="10" fill="#eef2f7"/>
            <text x="222" y="463" text-anchor="middle" font-size="12" font-weight="700" fill="#9aaab8">상품 설명 영역 1</text>
            <rect x="72" y="534" width="300" height="118" rx="10" fill="#eef2f7"/>
            <text x="222" y="597" text-anchor="middle" font-size="12" font-weight="700" fill="#9aaab8">상품 설명 영역 2</text>
            <rect x="72" y="668" width="300" height="118" rx="10" fill="#eef2f7"/>
            <text x="222" y="731" text-anchor="middle" font-size="12" font-weight="700" fill="#9aaab8">상품 설명 영역 3</text>
          </g>
        </g>
        <rect x="706" y="64" width="5" height="384" rx="2.5" fill="#f1f5f9"/>
        <rect x="706" y="64" width="5" height="90" rx="2.5" fill="#cdd6e0">
          <animate attributeName="y" values="64;294;294;64" keyTimes="0;0.4;0.62;1" dur="6s" repeatCount="indefinite"/>
        </rect>
        <g transform="translate(620,318)">
          <animate attributeName="opacity" values="0;0;1;1;0;0" keyTimes="0;0.32;0.44;0.58;0.66;1" dur="6s" repeatCount="indefinite"/>
          <rect x="0" y="0" width="84" height="126" rx="9" fill="#ffffff" stroke="#FF5F00" stroke-width="2"/>
          <rect x="5" y="5" width="74" height="90" rx="4" fill="#1e2637"/>
          <rect x="10" y="9" width="26" height="11" rx="2" fill="#FF5F00"/>
          <text x="23" y="17.5" text-anchor="middle" font-size="6" font-weight="800" fill="#fff">LIVE</text>
          <circle cx="42" cy="46" r="9" fill="#3a465e"/>
          <path d="M28 74 a14 13 0 0 1 28 0 Z" fill="#3a465e"/>
          <circle cx="71" cy="13" r="5" fill="rgba(255,255,255,.9)"/>
          <text x="71" y="16" text-anchor="middle" font-size="7" font-weight="800" fill="#52627a">×</text>
          <rect x="6" y="100" width="48" height="6" rx="2" fill="#e8edf3"/>
          <rect x="6" y="111" width="72" height="11" rx="3" fill="#f8fafc" stroke="#e8edf3"/>
        </g>
        <text x="470" y="250" font-size="12" font-weight="700" fill="#52627a">스크롤 ↓</text>
      </svg>
      </div>
      <ul class="mode-behavior">
        <li>닫기 버튼: UI가 사라지지만 원래 위치로 스크롤 시 다시 생성됩니다.</li>
        <li>확대 버튼: 최상단 위치로 스크롤을 올려줍니다.</li>
      </ul>
      <div style="margin-top:12px;padding-top:12px;border-top:1px solid var(--border);font-size:.8rem;color:var(--text-light);font-weight:700;letter-spacing:.3px;text-transform:uppercase;">이런 상황에 적합</div>
      <ul class="mode-behavior" style="margin-top:6px;">
        <li>자사몰 페이지에 일반 플레이어가 이미 임베드되어 있을 때</li>
        <li>사용자가 스크롤해 플레이어를 지나쳐도 시청을 유지시키고 싶을 때</li>
      </ul>
    </div>
  </div>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript — 기본 플로팅</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre>window.SauceLiveLib.<span class="fn">setInit</span>({ <span class="k">broadcastId</span>: <span class="s">'라이브ID를 입력해주세요'</span> });
window.SauceLiveLib.<span class="fn">setFloatingType</span>({ <span class="k">type</span>: <span class="s">'basic'</span> });
window.SauceLiveLib.<span class="fn">load</span>();</pre>
  </div>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript — 스크롤 플로팅</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre>window.SauceLiveLib.<span class="fn">setInit</span>({ <span class="k">broadcastId</span>: <span class="s">'라이브ID를 입력해주세요'</span> });
window.SauceLiveLib.<span class="fn">setFloatingType</span>({ <span class="k">type</span>: <span class="s">'scroll'</span> });
window.SauceLiveLib.<span class="fn">load</span>();</pre>
  </div>
</div>

<div class="divider"></div>

<!-- 세부 옵션 커스텀 -->
<div class="section">
  <div class="section-title">세부 옵션 커스텀</div>
  <p class="section-sub">플로팅 사이즈, 위치, 노출 버튼 등을 상세하게 설정할 수 있습니다. 전체 파라미터는 <a href="/docs/saucelive-player-web-library-payload#setFloatingType" style="color:var(--brand);font-weight:600;" target="_blank" rel="noopener noreferrer">파라미터 레퍼런스 — setFloatingType</a>을 참고하세요.</p>
  <div class="mode-figure" style="margin:8px 0 18px;border:1px solid var(--border);border-radius:10px;overflow:hidden;background:var(--surface);">
  <svg viewBox="24 58 676 438" xmlns="http://www.w3.org/2000/svg" style="display:block;width:100%;height:auto;" font-family="'Pretendard', -apple-system, sans-serif" role="img" aria-label="플로팅 플레이어 노출 위치 4분면(기본값 bottom right)과 닫기·음소거·확대 버튼 구성">
    <rect x="30" y="66" width="660" height="420" rx="12" fill="#ffffff" stroke="#e8edf3" stroke-width="1.5"/>
    <rect x="30" y="66" width="660" height="30" rx="12" fill="#f8fafc"/>
    <rect x="30" y="84" width="660" height="12" fill="#f8fafc"/>
    <circle cx="50" cy="81" r="4" fill="#e8edf3"/><circle cx="64" cy="81" r="4" fill="#e8edf3"/><circle cx="78" cy="81" r="4" fill="#e8edf3"/>
    <text x="350" y="85" text-anchor="middle" font-size="11" font-weight="600" fill="#9aaab8">자사몰 페이지</text>

    <rect x="60" y="120" width="280" height="14" rx="4" fill="#f1f5f9"/>
    <rect x="60" y="144" width="220" height="10" rx="4" fill="#f4f7fa"/>
    <rect x="60" y="300" width="180" height="10" rx="4" fill="#f4f7fa"/>
    <rect x="60" y="320" width="240" height="10" rx="4" fill="#f4f7fa"/>

    <rect x="58" y="112" width="92" height="138" rx="8" fill="none" stroke="#d6dee8" stroke-width="1.3" stroke-dasharray="5 5"/>
    <text x="104" y="186" text-anchor="middle" font-size="11" font-weight="700" fill="#9aaab8" letter-spacing="0.3">top left</text>
    <rect x="464" y="112" width="92" height="138" rx="8" fill="none" stroke="#d6dee8" stroke-width="1.3" stroke-dasharray="5 5"/>
    <text x="510" y="186" text-anchor="middle" font-size="11" font-weight="700" fill="#9aaab8" letter-spacing="0.3">top right</text>
    <rect x="58" y="334" width="92" height="138" rx="8" fill="none" stroke="#d6dee8" stroke-width="1.3" stroke-dasharray="5 5"/>
    <text x="104" y="408" text-anchor="middle" font-size="11" font-weight="700" fill="#9aaab8" letter-spacing="0.3">bottom left</text>

    <rect x="470" y="306" width="148" height="22" rx="11" fill="rgba(255,95,0,0.08)"/>
    <text x="544" y="321" text-anchor="middle" font-size="11" font-weight="800" fill="#FF5F00">기본값 · bottom right</text>

    <rect x="546" y="334" width="120" height="138" rx="10" fill="#1e2637" stroke="#FF5F00" stroke-width="2"/>
    <circle cx="567" cy="352" r="9" fill="#2b3650"/>
    <text x="567" y="356" text-anchor="middle" font-size="11" font-weight="700" fill="#ffffff">×</text>
    <circle cx="606" cy="352" r="9" fill="#2b3650"/>
    <text x="606" y="356" text-anchor="middle" font-size="10" fill="#ffffff">🔇</text>
    <circle cx="645" cy="352" r="9" fill="#2b3650"/>
    <text x="645" y="356" text-anchor="middle" font-size="10" fill="#ffffff">⤢</text>
    <rect x="556" y="372" width="34" height="15" rx="3" fill="#FF5F00"/>
    <text x="573" y="383" text-anchor="middle" font-size="9" font-weight="800" fill="#ffffff">LIVE</text>
    <circle cx="606" cy="430" r="15" fill="rgba(255,255,255,0.14)"/>
    <path d="M601 423 L601 437 L613 430 Z" fill="#ffffff"/>

    <path d="M567 343 C 567 270, 300 250, 250 250" stroke="#52627a" stroke-width="1.2" fill="none"/>
    <path d="M606 343 C 606 250, 320 218, 250 218" stroke="#52627a" stroke-width="1.2" fill="none"/>
    <path d="M645 343 C 645 230, 340 186, 250 186" stroke="#52627a" stroke-width="1.2" fill="none"/>

    <text x="244" y="190" text-anchor="end" font-size="12.5" font-weight="700" fill="#1a2332">⤢ fullscreen</text>
    <text x="244" y="205" text-anchor="end" font-size="10.5" font-weight="500" fill="#52627a">확대 — 기본 플레이어로 이동</text>
    <text x="244" y="222" text-anchor="end" font-size="12.5" font-weight="700" fill="#1a2332">🔇 mute</text>
    <text x="244" y="237" text-anchor="end" font-size="10.5" font-weight="500" fill="#52627a">음소거 토글</text>
    <text x="244" y="254" text-anchor="end" font-size="12.5" font-weight="700" fill="#1a2332">× exit</text>
    <text x="244" y="269" text-anchor="end" font-size="10.5" font-weight="500" fill="#52627a">닫기 — 재접속 시 다시 노출</text>

    <text x="606" y="466" text-anchor="middle" font-size="11" font-weight="600" fill="#52627a">size · position · buttonList 로 커스텀</text>
  </svg>
  </div>

  <table class="param-table">
    <thead>
      <tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr>
    </thead>
    <tbody>
      <tr>
        <td>type</td>
        <td>'basic' | 'scroll'</td>
        <td><span class="req">필수</span></td>
        <td>—</td>
        <td>플로팅 모드 타입</td>
      </tr>
      <tr>
        <td>size</td>
        <td>{ width, height? }</td>
        <td><span class="opt-badge">선택</span></td>
        <td>—</td>
        <td>플로팅 플레이어 크기. CSS 값으로 지정합니다. (예: <code>{ width: '135px', height: '230px' }</code>)</td>
      </tr>
      <tr>
        <td>position</td>
        <td>{ position, offsetX?, offsetY? }</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>bottom right</code></td>
        <td>플로팅 노출 위치. <code>'top left'</code> <code>'top right'</code> <code>'bottom left'</code> <code>'bottom right'</code> 중 선택. 기본 20px 여백 적용. offsetX/Y로 미세 조정 가능.</td>
      </tr>
      <tr>
        <td>restrictionArea</td>
        <td>{ element? | elementId? }</td>
        <td><span class="opt-badge">선택</span></td>
        <td>—</td>
        <td>플로팅 플레이어가 이동할 수 있는 영역을 특정 HTML 요소 안으로 제한합니다.</td>
      </tr>
      <tr>
        <td>buttonList</td>
        <td>string[]</td>
        <td><span class="opt-badge">선택</span></td>
        <td><code>['exit','mute','fullscreen']</code></td>
        <td>노출할 버튼 지정. <code>'exit'</code> 닫기, <code>'mute'</code> 음소거, <code>'fullscreen'</code> 확대. 미설정 시 기본 3개 버튼 노출.</td>
      </tr>
    </tbody>
  </table>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript — 커스텀 옵션 예시</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre>window.SauceLiveLib.<span class="fn">setInit</span>({ <span class="k">broadcastId</span>: <span class="s">'라이브ID를 입력해주세요'</span> });
window.SauceLiveLib.<span class="fn">setFloatingType</span>({
  <span class="k">type</span>: <span class="s">'basic'</span>,
  <span class="k">size</span>: { <span class="k">width</span>: <span class="s">'135px'</span>, <span class="k">height</span>: <span class="s">'230px'</span> },
  <span class="k">restrictionArea</span>: { <span class="k">element</span>: document.body },
  <span class="k">position</span>: { <span class="k">position</span>: <span class="s">'bottom right'</span> },
  <span class="k">buttonList</span>: [<span class="s">'exit'</span>]  <span class="c">// 닫기 버튼만 노출</span>
});
window.SauceLiveLib.<span class="fn">load</span>();</pre>
  </div>

  <div class="note-info">
    📌 <span><strong>스냅(자동 정렬)</strong> — 플로팅 플레이어를 드래그하면 화면 모서리(상단 좌/우, 하단 좌/우) 중 가장 가까운 위치로 자동 정렬됩니다. 별도 설정 없이 기본 적용되며, <code>restrictionArea</code>로 이동 영역을 제한한 경우 그 영역의 모서리를 기준으로 정렬됩니다.</span>
  </div>
</div>

<div class="divider"></div>

<!-- 버튼 동작 커스텀 (브릿지 이벤트) -->
<div class="section">
  <div class="section-title">버튼 동작 커스텀 (브릿지 이벤트)</div>
  <p class="section-sub">닫기·확대 버튼의 기본 동작을 취소하고 직접 정의한 함수로 대체할 수 있습니다. 아래 함수명을 전역으로 선언하면 기본 동작이 자동으로 비활성화됩니다.</p>

  <table class="simple-table">
    <thead>
      <tr><th>함수명</th><th>설명</th></tr>
    </thead>
    <tbody>
      <tr>
        <td>sauceflexFloatingModeFullscreen</td>
        <td>확대 버튼의 기본 동작(리다이렉트)이 취소되고 선언된 함수가 실행됩니다.</td>
      </tr>
      <tr>
        <td>sauceflexFloatingModeExit</td>
        <td>닫기 버튼의 기본 동작이 취소되고 선언된 함수가 실행됩니다.</td>
      </tr>
      <tr>
        <td>sauceflexFloatingTogglePlay</td>
        <td>정지/재생 버튼의 기본 동작을 커스텀합니다.</td>
      </tr>
    </tbody>
  </table>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript — 버튼 동작 커스텀 예시</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre><span class="c">// ⚠️ 함수 내부에서 직접 호출하지 마세요</span>
function <span class="fn">sauceflexFloatingModeFullscreen</span>() {
  <span class="c">// 확대 버튼 클릭 시 실행할 커스텀 동작을 정의합니다</span>
  console.<span class="fn">log</span>(<span class="s">'확대 버튼 클릭'</span>);
}
function <span class="fn">sauceflexFloatingModeExit</span>() {
  <span class="c">// 닫기 버튼 클릭 시 실행할 커스텀 동작을 정의합니다</span>
  console.<span class="fn">log</span>(<span class="s">'닫기 버튼 클릭'</span>);
}

window.SauceLiveLib.<span class="fn">setInit</span>({ <span class="k">broadcastId</span>: <span class="s">'라이브ID를 입력해주세요'</span> });
window.SauceLiveLib.<span class="fn">setFloatingType</span>({ <span class="k">type</span>: <span class="s">'basic'</span> });
window.SauceLiveLib.<span class="fn">load</span>();</pre>
  </div>

  <div class="note-warn">
    ⚠️ <span><strong>주의</strong> — 커스텀 함수는 전역으로 선언만 해주세요. 함수 내부에서 직접 호출하면 의도하지 않은 동작이 발생할 수 있습니다.</span>
  </div>
</div>

<div class="divider"></div>

<!-- 이벤트 태깅 -->
<div class="section">
  <div class="section-title">이벤트 태깅 및 인터랙션 추적</div>
  <p class="section-sub">플로팅 플레이어 내 버튼과 컨트롤에는 고정된 <code>data-action</code> 속성이 부여되어 있습니다. 이를 활용해 Adobe Analytics 등의 분석 도구로 사용자 인터랙션을 추적할 수 있습니다.</p>

  <table class="simple-table">
    <thead>
      <tr><th>이벤트</th><th>data-action 값</th><th>설명</th></tr>
    </thead>
    <tbody>
      <tr>
        <td>플로팅 닫기</td>
        <td>floating-close</td>
        <td>닫기 버튼 클릭</td>
      </tr>
      <tr>
        <td>플로팅 풀스크린</td>
        <td>floating-fullscreen</td>
        <td>확대 버튼 클릭 (원래 플레이어로 이동)</td>
      </tr>
      <tr>
        <td>플로팅 음소거</td>
        <td>floating-mute-on / floating-mute-off</td>
        <td>음소거 상태에 따라 전환</td>
      </tr>
      <tr>
        <td>영상 정지 / 재생</td>
        <td>floating-pause / floating-play</td>
        <td>플레이어의 재생 상태 변화</td>
      </tr>
    </tbody>
  </table>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript — Analytics 이벤트 태깅 예시</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre>const sauceLiveEl = document.<span class="fn">getElementById</span>(<span class="s">'sauce_live'</span>);
sauceLiveEl?.<span class="fn">addEventListener</span>(<span class="s">'click'</span>, function(event) {
  const action = event.target.<span class="fn">getAttribute</span>(<span class="s">'data-action'</span>);

  if (action === <span class="s">'floating-close'</span>) {
    <span class="c">// 닫기 이벤트 트래킹 코드 추가</span>
  }
  if (action === <span class="s">'floating-fullscreen'</span>) {
    <span class="c">// 확대 이벤트 트래킹 코드 추가</span>
  }
  if (action === <span class="s">'floating-mute-on'</span>) {
    <span class="c">// 음소거 이벤트 트래킹 코드 추가</span>
  }
  if (action === <span class="s">'floating-pause'</span>) {
    <span class="c">// 일시정지 이벤트 트래킹 코드 추가</span>
  }
});</pre>
  </div>
</div>

<div class="divider"></div>

<!-- 완성 예시 -->
<div class="section">
  <div class="section-title">완성 예시 코드</div>
  <p class="section-sub">기본 플로팅 모드 전체 구현 예시입니다. <code>broadcastId</code>를 교체하면 바로 실행할 수 있습니다.</p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">HTML — 완성 예시</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre><span class="t">&lt;html&gt;</span>
<span class="t">&lt;head&gt;</span>
  <span class="t">&lt;meta</span> <span class="k">name</span><span class="p">=</span><span class="s">"viewport"</span> <span class="k">content</span><span class="p">=</span><span class="s">"width=device-width, initial-scale=1.0, maximum-scale=1.0, viewport-fit=cover"</span> <span class="t">/&gt;</span>
  <span class="t">&lt;script</span> <span class="k">type</span><span class="p">=</span><span class="s">"text/javascript"</span>
          <span class="k">src</span><span class="p">=</span><span class="s">"https://player.sauceflex.com/static/js/SauceLiveLib.js"</span><span class="t">&gt;&lt;/script&gt;</span>
  <span class="t">&lt;style&gt;</span>
    html, body { margin: <span class="v">0</span>; padding: <span class="v">0</span>; background-color: <span class="s">#333</span>; }
  <span class="t">&lt;/style&gt;</span>
<span class="t">&lt;/head&gt;</span>
<span class="t">&lt;body&gt;</span>
  <span class="t">&lt;div</span> <span class="k">id</span><span class="p">=</span><span class="s">'sauce_live'</span><span class="t">&gt;&lt;/div&gt;</span>
<span class="t">&lt;/body&gt;</span>
<span class="t">&lt;script&gt;</span>
window.<span class="fn">addEventListener</span>(<span class="s">"DOMContentLoaded"</span>, () => {
  window.SauceLiveLib.<span class="fn">setInit</span>({ <span class="k">broadcastId</span>: <span class="s">'라이브ID를 입력해주세요'</span> });
  window.SauceLiveLib.<span class="fn">setFloatingType</span>({ <span class="k">type</span>: <span class="s">'basic'</span> });
  window.SauceLiveLib.<span class="fn">load</span>();
});
<span class="t">&lt;/script&gt;</span>
<span class="t">&lt;/html&gt;</span></pre>
  </div>
</div>

<!-- 다음 페이지 -->
<a href="/docs/saucelive-player-web-bridge" class="nav-next" target="_blank" rel="noopener noreferrer">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🔗 브릿지 이벤트 연동 — 플레이어와 자사몰 간 이벤트 연동 시작하기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
