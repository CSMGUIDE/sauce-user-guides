---
title: 플로팅 플레이어
deprecated: false
hidden: true
icon: 🪟
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>카페24 플로팅 플레이어 — 소스라이브 플레이어</title>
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

</style>
</head>
<body>
<div class="sl-wrap">

<div class="intro">
  <p>특정 페이지에서 작은 창으로 따라다니는 플로팅 플레이어를 카페24에 구현하는 방법을 안내합니다.</p>
  <div class="intro-meta">
    <div class="meta-chip"><span>🛒</span> 카페24</div>
    <div class="meta-chip"><span>📦</span> SauceLiveLib.js</div>
    <div class="meta-chip"><span>🔑</span> platform: CAFE24</div>
  </div>
</div>

<div class="section" id="floating">
  <div class="section-title">개별 페이지 플로팅 플레이어 구현</div>
  <p class="section-sub">상품 상세 페이지 등 개별 페이지에서 라이브 ID를 URL에 붙이면 플레이어가 작은 창(플로팅) 형태로 자동 노출됩니다. 공통 레이아웃 파일에 코드를 한 번만 삽입하면 전체 페이지에 적용됩니다.</p>

  <div class="note-info">
    💡 <span><strong>플로팅은 두 가지 방식이 있습니다.</strong><br>
    ① <strong>커스텀 플로팅</strong> (권장) — 쿠키 기반으로 페이지를 이동해도 플레이어가 계속 따라다닙니다. 아래 <code>layout.html</code> 코드 설치가 필요하며 가장 안정적입니다.<br>
    ② <strong>간단 플로팅</strong> — 플레이어·회원 연동 스크립트만으로 제공되는 일회성 플로팅입니다. 별도 설치가 없고 <strong>모바일에서만</strong>, <strong>같은 도메인</strong>의 상품·배너 클릭 시에만 노출되며 한 번 이동하면 새로고침과 함께 종료됩니다. 지속적으로 따라다니는 UX가 필요하면 ①을 사용하세요.</span>
  </div>

  <ul class="step-list">
    <li class="step-item">
      <div class="step-num">1</div>
      <div class="step-body">
        <strong>스마트 디자인 편집기에서 공통 레이아웃 파일을 선택합니다.</strong>
        <p>왼쪽 하단에서 <strong>공통 레이아웃(layout.html)</strong>을 클릭합니다.</p>
        <details class="sl-fig"><summary>🖼 화면 보기 — 레이아웃 › 기본 레이아웃(basic) › 공통 레이아웃(layout.html) 선택 → 하단 HTML 영역에 코드 추가</summary><div class="sl-fig-body"><img src="data:image/jpeg;base64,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0VbaEoWVFKAVpbB0GxIFwQTcWkVW+2Kd5pD1MtByIaQ0CnKlKidhHp44FImhqlNJdDCt2q1lnQDpt+mdGG1ag4UsFQaUUrIIskg2PPJBU0i0028ae3jKUozBYCdCib7L88kcr6dCqxsU4eRUuL3iybEpzEpy6NFjp9MCmGH1S3lsoYW443bMEC9ryNxlbSW1LTYOJzJ9VyP0gy5qrmna6qKXKZLZCFtlxslKlptYnnvpVplHXuhzcDeodUhBCloJsSVqVzgccClic+CPggdic+CPggdic+CPggdic+CPggdic+CPggdic+CPggfU3ufvwY0vx17+YJmiYX9z9+DGl+OvfzBMtUuO4VW1rtDS4nQv1bN94w0+hTiLbbpBuJwy2tQrokArqRTj7QqWC5TAF5IcF2gRcFQ/duNOmdNZTJYbfNQyGXSkNuFYyrKiAmx2G9xbjvIJolBU6wYPRV7eH1OK0DFa7bd0ztQhLq77LJJuZDVa26u0NSulqsewqnqGzlW07VtpWk8RBNxAusSCtr6TDqVdXW1TFLTNi63nnAhCR6VHQJAjHsJcw04ojFKFWHjSasPoLO23v7226NsCuiUFJj+EV9OuppMVoKhhtQQt1qoQtCVE2AJBsCSRo9MVuP4RhlWzR12K0FLUv23TL9QhC3Lm3kpJudPFAr4kD2IUdOtSHqunbUnJmStwAjOcqL3P7xBA4zskin2kvIZU6gOrSVJQVDMoC1yBzgXHKIHuJAnEKNaKhaaphSaZRS+oOAhogXIVp8kgEHTzSZC0uIStCkqQoAhSTcEccDsREBE4pSUJKlEADaTOwEREBEtK9btXWqo0jmP4SipSvdllVY2Fhd7Zct73votLgK2lNJ00VLJpcm93wWMmS182bZa2m8CaJaXdb9XGak0ruP4S2+FBBaVWNhYUdgtmvf0SvFfSKp3agVTBZZKw44HBlQUkhVzsFiDe+y0CeJZ6jXLVqlecZqNYcIZdaOVaHKxtKkHiIKtEuzTqHm0OtLS42sBSVJNwoHYQecQPUREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAxR7pj8GD3x2m+vEe6Z/Bg98dpvrxOuGxmXyRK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oqhlTyH05EGyrixGm2zbJaetp6skMOhyyQu6dliSB86TyS34dhdVRsL3T6KZa7jIhvyUeV74C9sxGn1nTKikw8UlataAsNJYbaQSsm9iom45zpGk8ZjLHCLqTDPUmt6FdEROLuREQEREBML+6O/yBn4y3+gzNEwv7o7/ACBn4y3+gzWO0lf/AHPv4MKX469/MEzTMLe5+P8A+saX469/MEzTM5bQiIkCIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiBij3TP4L3vjtN9eI90z+C9747TfXidcNjMsFeYv+23/wCMr6yZ9Vo96PVPlrzAsof17KXE3HRVnb/1Jn1KlpGzILTOe1YeolSxSMLtmbHKZSKbQFrGUWCiByzKvUSnepnFqu2/uhb3u7Cv0zjdM8lYK6hK0jandAX+G8kTMzsVUxPORPdTGRPdTKj1E85Ed1MZE91MD1E85Ed1MZEd1MD1E85Ed1MZEd1MD1E85E91MZE91MD1E85E91MZE91MD1E85E91MZE91MD1MLe6O/yBn4y3+gzM+RPdTMP+6PYbTqpTupTZZqmxe/8AFLjtJaD5r9ZsboaagoKXFKpij6egFhCgEHM6nNcW57z6/E+LvNz+toPj7P8ANRPtETWp3JBEROakREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREDFHumvwXvfHab68R7pn8F73x2m+vE64bElhP3Pf9vVfFF/XTPqVO2fLXue/wC3qvii/rpn1KnbM57SFdTbRKBX6xz+NX6ZX020SgV+sc/jV+mZVyQPVbbJUFKQnKQPKVYkkX0aOKTy21VJViteqKZLat62EXUqxTosZ5ubz1McL0oubbwiJnirU1CrZnKaoZQbWW4iydOzTLVrfibuDYM5XNYk1Qqa96F0wfVULIshpCMySVqVYAC50yVNA+p4uHpoKynMHK5TjQsQTZvYNmi2yXB6kp33mX3WGnHadRUytaAVNEixKSdhI0XHNPRF1xYY9xbWzWPCKPERU1VCziVMnB7tLSkMhxwKVUpTcjaEqtdQ2aCJV+bfXiv1yxOs6WumbYLDSqanQ3u3M2dYcUpOdZG1vaR6BzzZMR1VocScrnXHq1lytVSrW5TvbtSFU6szRSbaNO3beVeGYa5hu8zYritdnt/3tQHclu7ZIttlGLcZ85GsYwxysonQmjfXekqwwyheUNVBUFoDqyBmbbykgE2VcCXnF9dcap14o41WUQbvi1KzSIaG/pFUrK1oeUq5zXKQSCLWcRb07Ti+o+AYxRqpXcOYp0rUVldIhLKyopUm5KRp0LVtvpN5WV+r+GYgiv3lEwh7EKddLUVLTaUvLbUkpIK7XOg6L8QgaTiGu2NMmpcbraNKEuvUCaTdDfoUmgNQKnNfvC+XLlykc8hxvXDWFDeFPsUmsLdPU0bCCmmokhw1a9hUtTTiFJItYJsQb3vew3uo1dwupbdC6NjfPUZoVVQbSH9yUZcue19nwSjxLUvDcXRStVr+IrYo0Npp2EVSmkNOIFkvDJY7wcyiSAdggesNxLEHdWsPeqwUYk9umHlLplMgOkhKlBtYuBtIvt0SSmxpxCD0pkAFT+7dLiUpWELtY93RbTzyuThyTh6aJ+oqKnKAN88ob1RBuFEgAZgbabc08+DUB3hNOkly+a6jznMbafJ0gHRbTAok6xodQClhbeZpxYWtQtmTmBSnvHyfRoIkj2KvuUFTVU7JSinSVb1RFnFIsVJy7QDpF5U+D0Nkjo4ITmsCtRGm9za+3yjp26Ycweicz/ZFActnCVkBYFtBF7abC/OYFYCFAEXsRfTERATEXukv7IU/xtv/AN0y7MRe6S/shT/G2/8A3TWO0lirzc/raD4+z/NTPtIT4t83P62g+Ps/zUz7SE1qdzMERE5NEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREDFHumvwXvfHab68R7pn8F73x2m+vE64bElhP3Pf8Ab1XxRf10z6lTtny17nv+3qvii/rpn1KnbM57SFdTbRKBX6xz+NX6ZX020SgV+sc/jV+mZVyIiBHvAXXUF0N7tKVe9ve9+CUicUSKhxhxdKXG20PKbQ7dYQokA5fgOjmklXhqKp3eb51slIScltI/+jKJGrVOnEHK7d0gfdbS0t1LFnClJuNN9p5zzzzaeOr6zKc9ndxbmYqKVeLY1h+BMIfxGqTToWsNIulSlLXYnKlKQSo2BOgbATKFeuuryEvLOJoKWXUsKKWnFXdOgITZPlq0G6U3Isb2tJsewR3FnaCqpMQVh9dh7y3mHgyHU+W2ptaVIJFwUq4wQQJYK/zcGvexN5eLISa8JKkChSG0uBRO+yhY+206HBlI9M9LDc23EutpcQbpWApJttB0idkNDTGioqelL71QWGkNF55WZxzKkDMo86ja5PGZNAREQEREBERAREQExF7pL+yFP8bb/wDdMuzEXukv7IU/xtv/AN01jtJYq83P62g+Ps/zUz7SE+LfNz+toPj7P81M+0hNanczBEROTRERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAxR7pr8F73x2m+vEe6a/Be98dpvrxOuGxJYT9z3/AG9V8UX9dM+pU7Z8te57/t6r4ov66Z9Sp2zOe0hXU20SgV+sc/jV+mV9NtEoFfrHP41fpmVciIgcBUpS0obUsoAKrW0X2bfVIUVrDisoUQf+pJA5ZBVtVofWumShSXEBJzKtYi/DLaKHFVYrUVCqyvXTu0zTCaVaEBpBSokm+22nQdvHzTzaeeplqZRlFRGzhtbmIiIpfXH2mltIccQhbqsjaSbFarE2HGbAn4JIQQbEEH0zVNeRU1lThGG0TmIIdqHKlThoiUrS30V5ObOfISQtSLZiPKtKzUikxGh1dZpsTpU0z7brgSgLKlKbzHIpXlryqI0lIWoDm4h6WF+iIgIiICIiAiIgIiICYi90l/ZCn+Nt/wDumXZiL3SX9kKf423/AO6WNpLFXm5/W0Hx9n+amfaQnyX5nNXGcVwqqxJ2tbQrD6hlxFOk/aLO9R5RHdH6Z9aCa1JSCIic1IiICIiAiIgIiICIiAiIgIiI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" alt="공통 레이아웃(layout.html) 편집기" style="max-width:720px;width:100%;height:auto;border-radius:12px;border:1px solid var(--border);box-shadow:0 6px 20px rgba(20,30,50,.1);"></div></details>
        <div class="note" style="margin-top:8px;">⚠️ <span>공통 레이아웃을 사용하지 않는 경우, 상품 상세 페이지에서 사용 중인 레이아웃 파일에 추가합니다.</span></div>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">2</div>
      <div class="step-body">
        <strong><code>@js(/js/common.js)</code> 하단에 아래 코드를 추가합니다.</strong>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">3</div>
      <div class="step-body">
        <strong><code>&lt;body&gt;</code> 바로 아래에 빈 div를 추가하고 저장합니다.</strong>
        <p><code>&lt;div id='sauce_live'&gt;&lt;/div&gt;</code></p>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">4</div>
      <div class="step-body">
        <strong>상품 상세 페이지 URL 끝에 라이브 ID를 추가해 플로팅이 노출되면 완료입니다.</strong>
        <p>예) <code>카페24도메인/product/detail.html?broadcastId=라이브ID</code></p>
      </div>
    </li>
  </ul>

  <div class="sub-title" style="margin-top:8px;">layout.html에 삽입할 플로팅 코드</div>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">HTML — layout.html 삽입 코드</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre><span class="c">...<!--@js(/js/common.js)--></span>
