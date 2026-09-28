---
title: 카페24 연동
excerpt: '카페24 연동은 **플레이어 설치·회원 연동 → 플로팅 플레이어 → 라이브 URL 확인 → 커머스** 순으로 진행합니다.'
deprecated: false
hidden: true
icon: 🏪
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>카페24 연동 가이드 — 소스라이브 플레이어</title>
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
    <div class="meta-chip"><span>🛒</span> 카페24</div>
    <div class="meta-chip"><span>📦</span> SauceLiveLib.js</div>
    <div class="meta-chip"><span>🔑</span> platform: CAFE24</div>
</div>

<div class="section">
  <div class="section-title">시작 전 상점 아이디 전달</div>
  <p class="section-sub">카페24와 소스라이브를 연동하려면 가장 먼저 <strong>카페24 상점 아이디</strong>를 모비두 담당자에게 전달해야 합니다. 담당자가 상점 아이디를 소스라이브 파트너 계정에 등록하면 이후 상품·주문 연동 기능을 사용할 수 있습니다. (보통 최초 계정 발급 시 제출하는 사전 설문지로 전달됩니다.)</p>
  <div class="note-info">
    📘 <span><strong>상점 아이디</strong>는 카페24 도메인 앞부분입니다. 예) <code>https://saucelive.cafe24.com</code> → 상점 아이디 <code>saucelive</code>. 카페24 대표운영자 로그인 아이디와 같습니다.</span>
  </div>
  <div class="note-info">
    📘 <span><strong>자체 도메인을 써서 상점 아이디가 보이지 않으면</strong> — 자사몰에서 개발자 도구(F12) → <strong>Sources</strong> 탭 → <code>cfa-js.cafe24.com</code> → <code>cfa.html</code> 파일을 열어 주소의 <code>uid=</code> 값으로 확인할 수 있습니다.</span>
  </div>
  <div class="note-warn">
    ⚠️ <span>모비두는 여러 고객사가 공통으로 쓰는 <strong>범용 스크립트</strong>를 제공합니다. 기존에 사용 중인 스크립트와 충돌할 수 있으니 이슈가 생기면 기존 스크립트 충돌 여부를 함께 확인하세요. 상품·주문·플로팅·쿠폰은 가장 기본 형태로 제공되며, 추가 항목·상세 커스텀·고도화 UI가 필요하면 자체 개발이 필요할 수 있습니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">카페24 연동 가이드</div>
  <p class="section-sub">카페24 연동은 아래 항목으로 구성됩니다. 커머스(상품·주문·쿠폰)는 필요 시 별도로 진행합니다.</p>
  <div style="font-size:.72rem;font-weight:800;letter-spacing:.4px;color:var(--brand);margin:4px 0 8px;">기본 연동</div>
  <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px;margin-bottom:20px;">
    <a href="/docs/saucelive-player-web-platform-cafe24-install" style="display:block;padding:16px 18px;border:1.5px solid var(--border);border-radius:12px;background:var(--surface);">
      <div style="font-size:1rem;font-weight:800;color:var(--text-dark);margin-bottom:6px;">플레이어 설치·회원 연동 →</div>
      <div style="font-size:.85rem;color:var(--text-mid);line-height:1.6;">전용 페이지를 만들어 플레이어를 노출하고 로그인 회원을 자동 연동</div>
    </a>
    <a href="/docs/saucelive-player-web-platform-cafe24-floating" style="display:block;padding:16px 18px;border:1.5px solid var(--border);border-radius:12px;background:var(--surface);">
      <div style="font-size:1rem;font-weight:800;color:var(--text-dark);margin-bottom:6px;">플로팅 플레이어 →</div>
      <div style="font-size:.85rem;color:var(--text-mid);line-height:1.6;">작은 창으로 따라다니는 플로팅 플레이어 구현</div>
    </a>
    <a href="/docs/saucelive-player-web-platform-cafe24-live-url" style="display:block;padding:16px 18px;border:1.5px solid var(--border);border-radius:12px;background:var(--surface);">
      <div style="font-size:1rem;font-weight:800;color:var(--text-dark);margin-bottom:6px;">라이브 URL 확인·사용 →</div>
      <div style="font-size:.85rem;color:var(--text-mid);line-height:1.6;">소스 어드민에서 라이브 URL 확인·노출</div>
    </a>
  </div>
  <div style="font-size:.72rem;font-weight:800;letter-spacing:.4px;color:var(--dev);margin:4px 0 8px;">커머스</div>
  <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px;">
    <a href="/docs/saucelive-player-web-platform-cafe24-product" style="display:block;padding:16px 18px;border:1.5px solid var(--border);border-radius:12px;background:var(--surface);">
    <div style="font-size:1rem;font-weight:800;color:var(--text-dark);margin-bottom:6px;">상품 연동 →</div>
    <div style="font-size:.85rem;color:var(--text-mid);line-height:1.6;">카페24 상품을 소스 어드민으로 연동해 라이브에 노출</div>
    </a>
    <a href="/docs/saucelive-player-web-platform-cafe24-order" style="display:block;padding:16px 18px;border:1.5px solid var(--border);border-radius:12px;background:var(--surface);">
    <div style="font-size:1rem;font-weight:800;color:var(--text-dark);margin-bottom:6px;">주문 연동 →</div>
    <div style="font-size:.85rem;color:var(--text-mid);line-height:1.6;">라이브 주문 데이터를 소스 어드민으로 연동해 매출 분석</div>
    </a>
    <a href="/docs/saucelive-player-web-platform-cafe24-coupon" style="display:block;padding:16px 18px;border:1.5px solid var(--border);border-radius:12px;background:var(--surface);">
    <div style="font-size:1rem;font-weight:800;color:var(--text-dark);margin-bottom:6px;">쿠폰 설정 →</div>
    <div style="font-size:.85rem;color:var(--text-mid);line-height:1.6;">라이브 중 시청자에게 쿠폰을 발급</div>
    </a>
  </div>
