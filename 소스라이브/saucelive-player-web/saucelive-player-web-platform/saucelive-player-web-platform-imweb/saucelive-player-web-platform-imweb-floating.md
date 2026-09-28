---
title: 플로팅 플레이어
excerpt: '특정 페이지에서 작은 창으로 따라다니는 플로팅 플레이어를 아임웹에 구현합니다.'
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
<title>아임웹 플로팅 플레이어 — 소스라이브 플레이어</title>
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
.diff-box ul {
  margin: 8px 0 0 16px;
  font-size: .875rem; color: var(--text-mid); line-height: 1.75;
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

/* ── 완료 배너 ── */
.complete-banner {
  text-align: center;
  padding: 28px 20px;
  background: var(--green-light);
  border: 1.5px solid rgba(16,185,129,.25);
  border-radius: 12px;
  margin-top: 48px;
}
.complete-banner .cb-icon { font-size: 2rem; margin-bottom: 8px; }
.complete-banner .cb-title {
  font-size: 1.1rem; font-weight: 800;
  color: var(--text-dark); margin-bottom: 6px;
}
.complete-banner .cb-desc {
  font-size: .9rem; color: var(--text-mid); line-height: 1.65;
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
<div class="meta-chip"><span>🛒</span> 아임웹</div>
<div class="meta-chip"><span>📦</span> SauceLiveLib.js</div>
<div class="meta-chip"><span>🔑</span> platform: IMWEB</div>
</div>

<div class="section" id="floating">
  <div class="section-title">플로팅 플레이어</div>
  <p class="section-sub">아임웹에서는 <strong>SEO Header Code</strong>에 스크립트를 한 번 삽입하면 사이트 전체 페이지에 플로팅이 적용됩니다. URL에 라이브 ID를 붙이면 어느 페이지에서든 플레이어가 작은 창으로 자동 노출됩니다.</p>

  <div class="note-info">
    📘 <span><strong>아임웹 플로팅의 특징:</strong> 다른 웹빌더(개별 레이아웃 파일 수정)와 달리 아임웹은 SEO Header Code를 통해 <strong>사이트 전체 페이지</strong>에 일괄 적용합니다. 한 번 설정하면 모든 페이지에서 플로팅이 동작합니다.</span>
  </div>

  <ul class="step-list" style="margin-top: 16px;">
    <li class="step-item">
      <div class="step-num">1</div>
      <div class="step-body">
        <strong>아임웹 관리자 &gt; 사이트 설정 &gt; SEO / 스크립트로 이동합니다.</strong>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">2</div>
      <div class="step-body">
        <strong>Header Code 영역에 아래 플로팅 스크립트를 추가합니다.</strong>
        <p>기존 코드가 있다면 그 아래에 추가합니다.</p>
      </div>
    </li>
    <li class="step-item">
      <div class="step-num">3</div>
      <div class="step-body">
        <strong>저장 후 사이트 임의 페이지 URL에 라이브 ID를 추가해 플로팅이 노출되면 완료입니다.</strong>
        <p>예) <code>사이트주소/임의페이지?broadcastId=라이브ID</code></p>
      </div>
    </li>
  </ul>

  <div class="sub-title" style="margin-top:8px;">SEO Header Code에 삽입할 플로팅 스크립트</div>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">HTML — SEO Header Code 삽입 스크립트</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre><span class="t">&lt;script</span> <span class="k">type</span>=<span class="s">"text/javascript"</span> <span class="k">defer</span> <span class="k">id</span>=<span class="s">"sauce-live-lib"</span>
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

  <span class="c">// 플로팅 확대 버튼: 소스라이브 플레이어 페이지로 이동</span>
  <span class="k">window</span>.<span class="fn">sauceflexFloatingModeFullscreen</span> = () =&gt; {
    <span class="k">const</span> broadcastId = <span class="k">new</span> <span class="fn">URL</span>(location.href).searchParams.<span class="fn">get</span>(<span class="s">'broadcastId'</span>)
      || <span class="fn">getSauceCookie</span>(<span class="s">'saucelive_id'</span>);
    window.location.href = <span class="s">'/소스라이브페이지?broadcastId='</span> + broadcastId;
    <span class="c">// ↑ 아임웹 소스라이브 페이지 경로로 변경하세요</span>
  }

  <span class="c">// 플로팅 닫기 버튼</span>
  <span class="k">window</span>.<span class="fn">sauceflexFloatingModeExit</span> = () =&gt; {
    <span class="fn">setSauceCookie</span>(<span class="s">'saucelive_id'</span>, <span class="s">''</span>, -<span class="v">10</span>);
    document.<span class="fn">getElementById</span>(<span class="s">'sauce_live'</span>)?.<span class="fn">remove</span>();
  }

  <span class="c">// 플로팅 초기화</span>
  <span class="k">const</span> <span class="fn">initFloating</span> = (broadcastId) =&gt; {
    <span class="k">if</span> (!broadcastId || broadcastId === <span class="s">'undefined'</span>) <span class="k">return</span>;
    <span class="c">// 마운트 영역이 없으면 동적으로 생성</span>
    <span class="k">if</span> (!document.<span class="fn">getElementById</span>(<span class="s">'sauce_live'</span>)) {
      <span class="k">const</span> el = document.<span class="fn">createElement</span>(<span class="s">'div'</span>);
      el.id = <span class="s">'sauce_live'</span>;
      document.body.<span class="fn">prepend</span>(el);
    }
    <span class="fn">setSauceCookie</span>(<span class="s">'saucelive_id'</span>, broadcastId, <span class="v">3600</span>);
    window.SauceLiveLib.<span class="fn">setInit</span>({ broadcastId, id: <span class="s">'sauce_live'</span> });
    window.SauceLiveLib.<span class="fn">setFloatingType</span>({ type: <span class="s">'basic'</span> });
    window.SauceLiveLib.<span class="fn">load</span>();
  };

  document.<span class="fn">getElementById</span>(<span class="s">'sauce-live-lib'</span>).onload = () =&gt; {
    <span class="k">const</span> broadcastId = <span class="k">new</span> <span class="fn">URL</span>(location.href).searchParams.<span class="fn">get</span>(<span class="s">'broadcastId'</span>)
      || <span class="fn">getSauceCookie</span>(<span class="s">'saucelive_id'</span>);
    <span class="fn">initFloating</span>(broadcastId);
  };
<span class="t">&lt;/script&gt;</span></pre>
  </div>

  <div class="note-warn">
    ⚠️ <span><code>sauceflexFloatingModeFullscreen</code> 함수 안의 <code>/소스라이브페이지</code>를 실제 아임웹 소스라이브 플레이어 페이지 경로로 변경하세요.</span>
  </div>
</div>

<hr class="divider">

<!-- ──────────────────────────────────────── -->
<!-- ④ 상품 연동 -->
<!-- ──────────────────────────────────────── -->

<a href="/docs/saucelive-player-web-platform-imweb-product" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">📦 상품 연동</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>

</div>
</body>
</html>

`}</HTMLBlock>