<span class="t">&lt;script</span> <span class="k">type</span>=<span class="s">"text/javascript"</span> <span class="k">defer</span> <span class="k">id</span>=<span class="s">"sauce-live-lib"</span>
  <span class="k">src</span>=<span class="s">"https://player.sauceflex.com/static/js/SauceLiveLib.js"</span><span class="t">&gt;&lt;/script&gt;</span>
<span class="t">&lt;script&gt;</span>
  <span class="k">const</span> <span class="fn">setSauceCookie</span> = (n, v, e) =&gt; {
    <span class="k">if</span> (v === <span class="k">undefined</span> || v === <span class="s">'undefined'</span> || v === <span class="k">null</span>) <span class="k">return</span>;
    document.cookie = <span class="s">\`</span>${n}<span class="s">=</span>${v}<span class="s">; expires=</span>${<span class="k">new</span> <span class="fn">Date</span>(Date.<span class="fn">now</span>() + e * <span class="v">1000</span>).<span class="fn">toUTCString</span>()}<span class="s">; path=/\`</span>;
  }
  <span class="k">const</span> <span class="fn">getSauceCookie</span> = (n) =&gt; {
    <span class="k">const</span> v = document.cookie.<span class="fn">split</span>(<span class="s">';'</span>).<span class="fn">find</span>(r =&gt; r.<span class="fn">trim</span>().<span class="fn">startsWith</span>(n + <span class="s">'='</span>))?.<span class="fn">split</span>(<span class="s">'='</span>)[<span class="v">1</span>] ?? <span class="k">null</span>;
    <span class="k">return</span> v === <span class="s">'undefined'</span> ? <span class="k">null</span> : v;
  }

  <span class="c">// 플로팅 확대 버튼 클릭 시 플레이어 페이지로 이동</span>
  window.<span class="fn">sauceflexFloatingModeFullscreen</span> = () =&gt; {
    <span class="k">const</span> broadcastId = <span class="k">new</span> <span class="fn">URL</span>(location.href).searchParams.<span class="fn">get</span>(<span class="s">'broadcastId'</span>)
      || <span class="fn">getSauceCookie</span>(<span class="s">'saucelive_id'</span>);
    window.location.href = <span class="s">'/saucelive/saucelive-player.html?broadcastId='</span> + broadcastId;
  }

  <span class="c">// 플로팅 닫기 클릭 시 쿠키 삭제 및 플레이어 제거</span>
  window.<span class="fn">sauceflexFloatingModeExit</span> = () =&gt; {
    <span class="fn">setSauceCookie</span>(<span class="s">'saucelive_id'</span>, <span class="s">''</span>, -<span class="v">10</span>);
    document.<span class="fn">getElementById</span>(<span class="s">'sauce_live'</span>)?.<span class="fn">remove</span>();
  }

  <span class="k">const</span> <span class="fn">init</span> = (broadcastId) =&gt; {
    <span class="k">if</span> (!broadcastId || broadcastId === <span class="s">'undefined'</span>) <span class="k">return</span>;
    <span class="fn">setSauceCookie</span>(<span class="s">'saucelive_id'</span>, broadcastId, <span class="v">3600</span>);
    window.SauceLiveLib.<span class="fn">setInit</span>({ broadcastId });
    window.SauceLiveLib.<span class="fn">setFloatingType</span>({ type: <span class="s">'basic'</span> });
    window.SauceLiveLib.<span class="fn">load</span>();
  };

  document.<span class="fn">getElementById</span>(<span class="s">'sauce-live-lib'</span>).onload = () =&gt; {
    <span class="k">const</span> broadcastId = <span class="k">new</span> <span class="fn">URL</span>(location.href).searchParams.<span class="fn">get</span>(<span class="s">'broadcastId'</span>)
      || <span class="fn">getSauceCookie</span>(<span class="s">'saucelive_id'</span>);
    <span class="fn">init</span>(broadcastId);
  };
<span class="t">&lt;/script&gt;</span>

<span class="c">... &lt;/head&gt;</span>
<span class="t">&lt;body&gt;</span>
  <span class="t">&lt;div</span> <span class="k">id</span>=<span class="s">'sauce_live'</span><span class="t">&gt;&lt;/div&gt;</span>  <span class="c">&lt;!-- 플로팅 플레이어 마운트 영역 --&gt;</span>
  <span class="c">... (레이아웃의 기존 내용) ...</span>
<span class="t">&lt;/body&gt;</span>
<span class="t">&lt;/html&gt;</span></pre>
  </div>

  <div class="note-info">
    💡 <span><strong>플로팅 위치·사이즈 커스터마이징:</strong> <code>setFloatingType()</code>에 옵션을 추가합니다.<br>
    위치: <code>position: { position: 'bottom right' }</code><br>
    사이즈: <code>size: { width: '300px', height: '200px' }</code><br>
    버튼: <code>buttonList: ['exit', 'fullscreen', 'mute']</code></span>
  </div>

  <div class="note-warn">
    ⚠️ <span><strong>PC에서 흰 화면이 뜬다면</strong> 상단 레이아웃에서 실행 중인 기존 라이브/플로팅 코드와 충돌했을 가능성이 큽니다. <code>&lt;!--@layout(/layout/basic/main.html)--&gt;</code> 같은 코드가 있으면 제거해 주세요.</span>
  </div>
  <div class="note">
    📍 <span><strong>플로팅 노출 범위</strong> — 장바구니 페이지까지는 플로팅이 유지되고 결제 단계에서는 자동 종료됩니다(정상 동작). 카페24 내부 로직으로 PC 상품 URL이 모바일 URL로 강제 이동되며 <code>broadcastId</code>가 제거되는 경우 플로팅이 동작하지 않을 수 있습니다.</span>
  </div>
</div>



<a href="/docs/saucelive-player-web-platform-cafe24-live-url" class="nav-next" target="_blank" rel="noopener noreferrer">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🔗 라이브 URL 확인·사용</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>

</div>
</body>
</html>

`}</HTMLBlock>