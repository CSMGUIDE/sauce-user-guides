---
title: 샵바이 연동
deprecated: false
hidden: true
icon: 💬
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>샵바이 연동 가이드 — 소스라이브 플레이어</title>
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
 [data-color-mode="dark"] .sl-wrap .toc{ background: var(--surface); }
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
   [data-color-mode="system"] .sl-wrap .toc{ background: var(--surface); }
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
@media (max-width: 600px) { .sl-wrap { padding: 0 16px 60px; } }
.sl-wrap a, .sl-wrap a:link, .sl-wrap a:visited, .sl-wrap a:hover, .sl-wrap a:active, .sl-wrap a:focus {
  text-decoration: none !important;
  color: inherit !important;
}
.sl-wrap code {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .85em;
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
.intro p  { font-size: 1.05rem; color: #3d4a60; max-width: 560px; line-height: 1.7; }
.intro-meta {
  display: flex; gap: 10px; flex-wrap: wrap;
  margin-top: 16px;
}
.meta-chip {
  display: flex; align-items: center; gap: 6px;
  font-size: .82rem; font-weight: 600; color: var(--text-mid);
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 20px;
  padding: 4px 12px;
}
.meta-chip span { font-size: 14px; }

/* ── 섹션 ── */
.section { margin-bottom: 52px; }
.section-title {
  font-size: 1.15rem; font-weight: 800;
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
  margin-bottom: 20px; line-height: 1.7;
  padding-left: 11px;
}

/* ── 서브 섹션 ── */
.sub-section { margin-bottom: 36px; }
.sub-title {
  font-size: 1rem; font-weight: 800;
  color: var(--text-dark);
  margin-bottom: 12px;
  padding-bottom: 8px;
  border-bottom: 1px solid var(--border);
}

/* ── STEP 리스트 ── */
.step-list { list-style: none; display: flex; flex-direction: column; gap: 0; }
.step-item {
  display: flex; align-items: flex-start; gap: 16px;
  padding: 16px 0;
  border-bottom: 1px solid var(--border);
}
.step-item:last-child { border-bottom: none; }
.step-num {
  flex-shrink: 0;
  width: 28px; height: 28px;
  border-radius: 50%;
  background: var(--brand);
  color: #fff;
  font-size: .8rem; font-weight: 800;
  display: flex; align-items: center; justify-content: center;
  margin-top: 1px;
}
.step-body { flex: 1; min-width: 0; }
.step-body > strong {
  display: block; font-size: .97rem; font-weight: 700;
  color: var(--text-dark); margin-bottom: 4px;
}
.step-body p {
  font-size: .88rem; color: var(--text-mid);
  line-height: 1.65;
}

/* ── 코드 블록 ── */
.code-block {
  position: relative;
  background: var(--code-bg);
  border-radius: 10px;
  overflow: hidden;
  margin: 16px 0;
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
  border-radius: 6px;
  padding: 3px 10px;
  cursor: pointer;
  transition: background .15s, color .15s;
  font-family: inherit;
}
.copy-btn:hover { background: rgba(255,255,255,.12); color: #fff; }
.copy-btn.copied { color: var(--green); border-color: var(--green); }
.sl-wrap pre {
  padding: 18px 20px;
  overflow-x: auto;
  font-family: 'SF Mono', 'Fira Code', 'Cascadia Code', monospace;
  font-size: .82rem;
  line-height: 1.7;
  color: #e2e8f0;
}
.c  { color: #64748b; }
.s  { color: #86efac; }
.k  { color: #93c5fd; }
.v  { color: #fca5a5; }
.fn { color: #fde68a; }
.t  { color: #6ee7b7; }
.p  { color: #cbd5e1; }
.hl { background: rgba(255,95,0,.12); border-left: 3px solid var(--brand); padding-left: 6px; margin-left: -6px; }

/* ── 노트 ── */
.note {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 13px 15px; border-radius: 8px;
  background: var(--amber-light);
  border: 1px solid rgba(245,158,11,.2);
  font-size: .875rem; color: var(--text-mid);
  margin: 12px 0; line-height: 1.65;
}
.note strong { color: var(--text-dark); }
.note-warn {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 13px 15px; border-radius: 8px;
  background: var(--red-light);
  border: 1px solid rgba(239,68,68,.18);
  font-size: .875rem; color: var(--text-mid);
  margin: 12px 0; line-height: 1.65;
}
.note-warn strong { color: var(--red); }
.note-info {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 13px 15px; border-radius: 8px;
  background: var(--dev-light);
  border: 1px solid rgba(99,102,241,.18);
  font-size: .875rem; color: var(--text-mid);
  margin: 12px 0; line-height: 1.65;
}
.note-info strong { color: var(--dev); }
.note-green {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 13px 15px; border-radius: 8px;
  background: var(--green-light);
  border: 1px solid rgba(16,185,129,.2);
  font-size: .875rem; color: var(--text-mid);
  margin: 12px 0; line-height: 1.65;
}
.note-green strong { color: var(--green); }

/* ── 태그 ── */
.tag {
  display: inline-block;
  font-size: .72rem; font-weight: 700;
  padding: 2px 8px; border-radius: 20px;
  vertical-align: middle; margin-left: 4px;
}
.tag.required { background: var(--brand-light); color: var(--brand); }
.tag.optional { background: var(--bg); color: var(--text-light); border: 1px solid var(--border); }
.tag.green    { background: var(--green-light); color: var(--green); }
.tag.red      { background: var(--red-light); color: var(--red); }

/* ── 기능 레퍼런스 카드 ── */
.feature-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 12px;
  margin-bottom: 16px;
}
.feature-card {
  padding: 16px 18px;
  border: 1.5px solid var(--border);
  border-radius: 10px;
  background: var(--surface);
}
.feature-card.disabled {
  background: var(--bg);
  opacity: .7;
}
.feature-card .fc-title {
  font-size: .95rem; font-weight: 800;
  color: var(--text-dark); margin-bottom: 6px;
  display: flex; align-items: center; gap: 6px;
}
.feature-card .fc-desc {
  font-size: .85rem; color: var(--text-mid); line-height: 1.65;
}
.feature-card .fc-badge {
  display: inline-block;
  font-size: .7rem; font-weight: 700;
  padding: 2px 7px; border-radius: 20px;
  margin-top: 8px;
}
.fc-badge.auto { background: var(--dev-light); color: var(--dev); }
.fc-badge.opt  { background: var(--bg); color: var(--text-light); border: 1px solid var(--border); }
.fc-badge.na   { background: var(--red-light); color: var(--red); }

/* ── 테이블 ── */
.table-scroll {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  margin-bottom: 16px;
}
.param-table {
  width: 100%; min-width: 480px;
  border-collapse: collapse;
  font-size: .875rem;
  border: 1.5px solid var(--border);
  border-radius: 10px;
  overflow: hidden;
  margin-bottom: 0;
}
.param-table th {
  padding: 10px 14px;
  background: var(--bg);
  font-weight: 700; color: var(--text-mid);
  text-align: left;
  border-bottom: 1.5px solid var(--border);
  font-size: .82rem;
}
.param-table td {
  padding: 10px 14px;
  border-bottom: 1px solid var(--border);
  color: var(--text-mid);
  vertical-align: top; line-height: 1.55;
}
.param-table tr:last-child td { border-bottom: none; }
.param-table td:first-child { font-weight: 700; color: var(--text-dark); }

/* ── 차이점 박스 ── */
.diff-box {
  background: var(--brand-light);
  border: 1.5px solid var(--brand-border);
  border-radius: 10px;
  padding: 16px 18px;
  margin: 16px 0;
}
.diff-box .diff-title {
  font-size: .88rem; font-weight: 800;
  color: var(--brand); margin-bottom: 8px;
  display: flex; align-items: center; gap: 6px;
}
.diff-box p {
  font-size: .875rem; color: var(--text-mid); line-height: 1.65;
}

/* ── 구분선 ── */
.divider {
  border: none; border-top: 1px solid var(--border);
  margin: 44px 0;
}

/* ── 목차 (TOC) ── */
.toc {
  background: var(--bg);
  border: 1.5px solid var(--border);
  border-radius: 10px;
  padding: 16px 20px;
  margin-bottom: 40px;
}
.toc-title {
  font-size: .82rem; font-weight: 800;
  color: var(--text-mid);
  text-transform: uppercase; letter-spacing: .6px;
  margin-bottom: 10px;
}
.toc ol {
  list-style: none;
  display: flex; flex-direction: column; gap: 4px;
  counter-reset: toc;
}
.toc ol li {
  counter-increment: toc;
  font-size: .88rem;
  display: flex; align-items: center; gap: 8px;
  color: var(--text-mid);
}
.toc ol li::before {
  content: counter(toc);
  font-size: .72rem; font-weight: 800;
  color: var(--brand);
  width: 18px; height: 18px;
  background: var(--brand-light);
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0;
}
.toc ol li a { color: var(--text-mid); font-weight: 600; }
.toc ol li a:hover { color: var(--brand) !important; }
.toc-badge {
  font-size: .68rem; font-weight: 700;
  padding: 1px 6px; border-radius: 20px;
  background: var(--brand-light); color: var(--brand);
  margin-left: 4px;
}
.toc-badge.opt {
  background: var(--bg); color: var(--text-light);
  border: 1px solid var(--border);
}

/* ── nav-next ── */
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
/* R16 방어: ReadMe '.markdown-body pre' override 차단 (2026-05-27 추가) */
.sl-wrap.sl-wrap pre{
  background: transparent !important;
  color: var(--code-text) !important;
}

</style>
</head>
<body>
<div class="sl-wrap">

<!-- ① 인트로 -->
<div class="intro">
  <p>샵바이 서비스어드민의 <strong>외부 스크립트 &gt; 공통 영역 스크립트</strong>에 코드를 한 번 넣어 PC·모바일 전체에 플레이어를 노출하고, 샵바이 JS 전역 객체로 회원을 자동 연동하는 방법을 단계별로 안내합니다.</p>
  <div class="intro-meta">
    <div class="meta-chip"><span>🛒</span> 샵바이</div>
    <div class="meta-chip"><span>📦</span> SauceLiveLib.js</div>
    <div class="meta-chip"><span>💡</span> platform 파라미터 없음</div>
  </div>
</div>

<!-- 목차 -->
<div class="toc">
  <div class="toc-title">이 페이지에서 다루는 내용</div>
  <ol>
    <li><a href="#install">플레이어 설치와 회원 연동</a></li>
    <li><a href="#floating">플로팅 동작과 세부 옵션</a></li>
    <li><a href="#product">상품 연동</a></li>
    <li><a href="#features">플랫폼 기능 레퍼런스</a></li>
  </ol>
</div>

<!-- ──────────────────────────────────────── -->
<!-- ② 플레이어 설치와 회원 연동 -->
<!-- ──────────────────────────────────────── -->
<div class="section" id="install">
  <div class="section-title">플레이어 설치와 회원 연동</div>
  <p class="section-sub">샵바이는 별도 페이지 파일을 만들지 않습니다. 서비스어드민의 <strong>외부 서비스 설정 &gt; 외부 스크립트 &gt; 공통 영역 스크립트</strong>에 코드를 한 번 넣으면 전 페이지에 적용되고, 홈(<code>/</code>)에 <code>?broadcastId=라이브ID</code>로 접속하면 플레이어가 노출됩니다. 회원 정보는 샵바이가 제공하는 JS 전역 객체 <code>sb.profile</code>로 전달합니다.</p>

  <div class="diff-box" style="margin-bottom: 20px;">
    <div class="diff-title">🔑 샵바이 연동의 세 가지 특이사항</div>
    <p><strong>① 공통 영역 스크립트로 전역 삽입.</strong> 스킨 파일을 수정하지 않고 <strong>외부 스크립트</strong> 한 곳에 넣습니다. URL에 <code>broadcastId</code>가 있으면 <code>document.body</code>를 마운트(<code>id="sauce_live"</code>)로 사용하므로 별도 마운트 <code>&lt;div&gt;</code>가 필요 없습니다.<br>
    <strong>② platform 파라미터 없음.</strong> 다른 플랫폼과 달리 <code>setInit()</code>에 <code>platform</code>을 지정하지 않습니다.<br>
    <strong>③ JS 전역 객체로 회원 조회.</strong> 샵바이는 페이지 로드 시 <code>sb.profile</code> 객체를 자동으로 주입합니다. 별도 API 호출이나 치환 태그 없이 회원 정보를 읽을 수 있습니다.</p>
  </div>

  <div class="note-warn">
    ⚠️ <span><strong>외부 스크립트 전체 사용여부를 '사용함'으로 설정하세요.</strong> 이 옵션이 꺼져 있으면 공통 영역 스크립트가 적용되지 않습니다.</span>
  </div>

  <ul class="step-list" style="margin-top: 16px;">
    <li class="step-item">
      <div class="step-num">1</div>
      <div class="step-body">
        <strong>샵바이 서비스어드민에 로그인합니다.</strong>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">2</div>
      <div class="step-body">
        <strong>외부 서비스 설정 &gt; 외부 스크립트 메뉴로 이동합니다.</strong>
        <p>좌측 메뉴에서 <strong>외부 서비스 설정</strong>을 선택한 뒤 <strong>외부 스크립트</strong> 화면으로 이동합니다.</p>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">3</div>
      <div class="step-body">
        <strong>외부 스크립트 전체 사용여부를 '사용함'으로 설정합니다.</strong>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">4</div>
      <div class="step-body">
        <strong>공통 영역 스크립트 &gt; 상단 공통 &gt; PC 웹에 아래 코드를 붙여넣습니다.</strong>
        <p>라이브 ID는 진입 URL의 <code>?broadcastId=</code>에서 읽으므로 코드에 직접 넣지 않습니다. 로그인 경로(<code>/sign-in</code>) 등 자사몰에 맞는 값만 수정합니다.</p>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">5</div>
      <div class="step-body">
        <strong>모바일 웹은 'PC웹 내용과 동일하게 적용'을 체크합니다.</strong>
        <p>상단 공통 <strong>모바일 웹</strong> 영역의 <strong>PC웹 내용과 동일하게 적용</strong> 체크박스를 선택하면 같은 코드가 모바일에도 적용됩니다.</p>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">6</div>
      <div class="step-body">
        <strong>저장합니다.</strong>
        <div class="note-green" style="margin-top:10px;">
          ✓ <span>적용 확인: <code>쇼핑몰도메인/?broadcastId=라이브ID</code>로 접속했을 때 소스라이브 플레이어가 노출되면 완료입니다.</span>
        </div>
      </div>
    </li>
  </ul>

  <!-- 공통 코드 -->
  <div class="sub-title" style="margin-top: 24px;">공통 영역 스크립트에 넣을 코드 (상단 공통)</div>
  <div class="note-info">
    💡 <span>이 코드는 <code>waitForCondition</code>으로 라이브러리 로드를 기다린 뒤, URL의 <code>broadcastId</code>와 <code>sb.profile</code> 회원 정보로 플레이어를 초기화합니다. 로그인 복귀(<code>saucelogin</code> 쿠키)와 <code>setPlatformBridge</code>로 등록한 브릿지(상품·배너·리워드·종료)까지 포함합니다. PC웹·모바일웹에 동일하게 넣습니다.</span>
  </div>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">HTML — 상단 공통 (PC웹 · 모바일웹 동일)</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre><span class="t">&lt;script</span> <span class="k">type</span>=<span class="s">"text/javascript"</span> <span class="k">src</span>=<span class="s">"https://player.sauceflex.com/static/js/SauceLiveLib.js"</span><span class="t">&gt;&lt;/script&gt;</span>
<span class="t">&lt;script&gt;</span>
  <span class="c">/* 라이브러리 로드를 폴링으로 대기 — 공통 영역 스크립트는 주입 타이밍이 보장되지 않으므로 필요 */</span>
  <span class="k">const</span> <span class="fn">waitForCondition</span> = (conditionFn, interval = <span class="v">100</span>, timeout = <span class="v">2000</span>) =&gt; {
    <span class="k">return new</span> <span class="fn">Promise</span>((resolve, reject) =&gt; {
      <span class="k">const</span> startTime = Date.<span class="fn">now</span>();
      <span class="k">const</span> <span class="fn">check</span> = () =&gt; {
        <span class="k">if</span> (<span class="fn">conditionFn</span>()) <span class="fn">resolve</span>();
        <span class="k">else if</span> (Date.<span class="fn">now</span>() - startTime &gt; timeout) <span class="fn">reject</span>(<span class="k">new</span> <span class="fn">Error</span>(<span class="s">'Timeout'</span>));
        <span class="k">else</span> <span class="fn">setTimeout</span>(check, interval);
      };
      <span class="fn">check</span>();
    });
  };

  <span class="c">// 로그인 복귀용 쿠키 유틸</span>
  <span class="k">const</span> <span class="fn">setSauceCookie</span> = () =&gt; {
    <span class="k">const</span> exp = <span class="k">new</span> <span class="fn">Date</span>(); exp.<span class="fn">setDate</span>(exp.<span class="fn">getDate</span>() + <span class="v">1</span>);
    document.cookie = <span class="s">\`saucelogin=${location.href};path=/;expires=${exp.toUTCString()};SameSite=None;Secure\`</span>;
  };
  <span class="k">const</span> <span class="fn">getSauceCookie</span> = (name) =&gt; {
    <span class="k">const</span> v = document.cookie.<span class="fn">match</span>(<span class="s">'(^|;) ?'</span> + name + <span class="s">'=([^;]*)(;|$)'</span>);
    <span class="k">return</span> v ? <span class="fn">unescape</span>(v[<span class="v">2</span>]) : <span class="k">null</span>;
  };
  <span class="k">const</span> <span class="fn">deleteSauceCookie</span> = (name) =&gt; {
    document.cookie = name + <span class="s">'=; path=/; expires=Thu, 01 Jan 1970 00:00:01 GMT;'</span>;
  };

  <span class="c">// 브릿지 기본 동작 — setPlatformBridge로 등록</span>
  <span class="k">const</span> bridge = {
    <span class="fn">sauceflexMoveLogin</span>: () =&gt; { <span class="fn">setSauceCookie</span>(); location.href = <span class="s">'/sign-in'</span>; },
    <span class="fn">sauceflexMoveExit</span>:    () =&gt; history.<span class="fn">back</span>(),
    <span class="fn">sauceflexMoveBanner</span>:  (p) =&gt; { <span class="k">if</span> (p?.linkUrl) location.href = p.linkUrl; },
    <span class="fn">sauceflexMoveReward</span>:  (p) =&gt; { <span class="k">if</span> (p?.linkUrl) location.href = p.linkUrl; },
    <span class="fn">sauceflexMoveProduct</span>: (p) =&gt; { <span class="k">if</span> (p?.linkUrl) location.href = p.linkUrl; },
  };

  (<span class="k">async</span> () =&gt; {
    <span class="k">const</span> broadcastId = <span class="k">new</span> <span class="fn">URLSearchParams</span>(location.search).<span class="fn">get</span>(<span class="s">'broadcastId'</span>);
    <span class="k">if</span> (!broadcastId || location.pathname !== <span class="s">'/'</span>) <span class="k">return</span>; <span class="c">// 홈에서 broadcastId가 있을 때만</span>

    <span class="hl">document.body.<span class="fn">setAttribute</span>(<span class="s">'id'</span>, <span class="s">'sauce_live'</span>);</span> <span class="c">// body를 마운트로 사용</span>
    document.body.style.visibility = <span class="s">'hidden'</span>;

    <span class="hl"><span class="k">await</span> <span class="fn">waitForCondition</span>(() =&gt; window.SauceLiveLib);</span>

    <span class="k">const</span> { memberId } = sb?.profile ?? {};
    <span class="k">const</span> returnUrl = <span class="fn">getSauceCookie</span>(<span class="s">'saucelogin'</span>);
    <span class="k">if</span> (returnUrl &amp;&amp; memberId) { <span class="fn">deleteSauceCookie</span>(<span class="s">'saucelogin'</span>); location.href = returnUrl; <span class="k">return</span>; }

    window.SauceLiveLib.<span class="fn">setInit</span>({ broadcastId });
    <span class="hl">window.SauceLiveLib.<span class="fn">setPlatformBridge</span>(bridge);</span>
    <span class="k">if</span> (memberId) window.SauceLiveLib.<span class="fn">setMemberObject</span>({ memberId, nickName: memberId });
    <span class="k">else</span>          window.SauceLiveLib.<span class="fn">setMemberToken</span>(<span class="s">' '</span>);
    window.SauceLiveLib.<span class="fn">load</span>();

    document.body.style.visibility = <span class="s">'visible'</span>;
    <span class="fn">deleteSauceCookie</span>(<span class="s">'saucelogin'</span>);
  })();
<span class="t">&lt;/script&gt;</span></pre>
  </div>

  <div class="note">
    ⚠️ <span><strong>로그인 경로·오로라 스킨 주의:</strong> <code>sauceflexMoveLogin</code> 처리의 <code>/sign-in</code>은 자사몰 로그인 경로에 맞게 교체하세요. <strong>오로라 스킨</strong>을 쓰는 경우 <code>document.body</code> 마운트 방식과 로그인 링크를 별도로 조정해야 합니다.</span>
  </div>

  <div class="note-green" style="margin-top:8px;">
    ✅ <span><strong>연동 완료 후:</strong> 소스라이브 플레이어가 정상 노출되면 설치가 완료된 것입니다. 이후 <strong>라이브 편성하기</strong>로 라이브를 편성하고, 운영은 <strong>라이브콘솔</strong>에서 진행합니다.</span>
  </div>
</div>

<hr class="divider">

<!-- ──────────────────────────────────────── -->
<!-- ③ 플로팅 구현 -->
<!-- ──────────────────────────────────────── -->
<div class="section" id="floating">
  <div class="section-title">플로팅 동작과 세부 옵션</div>
  <p class="section-sub">위 기본 설치는 홈(<code>/</code>)에서 플레이어를 노출합니다. 작은 창(<strong>플로팅 플레이어</strong>)으로 띄우려면 아래 옵션을 참고하세요.</p>

  <div class="note-info">
    💡 <span>플로팅으로 전환하려면 설치 코드의 <code>load()</code> 호출 전에 <code>window.SauceLiveLib.setFloatingType({ type: 'basic' })</code>를 추가합니다.</span>
  </div>

  <div class="note">
    ℹ️ <span>플로팅 모드 종류(기본·스크롤), 노출 위치, 닫기·확대 동작 등 세부 옵션은 <a href="/docs/saucelive-player-web-library-floating">플로팅 플레이어 가이드</a>를 참고하세요. 모든 옵션은 위 공통 영역 스크립트 안에서 동일하게 설정합니다.</span>
  </div>
</div>

<hr class="divider">

<!-- ──────────────────────────────────────── -->
<!-- ④ 상품 연동 -->
<!-- ──────────────────────────────────────── -->
<div class="section" id="product">
  <div class="section-title">상품 연동</div>
  <p class="section-sub">샵바이 앱스토어에서 소스라이브 앱을 설치하면 샵바이에 등록된 상품을 소스 어드민으로 가져올 수 있습니다.</p>

  <ul class="step-list">
    <li class="step-item">
      <div class="step-num">1</div>
      <div class="step-body">
        <strong>샵바이 관리자로 로그인합니다.</strong>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">2</div>
      <div class="step-body">
        <strong>앱 &gt; 앱스토어에서 소스라이브 앱을 검색 후 설치합니다.</strong>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">3</div>
      <div class="step-body">
        <strong>소스라이브 계정 보유 여부에 따라 진행합니다.</strong>
        <p><strong>계정 없음:</strong> 신청하기 → 신청서 작성 → 모비두 담당자 계정 발급 → 로그인 → 앱 설치<br>
        <strong>계정 있음:</strong> 소스라이브 어드민 로그인 상태에서 바로 앱 설치하기 클릭</p>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">4</div>
      <div class="step-body">
        <strong>동의함을 클릭해 앱 설치를 완료합니다.</strong>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">5</div>
      <div class="step-body">
        <strong>소스라이브에서 샵바이 상품 연동 버튼을 클릭합니다.</strong>
        <p>샵바이 상품이 소스 어드민으로 불러와집니다.</p>
        <div class="note-green" style="margin-top:8px;">
          ✓ <span>연동 완료 후 <strong>소스 어드민 &gt; 상품</strong>에서 샵바이 상품을 검색·등록할 수 있습니다.</span>
        </div>
      </div>
    </li>
  </ul>

  <div class="note-info" style="margin-top:8px;">
    💡 <span><strong>주문 연동·쿠폰은 샵바이에서 지원하지 않습니다.</strong> 라이브 판매 분석은 소스 어드민 내 통계 기능을 활용하세요.</span>
  </div>
</div>

<hr class="divider">

<!-- ──────────────────────────────────────── -->
<!-- ⑤ 플랫폼 기능 레퍼런스 -->
<!-- ──────────────────────────────────────── -->
<div class="section" id="features">
  <div class="section-title">플랫폼 기능 레퍼런스</div>
  <p class="section-sub">샵바이 연동 시 자동으로 활성화되는 기본 기능을 확인합니다. 샵바이는 <code>platform</code> 파라미터를 사용하지 않아도 소스라이브가 환경을 자동으로 감지합니다.</p>

  <div class="feature-grid">
    <div class="feature-card">
      <div class="fc-title">📱 플로팅</div>
      <div class="fc-desc">상품·배너 클릭 시 플레이어가 작은 창으로 전환됩니다. 확대 버튼(⤢)으로 원래 크기로 복귀.</div>
      <span class="fc-badge auto">자동 내장</span>
    </div>
    <div class="feature-card">
      <div class="fc-title">🔗 URL 복사</div>
      <div class="fc-desc">플레이어 공유 아이콘 클릭 시 현재 페이지 URL이 클립보드에 복사됩니다.</div>
      <span class="fc-badge auto">자동 내장</span>
    </div>
    <div class="feature-card">
      <div class="fc-title">✖️ 닫기</div>
      <div class="fc-desc">라이브 나가기 클릭 시 이전 페이지로 이동합니다. 이전 페이지가 없으면 현재 탭이 닫힙니다.</div>
      <span class="fc-badge auto">자동 내장</span>
    </div>
    <div class="feature-card">
      <div class="fc-title">🔐 로그인</div>
      <div class="fc-desc">게스트가 로그인 버튼을 클릭하면 쇼핑몰 로그인 페이지로 이동합니다. 로그인 복귀 처리가 필요한 경우 브릿지 이벤트 커스텀을 사용하세요.</div>
      <span class="fc-badge auto">자동 내장</span>
    </div>
    <div class="feature-card">
      <div class="fc-title">🎁 리워드</div>
      <div class="fc-desc">라이브콘솔에서 지정한 연결 URL로 자동 이동됩니다.</div>
      <span class="fc-badge auto">자동 내장</span>
    </div>
    <div class="feature-card">
      <div class="fc-title">📦 상품 연동</div>
      <div class="fc-desc">앱스토어에서 소스라이브 앱 설치 후 소스 어드민에서 직접 상품을 등록합니다.</div>
      <span class="fc-badge opt">앱 설치 필요</span>
    </div>
    <div class="feature-card disabled">
      <div class="fc-title">📋 주문 연동</div>
      <div class="fc-desc">샵바이에서는 주문 연동을 지원하지 않습니다.</div>
      <span class="fc-badge na">미지원</span>
    </div>
    <div class="feature-card disabled">
      <div class="fc-title">🎟️ 쿠폰</div>
      <div class="fc-desc">샵바이에서는 쿠폰 발급 연동을 지원하지 않습니다.</div>
      <span class="fc-badge na">미지원</span>
    </div>
  </div>

  <div class="sub-title" style="margin-top:24px;">브릿지 이벤트 커스터마이징</div>
  <p style="font-size:.9rem; color:var(--text-mid); margin-bottom:14px; line-height:1.65;">위 설치 코드의 <code>setPlatformBridge(bridge)</code>에서 상품 클릭·로그인·종료·공유 등 각 이벤트의 동작을 정의합니다. 자사몰 상황에 맞게 <code>bridge</code> 객체 안의 함수만 수정하면 됩니다.</p>
  <div class="note-info">
    💡 <span>사용 가능한 브릿지 이벤트 키 전체 목록은 <a href="/docs/saucelive-player-web-bridge-payload" target="_blank" rel="noopener noreferrer"><strong>브릿지 이벤트 레퍼런스</strong></a>를 참고하세요.</span>
  </div>
</div>

<!-- 다음 단계 -->
<a href="/docs/saucelive-player-web-platform-godomall" class="nav-next" target="_blank" rel="noopener noreferrer">
  <div>
    <div class="nav-next-label">다음 플랫폼</div>
    <div class="nav-next-title">🏬 고도몰 연동 가이드</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>

</div>
</body>
</html>

`}</HTMLBlock>