---
title: 플레이어 설치·회원 연동
excerpt: 'Shopify 스토어에 페이지와 Custom Liquid 섹션으로 소스라이브 플레이어를 설치하고, 로그인 고객 정보로 간편인증합니다.'
deprecated: false
hidden: true
icon: 🧩
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>쇼피파이 플레이어 설치·회원 연동 — 소스라이브 플레이어</title>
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
<body>
<div class="sl-wrap" onclick="(function(e){if(e.button!==0)return;if(e.metaKey)return;if(e.ctrlKey)return;if(e.shiftKey)return;if(e.altKey)return;if(e.defaultPrevented)return;var t=e.target;if(!t)return;if(!t.closest)return;var a=t.closest('a');if(!a)return;var h=a.getAttribute('href');if(!h)return;if(h.indexOf('/docs/')!==0)return;if(h.indexOf('#')!==-1)return;if(a.target){if(a.target!=='_self')return}var ls=document.querySelectorAll('a.rm-Sidebar-link');for(var i=0;i!==ls.length;i++){if(ls[i].getAttribute('href')===h){var p=location.pathname;e.preventDefault();ls[i].click();setTimeout(function(){if(location.pathname===p){location.href=h}},400);return}}})(event)">

<div class="page-meta">
<div class="meta-chip"><span>🛍️</span> Shopify</div>
<div class="meta-chip"><span>📦</span> SauceLiveLib.js</div>
<div class="meta-chip"><span>🧩</span> Custom Liquid</div>
</div>

<div class="section" id="install">
  <div class="section-title">설치 단계</div>
  <ul class="step-list">
    <li class="step-item">
      <div class="step-num">1</div>
      <div class="step-body">
        <strong>페이지·상품을 생성합니다.</strong>
        <p>관리자 → <strong>Online Store → Pages → Add page</strong>로 2개 페이지(라이브 방송 / 라이브 쇼핑 데모)를 만듭니다. 제목만 입력하고 본문은 비웁니다. 상품은 <strong>Products → Add product</strong>로 만들고 가격·Active·판매 채널을 설정합니다.</p>
        <details class="sl-fig"><summary>🖼 화면 보기(예정) — Online Store → Pages → Add page — 페이지 생성</summary><div class="sl-fig-body"><div style="max-width:720px;width:100%;aspect-ratio:1000/620;margin:0 auto;border:1.5px dashed var(--border);border-radius:12px;background:var(--bg);display:flex;align-items:center;justify-content:center;text-align:center;"><span style="font-size:.9rem;font-weight:700;color:var(--text-light);">🖼️ 이미지 예정</span></div></div></details>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">2</div>
      <div class="step-body">
        <strong>지원(진입) 페이지에 버튼을 넣습니다.</strong>
        <p>「라이브 쇼핑 데모」 페이지 본문(HTML)에 버튼을 넣고, href에 플레이어 페이지 경로 + <code>?broadcastId=&lt;라이브ID&gt;</code>를 붙입니다.</p>
        <div class="code-block">
<div class="code-header">
<span class="code-lang">HTML — 지원(진입) 페이지 본문 버튼</span>
<button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
</div>
<pre><span class="t">&lt;div</span> style=<span class="s">&quot;text-align:center;padding:56px 16px;&quot;</span><span class="t">&gt;</span>
  <span class="t">&lt;h2</span> style=<span class="s">&quot;font-size:26px;font-weight:700;margin-bottom:10px;&quot;</span><span class="t">&gt;</span>지금 라이브 방송 중! 🔴<span class="t">&lt;/h2</span><span class="t">&gt;</span>
  <span class="t">&lt;p</span> style=<span class="s">&quot;color:#555;margin-bottom:28px;&quot;</span><span class="t">&gt;</span>모바일/PC로 실시간 쇼핑을 즐겨보세요.<span class="t">&lt;/p</span><span class="t">&gt;</span>
  <span class="t">&lt;a</span> href=<span class="s">&quot;/pages/라이브-방송?broadcastId=&lt;라이브ID를_입력&gt;&quot;</span>
     style=<span class="s">&quot;display:inline-block;background:#111;color:#fff;text-decoration:none;padding:15px 30px;border-radius:9999px;font-weight:600;font-size:16px;&quot;</span><span class="t">&gt;</span>라이브 보러가기 →<span class="t">&lt;/a</span><span class="t">&gt;</span>
