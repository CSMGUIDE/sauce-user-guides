---
title: 상품 연동
excerpt: '카페24 상품을 소스 어드민으로 연동해 라이브에 노출합니다. 소스라이브 앱 설치가 상품·주문 연동의 공통 전제입니다.'
deprecated: false
hidden: true
icon: 📦
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>카페24 상품 연동 — 소스라이브 플레이어</title>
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

/* ── 탭 (CSS-only) ── */
input[type="radio"] { display: none; }
.tab-wrap { margin-bottom: 4px; }
.tabs {
  display: flex; gap: 4px;
  border-bottom: 2px solid var(--border);
  margin-bottom: 24px;
}
.tab-label {
  padding: 9px 20px;
  font-size: .9rem; font-weight: 700;
  color: var(--text-light);
  cursor: pointer;
  border-bottom: 2.5px solid transparent;
  margin-bottom: -2px;
  transition: color .15s, border-color .15s;
  white-space: nowrap;
}
.tab-label:hover { color: var(--brand); }
#tab-pc:checked   ~ .tabs label[for="tab-pc"],
#tab-mob:checked  ~ .tabs label[for="tab-mob"] {
  color: var(--brand); border-bottom-color: var(--brand);
}
.panel { display: none; }
#tab-pc:checked  ~ .panels #p-pc,
#tab-mob:checked ~ .panels #p-mob { display: block; }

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
.step-body .step-note {
  margin-top: 8px;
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
.note-warn,.note-limit {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 13px 15px; border-radius: 8px;
  background: var(--red-light);
  border: 1px solid rgba(239,68,68,.18);
  font-size: .875rem; color: var(--text-mid);
  margin: 12px 0; line-height: 1.65;
}
.note-limit { border-left: 3px solid var(--red); }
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

.sl-wrap details.sl-fig { margin: 14px 0; border: 1px solid var(--border); border-radius: 10px; overflow: hidden; }
.sl-wrap details.sl-fig > summary { cursor: pointer; list-style: none; font-size: .85rem; font-weight: 600; color: var(--text-mid); padding: 10px 14px; background: var(--bg); }
.sl-wrap details.sl-fig > summary::-webkit-details-marker { display: none; }
.sl-wrap details.sl-fig > summary::before { content: '▸ '; color: var(--brand); font-weight: 800; }
.sl-wrap details.sl-fig[open] > summary::before { content: '▾ '; }
.sl-wrap details.sl-fig[open] > summary { border-bottom: 1px solid var(--border); }
.sl-wrap details.sl-fig .sl-fig-body { padding: 12px 14px; text-align: center; }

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

/* ── ReadMe.io CSS-only radio 탭 노출 방어 (2026-05-26 · R17) ── */
.sl-wrap.sl-wrap input[type="radio"]{
  display: none !important;
  position: absolute !important;
  opacity: 0 !important;
  pointer-events: none !important;
}

/* 라이브 환경 fallback (CSS-only :checked 깨질 때 onclick IIFE가 .is-active 토글) */
.sl-wrap.sl-wrap .tab-label.is-active {
  color: var(--brand) !important;
  border-bottom-color: var(--brand) !important;
}
/* R16 방어: ReadMe '.markdown-body pre' override 차단 (2026-05-27 추가) */
.sl-wrap.sl-wrap pre{
  background: transparent !important;
  color: var(--code-text) !important;
}



/* ── ReadMe .markdown-body ul/ol/li+li 오버라이드 방어 (R23) ── */
.sl-wrap.sl-wrap .step-list,
.sl-wrap.sl-wrap .toc ol{
  list-style: none !important;
  padding-left: 0 !important;
  margin: 0 !important;
}
.sl-wrap.sl-wrap .step-list > li + li,
.sl-wrap.sl-wrap .toc ol > li + li{ margin-top: 0 !important; }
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

<div class="page-meta">
<div class="meta-chip"><span>🛒</span> 카페24</div>
<div class="meta-chip"><span>🔗</span> 소스 어드민 연동</div>
</div>

<div class="section" id="product">
  <div class="section-title">상품 연동 (카페24 → 소스 어드민)</div>
  <p class="section-sub">카페24 앱스토어에서 소스라이브 앱을 설치하고, 담당자가 <strong>상점 아이디를 소스라이브 파트너 계정에 등록</strong>하면 카페24에 등록된 상품을 소스 어드민으로 가져올 수 있습니다. (상품·주문 연동 공통 전제)</p>

  <div class="sub-section">
    <div class="sub-title">앱 설치</div>
    <ul class="step-list">
      <li class="step-item">
        <div class="step-num">1</div>
        <div class="step-body">
          <strong>카페24에 대표운영자로 로그인합니다.</strong>
        </div>
      </li>
      <li class="step-item">
        <div class="step-num">2</div>
        <div class="step-body">
          <strong>앱 &gt; 앱스토어 바로가기에서 소스라이브 앱을 검색 후 설치하기를 클릭합니다.</strong>
          <p>직접 링크: <code>store.cafe24.com/kr/apps</code></p>
          <div style="margin:14px 0;text-align:center;"><div style="max-width:640px;width:100%;aspect-ratio:1000/672;margin:0 auto;border:1.5px dashed var(--border);border-radius:12px;background:var(--bg);display:flex;align-items:center;justify-content:center;text-align:center;"><span style="font-size:.9rem;font-weight:700;color:var(--text-light);">🖼️ 이미지 예정</span></div><div style="margin-top:8px;font-size:.85rem;color:var(--text-mid);font-weight:600;">▲ 앱 &gt; 앱스토어에서 소스라이브 앱 검색 · 설치하기</div></div>
        </div>
      </li>
      <li class="step-item">
        <div class="step-num">3</div>
        <div class="step-body">
          <strong>소스라이브 계정 보유 여부에 따라 진행합니다.</strong>
          <p><strong>계정 없음:</strong> 신청하기 → 신청서 작성 → 모비두 담당자 계정 발급 → 로그인 → 앱 설치<br>
          <strong>계정 있음:</strong> 소스라이브 어드민 로그인 상태에서 바로 앱 설치하기 클릭</p>
          <details class="sl-fig"><summary>🖼 화면 보기(예정) — 소스라이브 계정 신청 / 로그인 화면</summary><div class="sl-fig-body"><div style="max-width:720px;width:100%;aspect-ratio:1000/672;margin:0 auto;border:1.5px dashed var(--border);border-radius:12px;background:var(--bg);display:flex;align-items:center;justify-content:center;text-align:center;"><span style="font-size:.9rem;font-weight:700;color:var(--text-light);">🖼️ 이미지 예정</span></div></div></details>
        </div>
      </li>
      <li class="step-item">
        <div class="step-num">4</div>
        <div class="step-body">
          <strong>동의함을 클릭해 앱 설치를 완료합니다.</strong>
          <details class="sl-fig"><summary>🖼 화면 보기(예정) — 앱 설치 동의 화면</summary><div class="sl-fig-body"><div style="max-width:720px;width:100%;aspect-ratio:1000/672;margin:0 auto;border:1.5px dashed var(--border);border-radius:12px;background:var(--bg);display:flex;align-items:center;justify-content:center;text-align:center;"><span style="font-size:.9rem;font-weight:700;color:var(--text-light);">🖼️ 이미지 예정</span></div></div></details>
        </div>
      </li>
      <li class="step-item">
        <div class="step-num">5</div>
        <div class="step-body">
          <strong>소스라이브에서 카페24 상품 연동 버튼을 클릭합니다.</strong>
          <p>카페24 상품이 소스 어드민으로 불러와집니다.</p>
          <details class="sl-fig"><summary>🖼 화면 보기(예정) — 소스 어드민 — 카페24 상품 연동 버튼</summary><div class="sl-fig-body"><div style="max-width:720px;width:100%;aspect-ratio:1000/672;margin:0 auto;border:1.5px dashed var(--border);border-radius:12px;background:var(--bg);display:flex;align-items:center;justify-content:center;text-align:center;"><span style="font-size:.9rem;font-weight:700;color:var(--text-light);">🖼️ 이미지 예정</span></div></div></details>
        </div>
      </li>
    </ul>
  </div>

  <div class="sub-section">
    <div class="sub-title">소스 어드민에서 상품 관리</div>
    <p style="font-size:.9rem; color:var(--text-mid); margin-bottom:14px; line-height:1.65;">연동 완료 후 <strong>소스 어드민 &gt; 상품</strong> 목록 상단에서 <strong>카페24 상품 연동</strong> 메뉴를 확인할 수 있습니다. 3가지 기능을 제공합니다.</p>
    <div class="table-scroll">
      <table class="param-table">
        <thead>
          <tr><th>메뉴</th><th>설명</th></tr>
        </thead>
        <tbody>
          <tr>
            <td>상품 등록</td>
            <td>카페24 상품 모달에서 상품 선택 후 소스 어드민에 등록합니다. 상품명·브랜드명·상품 코드로 검색 가능. 한 페이지에 최대 100개까지 표시.</td>
          </tr>
          <tr>
            <td>등록할 상품 필드 변경</td>
            <td>브랜드명(기본값: 브랜드명 → 상점명 변경 가능), 할인판매가(기본값: PC 할인가 → 모바일 할인가 변경 가능)</td>
          </tr>
          <tr>
            <td>상품 최신화</td>
            <td>카페24에서 상품 정보가 변경된 경우 소스 어드민에서 해당 상품 선택 후 최신화. 삭제된 상품은 최신화 불가.</td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="note-limit">
      ❗ <span><strong>상품 코드는 수정할 수 없습니다.</strong> 소스 어드민 기준(상품명 100자)이 카페24 기준(150자)보다 짧은 경우 소스 어드민 기준이 적용됩니다.</span>
    </div>
  </div>

  <div class="sub-section">
    <div class="sub-title">할인가 연동 (프로모션·회원)</div>
    <p style="font-size:.9rem; color:var(--text-mid); margin-bottom:14px; line-height:1.65;">카페24에서 프로모션 또는 특정 회원 대상 할인가를 설정하면 소스 어드민에서도 해당 조건의 할인가가 우선 적용됩니다.</p>
    <ul class="step-list">
      <li class="step-item">
        <div class="step-num">1</div>
        <div class="step-body">
          <strong>카페24 어드민 &gt; 프로모션 &gt; 고객 혜택 관리 &gt; 혜택 등록을 선택합니다.</strong>
          <details class="sl-fig"><summary>🖼 화면 보기(예정) — 카페24 프로모션 &gt; 고객 혜택 관리 &gt; 혜택 등록</summary><div class="sl-fig-body"><div style="max-width:720px;width:100%;aspect-ratio:1000/672;margin:0 auto;border:1.5px dashed var(--border);border-radius:12px;background:var(--bg);display:flex;align-items:center;justify-content:center;text-align:center;"><span style="font-size:.9rem;font-weight:700;color:var(--text-light);">🖼️ 이미지 예정</span></div></div></details>
        </div>
      </li>
      <li class="step-item">
        <div class="step-num">2</div>
        <div class="step-body">
          <strong>조건 설정, 혜택 설정 영역을 입력 후 저장합니다.</strong>
          <details class="sl-fig"><summary>🖼 화면 보기(예정) — 혜택 조건 · 설정 입력 화면</summary><div class="sl-fig-body"><div style="max-width:720px;width:100%;aspect-ratio:1000/672;margin:0 auto;border:1.5px dashed var(--border);border-radius:12px;background:var(--bg);display:flex;align-items:center;justify-content:center;text-align:center;"><span style="font-size:.9rem;font-weight:700;color:var(--text-light);">🖼️ 이미지 예정</span></div></div></details>
          <div class="note-info" style="margin-top:8px;">📘 <span>여러 프로모션 가격이 설정된 경우, 가장 가까운 날짜의 혜택이 우선 적용됩니다.</span></div>
        </div>
      </li>
    </ul>
  </div>
</div>

<a href="/docs/saucelive-player-web-platform-cafe24-order" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🧾 주문 연동</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>

</div>
</body>
</html>

`}</HTMLBlock>
