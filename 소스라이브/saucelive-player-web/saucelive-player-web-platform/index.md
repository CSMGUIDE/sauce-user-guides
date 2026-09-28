---
title: 웹빌더 연동
excerpt: '카페24·메이크샵·샵바이·고도몰·아임웹·쇼피파이 등 웹빌더 기반 쇼핑몰에서 소스라이브 플레이어를 연동하는 방법입니다. 웹빌더를 선택하면 단계별 설치 가이드로 바로 이동합니다.'
deprecated: false
hidden: true
icon: 🛒
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>웹빌더 연동 개요 — 소스라이브 플레이어</title>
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
  --purple: #8b5cf6;
  --purple-light: rgba(139,92,246,0.07);
  --surface: #fff;
  --bg: #f8fafc;
  --border: #e8edf3;
  --text-dark: #1a2332;
  --text-mid: #52627a;
  --text-light: #9aaab8;
  --code-bg: #1e2637;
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
  margin-bottom: 20px; line-height: 1.7;
  padding-left: 11px;
}

/* ── 노트 ── */
.note-info {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px;
  border-radius: 8px;
  background: var(--dev-light);
  border: 1px solid rgba(99,102,241,.18);
  font-size: .88rem; color: var(--text-mid);
  margin-bottom: 16px; line-height: 1.65;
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
.note {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px;
  border-radius: 8px;
  background: var(--amber-light);
  border: 1px solid rgba(245,158,11,.2);
  font-size: .88rem; color: var(--text-mid);
  margin-bottom: 16px; line-height: 1.65;
}
.note strong { color: var(--text-dark); }

/* ── 사전 준비 박스 ── */
.prereq-box {
  background: var(--brand-light);
  border: 1.5px solid var(--brand-border);
  border-radius: 12px;
  padding: 20px 22px;
  margin-bottom: 32px;
}
.prereq-box .prereq-title {
  font-size: .9rem; font-weight: 800;
  color: var(--brand); margin-bottom: 12px;
  display: flex; align-items: center; gap: 6px;
}
.prereq-steps {
  list-style: none;
  display: flex; flex-direction: column; gap: 8px;
}
.prereq-steps li {
  display: flex; align-items: flex-start; gap: 12px;
  font-size: .9rem; color: var(--text-mid); line-height: 1.6;
}
.prereq-num {
  flex-shrink: 0;
  width: 22px; height: 22px;
  background: var(--brand);
  color: #fff;
  border-radius: 50%;
  font-size: .75rem; font-weight: 800;
  display: flex; align-items: center; justify-content: center;
  margin-top: 1px;
}
.prereq-steps li strong { color: var(--text-dark); }

/* ── 웹빌더 카드 그리드 ── */
.platform-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 12px;
  margin-bottom: 8px;
}
.platform-card {
  display: block;
  padding: 20px 18px 16px;
  border-radius: 12px;
  border: 1.5px solid var(--border);
  background: var(--surface);
  transition: border-color .18s, box-shadow .18s, transform .15s;
  cursor: pointer;
  position: relative;
}
.platform-card:hover {
  border-color: var(--c, var(--brand));
  box-shadow: 0 4px 18px rgba(0,0,0,.07);
  transform: translateY(-2px);
}
.platform-card.featured {
  border-color: var(--brand);
  background: var(--brand-light);
}
.platform-logo {
  min-height: 31px;
  margin-bottom: 12px;
  display: flex;
  align-items: flex-end;
  justify-content: center;
}
.platform-card h3 {
  font-size: 1rem; font-weight: 800;
  color: var(--text-dark); margin-bottom: 6px;
}
.platform-card .platform-desc {
  font-size: .83rem; color: var(--text-mid); line-height: 1.6;
  margin-bottom: 12px;
}
.platform-badges {
  display: flex; flex-wrap: wrap; gap: 4px;
  margin-bottom: 12px;
}
.pbadge {
  font-size: .72rem; font-weight: 700;
  padding: 2px 8px; border-radius: 20px;
}
.pbadge.green { background: var(--green-light); color: var(--green); }
.pbadge.amber { background: var(--amber-light); color: var(--amber); }
.pbadge.dev   { background: var(--dev-light);   color: var(--dev); }
.pbadge.brand { background: var(--brand-light); color: var(--brand); }
.pbadge.gray  { background: var(--bg); color: var(--text-light); border: 1px solid var(--border); }
.platform-arrow {
  font-size: .8rem; font-weight: 700;
  color: var(--c, var(--brand));
  display: flex; align-items: center; gap: 4px;
}
.featured-tag {
  position: absolute; top: 12px; right: 12px;
  font-size: 9px; font-weight: 800;
  color: var(--brand); background: rgba(255,95,0,.12);
  padding: 2px 8px; border-radius: 20px;
  letter-spacing: .4px; text-transform: uppercase;
}

/* ── 비교 테이블 ── */
.table-scroll {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  margin-bottom: 16px;
}
.compare-table {
  width: 100%;
  min-width: 560px;
  border-collapse: collapse;
  font-size: .875rem;
  border-radius: 10px;
  overflow: hidden;
  border: 1.5px solid var(--border);
}
.compare-table th {
  padding: 11px 14px;
  background: var(--bg);
  font-weight: 700;
  color: var(--text-dark);
  text-align: left;
  border-bottom: 1.5px solid var(--border);
  white-space: nowrap;
}
.compare-table th:first-child { width: 24%; }
.compare-table td {
  padding: 10px 14px;
  border-bottom: 1px solid var(--border);
  color: var(--text-mid);
  vertical-align: top;
  line-height: 1.55;
}
.compare-table tr:last-child td { border-bottom: none; }
.compare-table td:first-child {
  font-weight: 700;
  color: var(--text-dark);
  background: var(--bg);
  white-space: nowrap;
}
.check { color: var(--green); font-weight: 700; }
.cross { color: var(--text-light); }
.partial { color: var(--amber); font-weight: 700; }

.tag {
  display: inline-block;
  font-size: .72rem; font-weight: 700;
  padding: 2px 7px; border-radius: 20px;
  vertical-align: middle;
}
.tag.green  { background: var(--green-light);  color: var(--green); }
.tag.amber  { background: var(--amber-light);  color: var(--amber); }
.tag.dev    { background: var(--dev-light);    color: var(--dev); }
.tag.brand  { background: var(--brand-light);  color: var(--brand); }
.tag.gray   { background: var(--bg); color: var(--text-light); border: 1px solid var(--border); }

/* ── 작동 방식 흐름 ── */
.flow-list {
  list-style: none;
  display: flex; flex-direction: column; gap: 0;
  border: 1.5px solid var(--border);
  border-radius: 12px;
  overflow: hidden;
}
.flow-item {
  display: flex; align-items: flex-start; gap: 14px;
  padding: 14px 18px;
  border-bottom: 1px solid var(--border);
  background: var(--surface);
  font-size: .9rem;
}
.flow-item:last-child { border-bottom: none; }
.flow-num {
  flex-shrink: 0;
  width: 26px; height: 26px;
  background: var(--brand);
  color: #fff; border-radius: 50%;
  font-size: .78rem; font-weight: 800;
  display: flex; align-items: center; justify-content: center;
  margin-top: 1px;
}
.flow-text { flex: 1; min-width: 0; }
.flow-text strong { display: block; font-weight: 700; margin-bottom: 2px; color: var(--text-dark); }
.flow-text span { color: var(--text-mid); font-size: .85rem; line-height: 1.6; }

.sl-wrap code {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .85em;
  background: var(--bg);
  padding: 2px 6px;
  border-radius: 4px;
  border: 1px solid var(--border);
  color: var(--brand);
}