<span class="t">&lt;/div</span><span class="t">&gt;</span></pre>
</div>
        <div class="note-warn" style="margin-top:10px;">⚠️ <span><code>broadcastId</code>는 라이브 인스턴스마다 바뀝니다. 매 방송마다 값을 교체하거나 별도 설정/메타필드로 관리하는 방법을 권장합니다.</span></div>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">3</div>
      <div class="step-body">
        <strong>플레이어 페이지에 Custom Liquid를 적용합니다. (가장 중요)</strong>
        <p>관리자 → <strong>Online Store → Themes → Customize</strong> → 상단 페이지 선택기에서 <strong>페이지 → 라이브 방송</strong> 선택 → 좌측 <strong>섹션 추가 → 사용자 지정 Liquid(Custom Liquid)</strong> 추가 → 아래 <a class="sl-link" href="#code-player">플레이어 페이지 코드</a>를 통째로 붙여넣고 저장합니다.</p>
        <details class="sl-fig"><summary>🖼 화면 보기(예정) — Customize → 페이지: 라이브 방송 → 섹션 추가 → Custom Liquid</summary><div class="sl-fig-body"><div style="max-width:720px;width:100%;aspect-ratio:1000/620;margin:0 auto;border:1.5px dashed var(--border);border-radius:12px;background:var(--bg);display:flex;align-items:center;justify-content:center;text-align:center;"><span style="font-size:.9rem;font-weight:700;color:var(--text-light);">🖼️ 이미지 예정</span></div></div></details>
        <div class="note-info" style="margin-top:10px;">📘 <span><strong>왜 Custom Liquid인가:</strong> 간편인증은 로그인 고객 정보(<code>customer.id</code> 등)를 써야 하는데, 이 정보는 <strong>테마 Liquid에서만</strong> 읽힙니다. <strong>일반 페이지 본문 HTML에서는 Liquid가 처리되지 않습니다.</strong> 회원 정보가 필요한 코드는 반드시 Custom Liquid 섹션(또는 테마 파일)에 넣어야 합니다.</span></div>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">4</div>
      <div class="step-body">
        <strong>상품 페이지에 프로필(이어보기) 스니펫을 넣습니다.</strong>
        <p>상품 설명(HTML) 또는 테마 <code>theme.liquid</code>의 <code>&lt;/body&gt;</code> 직전에 <a class="sl-link" href="/docs/saucelive-player-web-platform-shopify-floating">프로필 스니펫</a>을 넣습니다. 쿠키 <code>saucelive_id</code>가 있으면 작은 플로팅 플레이어로 이어집니다.</p>
        <details class="sl-fig"><summary>🖼 화면 보기(예정) — 상품 페이지 — 프로필 플로팅 플레이어 노출</summary><div class="sl-fig-body"><div style="max-width:720px;width:100%;aspect-ratio:1000/620;margin:0 auto;border:1.5px dashed var(--border);border-radius:12px;background:var(--bg);display:flex;align-items:center;justify-content:center;text-align:center;"><span style="font-size:.9rem;font-weight:700;color:var(--text-light);">🖼️ 이미지 예정</span></div></div></details>
      </div>
    </li>
  </ul>
</div>


<hr class="divider">

<div class="section" id="code-player">
  <div class="section-title">플레이어 페이지 코드</div>
  <p class="section-sub">「라이브 방송」 페이지 <strong>Custom Liquid 섹션</strong>에 통째로 붙여넣습니다. 스토어에 맞게 <code>ENTRY_URL / PRODUCT_URL</code>만 수정하세요.</p>
  <div class="code-block">
<div class="code-header">
<span class="code-lang">Liquid — 라이브 방송 페이지 · Custom Liquid 섹션</span>
<button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
</div>
<pre><span class="c">{%- comment -%} SauceLive 플레이어 + 간편인증 — &quot;라이브 방송&quot; 페이지 Custom Liquid 섹션에 붙여넣기 {%- endcomment -%}</span>