</div>

<hr class="divider">

<div class="section" id="features">
  <div class="section-title">카페24 기능 레퍼런스</div>
  <p class="section-sub"><code>platform: 'CAFE24'</code>로 초기화하면 카페24 환경에 맞는 기본 동작이 자동으로 활성화됩니다. 아래 기능 중 대부분은 별도 코드 없이 동작하며, <strong>커스텀 플로팅·쿠폰</strong>은 추가 설정이 필요합니다(각 상세 페이지 참고).</p>

  <div class="feature-grid">
    <div class="feature-card">
      <div class="fc-title">📱 플로팅</div>
      <div class="fc-desc">모바일에서 상품·배너 클릭 시 플레이어가 작은 창으로 전환됩니다. 확대 버튼(⤢)으로 원래 크기로 복귀. 상품 링크는 (PC·외부 URL이 아니라) 같은 쇼핑몰 도메인의 모바일 상품 페이지 URL로 등록해야 플로팅에서 정상 이동합니다. 페이지를 이동해도 계속 따라다니는 <strong>커스텀 플로팅</strong>은 <code>layout.html</code> 설치가 필요합니다 — 자세히는 <a class="sl-link" href="/docs/saucelive-player-web-platform-cafe24-floating">플로팅 플레이어</a> 페이지에 있습니다.</div>
      <span class="fc-badge auto">자동 내장</span>
    </div>
    <div class="feature-card">
      <div class="fc-title">🔗 URL 복사</div>
      <div class="fc-desc">플레이어 공유 아이콘 클릭 시 카페24 자체 링크 URL이 클립보드에 복사됩니다.</div>
      <span class="fc-badge auto">자동 내장</span>
    </div>
    <div class="feature-card">
      <div class="fc-title">🎟️ 쿠폰</div>
      <div class="fc-desc">라이브 중 쿠폰 발급 기능. 카페24 쿠폰 설정 후 소스 어드민 편성에 등록 필요. 클릭 이벤트는 쿠폰 다운로드로 설정. 자세히는 <a class="sl-link" href="/docs/saucelive-player-web-platform-cafe24-coupon">쿠폰 설정</a> 페이지 참고.</div>
      <span class="fc-badge opt">설정 필요</span>
    </div>
    <div class="feature-card">
      <div class="fc-title">✖️ 닫기</div>
      <div class="fc-desc">라이브 나가기 클릭 시 이전 페이지로 이동합니다. 이전 페이지가 없으면 현재 탭이 닫힙니다.</div>
      <span class="fc-badge auto">자동 내장</span>
    </div>
    <div class="feature-card">
      <div class="fc-title">🔐 로그인</div>
      <div class="fc-desc">로그인 버튼 클릭 시 <code>/member/login.html</code>로 자동 이동. 다른 경로로 변경하려면 모비두 담당자에게 문의.</div>
      <span class="fc-badge auto">자동 내장</span>
    </div>
    <div class="feature-card">
      <div class="fc-title">🎁 리워드</div>
      <div class="fc-desc">라이브콘솔에서 지정한 연결 URL로 자동 이동됩니다.</div>
      <span class="fc-badge auto">자동 내장</span>
    </div>
  </div>

  <div class="sub-title" style="margin-top:24px;">브릿지 이벤트로 기본 동작 교체하기</div>
  <p style="font-size:.9rem; color:var(--text-mid); margin-bottom:14px; line-height:1.65;">위의 기본 동작 대신 직접 함수를 정의하고 싶을 때 <code>setPlatformBridge()</code>를 사용합니다.</p>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre><span class="k">const</span> bridge = {
  <span class="fn">sauceflexMoveLogin</span>:   () =&gt; <span class="k">console</span>.<span class="fn">log</span>(<span class="s">'로그인 버튼 클릭'</span>),
  <span class="fn">sauceflexMoveExit</span>:    () =&gt; <span class="k">console</span>.<span class="fn">log</span>(<span class="s">'나가기 버튼 클릭'</span>),
  <span class="fn">sauceflexMoveProduct</span>: (params) =&gt; <span class="k">console</span>.<span class="fn">log</span>(params),
};
window.SauceLiveLib.<span class="fn">setPlatformBridge</span>(bridge);</pre>
  </div>
  <div class="note-info">
    📘 <span>사용 가능한 브릿지 이벤트 키 전체 목록은 <a class="sl-link" href="/docs/saucelive-player-web-bridge-payload"><strong>브릿지 이벤트 레퍼런스</strong></a>에 있습니다.</span>
  </div>
</div>

<a href="/docs/saucelive-player-web-platform-cafe24-install" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🧩 플레이어 설치·회원 연동</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>

</div>
</body>
</html>
`}</HTMLBlock>