/* ── 구분선 ── */
.divider {
  border: none; border-top: 1px solid var(--border);
  margin: 40px 0;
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


/* ── ReadMe .markdown-body ul/ol/li+li 오버라이드 방어 (R23) ── */
.sl-wrap.sl-wrap .prereq-steps,
.sl-wrap.sl-wrap .flow-list,
.sl-wrap.sl-wrap .toc ol{
  list-style: none !important;
  padding-left: 0 !important;
  margin: 0 !important;
}
.sl-wrap.sl-wrap .prereq-steps > li + li,
.sl-wrap.sl-wrap .flow-list > li + li,
.sl-wrap.sl-wrap .toc ol > li + li{ margin-top: 0 !important; }
/* ── R29 방어: ReadMe .markdown-body table { display:block } 무력화 ──
   main.css 가 모든 <table> 을 display:block 으로 만든다. 그러면 내부에
   anonymous table box 가 생겨 **셀이 내용 크기로 축소**되고, width:100% 는
   block 인 <table> 에만 적용돼 표가 좁게 그려진다.
   내용이 긴 표는 우연히 넓어 보여 눈에 안 띄지만, 셀이 짧은 표에서 바로 드러난다.
   ReadMe 자신도 .rdmd-table table { display:table } 로 되돌린다. */
.sl-wrap.sl-wrap .compare-table{ display: table !important; width: 100% !important; }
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

<!-- ① 인트로 -->
<div class="page-meta">
    <div class="meta-chip"><span>🏗️</span> 웹빌더 6종</div>
    <div class="meta-chip"><span>📦</span> 라이브러리 방식</div>
</div>

<div class="toc">
  <div class="toc-title">이 페이지에서 다루는 내용</div>
  <ol>
    <li><a class="sl-link" href="#prereq">시작 전 필수 준비</a></li>
    <li><a class="sl-link" href="#select">내 웹빌더 선택</a></li>
    <li><a class="sl-link" href="#compare">웹빌더별 지원 기능 비교</a></li>
    <li><a class="sl-link" href="#flow">공통 작동 방식</a></li>
    <li><a class="sl-link" href="#diff">일반 라이브러리 연동과의 차이</a></li>
  </ol>
</div>

<!-- ② 시작 전 확인 -->
<div class="section" id="prereq">
  <div class="section-title">시작 전 필수 준비</div>
  <p class="section-sub">어떤 웹빌더를 사용하든 아래 두 가지가 먼저 완료되어야 연동을 진행할 수 있습니다.</p>

  <div class="prereq-box">
    <div class="prereq-title">✅ 공통 사전 준비</div>
    <ul class="prereq-steps">
      <li>
        <div class="prereq-num">1</div>
        <div><strong>소스라이브 파트너 계약 완료</strong> — 모비두와 파트너 계약을 체결해야 합니다. 계약 전이라면 <strong>모비두 담당자</strong>에게 문의하세요.</div>
      </li>
      <li>
        <div class="prereq-num">2</div>
        <div><strong>파트너 ID 발급</strong> — 계약 완료 후 모비두 담당자로부터 파트너 ID를 발급받습니다. 코드 내 <code>partnerId</code>에 입력하는 값입니다.</div>
      </li>
    </ul>
  </div>

  <div class="note-info">
    📘 <span><strong>파트너 ID란?</strong> 소스라이브가 어떤 파트너사의 플레이어인지 식별하는 고유 키입니다. 모든 웹빌더 연동 코드에서 공통으로 사용됩니다.</span>
  </div>
</div>

<hr class="divider">

<!-- ③ 웹빌더 선택 -->
<div class="section" id="select">
  <div class="section-title">내 웹빌더 선택</div>
  <p class="section-sub">현재 사용 중인 웹빌더를 선택하면 상세 연동 가이드로 이동합니다.</p>

  <div class="platform-grid">

    <a href="/docs/saucelive-player-web-platform-cafe24" class="platform-card" style="--c: var(--brand)">
      <div class="platform-logo"><img src="data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTEyIiBoZWlnaHQ9IjIwIiB2aWV3Qm94PSIwIDAgMTEyIDIwIiBmaWxsPSJub25lIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciPgo8cGF0aCBkPSJNOTAuNDgxNSAxLjY2Mzk5QzkxLjM2OTEgMi4xNjQ3MyA5Mi4xMTE4IDIuODg3NzQgOTIuNjM2OCAzLjc2MjI2QzkzLjE2MTcgNC42MzY3OCA5My40NTExIDUuNjMyODUgOTMuNDc2NCA2LjY1Mjk5QzkzLjQ5NjYgOC4wNDU1NiA5Mi45ODIgOS4zOTI2OSA5Mi4wMzg4IDEwLjQxNkM5MC44NjI0IDExLjQzMDQgODkuNDIyNiAxMi4wODkzIDg3Ljg4NjkgMTIuMzE2Qzg2Ljc4MzggMTIuNTAzMyA4NS42OTU4IDEyLjc3MDcgODQuNjMxNCAxMy4xMTZDODMuNTQ0MyAxMy41NTQgODIuNDI5MiAxNC4yMzcgODIuNDI5MiAxNS41OTFIOTMuNzAyVjE5LjI5MUg3OC4yMzQzVjE2LjEyNEM3OC4yNDE0IDE1LjA5OTIgNzguNTA4MiAxNC4wOTMgNzkuMDA5NyAxMy4xOTk4Qzc5LjUxMTIgMTIuMzA2NSA4MC4yMzA5IDExLjU1NTQgODEuMTAxNCAxMS4wMTdDODIuNTY3IDEwLjA3OTEgODQuMjA4IDkuNDUwMzQgODUuOTI0MiA5LjE2ODk5Qzg3LjQ3MDYgOC44Njg5OSA4OS40NzIyIDguNzAzOTkgODkuNDcyMiA2LjY3Mzk5Qzg5LjQ3MjIgNC42OTQ5OSA4Ni45OTI0IDQuMDc0IDg1LjMxNzMgNC4xNjVDODQuNDk5MSA0LjE4OTEgODMuNjk0IDQuMzc3MjYgODIuOTQ5NiA0LjcxODM4QzgyLjIwNTMgNS4wNTk0OSA4MS41MzY4IDUuNTQ2NjMgODAuOTgzNiA2LjE1MDk5TDc4LjIxNTMgMy42MzQ5OUM3OS4xMjEyIDIuNjUxMjIgODAuMjE4NyAxLjg2Mzg4IDgxLjQ0MDIgMS4zMjE1OEM4Mi42NjE3IDAuNzc5MjgzIDgzLjk4MTIgMC40OTM1NDEgODUuMzE3MyAwLjQ4MTk5NkM4Ny4xMTQzIDAuMzkzNzcyIDg4LjkwMSAwLjgwMjcwNSA5MC40ODE1IDEuNjYzOTlaIiBmaWxsPSJibGFjayIvPgo8cGF0aCBkPSJNOTQuODIwMSAxMS4xODcxQzk0LjQzOSAxMS42MTUzIDk0LjE3OTUgMTIuMTM4IDk0LjA2ODUgMTIuNzAwOEM5My45NTc2IDEzLjI2MzYgOTMuOTk5MiAxMy44NDU5IDk0LjE4OTIgMTQuMzg3MUM5NC40MTA5IDE0LjkzMTYgOTQuODA2MSAxNS4zODczIDk1LjMxMzQgMTUuNjgzMkM5NS44MjA2IDE1Ljk3OTEgOTYuNDExMyAxNi4wOTg2IDk2Ljk5MzUgMTYuMDIzMUgxMDQuNzE5VjE5LjI5OTFIMTA4LjcyM1YxNi4wMTkxSDExMlYxMi42OTUxSDEwOC43MjZWMy4xNzQxMUMxMDguNzExIDIuNDg0NDcgMTA4LjQzMiAxLjgyNjg5IDEwNy45NDcgMS4zMzY5OUMxMDcuNDYyIDAuODQ3MDg2IDEwNi44MDggMC41NjIyMTEgMTA2LjEyIDAuNTQxMTE1QzEwNS40ODQgMC40NzEzNjEgMTA0Ljg0IDAuNTU3NDA1IDEwNC4yNDQgMC43OTE4NTVDMTAzLjY0OCAxLjAyNjMgMTAzLjExOCAxLjQwMjE1IDEwMi42OTkgMS44ODcxMUw5NC44MjAxIDExLjE4NzFaTTEwNC43MTkgNC42NjQxMVYxMi42OTcxSDk3Ljg5NTlMMTA0LjcxOSA0LjY2NDExWiIgZmlsbD0iYmxhY2siLz4KPHBhdGggZD0iTTU0Ljg3NiA4Ljc0ODAySDQ0LjYwOTRWNi42MDcwMkM0NC42MDk0IDUuMTgwMDIgNDUuMTY5NCA0LjQyOTAzIDQ2LjY1MjkgNC40MjkwM0g1NS42MDY3VjAuNzI5MDI3SDQ1Ljk2ODFDNDIuNDU3IDAuNzI5MDI3IDQwLjYwNzIgMi44MDEwMyA0MC42MDcyIDUuODk1MDJWMTkuMjk1SDQ0LjYxMDRWMTIuMDg0SDU0Ljg3NlY4Ljc0ODAyWiIgZmlsbD0iYmxhY2siLz4KPHBhdGggZD0iTTc3LjkyMDIgOC43MzkwNEM3Ny42MjM5IDYuNTY5NzMgNzYuNTk4NiA0LjU0OTk0IDc0Ljk5NzQgMi45ODE0MUM3NC4wMTM3IDIuMDM4NTUgNzIuODQ0MyAxLjI4OTg1IDcxLjU1NjEgMC43NzgyMzlDNzAuMjY4IDAuMjY2NjI4IDY4Ljg4NjUgMC4wMDIxNjEyNCA2Ny40OTA5IDBDNjQuNzA0MiAwLjAwNTU0NzY4IDYyLjAzMzkgMS4wNjQ1NSA2MC4wNjY3IDIuOTQ0MjhDNTguMDk5NSA0LjgyNDAxIDU2Ljk5NjUgNy4zNzA2NiA1NyAxMC4wMjQ2QzU3LjAwMTggMTEuNzMwNyA1Ny40NjMyIDEzLjQwNzkgNTguMzQgMTQuODk1OEM1OS4yMTY4IDE2LjM4MzcgNjAuNDc5NyAxNy42MzI1IDYyLjAwOCAxOC41MjI4QzYzLjY2MjUgMTkuNDk1MSA2NS41Njk4IDIwLjAwNjggNjcuNTE0IDE5Ljk5OTlDNjguOTExNCAxOS45OTg2IDcwLjI5NDYgMTkuNzMyNCA3MS41ODI5IDE5LjIxNjlDNzIuODcxMyAxOC43MDE1IDc0LjAzOTEgMTcuOTQ3MSA3NS4wMTgzIDE2Ljk5NzZMNzEuODg5OSAxNC4zOTJDNzAuNzAyMiAxNS40NjU0IDY5LjEzMDUgMTYuMDY5IDY3LjQ5MzEgMTYuMDgwNUM2NS43OTQ4IDE2LjA3MDcgNjQuMTY4NCAxNS40MjY4IDYyLjk2MzIgMTQuMjg3M0M2Mi4zNTE2IDEzLjY5MTIgNjEuODcwNyAxMi45ODUyIDYxLjU0ODUgMTIuMjEwNEg3Ny43MzAxQzc4LjAwNzIgMTEuMDcyOSA3OC4wNzE1IDkuODk3OCA3Ny45MjAyIDguNzM5MDRaTTYxLjI2NDkgOC43MzkwNEM2MS41MjUxIDcuNjA5OTIgNjIuMTE0NSA2LjU3MzYyIDYyLjk2NTQgNS43NDkyNkM2My45NDc2IDQuODA4MzUgNjUuMjI0NiA0LjE5NzM0IDY2LjYwMzYgNC4wMDg0OUM2Ny45ODI1IDMuODE5NjQgNjkuMzg4NiA0LjA2MzIxIDcwLjYwOTMgNC43MDI0MkM3MS4zOTc0IDUuMTI5MDkgNzIuMDgyMyA1LjcwOTA2IDcyLjYxOTQgNi40MDQ1NUM3My4xNTY1IDcuMTAwMDQgNzMuNTMzOCA3Ljg5NTQ3IDczLjcyNjcgOC43MzkwNEg2MS4yNjQ5WiIgZmlsbD0iYmxhY2siLz4KPHBhdGggZD0iTTkuOTkyMDUgMTYuMDg5QzguMzc4NyAxNi4wODkgNi44MzEyOCAxNS40NDc3IDUuNjg5NTMgMTQuMzA1OUM0LjU0Nzc4IDEzLjE2NDEgMy45MDUwMyAxMS42MTUxIDMuOTAyMzggOS45OTlDMy45MDUwMyA4LjM4MjkxIDQuNTQ3NzggNi44MzM5MiA1LjY4OTUzIDUuNjkyMTFDNi44MzEyOCA0LjU1MDMgOC4zNzg3IDMuOTA5IDkuOTkyMDUgMy45MDlDMTEuNTMxIDMuOTEwNTIgMTMuMDEyNCA0LjQ5NDk0IDE0LjEzOSA1LjU0NUwxNy4wODYgMi45NTdDMTYuMTU4NSAyLjAxOSAxNS4wNTQ1IDEuMjc0NjYgMTMuODM3OCAwLjc2NzA3OEMxMi42MjExIDAuMjU5NDk5IDExLjMxNiAtMC4wMDEyMjY4IDkuOTk4MDQgNC4zMzk3N2UtMDZDOC42ODYwNCAtMC4wMDEwNDY2MiA3LjM4NjY5IDAuMjU2Nzg0IDYuMTc0MTcgMC43NTg3NzRDNC45NjE2NiAxLjI2MDc2IDMuODU5NzMgMS45OTcwOCAyLjkzMTMxIDIuOTI1NjhDMi4wMDI5IDMuODU0MjggMS4yNjYxNyA0Ljk1Njk3IDAuNzYzMjE2IDYuMTcwNzlDMC4yNjAyNTkgNy4zODQ2MSAwLjAwMDkxNzMzNiA4LjY4NTc4IDAgMTBDMC4wMDA5MTczMzYgMTEuMzE0MiAwLjI2MDI1OSAxMi42MTU0IDAuNzYzMjE2IDEzLjgyOTJDMS4yNjYxNyAxNS4wNDMgMi4wMDI5IDE2LjE0NTcgMi45MzEzMSAxNy4wNzQzQzMuODU5NzMgMTguMDAyOSA0Ljk2MTY2IDE4LjczOTIgNi4xNzQxNyAxOS4yNDEyQzcuMzg2NjkgMTkuNzQzMiA4LjY4NjA0IDIwLjAwMSA5Ljk5ODA0IDIwQzEyLjY0MjIgMjAuMDAyOSAxNS4xNzkyIDE4Ljk1MzYgMTcuMDUxMSAxNy4wODNMMTQuMzU1NiAxNC4yNEMxMy43ODkxIDE0LjgyNTMgMTMuMTEwOCAxNS4yOTA2IDEyLjM2MTIgMTUuNjA4MkMxMS42MTE2IDE1LjkyNTggMTAuODA2IDE2LjA4OTMgOS45OTIwNSAxNi4wODlaIiBmaWxsPSJibGFjayIvPgo8cGF0aCBkPSJNMzIuNjczNiAwLjc0MDAwNFYyLjY5NUMzMS45NjIyIDEuOTU5NjEgMzEuMTA2NCAxLjM3OTkxIDMwLjE2MDIgMC45OTI0NzZDMjkuMjEzOSAwLjYwNTA0MSAyOC4xOTc4IDAuNDE4Mjg4IDI3LjE3NTkgMC40NDQwMDJDMjQuNjQ1OSAwLjQ0MzQ3MiAyMi4yMTk0IDEuNDQ5NjEgMjAuNDMgMy4yNDExMkMxOC42NDA2IDUuMDMyNjMgMTcuNjM0OSA3LjQ2Mjc2IDE3LjYzNDEgOS45OTdDMTcuNjMwNiAxMi41MDUgMTguNjE5NSAxNC45MTIyIDIwLjM4NDEgMTYuNjkxNUMyMi4xNDg3IDE4LjQ3MDcgMjQuNTQ1MyAxOS40NzcgMjcuMDQ5MSAxOS40OUMyOC4wOTIxIDE5LjU0OTcgMjkuMTM1NSAxOS4zODEzIDMwLjEwNyAxOC45OTYzQzMxLjA3ODQgMTguNjExNCAzMS45NTQ2IDE4LjAxOTMgMzIuNjc0NiAxNy4yNjFWMTkuMjk2SDM2LjY5NDdWMC43NDAwMDRIMzIuNjczNlpNMjcuMTYyOSAxNS43NjdDMjUuNjI3MyAxNS43NjcgMjQuMTU0NSAxNS4xNTU5IDIzLjA2ODYgMTQuMDY4MkMyMS45ODI4IDEyLjk4MDUgMjEuMzcyNyAxMS41MDUzIDIxLjM3MjcgOS45NjdDMjEuMzcyNyA4LjQyODc0IDIxLjk4MjggNi45NTM0OSAyMy4wNjg2IDUuODY1NzhDMjQuMTU0NSA0Ljc3ODA3IDI1LjYyNzMgNC4xNjcgMjcuMTYyOSA0LjE2N0MyOC42OTg2IDQuMTY3IDMwLjE3MTMgNC43NzgwNyAzMS4yNTcyIDUuODY1NzhDMzIuMzQzMSA2Ljk1MzQ5IDMyLjk1MzEgOC40Mjg3NCAzMi45NTMxIDkuOTY3QzMyLjk1MzEgMTEuNTA1MyAzMi4zNDMxIDEyLjk4MDUgMzEuMjU3MiAxNC4wNjgyQzMwLjE3MTMgMTUuMTU1OSAyOC42OTg2IDE1Ljc2NyAyNy4xNjI5IDE1Ljc2N1oiIGZpbGw9ImJsYWNrIi8+Cjwvc3ZnPgo=" alt="카페24 로고" style="height:20px;width:auto;max-width:100%;display:block;object-fit:contain;"></div>
      <h3>카페24</h3>
      <p class="platform-desc">스마트 디자인 편집기에서 HTML 파일을 직접 생성해 연동합니다.</p>
      <div class="platform-badges">
        <span class="pbadge green">플로팅</span>
        <span class="pbadge green">쿠폰</span>
        <span class="pbadge green">주문 연동</span>
        <span class="pbadge dev">앱스토어</span>
      </div>
      <div class="platform-arrow">카페24 가이드 →</div>
    </a>

    <a href="/docs/saucelive-player-web-platform-makeshop" class="platform-card" style="--c: var(--amber)">
      <div class="platform-logo"><img src="data:image/png;base64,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" alt="메이크샵 로고" style="height:20px;width:auto;max-width:100%;display:block;object-fit:contain;"></div>
      <h3>메이크샵</h3>
      <p class="platform-desc">디자인 스킨에서 개별 페이지를 추가해 연동합니다. 상품 연동은 API 키 방식입니다.</p>
      <div class="platform-badges">
        <span class="pbadge amber">API 키 방식</span>
        <span class="pbadge green">플로팅</span>
        <span class="pbadge gray">이지팩 제한</span>
      </div>
      <div class="platform-arrow" style="color: var(--amber)">메이크샵 가이드 →</div>
    </a>

    <a href="/docs/saucelive-player-web-platform-shopby" class="platform-card" style="--c: var(--dev)">
      <div class="platform-logo"><img src="data:image/png;base64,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" alt="샵바이 로고" style="height:31px;width:auto;max-width:100%;display:block;object-fit:contain;"></div>
      <h3>샵바이</h3>
      <p class="platform-desc">공통 영역 스크립트에 코드를 한 번만 삽입하면 PC·모바일이 동시에 적용됩니다.</p>
      <div class="platform-badges">
        <span class="pbadge green">플로팅</span>
        <span class="pbadge dev">전역 삽입</span>
        <span class="pbadge dev">앱스토어</span>
      </div>
      <div class="platform-arrow" style="color: var(--dev)">샵바이 가이드 →</div>
    </a>

    <a href="/docs/saucelive-player-web-platform-godomall" class="platform-card" style="--c: var(--dev)">
      <div class="platform-logo"><img src="data:image/png;base64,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" alt="고도몰 로고" style="height:23px;width:auto;max-width:100%;display:block;object-fit:contain;"></div>
      <h3>고도몰</h3>
      <p class="platform-desc">기타 페이지에 HTML 파일을 생성해 연동합니다. 템플릿 치환 코드로 회원을 자동 연동합니다.</p>
      <div class="platform-badges">
        <span class="pbadge dev">템플릿 치환</span>
        <span class="pbadge green">플로팅</span>
        <span class="pbadge green">주문 연동</span>
        <span class="pbadge dev">앱스토어</span>
      </div>
      <div class="platform-arrow" style="color: var(--dev)">고도몰 가이드 →</div>
    </a>

    <a href="/docs/saucelive-player-web-platform-imweb" class="platform-card" style="--c: var(--green)">
      <div class="platform-logo"><img src="data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTM4IiBoZWlnaHQ9IjMwIiB2aWV3Qm94PSIwIDAgMTM4IDMwIiBmaWxsPSJub25lIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciPgogICAgICAgIDxwYXRoIGQ9Ik05Ny4xMTE1IDEyLjgwNkM5NC42Mzc0IDE0LjAwNjUgOTIuOTk4NCAxNS43NTYyIDkxLjY5NDggMTguMTc5NEM4OC42NyAyMy44MDYzIDkwLjg1NzUgMjkuODc3NyA5Ni45OTgyIDI5Ljg3NzdDMTAzLjEzOSAyOS44Nzc3IDEwNi41MTUgMjUuODQ5NCAxMDcuNjE4IDI0LjcwMjJDMTA4LjA3OCAyNC4yMDIgMTA4LjUyIDIzLjY4MTggMTA4Ljk0NCAyMy4xNTA0QzEwOS4xMTcgMjIuOTMyNiAxMDkuNDUzIDIzLjE1NDkgMTA5LjMyMiAyMy40MDE2QzEwOS4xOCAyMy42NzA2IDEwOS4wMjkgMjMuOTM3NCAxMDguODcxIDI0LjE5NzVDMTA3LjkwOSAyNS43NzE1IDEwOC4yMjIgMjcuODM5MSAxMDkuNjkgMjguOTU1MUMxMTAuMzU3IDI5LjQ2MiAxMTEuMjY5IDI5Ljc5OTkgMTEyLjUxOCAyOS43OTk5QzExNi40MzMgMjkuNzk5OSAxMTkuNjU4IDI2Ljc0MDggMTIxLjAxMiAyNS4yMjkxQzEyMS4xNzUgMjUuMDQ0NiAxMjEuMzMyIDI0Ljg2IDEyMS40OSAyNC42NzExQzEyMS42MjggMjQuNTAyMSAxMjIuMTM4IDIzLjg2NjMgMTIyLjM0NyAyMy41ODYyQzEyMi41MTQgMjMuMzYzOSAxMjIuODU2IDIzLjU3NzMgMTIyLjczMSAyMy44MjYzQzEyMi42NDUgMjQuMDAxOSAxMjIuNTU0IDI0LjE3NzUgMTIyLjQ2IDI0LjM0ODdDMTIxLjkxNCAyNS4zNDkxIDEyMS44ODUgMjYuNTU4NSAxMjIuMzc0IDI3LjU5MDFDMTIyLjk2OSAyOC44NDg0IDEyNC4wNjYgMjkuODc5OSAxMjYuMDQ3IDI5Ljg3OTlDMTI3LjU4MiAyOS44Nzk5IDEzMC4wNTggMjkuMTEwNyAxMzIuMzYzIDI2Ljk3ODdDMTM3LjA1OCAyMi42MzI0IDEzNy40NiAxOC45OTUzIDEzNy4xNDUgMTguMDUwNUMxMzYuMzQzIDE1LjY0NzIgMTMzLjM5NiAxNy4wNTQ1IDEzMC41ODcgMTkuMTI2NUMxMzAuNCAxOS4yNjQzIDEzMC4xNTEgMTkuMDY2NSAxMzAuMjQ1IDE4Ljg1M0MxMzEuMDU1IDE3LjAwNTYgMTMyLjc0MSAxMi41MTcgMTMxLjE0OCAxMC4xNjk0QzEyOS4yNyA3LjQwMzc1IDEyNS40MzkgOS4wOTU1OCAxMjEuNjQ4IDExLjk2MTJDMTIxLjQ3MiAxMi4wOTQ2IDEyMS4yMyAxMS45MjEyIDEyMS4yOTkgMTEuNzEyMkMxMjEuODk2IDkuODgwMzUgMTIzLjIwNCA0Ljk5NjA2IDEyMS4wMzcgMi44MjYyNUMxMTYuMDg0IC0yLjEzMTQxIDEwNS41NzMgMTEuMjY1NCAxMDIuNTc3IDE1LjMzMzhDMTAyLjQzMyAxNS41MzE2IDEwMi4xMjIgMTUuMzg5NCAxMDIuMTc1IDE1LjE0OTNDMTAyLjM1OSAxNC4zMTMzIDEwMi4zMzUgMTMuNzAyIDEwMi4yMzEgMTMuMzg2M0MxMDEuNjU4IDExLjY3NDQgOTkuMDcyNSAxMS44NTY3IDk3LjExNTkgMTIuODA4M0w5Ny4xMTE1IDEyLjgwNloiIGZpbGw9IiMxNTE4MUUiPjwvcGF0aD4KICAgICAgICA8cGF0aCBkPSJNMTA1LjEwNyA4LjY4ODQ1QzEwNy4wNDUgNi42Nzk0NiAxMDcuNDQ4IDMuOTIwMTcgMTA2LjAwNSAyLjUyNTRDMTA0LjU2MyAxLjEzMDYzIDEwMS44MjIgMS42Mjg1NSA5OS44ODM1IDMuNjM3NTRDOTcuOTQ0OCA1LjY0NjUzIDk3LjU0MjMgOC40MDU4MSA5OC45ODQ3IDkuODAwNThDMTAwLjQyNyAxMS4xOTU0IDEwMy4xNjggMTAuNjk3NCAxMDUuMTA3IDguNjg4NDVaIiBmaWxsPSIjMTUxODFFIj48L3BhdGg+CiAgICAgICAgPHBhdGggZD0iTTQ0Ljk2MTkgMTEuNjE4OEw0Ny44MjQ2IDIwLjMzNThMNTAuMjc2NCAxMS42MTg4SDU0LjY3MzdMNTAuMTI3NiAyNi4zMDI4SDQ1LjY3MDNMNDIuNDgzNCAxNi44MTg4TDM5LjM1NDIgMjYuMzAyOEgzNC44MDgxTDMwLjIwNDIgMTEuNjE4OEgzNC44NjhMMzcuMzE3NiAyMC4zMDQ3TDQwLjIwOTIgMTEuNjE4OEg0NC45NjE5WiIgZmlsbD0iIzE1MTgxRSI+PC9wYXRoPgogICAgICAgIDxwYXRoIGQ9Ik02OC43NzU3IDIyLjA3ODhDNjguMDY3MiAyNC42MTk5IDY1LjczNTMgMjYuNzQ3NSA2Mi4wMTU0IDI2Ljc0NzVDNTcuOTcxMiAyNi43NDc1IDU0LjM3MTIgMjMuODUwNyA1NC4zNzEyIDE4LjkxNzVDNTQuMzcxMiAxMy45ODQzIDU3Ljg4NDYgMTEuMTc2NCA2MS42OTExIDExLjE3NjRDNjYuMjM3MiAxMS4xNzY0IDY5LjA0IDEzLjk4NDMgNjkuMDQgMTguNzEwN0M2OS4wNCAxOS4zMzEgNjguOTggMjAuMDExMyA2OC45NTExIDIwLjEwMDJINTguNzM3NEM1OC44MjYyIDIxLjc1NDIgNjAuMzMxOSAyMi45MzcgNjIuMDczMSAyMi45MzdDNjMuNjk2NiAyMi45MzcgNjQuNjExNiAyMi4xNjc3IDY1LjAyNDYgMjEuMDE2MUw2OC43NzM1IDIyLjA3ODhINjguNzc1N1pNNjQuNzAyNiAxNy4yMDM0QzY0LjY0MjYgMTYuMDgwNyA2My44NzY1IDE0LjcyMjQgNjEuNzUxMSAxNC43MjI0QzU5Ljg2MTEgMTQuNzIyNCA1OC45MTczIDE2LjExMTggNTguODI4NCAxNy4yMDM0SDY0LjcwMjZaIiBmaWxsPSIjMTUxODFFIj48L3BhdGg+CiAgICAgICAgPHBhdGggZD0iTTcwLjYzNjggMjYuMzAyOFY0LjkxMTQ4SDc1LjAzNDFWMTMuMDA4M0M3NS42NTM3IDEyLjA5MjMgNzcuMjc3MiAxMS4yNjUzIDc5LjI4NDggMTEuMjY1M0M4My41MzU2IDExLjI2NTMgODYuMTAyOSAxNC41MTU2IDg2LjEwMjkgMTguOTE3NEM4Ni4xMDI5IDIzLjMxOTMgODMuMjA5MSAyNi42Mjk2IDc5LjEwNzIgMjYuNjI5NkM3Ny4xNTk1IDI2LjYyOTYgNzUuNjUzNyAyNS43NzM3IDc0Ljk3NDEgMjQuNjQ4OFYyNi4zMDI4SDcwLjYzNDZINzAuNjM2OFpNNzguMzEyMSAxNS4zMTE1Qzc2LjU3MDkgMTUuMzExNSA3NC45NzY0IDE2LjQ2MzEgNzQuOTc2NCAxOC45NDYzQzc0Ljk3NjQgMjEuNDI5NiA3Ni41NzA5IDIyLjYxMDEgNzguMzEyMSAyMi42MTAxQzgwLjA1MzMgMjIuNjEwMSA4MS42MTkgMjEuMzk4NSA4MS42MTkgMTguOTQ2M0M4MS42MTkgMTYuNDk0MiA4MC4wNTU1IDE1LjMxMTUgNzguMzEyMSAxNS4zMTE1WiIgZmlsbD0iIzE1MTgxRSI+PC9wYXRoPgogICAgICAgIDxwYXRoIGQ9Ik02Ljk1ODAxIDI2LjE1MzlWMTEuNDY3N0gxMS4yMzc2VjEzLjE1MjhDMTEuOTc0OSAxMS44NTIzIDEzLjg2NDkgMTEuMDI1MyAxNS40NTk1IDExLjAyNTNDMTcuNTU2IDExLjAyNTMgMTkuMDYxNyAxMS44ODEyIDE5Ljc5OSAxMy4zMzA3QzIwLjk0OTQgMTEuNjc2NyAyMi4zNjY0IDExLjAyNTMgMjQuMzQ1MSAxMS4wMjUzQzI3LjExOSAxMS4wMjUzIDI5Ljc3NzQgMTIuNjUwNCAyOS43Nzc0IDE2LjYzODhWMjYuMTUzOUgyNS40Mzc4VjE3LjY0MzZDMjUuNDM3OCAxNi4yNTQyIDI0LjcwMDUgMTUuMTYyNiAyMy4xMDU5IDE1LjE2MjZDMjEuNTExMyAxNS4xNjI2IDIwLjY1NjMgMTYuMzc0MiAyMC42NTYzIDE3LjY3NDhWMjYuMTU2MUgxNi4yMjc5VjE3LjY0NTlDMTYuMjI3OSAxNi4yNTY0IDE1LjQ5MDYgMTUuMTY0OCAxMy44NjcxIDE1LjE2NDhDMTIuMjQzNyAxNS4xNjQ4IDExLjQ0NjQgMTYuMzc2NCAxMS40NDY0IDE3LjcwNTlWMjYuMTU2MUg2Ljk2MDIzTDYuOTU4MDEgMjYuMTUzOVoiIGZpbGw9IiMxNTE4MUUiPjwvcGF0aD4KICAgICAgICA8cGF0aCBkPSJNNC43MTcxIDExLjQ2NzZIMC4yMzA5NTdWMjYuMTUzOUg0LjcxNzFWMTEuNDY3NloiIGZpbGw9IiMxNTE4MUUiPjwvcGF0aD4KICAgICAgICA8cGF0aCBkPSJNNS4xNjEyOCA3LjQ1NDgzQzUuMTYxMjggOC44ODIxIDQuMDA2NDQgMTAuMDM4MSAyLjU4MDY0IDEwLjAzODFDMS4xNTQ4NSAxMC4wMzgxIDAgOC44ODIxIDAgNy40NTQ4M0MwIDYuMDI3NTUgMS4xNTQ4NSA0Ljg3MTUxIDIuNTgwNjQgNC44NzE1MUM0LjAwNjQ0IDQuODcxNTEgNS4xNjEyOCA2LjAyNzU1IDUuMTYxMjggNy40NTQ4M1oiIGZpbGw9IiMxNTE4MUUiPjwvcGF0aD4KICAgICAgPC9zdmc+Cg==" alt="아임웹 로고" style="height:29px;width:auto;max-width:100%;display:block;object-fit:contain;"></div>
      <h3>아임웹</h3>
      <p class="platform-desc">메뉴에 페이지를 추가하고 위젯 코드를 삽입해 연동합니다. 플로팅도 지원합니다.</p>
      <div class="platform-badges">
        <span class="pbadge green">플로팅</span>
        <span class="pbadge green">주문 연동</span>
        <span class="pbadge dev">앱스토어</span>
      </div>
      <div class="platform-arrow" style="color: var(--green)">아임웹 가이드 →</div>
    </a>

    <a href="/docs/saucelive-player-web-platform-shopify" class="platform-card" style="--c: #95BF47">
      <div class="platform-logo"><img src="data:image/svg+xml;base64,PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0idXRmLTgiPz4KPCEtLSBHZW5lcmF0b3I6IEFkb2JlIElsbHVzdHJhdG9yIDIzLjAuMiwgU1ZHIEV4cG9ydCBQbHVnLUluIC4gU1ZHIFZlcnNpb246IDYuMDAgQnVpbGQgMCkgIC0tPgo8c3ZnIHZlcnNpb249IjEuMSIgaWQ9IkxheWVyXzEiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyIgeG1sbnM6eGxpbms9Imh0dHA6Ly93d3cudzMub3JnLzE5OTkveGxpbmsiIHg9IjBweCIgeT0iMHB4IgoJIHZpZXdCb3g9IjAgMCA1MDAgMTQyLjgiIHN0eWxlPSJlbmFibGUtYmFja2dyb3VuZDpuZXcgMCAwIDUwMCAxNDIuODsiIHhtbDpzcGFjZT0icHJlc2VydmUiPgo8c3R5bGUgdHlwZT0idGV4dC9jc3MiPgoJLnN0MHtmaWxsOiM5NUJGNDc7fQoJLnN0MXtmaWxsOiM1RThFM0U7fQoJLnN0MntmaWxsOiNGRkZGRkY7fQo8L3N0eWxlPgo8Zz4KCTxnPgoJCTxwYXRoIGNsYXNzPSJzdDAiIGQ9Ik0xMDcuNCwyNy4xYy0wLjEtMC43LTAuNy0xLjEtMS4yLTEuMWMtMC41LDAtMTAuNC0wLjItMTAuNC0wLjJzLTguMy04LTkuMS04LjljLTAuOC0wLjgtMi40LTAuNi0zLTAuNAoJCQljMCwwLTEuNiwwLjUtNC4yLDEuM2MtMC40LTEuNC0xLjEtMy4xLTItNC45Yy0yLjktNS42LTcuMy04LjYtMTIuNS04LjZjMCwwLDAsMCwwLDBjLTAuNCwwLTAuNywwLTEuMSwwLjEKCQkJYy0wLjItMC4yLTAuMy0wLjQtMC41LTAuNWMtMi4zLTIuNC01LjItMy42LTguNy0zLjVjLTYuNywwLjItMTMuNCw1LjEtMTguOSwxMy43Yy0zLjgsNi4xLTYuNywxMy43LTcuNiwxOS42CgkJCWMtNy43LDIuNC0xMy4xLDQuMS0xMy4zLDQuMWMtMy45LDEuMi00LDEuMy00LjUsNUMxMC4yLDQ1LjYsMCwxMjQuNSwwLDEyNC41bDg1LjYsMTQuOGwzNy4xLTkuMgoJCQlDMTIyLjYsMTMwLjEsMTA3LjUsMjcuOCwxMDcuNCwyNy4xeiBNNzUuMiwxOS4yYy0yLDAuNi00LjIsMS4zLTYuNiwyLjFjMC0zLjQtMC41LTguMi0yLTEyLjJDNzEuNyw5LjksNzQuMiwxNS43LDc1LjIsMTkuMnoKCQkJIE02NC4xLDIyLjZjLTQuNSwxLjQtOS40LDIuOS0xNC4zLDQuNGMxLjQtNS4zLDQtMTAuNSw3LjItMTRjMS4yLTEuMywyLjktMi43LDQuOC0zLjVDNjMuOCwxMy40LDY0LjIsMTguOSw2NC4xLDIyLjZ6IE01NC45LDQuOQoJCQljMS42LDAsMi45LDAuMyw0LDEuMWMtMS44LDAuOS0zLjYsMi4zLTUuMiw0LjFjLTQuMyw0LjYtNy42LDExLjctOC45LDE4LjZjLTQuMSwxLjMtOC4xLDIuNS0xMS43LDMuNgoJCQlDMzUuNSwyMS40LDQ0LjYsNS4yLDU0LjksNC45eiIvPgoJCTxnPgoJCQk8cGF0aCBjbGFzcz0ic3QxIiBkPSJNMTA2LjIsMjZjLTAuNSwwLTEwLjQtMC4yLTEwLjQtMC4ycy04LjMtOC05LjEtOC45Yy0wLjMtMC4zLTAuNy0wLjUtMS4xLTAuNWwwLDEyMi45bDM3LjEtOS4yCgkJCQljMCwwLTE1LjEtMTAyLjMtMTUuMi0xMDNDMTA3LjMsMjYuNCwxMDYuNywyNiwxMDYuMiwyNnoiLz4KCQkJPHBhdGggY2xhc3M9InN0MiIgZD0iTTY1LDQ1LjFsLTQuMywxNi4xYzAsMC00LjgtMi4yLTEwLjUtMS44Yy04LjQsMC41LTguNCw1LjgtOC40LDcuMWMwLjUsNy4yLDE5LjQsOC44LDIwLjUsMjUuNwoJCQkJYzAuOCwxMy4zLTcsMjIuNC0xOC40LDIzLjFDMzAuMywxMTYsMjIuOCwxMDgsMjIuOCwxMDhsMi45LTEyLjNjMCwwLDcuNiw1LjcsMTMuNiw1LjNjMy45LTAuMiw1LjQtMy41LDUuMi01LjcKCQkJCWMtMC42LTkuNC0xNi04LjgtMTctMjQuM0MyNi43LDU4LDM1LjIsNDQuOSw1NCw0My43QzYxLjMsNDMuMiw2NSw0NS4xLDY1LDQ1LjF6Ii8+CgkJPC9nPgoJPC9nPgoJPGc+CgkJPHBhdGggaWQ9InNfNF8iIGZpbGw9IiMxYTIzMzIiIGQ9Ik0xNzIuOSw3OS40Yy00LjMtMi4zLTYuNS00LjMtNi41LTdjMC0zLjQsMy4xLTUuNiw3LjktNS42YzUuNiwwLDEwLjYsMi4zLDEwLjYsMi4zbDMuOS0xMgoJCQljMCwwLTMuNi0yLjgtMTQuMi0yLjhjLTE0LjgsMC0yNS4xLDguNS0yNS4xLDIwLjRjMCw2LjgsNC44LDExLjksMTEuMiwxNS42YzUuMiwyLjksNyw1LDcsOC4xYzAsMy4yLTIuNiw1LjgtNy40LDUuOAoJCQljLTcuMSwwLTEzLjktMy43LTEzLjktMy43bC00LjIsMTJjMCwwLDYuMiw0LjIsMTYuNyw0LjJjMTUuMiwwLDI2LjItNy41LDI2LjItMjFDMTg1LDg4LjQsMTc5LjUsODMuMiwxNzIuOSw3OS40eiIvPgoJCTxwYXRoIGlkPSJoXzRfIiBmaWxsPSIjMWEyMzMyIiBkPSJNMjMzLjUsNTQuMWMtNy41LDAtMTMuNCwzLjYtMTcuOSw5bC0wLjItMC4xbDYuNS0zNGgtMTYuOWwtMTYuNSw4Ni42aDE2LjlsNS42LTI5LjYKCQkJYzIuMi0xMS4yLDgtMTguMSwxMy40LTE4LjFjMy44LDAsNS4zLDIuNiw1LjMsNi4zYzAsMi4zLTAuMiw1LjItMC43LDcuNWwtNi40LDMzLjloMTYuOWw2LjYtMzVjMC43LTMuNywxLjItOC4xLDEuMi0xMS4xCgkJCUMyNDcuNCw1OS45LDI0Mi40LDU0LjEsMjMzLjUsNTQuMXoiLz4KCQk8cGF0aCBpZD0ib180XyIgZmlsbD0iIzFhMjMzMiIgZD0iTTI4NS43LDU0LjFjLTIwLjQsMC0zMy45LDE4LjQtMzMuOSwzOC45YzAsMTMuMSw4LjEsMjMuNywyMy4zLDIzLjdjMjAsMCwzMy41LTE3LjksMzMuNS0zOC45CgkJCUMzMDguNyw2NS43LDMwMS42LDU0LjEsMjg1LjcsNTQuMXogTTI3Ny40LDEwMy44Yy01LjgsMC04LjItNC45LTguMi0xMS4xYzAtOS43LDUtMjUuNSwxNC4yLTI1LjVjNiwwLDgsNS4yLDgsMTAuMgoJCQlDMjkxLjQsODcuOCwyODYuMywxMDMuOCwyNzcuNCwxMDMuOHoiLz4KCQk8cGF0aCBpZD0icF80XyIgZmlsbD0iIzFhMjMzMiIgZD0iTTM1Miw1NC4xYy0xMS40LDAtMTcuOSwxMC4xLTE3LjksMTAuMWgtMC4ybDEtOS4xaC0xNWMtMC43LDYuMS0yLjEsMTUuNS0zLjQsMjIuNWwtMTEuOCw2MmgxNi45CgkJCWw0LjctMjUuMWgwLjRjMCwwLDMuNSwyLjIsOS45LDIuMmMxOS45LDAsMzIuOS0yMC40LDMyLjktNDFDMzY5LjUsNjQuMywzNjQuNCw1NC4xLDM1Miw1NC4xeiBNMzM1LjgsMTA0Yy00LjQsMC03LTIuNS03LTIuNQoJCQlsMi44LTE1LjhjMi0xMC42LDcuNS0xNy42LDEzLjQtMTcuNmM1LjIsMCw2LjgsNC44LDYuOCw5LjNDMzUxLjgsODguNCwzNDUuMywxMDQsMzM1LjgsMTA0eiIvPgoJCTxwYXRoIGlkPSJkb3RfNF8iIGZpbGw9IiMxYTIzMzIiIGQ9Ik0zOTMuNywyOS44Yy01LjQsMC05LjcsNC4zLTkuNyw5LjhjMCw1LDMuMiw4LjUsOCw4LjVoMC4yYzUuMywwLDkuOC0zLjYsOS45LTkuOAoJCQlDNDAyLjEsMzMuNCwzOTguOCwyOS44LDM5My43LDI5Ljh6Ii8+CgkJPHBvbHlnb24gaWQ9ImlfNF8iIGZpbGw9IiMxYTIzMzIiIHBvaW50cz0iMzcwLDExNS41IDM4Ni45LDExNS41IDM5OC40LDU1LjUgMzgxLjQsNTUuNSAJCSIvPgoJCTxwYXRoIGlkPSJmXzRfIiBmaWxsPSIjMWEyMzMyIiBkPSJNNDQxLjUsNTUuNGgtMTEuOGwwLjYtMi44YzEtNS44LDQuNC0xMC45LDEwLjEtMTAuOWMzLDAsNS40LDAuOSw1LjQsMC45bDMuMy0xMy4zCgkJCWMwLDAtMi45LTEuNS05LjItMS41Yy02LDAtMTIsMS43LTE2LjYsNS42Yy01LjgsNC45LTguNSwxMi05LjgsMTkuMmwtMC41LDIuOGgtNy45bC0yLjUsMTIuOGg3LjlsLTksNDcuNGgxNi45bDktNDcuNGgxMS43CgkJCUw0NDEuNSw1NS40eiIvPgoJCTxwYXRoIGlkPSJ5XzRfIiBmaWxsPSIjMWEyMzMyIiBkPSJNNDgyLjMsNTUuNWMwLDAtMTAuNiwyNi43LTE1LjMsNDEuM2gtMC4yYy0wLjMtNC43LTQuMi00MS4zLTQuMi00MS4zaC0xNy44bDEwLjIsNTUuMQoJCQljMC4yLDEuMiwwLjEsMi0wLjQsMi44Yy0yLDMuOC01LjMsNy41LTkuMiwxMC4yYy0zLjIsMi4zLTYuOCwzLjgtOS42LDQuOGw0LjcsMTQuNGMzLjQtMC43LDEwLjYtMy42LDE2LjYtOS4yCgkJCWM3LjctNy4yLDE0LjktMTguNCwyMi4yLTMzLjZMNTAwLDU1LjVINDgyLjN6Ii8+Cgk8L2c+CjwvZz4KPC9zdmc+Cg==" alt="쇼피파이 로고" style="height:30px;width:auto;max-width:100%;display:block;object-fit:contain;"></div>
      <h3>쇼피파이</h3>
      <p class="platform-desc">페이지와 Custom Liquid 섹션에 코드를 넣어 연동합니다. 간편인증·플로팅 이어보기를 지원합니다.</p>
      <div class="platform-badges">
        <span class="pbadge green">플로팅</span>
        <span class="pbadge green">간편인증</span>
        <span class="pbadge dev">Custom Liquid</span>
      </div>
      <div class="platform-arrow" style="color: #95BF47">쇼피파이 가이드 →</div>
    </a>

  </div>
</div>

<hr class="divider">

<!-- ④ 웹빌더별 지원 기능 비교 -->
<div class="section" id="compare">
  <div class="section-title">웹빌더별 지원 기능 비교</div>
  <p class="section-sub">연동 전에 내 웹빌더에서 어떤 기능을 사용할 수 있는지 확인하세요.</p>

  <div class="table-scroll">
    <table class="compare-table">
      <thead>
        <tr>
          <th>기능</th>
          <th>카페24</th>
          <th>메이크샵</th>
          <th>샵바이</th>
          <th>고도몰</th>
          <th>아임웹</th>
          <th>쇼피파이</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>플레이어 설치</td>
          <td><span class="check">✓</span> HTML 파일</td>
          <td><span class="check">✓</span> 개별 페이지</td>
          <td><span class="check">✓</span> 공통 스크립트</td>
          <td><span class="check">✓</span> HTML 파일</td>
          <td><span class="check">✓</span> 위젯 코드</td>
          <td><span class="check">✓</span> Custom Liquid</td>
        </tr>
        <tr>
          <td>회원 연동</td>
          <td>API 조회</td>
          <td>치환 코드</td>
          <td>JS 전역변수</td>
          <td>치환 코드</td>
          <td>JS 전역변수</td>
          <td>간편인증 (Liquid)</td>
        </tr>
        <tr>
          <td>상품 연동</td>
          <td><span class="tag dev">앱스토어</span></td>
          <td><span class="tag amber">API 키</span></td>
          <td><span class="tag dev">앱스토어</span></td>
          <td><span class="tag dev">앱스토어</span></td>
          <td><span class="tag dev">앱스토어</span></td>
          <td><span class="cross">—</span></td>
        </tr>
        <tr>
          <td>주문 연동</td>
          <td><span class="check">✓</span></td>
          <td><span class="cross">—</span></td>
          <td><span class="cross">—</span></td>
          <td><span class="check">✓</span></td>
          <td><span class="check">✓</span></td>
          <td><span class="cross">—</span></td>
        </tr>
        <tr>
          <td>플로팅 기능</td>
          <td><span class="check">✓</span> 개별·공통</td>
          <td><span class="check">✓</span> 공통 레이아웃</td>
          <td><span class="check">✓</span> 공통 레이아웃</td>
          <td><span class="check">✓</span> 공통 레이아웃</td>
          <td><span class="check">✓</span> 전역 페이지</td>
          <td><span class="check">✓</span> 프로필 쿠키</td>
        </tr>
        <tr>
          <td>쿠폰 설정</td>
          <td><span class="check">✓</span> 전용 가이드</td>
          <td><span class="cross">—</span></td>
          <td><span class="cross">—</span></td>
          <td><span class="partial">△</span> 링크 이동만</td>
          <td><span class="cross">—</span></td>
          <td><span class="cross">—</span></td>
        </tr>
        <tr>
          <td>브릿지 이벤트 커스텀</td>
          <td><span class="check">✓</span></td>
          <td><span class="check">✓</span></td>
          <td><span class="check">✓</span></td>
          <td><span class="check">✓</span></td>
          <td><span class="check">✓</span></td>
          <td><span class="check">✓</span></td>
        </tr>
      </tbody>
    </table>
  </div>
  <div class="note-info" style="margin-top: 16px;">
    📘 <span><strong>표 보는 법.</strong> <strong>상품·주문·쿠폰</strong>은 각 웹빌더의 <strong>상품 연동</strong>·<strong>주문 연동</strong>·<strong>쿠폰 설정</strong> 하위 페이지에서 각각 다룹니다(쿠폰은 카페24만 제공). <strong>앱스토어</strong>는 소스라이브 앱스토어에서 연동하는 방식, <strong>API 키</strong>는 파트너 API 키 방식, <strong>△</strong>는 부분 지원을 뜻합니다.</span>
  </div>
</div>

<hr class="divider">

<!-- ⑤ 웹빌더 연동의 공통 작동 방식 -->
<div class="section" id="flow">
  <div class="section-title">공통 작동 방식</div>
  <p class="section-sub">웹빌더마다 UI 경로는 다르지만, 소스라이브 플레이어가 동작하는 원리는 동일합니다.</p>

  <ul class="flow-list">
    <li class="flow-item">
      <div class="flow-num">1</div>
      <div class="flow-text">
        <strong>플레이어 페이지 생성</strong>
        <span>웹빌더 어드민에서 소스라이브 전용 페이지(또는 영역)를 만들고, <code>SauceLiveLib.js</code>를 로드하는 HTML 코드를 삽입합니다.</span>
      </div>
    </li>
    <li class="flow-item">
      <div class="flow-num">2</div>
      <div class="flow-text">
        <strong>파트너 ID 입력 → 라이브 ID 자동 조회</strong>
        <span>코드 내 <code>partnerId</code>를 입력하면, API를 통해 현재 진행 중인 라이브 ID를 자동으로 가져옵니다. 특정 라이브를 지정하려면 URL 파라미터 <code>?broadcastId=XXX</code>를 사용합니다.</span>
      </div>
    </li>
    <li class="flow-item">
      <div class="flow-num">3</div>
      <div class="flow-text">
        <strong>회원 정보 연동</strong>
        <span>웹빌더별 방식으로 로그인한 회원의 ID와 닉네임을 가져와 <code>setMemberObject()</code>에 전달합니다. 로그인 하지 않은 상태면 <code>setMemberToken('guest')</code>로 게스트 처리합니다.</span>
      </div>
    </li>
    <li class="flow-item">
      <div class="flow-num">4</div>
      <div class="flow-text">
        <strong>플레이어 초기화 및 로드</strong>
        <span><code>setInit({ broadcastId, id: 'player', platform: 'PLATFORM명' })</code>으로 초기화하고, <code>load()</code>를 호출하면 플레이어가 화면에 표시됩니다.</span>
      </div>
    </li>
    <li class="flow-item">
      <div class="flow-num">5</div>
      <div class="flow-text">
        <strong>브릿지 이벤트 커스터마이징</strong>
        <span>상품 클릭·로그인·닫기 등의 기본 동작을 변경하려면 <code>setPlatformBridge()</code>로 함수를 등록합니다. 기본 동작이 이미 내장되어 있어 대부분의 경우 필수가 아닙니다.</span>
      </div>
    </li>
  </ul>
</div>

<hr class="divider">

<!-- ⑥ 일반 라이브러리 연동과의 차이 -->
<div class="section" id="diff">
  <div class="section-title">일반 라이브러리 연동과의 차이</div>
  <p class="section-sub">웹빌더 연동은 소스라이브의 라이브러리 방식을 기반으로 하지만, 웹빌더 환경에 맞춘 전용 설정이 적용됩니다.</p>

  <div class="table-scroll">
    <table class="compare-table">
      <thead>
        <tr>
          <th>구분</th>
          <th>일반 라이브러리 연동</th>
          <th>웹빌더 연동</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>설치 환경</td>
          <td>직접 구축한 자사몰</td>
          <td>카페24·메이크샵 등 웹빌더</td>
        </tr>
        <tr>
          <td>회원 연동</td>
          <td>자체 API or JWT 구현</td>
          <td>웹빌더 제공 치환코드 or JS 변수</td>
        </tr>
        <tr>
          <td>platform 값</td>
          <td>미설정 (기본값)</td>
          <td><code>'CAFE24'</code>, <code>'MAKESHOP'</code> 등 웹빌더별 지정</td>
        </tr>
        <tr>
          <td>기본 동작</td>
          <td>브릿지 이벤트 직접 구현 필요</td>
          <td>로그인·닫기·URL 복사 등 기본 내장</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="note-limit">
    ❗ <span><strong>웹빌더 환경의 제약:</strong> 웹빌더는 스크립트 삽입 방식에 따라 일부 기능이 제한될 수 있습니다. 예를 들어 메이크샵의 이지팩 스킨은 외부 스크립트 삽입이 불가합니다. 각 웹빌더 가이드의 제약사항 항목을 먼저 확인하세요.</span>
  </div>
</div>

<!-- 다음 단계 -->
<a href="/docs/saucelive-player-web-platform-cafe24" class="nav-next">
  <div>
    <div class="nav-next-label">첫 번째 웹빌더 가이드</div>
    <div class="nav-next-title">🏪 카페24 연동 가이드</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>

</div>
</body>
</html>

`}</HTMLBlock>