<span class="c">&lt;!-- broadcastId가 있을 때만 JS로 표시 --&gt;</span>
<span class="t">&lt;div</span> id=<span class="s">&quot;sauce_live&quot;</span> style=<span class="s">&quot;display:none;&quot;</span><span class="t">&gt;</span><span class="t">&lt;/div</span><span class="t">&gt;</span>

<span class="t">&lt;style</span><span class="t">&gt;</span>
  <span class="c">/* 플레이어로 화면 전체를 채우고 헤더·공지바·푸터를 그 위로 덮어 가림.
     화면 비율에 따라 플레이어가 1단(세로)/3단(가로)을 선택. 나가기는 플레이어 X 버튼. */</span>
  #sauce_live{
    position:fixed; inset:<span class="v">0</span>; z-index:<span class="v">99999</span>;
    width:100vw; height:100vh; height:100dvh;   <span class="c">/* 모바일 주소창 대응 */</span>
    overflow:hidden; background:#<span class="v">000</span>; margin:<span class="v">0</span>;
  }
  #sauce_live <span class="t">&gt;</span> div  { position:relative !important; width:<span class="v">100</span>% !important; height:<span class="v">100</span>% !important; }
  #sauce_live iframe { position:relative !important; width:<span class="v">100</span>% !important; height:<span class="v">100</span>% !important; }
<span class="t">&lt;/style</span><span class="t">&gt;</span>
<span class="c">&lt;!-- 전체화면이 아니라 페이지 내 영역만 채우려면: position:fixed→relative, inset/z-index 제거, height를 예: 80vh 로 --&gt;</span>

<span class="t">&lt;script</span> type=<span class="s">&quot;text/javascript&quot;</span> id=<span class="s">&quot;sauce-live-lib&quot;</span>
        src=<span class="s">&quot;https://player.sauceflex.com/static/js/SauceLiveLib.js&quot;</span><span class="t">&gt;</span><span class="t">&lt;/script</span><span class="t">&gt;</span>

<span class="t">&lt;script</span><span class="t">&gt;</span>
(<span class="k">function</span> () {
  <span class="c">// 1) 라이브 ID — URL 파라미터로 전달받음</span>
  <span class="k">var</span> BROADCAST_ID = <span class="k">new</span> <span class="fn">URLSearchParams</span>(<span class="k">window</span>.location.search).<span class="fn">get</span>(<span class="s">&#x27;broadcastId&#x27;</span>);

  <span class="c">// 1-2) 프로필용: 라이브 ID를 쿠키에 저장(다른 페이지에서 이어보기)</span>
  <span class="k">function</span> <span class="fn">setCookie</span>(n, v, sec) {
    <span class="k">document</span>.cookie = n + <span class="s">&#x27;=&#x27;</span> + v + <span class="s">&#x27;; expires=&#x27;</span> + <span class="k">new</span> <span class="fn">Date</span>(Date.<span class="fn">now</span>() + sec*<span class="v">1000</span>).<span class="fn">toUTCString</span>() + <span class="s">&#x27;; path=/&#x27;</span>;
  }
  <span class="k">if</span> (BROADCAST_ID) { <span class="fn">setCookie</span>(<span class="s">&#x27;saucelive_id&#x27;</span>, BROADCAST_ID, <span class="v">3600</span>); } <span class="c">// 1시간</span>

  <span class="c">// 2) 로그인 고객 정보(간편인증) — Liquid로 주입. memberId/nickName은 반드시 String.</span>
  <span class="k">{% if customer %}</span>
    <span class="k">{%- assign sl_nick = customer.name | default: customer.first_name -%}</span>
    <span class="k">{%- if sl_nick == blank -%}</span>
      <span class="k">{%- assign sl_nick = customer.id | append: &#x27;&#x27; | slice: -4, 4 | prepend: &#x27;회원&#x27; -%}</span>
    <span class="k">{%- endif -%}</span>
    <span class="k">var</span> MEMBER = {
      memberId:   <span class="k">{{ customer.id | append: &#x27;&#x27; | json }}</span>,   <span class="c">// 필수 · String (고유 식별자)</span>
      nickName:   <span class="k">{{ sl_nick | append: &#x27;&#x27; | json }}</span>,       <span class="c">// 필수 · String (이름 없으면 회원+ID뒤4자리)</span>
      memberType: <span class="s">&#x27;1&#x27;</span>                                       <span class="c">// 1 = 회원</span>
    };
  <span class="k">{% else %}</span>
    <span class="k">var</span> MEMBER = <span class="k">null</span>; <span class="c">// 게스트</span>
  <span class="k">{% endif %}</span>

  <span class="c">// 3) 로그인 후 현재 페이지 복귀 (신 고객 계정: /customer_authentication/login?return_to=)</span>
  <span class="k">function</span> <span class="fn">sauceLoginUrl</span>() {
    <span class="k">var</span> returnTo = <span class="k">window</span>.location.pathname + <span class="k">window</span>.location.search;
    <span class="k">return</span> <span class="s">&#x27;/customer_authentication/login?return_to=&#x27;</span> + <span class="fn">encodeURIComponent</span>(returnTo);
  }

  <span class="c">// 4) 이 페이지의 다른 섹션/헤더/푸터 숨김(플레이어만)</span>
  <span class="k">function</span> <span class="fn">declutterPage</span>() {
    <span class="k">var</span> node = <span class="k">document</span>.<span class="fn">getElementById</span>(<span class="s">&#x27;sauce_live&#x27;</span>); <span class="k">if</span> (!node) <span class="k">return</span>;
    <span class="k">var</span> section = node.<span class="fn">closest</span>(<span class="s">&#x27;.shopify-section&#x27;</span>) || node.parentElement;
    <span class="k">if</span> (section &amp;&amp; section.parentElement) {
      Array.prototype.forEach.<span class="fn">call</span>(section.parentElement.children, <span class="k">function</span> (ch) {
        <span class="k">if</span> (ch !== section &amp;&amp; ch.classList &amp;&amp; ch.classList.<span class="fn">contains</span>(<span class="s">&#x27;shopify-section&#x27;</span>)) ch.style.display = <span class="s">&#x27;none&#x27;</span>;
      });
    }
    Array.prototype.forEach.<span class="fn">call</span>(
      <span class="k">document</span>.<span class="fn">querySelectorAll</span>(<span class="s">&#x27;.shopify-section-group-header-group, .shopify-section-group-footer-group&#x27;</span>),
      <span class="k">function</span> (el) { el.style.display = <span class="s">&#x27;none&#x27;</span>; }
    );
    <span class="k">var</span> h = <span class="k">document</span>.<span class="fn">querySelector</span>(<span class="s">&#x27;header&#x27;</span>); <span class="k">if</span> (h) h.style.display = <span class="s">&#x27;none&#x27;</span>;
    <span class="k">var</span> f = <span class="k">document</span>.<span class="fn">querySelector</span>(<span class="s">&#x27;footer&#x27;</span>); <span class="k">if</span> (f) f.style.display = <span class="s">&#x27;none&#x27;</span>;
  }

  <span class="c">// 5) 초기화/실행</span>
  <span class="k">function</span> <span class="fn">startPlayer</span>() {
    <span class="k">if</span> (!BROADCAST_ID) <span class="k">return</span>;
    <span class="fn">declutterPage</span>();
    <span class="k">if</span> (<span class="k">window</span>.SauceLiveLib &amp;&amp; <span class="k">window</span>.SauceLiveLib.setInit) {
      <span class="k">var</span> c = <span class="k">document</span>.<span class="fn">getElementById</span>(<span class="s">&#x27;sauce_live&#x27;</span>);
      <span class="k">if</span> (c) { c.style.display = <span class="s">&#x27;block&#x27;</span>;
        <span class="k">document</span>.documentElement.style.overflow = <span class="s">&#x27;hidden&#x27;</span>; <span class="k">document</span>.body.style.overflow = <span class="s">&#x27;hidden&#x27;</span>; }
      <span class="k">window</span>.SauceLiveLib.<span class="fn">setInit</span>({ broadcastId: BROADCAST_ID });
      <span class="k">if</span> (MEMBER) <span class="k">window</span>.SauceLiveLib.<span class="fn">setMemberObject</span>(MEMBER); <span class="c">// 간편인증(로그인 사용자만)</span>
      <span class="k">else</span> <span class="k">window</span>.SauceLiveLib.<span class="fn">setMemberToken</span>(<span class="s">&#x27;guest&#x27;</span>); <span class="c">// 로그아웃 상태 — 저장된 회원 토큰 폐기</span>
      <span class="k">window</span>.SauceLiveLib.<span class="fn">load</span>();
    } <span class="k">else</span> { <span class="fn">setTimeout</span>(startPlayer, <span class="v">100</span>); }
  }
  <span class="fn">startPlayer</span>();

  <span class="c">// 6) 브릿지 이벤트 — 스토어에 맞게 아래 2개 경로 수정</span>
  <span class="k">var</span> ENTRY_URL   = <span class="s">&#x27;/pages/라이브-쇼핑-데모&#x27;</span>;
  <span class="k">var</span> PRODUCT_URL = <span class="s">&#x27;/products/&lt;상품-handle&gt;&#x27;</span>;
  <span class="k">function</span> <span class="fn">sameStore</span>(u){ <span class="k">if</span>(!u) <span class="k">return</span> <span class="k">false</span>; <span class="k">if</span>(u.<span class="fn">charAt</span>(<span class="v">0</span>)===<span class="s">&#x27;/&#x27;</span>) <span class="k">return</span> <span class="k">true</span>;
    <span class="k">try</span> { <span class="k">return</span> <span class="k">new</span> <span class="fn">URL</span>(u, location.origin).host === location.host; } <span class="k">catch</span>(e){ <span class="k">return</span> <span class="k">false</span>; } }

  <span class="k">window</span>.<span class="fn">addEventListener</span>(<span class="s">&#x27;message&#x27;</span>, <span class="k">function</span> (e) {
    <span class="k">if</span> (<span class="k">typeof</span> e.data !== <span class="s">&#x27;string&#x27;</span>) <span class="k">return</span>;
    <span class="k">var</span> msg; <span class="k">try</span> { msg = JSON.<span class="fn">parse</span>(e.data); } <span class="k">catch</span>(err){ <span class="k">return</span>; }
    <span class="k">if</span> (!msg || !msg.key) <span class="k">return</span>;
    <span class="k">var</span> p = msg.params || {};
    switch (msg.key) {
      case <span class="s">&#x27;sauceflexMoveLogin&#x27;</span>:   <span class="k">window</span>.location.href = <span class="fn">sauceLoginUrl</span>(); break;
      case <span class="s">&#x27;sauceflexMoveProduct&#x27;</span>: <span class="k">window</span>.location.href = <span class="fn">sameStore</span>(p.linkUrl) ? p.linkUrl : PRODUCT_URL; break;
      case <span class="s">&#x27;sauceflexOnShare&#x27;</span>:
        <span class="k">var</span> u = p.shortUrl || p.linkUrl || <span class="k">window</span>.location.href;
        <span class="k">if</span> (navigator.share) navigator.<span class="fn">share</span>({ title: p.broadcastName || <span class="k">document</span>.title, url: u }).<span class="k">catch</span>(<span class="k">function</span>(){});
        <span class="k">else</span> <span class="k">if</span> (navigator.clipboard) navigator.clipboard.<span class="fn">writeText</span>(u).<span class="fn">then</span>(<span class="k">function</span>(){ <span class="fn">alert</span>(<span class="s">&#x27;공유 링크 복사됨: &#x27;</span>+u); }, <span class="k">function</span>(){ <span class="k">window</span>.<span class="fn">prompt</span>(<span class="s">&#x27;공유 링크&#x27;</span>, u); });
        <span class="k">else</span> <span class="k">window</span>.<span class="fn">prompt</span>(<span class="s">&#x27;공유 링크&#x27;</span>, u);
        break;
      case <span class="s">&#x27;sauceflexMoveExit&#x27;</span>:
        <span class="k">if</span> (<span class="k">document</span>.referrer &amp;&amp; <span class="k">document</span>.referrer.<span class="fn">indexOf</span>(location.host) <span class="t">&gt;</span> -<span class="v">1</span>) history.<span class="fn">back</span>();
        <span class="k">else</span> <span class="k">window</span>.location.href = ENTRY_URL; break;
    }
  });
})();
<span class="t">&lt;/script</span><span class="t">&gt;</span></pre>
</div>
  <div class="note-green" style="margin-top:10px;">✅ <span>포함 기능: 플레이어 실행 · 간편인증(로그인 주입) · 로그인 복귀 URL · 브릿지 이벤트(상품/공유/나가기) · 프로필용 쿠키 저장 · 전체화면 표시.</span></div>
</div>


<hr class="divider">

<div class="section" id="layout">
  <div class="section-title">레이아웃(1단/3단·전체화면)</div>
  <p class="section-sub">플레이어는 <strong>컨테이너의 가로:세로 비율</strong>로 1단/3단을 선택합니다. 가로형(넓고 낮음)→3단(PC), 세로형(좁고 높음)→1단(모바일).</p>
  <div class="note-info">
    📘 <span><strong>권장 (A) 전체화면:</strong> <code>position:fixed; inset:0; width:100vw; height:100vh</code>(현재 코드 채택). 화면 비율=뷰포트 비율이라 기기에 맞춰 자동 선택되고, 헤더/푸터는 덮여서 가려집니다. — 가장 확실한 방법.</span>
  </div>
  <div class="note-info">
    📘 <span><strong>(B) 페이지 내 영역:</strong> 화면 폭(미디어쿼리)으로 박스 모양을 분리 — 넓은 화면은 가로형(3단), 좁은 화면은 세로형(최대폭 ~430px, 1단).</span>
  </div>
  <div class="note-warn">
    ⚠️ <span>플레이어는 <strong>로드 시점의 크기로 레이아웃을 계산</strong>합니다. 로드 후 컨테이너 크기를 JS로 바꾸면 화면이 깨집니다. 크기 변경은 <strong>CSS(로드 전 적용)</strong> 또는 <strong>새로고침</strong>으로 반영하세요. 내부 요소를 <code>position:absolute</code>로 강제하면 레이아웃이 어긋날 수 있어 <code>position:relative + width/height:100%</code>가 안전합니다.</span>
  </div>
</div>


<hr class="divider">

<div class="section" id="pitfalls">
  <div class="section-title">반드시 지켜야 할 함정</div>
  <div class="note-limit">❗ <span><strong>1. 페이지 본문 HTML에서는 Liquid가 실행되지 않습니다.</strong> <code>{{ customer }}</code> 같은 회원 정보를 쓰는 코드는 <strong>Custom Liquid 섹션 또는 테마 파일</strong>에 넣어야 합니다. 본문에 넣으면 <code>{{ ... }}</code>가 그대로 출력됩니다.</span></div>
  <div class="note-warn">⚠️ <span><strong>2. <code>memberId</code>·<code>nickName</code>은 반드시 String.</strong> <code>customer.id</code>는 숫자이므로 <code>| append: '' | json</code>으로 문자열화합니다. 숫자로 넘기면 간편인증이 실패(로그인 상태로 인식 안 됨)합니다 — 실제로 이 문제로 로그인 모달이 계속 뜬 사례가 있었습니다.</span></div>
  <div class="note-info">📘 <span><strong>3. 회원 구분은 <code>nickName</code>이 아니라 <code>memberId</code>로 합니다.</strong> 이메일 OTP 계정은 이름이 없어 닉네임이 겹칠 수 있으나, <code>memberId</code>(=customer.id)가 고유하므로 식별은 겹치지 않습니다. 이름 없는 회원만 <code>회원+ID뒤4자리</code>로 구분값을 줍니다.</span></div>
  <div class="note-info">📘 <span><strong>4. 로그인 복귀 URL은 신 고객 계정 기준</strong> <code>/customer_authentication/login?return_to=&lt;현재경로&gt;</code>. <code>routes.account_login_url</code> + <code>return_url</code> 방식은 신 계정에서 복귀가 안 되는 경우가 있습니다. ('Shop으로 로그인'은 return_to를 무시할 수 있음)</span></div>
  <div class="note-info">📘 <span><strong>5. 헤더/푸터 숨김</strong>은 <code>.shopify-section-group-header-group</code>·<code>.shopify-section-group-footer-group</code>·<code>header</code>·<code>footer</code>를 display:none 하되, 테마·렌더 타이밍에 따라 누락될 수 있어 <strong>전체화면 fixed 오버레이(§플레이어 코드)로 덮는 방식이 가장 확실</strong>합니다.</span></div>
  <div class="note-limit">❗ <span><strong>6. 중복 <code>#sauce_live</code> 금지.</strong> 플레이어 페이지 본문과 Custom Liquid 양쪽에 컨테이너가 있으면 충돌합니다. 본문은 비웁니다. (상품 페이지 프로필용 <code>#sauce_live</code>는 다른 페이지이므로 무관)</span></div>
</div>


<hr class="divider">

<div class="section" id="verify">
  <div class="section-title">검증 체크리스트</div>
  <ul class="step-list">
    <li class="step-item"><div class="step-num">✓</div><div class="step-body">지원 페이지 「라이브 보러가기」 → 플레이어 페이지 이동, 라이브 재생</div></li>
    <li class="step-item"><div class="step-num">✓</div><div class="step-body">(게스트) 채팅/쿠폰 등 로그인 필요 기능 → 로그인 페이지 이동(주소에 <code>return_to</code> 포함)</div></li>
    <li class="step-item"><div class="step-num">✓</div><div class="step-body">로그인 완료 후 플레이어 페이지 복귀 → 채팅 닉네임 표시 등 <strong>로그인 상태</strong> 확인</div></li>
    <li class="step-item"><div class="step-num">✓</div><div class="step-body">상품 클릭 → 상품 페이지 이동 + 우측 하단 <strong>프로필 플레이어</strong>로 이어보기</div></li>
    <li class="step-item"><div class="step-num">✓</div><div class="step-body">공유/나가기 동작</div></li>
    <li class="step-item"><div class="step-num">✓</div><div class="step-body">PC(넓게)·모바일(좁게) 각각 새로고침해 3단/1단이 짤림 없이 표시</div></li>
    <li class="step-item"><div class="step-num">✓</div><div class="step-body">라이브가 켜져 있어야 재생됨(종료 시 VOD/미표시)</div></li>
  </ul>
</div>


<hr class="divider">

<div class="section" id="production">
  <div class="section-title">운영 전환</div>
  <div class="note-warn">
    ⚠️ <span><strong>테스트 → 운영:</strong> 테스트에 사용한 <code>broadcastId</code>를 운영 라이브 값으로 교체합니다. (라이브러리는 기본 운영 환경으로 동작합니다.)</span>
  </div>
  <div class="note-info">
    📘 <span><strong>간편인증 → JWT 인증(권장):</strong> 쿠폰·리워드 등 실제 비용/보안이 걸리면 전환합니다. <code>setMemberObject()</code>를 <code>setMemberToken(JWT)</code>로 교체(나머지 코드 유지). 서버에서 RS256 개인키(PEM)로 서명한 JWT를 발급하고, PEM 키는 서버에서만 보관합니다. payload: <code>partnerId</code>·<code>memberId</code>·<code>nickName</code>·<code>memberType</code>.</span>
  </div>
  <div class="note-warn">
    ⚠️ <span><strong>보안:</strong> 간편인증은 클라이언트에서 <code>memberId</code>를 그대로 전달하므로 위·변조가 가능합니다. 민감 기능은 <a class="sl-link" href="/docs/saucelive-player-web-library-authentication">JWT 인증</a>을 사용하세요.</span>
  </div>
</div>


<a href="/docs/saucelive-player-web-platform-shopify-floating" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🪟 플로팅 플레이어</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>

</div>
</body>
</html>

`}</HTMLBlock>
