---
title: iframe 연동 가이드
excerpt: '소스라이브 플레이어를 `iframe`으로 직접 삽입할 때 발생할 수 있는 성능 저하, 브릿지 이벤트 통신 오류, 브라우저 정책 이슈를 방지하기 위한 주의사항입니다.'
icon: 🖼️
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
<title>iframe 연동 가이드 — 소스라이브 플레이어</title>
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

/* ── 페이지 메타 바 ──
   타이틀과 리드 문단은 ReadMe 네이티브(frontmatter title / excerpt)가 담당한다.
   여기엔 '시작하기 전에 판단할 정보'(소요 시간·사전 조건)만 둔다. */
.page-meta {
  display: flex; gap: 8px; flex-wrap: wrap;
  padding-bottom: 22px;
  border-bottom: 1px solid var(--border);
  margin-bottom: 30px;
}

/* ── 섹션 ── */
.section { margin-bottom: 48px; }
.section-title {
  font-size: 1.1rem; font-weight: 800;
  color: var(--text-dark); margin-bottom: 6px;
  display: flex; align-items: center; gap: 8px;
}
.section-title::before {
  content: ''; display: inline-block;
  width: 3px; height: 18px; background: var(--brand);
  border-radius: 2px; flex-shrink: 0;
}
.section-sub {
  font-size: .92rem; color: var(--text-mid);
  margin-bottom: 16px; line-height: 1.7; padding-left: 11px;
}
.subsection { margin-bottom: 28px; }
.subsection-title {
  font-size: .95rem; font-weight: 800;
  color: var(--text-dark); margin-bottom: 6px;
  padding-left: 11px;
  border-left: 2px solid var(--border);
}
.subsection-sub {
  font-size: .88rem; color: var(--text-mid);
  margin-bottom: 12px; line-height: 1.7; padding-left: 11px;
}

/* ── 코드 블록 ── */
.code-block {
  background: var(--code-bg); border-radius: 10px;
  overflow: hidden; margin-bottom: 12px;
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
  color: var(--text-light); background: rgba(255,255,255,.06);
  border: 1px solid rgba(255,255,255,.1); border-radius: 6px;
  padding: 3px 10px; cursor: pointer;
  transition: background .15s, color .15s; font-family: inherit;
}
.copy-btn:hover { background: rgba(255,255,255,.12); color: #fff; }
.copy-btn.copied { color: var(--green); border-color: var(--green); }
.sl-wrap pre{
  padding: 18px 20px; overflow-x: auto;
  font-family: 'SF Mono', 'Fira Code', 'Cascadia Code', monospace;
  font-size: .84rem; line-height: 1.75; color: var(--code-text);
}
.c  { color: var(--code-comment); font-style: italic; }
.s  { color: var(--code-string); }
.k  { color: var(--code-key); }
.v  { color: var(--code-val); }
.fn { color: #fde68a; }
.t  { color: #f0abfc; }
.p  { color: #94a3b8; }

/* ── 구조 비교 ── */
.structure-compare {
  display: grid; grid-template-columns: 1fr 1fr; gap: 12px;
  margin-bottom: 12px;
}
.struct-card {
  border-radius: 10px; overflow: hidden;
  border: 1.5px solid var(--border);
  display: flex; flex-direction: column;
}
.struct-body { flex: 1; }
.struct-card.good { border-color: var(--green); }
.struct-card.bad  { border-color: var(--red); }
.struct-header {
  padding: 9px 14px;
  font-size: .78rem; font-weight: 700;
  letter-spacing: .4px; text-transform: uppercase;
}
.struct-header.good { background: var(--green-light); color: var(--green); }
.struct-header.bad  { background: var(--red-light);   color: var(--red);   }
.struct-body {
  padding: 14px 16px;
  background: var(--code-bg);
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .82rem; line-height: 1.8; color: var(--code-text);
}
.struct-body .good-line  { color: var(--code-string); }
.struct-body .bad-line   { color: var(--code-val); }
.struct-body .dim-line   { color: var(--code-comment); }

/* ── URL 파라미터 박스 ── */
.table-scroll {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  margin-bottom: 12px;
}
.param-box {
  background: var(--bg);
  border: 1.5px solid var(--border);
  border-radius: 10px;
  overflow: hidden;
  min-width: 480px;
  margin-bottom: 0;
}
.param-box-row {
  display: flex; align-items: center; gap: 12px;
  padding: 12px 16px;
  border-bottom: 1px solid var(--border);
}
.param-box-row:last-child { border-bottom: none; }
.param-key {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .82rem; font-weight: 700; color: var(--brand);
  white-space: nowrap; min-width: 180px;
}
.param-val { font-size: .85rem; color: var(--text-mid); }

/* ── 체크리스트 ── */
.checklist {
  border: 1.5px solid var(--green);
  border-radius: 12px;
  overflow: hidden;
  margin-bottom: 16px;
}
.checklist-header {
  padding: 12px 18px;
  background: var(--green-light);
  font-size: .85rem; font-weight: 800; color: var(--green);
  border-bottom: 1px solid rgba(16,185,129,.15);
}
.checklist-body { background: var(--surface); }
.checklist-item {
  display: flex; align-items: flex-start; gap: 12px;
  padding: 12px 18px;
  border-bottom: 1px solid var(--border);
}
.checklist-item:last-child { border-bottom: none; }
.checklist-box {
  flex-shrink: 0;
  width: 20px; height: 20px;
  border: 2px solid var(--border);
  border-radius: 4px;
  margin-top: 1px;
  display: flex; align-items: center; justify-content: center;
  cursor: pointer;
  transition: background .15s, border-color .15s;
}
.checklist-box:hover { border-color: var(--green); }
.ci-text {
  font-size: .88rem; color: var(--text-mid); line-height: 1.6;
}
.ci-text strong { color: var(--text-dark); }
.ci-text code { font-size: .82em; }

/* ── 콜아웃 ── */
.note {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--amber-light); border: 1px solid rgba(245,158,11,.2);
  font-size: .88rem; color: var(--text-mid);
  margin-bottom: 12px; line-height: 1.65;
}
.note strong { color: var(--text-dark); }
.note-warn,.note-limit {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--red-light); border: 1px solid rgba(239,68,68,.15);
  font-size: .88rem; color: var(--text-mid);
  margin-bottom: 12px; line-height: 1.65;
}
.note-warn strong,.note-limit strong { color: var(--red); }
.note-limit { border-left: 3px solid var(--red); }
.note-info {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--dev-light); border: 1px solid rgba(99,102,241,.18);
  font-size: .88rem; color: var(--text-mid);
  margin-bottom: 12px; line-height: 1.65;
}
.note-info strong { color: var(--dev); }

/* ── nav-next ── */
.nav-next {
  display: flex; align-items: center; justify-content: space-between; gap: 16px;
  padding: 16px 20px; border: 1.5px solid var(--border); border-radius: 10px;
  background: var(--surface); margin-top: 48px;
  cursor: pointer; transition: border-color .18s, box-shadow .18s;
}
.nav-next:hover { border-color: var(--brand); box-shadow: 0 4px 18px rgba(0,0,0,.07); }
.nav-next-label {
  font-size: .82rem; font-weight: 700; letter-spacing: .5px;
  text-transform: uppercase; color: var(--text-light); margin-bottom: 4px;
}
.nav-next-title { font-size: 1rem; font-weight: 800; color: var(--text-dark); }
.nav-next-arrow { font-size: 20px; color: var(--brand); }

.divider { height: 1px; background: var(--border); margin: 36px 0; }

/* ── 인트로 메타 ── */
.meta-chip {
  display: inline-flex; align-items: center; gap: 5px;
  font-size: .78rem; font-weight: 600;
  color: var(--text-mid); background: var(--bg);
  border: 1px solid var(--border); border-radius: 20px;
  padding: 3px 10px;
}

/* ── 제약사항 카드 ── */
.limit-list { display: flex; flex-direction: column; gap: 10px; margin-bottom: 12px; }
.limit-card {
  display: flex; gap: 14px; align-items: flex-start;
  padding: 14px 16px; border-radius: 10px;
  border: 1.5px solid var(--border); background: var(--surface);
}
.limit-icon {
  flex-shrink: 0; font-size: 1.1rem; margin-top: 1px;
}
.limit-title {
  font-size: .9rem; font-weight: 800; color: var(--text-dark); margin-bottom: 3px;
}
.limit-title .limit-tag {
  display: inline-block; font-size: .72rem; font-weight: 700;
  padding: 1px 7px; border-radius: 10px; margin-left: 6px; vertical-align: middle;
  background: var(--amber-light); color: var(--amber);
}
.limit-desc {
  font-size: .85rem; color: var(--text-mid); line-height: 1.65;
}
.limit-desc code { word-break: break-all; overflow-wrap: break-word; }


@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
  .structure-compare { grid-template-columns: 1fr; }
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
    <span class="meta-chip">⏱ 15~30분</span>
    <span class="meta-chip">📋 사전 조건: 플레이어 URL 확보</span>
  </div>


<div class="note-limit">
  ❗ <span><strong>신규 연동을 시작한다면 이 페이지는 적합하지 않습니다.</strong><br>
  소스라이브는 <a class="sl-link" href="/docs/saucelive-player-web-library-installation">라이브러리 연동</a>(소스라이브 플레이어 웹 SDK 설치) 또는 <a class="sl-link" href="/docs/saucelive-player-web-url">URL 연동</a>을 권장합니다. 이 가이드는 기존에 iframe 방식으로 구현된 환경에서 주의사항과 제약을 안내하는 참고 문서입니다.</span>
</div>

<!-- 1. 기본 삽입 -->
<div class="section">
  <div class="section-title">기본 iframe 삽입</div>
  <p class="section-sub">브라우저 정책에 의해 자동 재생·전체 화면 등의 기능이 제한되지 않도록 <code>allow</code> 속성을 반드시 포함하세요.</p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">HTML</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre><span class="t">&lt;iframe</span>
  <span class="k">id</span><span class="p">=</span><span class="s">"sauce-player"</span>
  <span class="k">src</span><span class="p">=</span><span class="s">"https://player.sauceflex.com/broadcast/<span class="v">{라이브_ID}</span>"</span>
  <span class="k">width</span><span class="p">=</span><span class="s">"100%"</span>
  <span class="k">height</span><span class="p">=</span><span class="s">"100%"</span>
  <span class="k">allow</span><span class="p">=</span><span class="s">"autoplay; fullscreen; picture-in-picture"</span>
  <span class="k">title</span><span class="p">=</span><span class="s">"Saucelive Player"</span>
<span class="t">&gt;&lt;/iframe&gt;</span></pre>
  </div>

  <div class="note">
    📌 <span><code>allow</code> 속성에 <strong>autoplay; fullscreen; picture-in-picture</strong>를 포함하지 않으면 자동 재생이 차단되거나 전체 화면 전환이 동작하지 않을 수 있습니다.</span>
  </div>
</div>

<div class="divider"></div>

<!-- 2. 성능 최적화 -->
<div class="section">
  <div class="section-title">성능 최적화 및 로딩 지연 방지</div>
  <p class="section-sub">진입 시 빈 화면·로딩 지연을 줄이는 세 가지 권장 사항입니다.</p>

  <!-- 2-1. 중첩 iframe -->
  <div class="subsection">
    <div class="subsection-title">중첩 iframe 사용 금지</div>
    <p class="subsection-sub">소스라이브 플레이어는 반드시 <strong>최상위 window 기준 자식 Depth 1</strong> 위치에서 직접 호출해야 합니다. 다른 iframe 내부에서 플레이어를 다시 삽입하는 중첩 구조는 지원하지 않습니다.</p>

    <div class="structure-compare">
      <div class="struct-card good">
        <div class="struct-header good">✅ 권장 구조</div>
        <div class="struct-body">
          <span class="good-line">Customer Page</span><br>
          <span class="good-line">&nbsp;└ iframe (Saucelive Player)</span>
        </div>
      </div>
      <div class="struct-card bad">
        <div class="struct-header bad">❌ 비권장 구조</div>
        <div class="struct-body">
          <span class="bad-line">Customer Page</span><br>
          <span class="bad-line">&nbsp;└ iframe</span><br>
          <span class="bad-line">&nbsp;&nbsp;&nbsp;&nbsp;└ iframe (Saucelive Player)</span>
        </div>
      </div>
    </div>

    <div class="note-limit">
      ❗ <span><strong>중첩 iframe 사용 시 발생할 수 있는 문제:</strong> 단계별 표시 지연으로 빈 화면 노출 시간이 길어지고, 상품 클릭·플레이어 닫기 등 주요 브릿지 이벤트가 누락되거나 예상과 다르게 동작할 수 있습니다.</span>
    </div>
  </div>

  <!-- 2-2. preconnect -->
  <div class="subsection">
    <div class="subsection-title">도메인 사전 연결 (preconnect)</div>
    <p class="subsection-sub">부모 페이지의 <code>&lt;head&gt;</code>에 아래 태그를 추가하면 브라우저가 소스라이브 서버와 미리 연결을 맺어 플레이어 로딩 속도를 단축할 수 있습니다.</p>

    <div class="code-block">
      <div class="code-header">
        <span class="code-lang">HTML</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="t">&lt;link</span> <span class="k">rel</span><span class="p">=</span><span class="s">"preconnect"</span> <span class="k">href</span><span class="p">=</span><span class="s">"https://player.sauceflex.com/"</span> <span class="t">/&gt;</span></pre>
    </div>

    <div class="note-warn">
      ⚠️ <span><code>preconnect</code> 대상은 실제 <code>iframe src</code>에 사용하는 플레이어 도메인과 동일해야 합니다.</span>
    </div>
  </div>

  <!-- 2-3. Short URL -->
  <div class="subsection">
    <div class="subsection-title">Short URL 사용 비권장</div>
    <p class="subsection-sub">단축 URL(<code>sflex.us</code> 등)은 내부적으로 301/302 리다이렉트가 발생하여 추가 대기 시간을 유발합니다. <code>iframe src</code>에는 리다이렉트가 없는 <strong>최종 목적지 Full URL</strong>을 직접 사용하세요.</p>

    <div class="table-scroll"><div class="param-box">
      <div class="param-box-row">
        <div class="param-key">❌ 비권장</div>
        <div class="param-val" style="font-family:'SF Mono','Fira Code',monospace;font-size:.83rem;color:var(--text-light);">https://sflex.us/<span style="color:var(--brand);">{단축코드}</span></div>
      </div>
      <div class="param-box-row">
        <div class="param-key">✅ 권장</div>
        <div class="param-val" style="font-family:'SF Mono','Fira Code',monospace;font-size:.83rem;color:var(--green);">https://player.sauceflex.com/broadcast/<span style="color:var(--brand);">{라이브_ID}</span></div>
      </div>
    </div></div>
  </div>
</div>

<div class="divider"></div>

<!-- 3. 브릿지 이벤트 통신 -->
<div class="section">
  <div class="section-title">양방향 통신 (브릿지 이벤트)</div>
  <p class="section-sub">플레이어의 닫기, 상품 클릭 등 이벤트를 부모 페이지에서 처리하려면 <code>message</code> 리스너를 등록해야 합니다.</p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">JavaScript</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre>window.<span class="fn">addEventListener</span>(<span class="s">'message'</span>, (event) => {
  <span class="k">try</span> {
    <span class="k">const</span> { key, params } = JSON.<span class="fn">parse</span>(event.data)

    <span class="k">switch</span> (key) {
      <span class="k">case</span> <span class="s">'sauceflexMoveExit'</span>:
        <span class="c">// 플레이어 닫기 처리</span>
        document.<span class="fn">getElementById</span>(<span class="s">'sauce-player'</span>).style.display = <span class="s">'none'</span>
        <span class="k">break</span>
      <span class="k">case</span> <span class="s">'sauceflexMoveProduct'</span>:
        <span class="c">// 상품 클릭 처리</span>
        <span class="k">if</span> (params.linkUrl) window.location.href = params.linkUrl
        <span class="k">break</span>
      <span class="c">// 추가 이벤트는 브릿지 이벤트 레퍼런스 참고</span>
    }
  } <span class="k">catch</span> (e) { <span class="c">/* 비형식 메시지 무시 */</span> }
})</pre>
  </div>

  <div class="note-info">
    📘 <span>부모 페이지가 받는 <code>key</code>와 <code>params</code>는 브릿지 이벤트 레퍼런스의 <a class="sl-link" href="/docs/saucelive-player-web-bridge-payload#sl-webview-names">앱 웹뷰 이름</a> 표에 있습니다.</span>
  </div>
</div>

<div class="divider"></div>

<!-- 4. UI 및 스크롤 -->
<div class="section">
  <div class="section-title">UI 및 스크롤 옵션</div>

  <div class="subsection">
    <div class="subsection-title">스크롤 잠금 해제 (unlockIframeScroll)</div>
    <p class="subsection-sub">플레이어는 기본적으로 내부 스크롤이 잠겨 있습니다. 부모 페이지 레이아웃에 따라 스크롤이 필요한 경우 아래 URL 파라미터를 추가하세요.</p>

    <div class="table-scroll"><div class="param-box">
      <div class="param-box-row">
        <div class="param-key">파라미터</div>
        <div class="param-val"><code>unlockIframeScroll=true</code></div>
      </div>
      <div class="param-box-row">
        <div class="param-key">적용 예시</div>
        <div class="param-val" style="font-family:'SF Mono','Fira Code',monospace;font-size:.82rem;color:var(--text-mid);">
          https://player.sauceflex.com/broadcast/<span style="color:var(--brand);">{라이브_ID}</span>?<span style="color:var(--green);font-weight:700;">unlockIframeScroll=true</span>
        </div>
      </div>
    </div></div>
  </div>
</div>

<div class="divider"></div>

<!-- 브라우저 제약사항 -->
<div class="section">
  <div class="section-title">브라우저 환경별 제약사항</div>
  <p class="section-sub">iframe 방식은 브라우저 보안 정책의 영향을 직접 받습니다.</p>

  <div class="limit-list">
    <div class="limit-card">
      <div class="limit-icon">🍪</div>
      <div class="limit-body">
        <div class="limit-title">서드파티 쿠키 차단 (ITP)<span class="limit-tag">iOS Safari</span></div>
        <div class="limit-desc">iOS Safari는 크로스 오리진 iframe 내 서드파티 쿠키를 기본으로 차단합니다. 플레이어가 쿠키 기반으로 로그인 세션·사용자 상태를 유지하는 경우, 해당 정보가 저장되지 않아 매 접속 시 인증이 초기화될 수 있습니다.</div>
      </div>
    </div>
    <div class="limit-card">
      <div class="limit-icon">💾</div>
      <div class="limit-body">
        <div class="limit-title">localStorage / sessionStorage 접근 불가<span class="limit-tag">크로스 오리진 전체</span></div>
        <div class="limit-desc">크로스 오리진 iframe 내에서는 부모 페이지의 <code>localStorage</code>·<code>sessionStorage</code>에 접근할 수 없습니다. 플레이어와 부모 페이지 간 상태 공유가 필요한 경우 <code>postMessage</code>를 통한 명시적 메시지 전달 방식으로 대체해야 합니다.</div>
      </div>
    </div>
    <div class="limit-card">
      <div class="limit-icon">🪟</div>
      <div class="limit-body">
        <div class="limit-title">팝업·새 창 차단<span class="limit-tag">Chrome · Safari</span></div>
        <div class="limit-desc">iframe 내에서 <code>window.open()</code>을 호출하면 브라우저 팝업 차단 정책에 의해 새 창이 열리지 않을 수 있습니다. 상품 상세 페이지 이동 등 새 창이 필요한 경우, 부모 페이지에서 브릿지 이벤트를 수신해 직접 처리하는 방식으로 구현해야 합니다.</div>
      </div>
    </div>
    <div class="limit-card">
      <div class="limit-icon">🤖</div>
      <div class="limit-body">
        <div class="limit-title">Android WebView 쿠키 미저장<span class="limit-tag">Android 앱 내 WebView</span></div>
        <div class="limit-desc">Android 앱 내 WebView에서 iframe을 사용할 경우, 기본 설정으로는 쿠키가 저장되지 않습니다. <code>CookieManager.setAcceptThirdPartyCookies(webView, true)</code>를 명시적으로 설정해야 쿠키가 정상 저장됩니다.</div>
      </div>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- 체크리스트 -->
<div class="section">
  <div class="section-title">연동 전 체크리스트</div>
  <p class="section-sub">iframe 연동 완료 후 아래 항목을 최종 점검하세요.</p>

  <div class="checklist">
    <div class="checklist-header">✅ iframe 연동 체크리스트</div>
    <div class="checklist-body">
      <div class="checklist-item">
        <div class="checklist-box" onclick="(function(b){var c=b.dataset.checked==='true';var ci=b.closest('.checklist-item').querySelector('.ci-text');if(c){b.dataset.checked='false';b.style.background='';b.style.borderColor='';b.textContent='';b.style.color='';ci.style.opacity=''}else{b.dataset.checked='true';b.style.background='var(--green)';b.style.borderColor='var(--green)';b.textContent='✓';b.style.color='#fff';ci.style.opacity='0.5'}})(this)"></div>
        <div class="ci-text"><strong>중첩 iframe 구조를 사용하지 않았나요?</strong><br>플레이어는 최상위 페이지에서 직접 삽입되어야 합니다.</div>
      </div>
      <div class="checklist-item">
        <div class="checklist-box" onclick="(function(b){var c=b.dataset.checked==='true';var ci=b.closest('.checklist-item').querySelector('.ci-text');if(c){b.dataset.checked='false';b.style.background='';b.style.borderColor='';b.textContent='';b.style.color='';ci.style.opacity=''}else{b.dataset.checked='true';b.style.background='var(--green)';b.style.borderColor='var(--green)';b.textContent='✓';b.style.color='#fff';ci.style.opacity='0.5'}})(this)"></div>
        <div class="ci-text"><strong>iframe src에 Full URL을 사용했나요?</strong><br>단축 URL(<code>sflex.us</code> 등) 대신 최종 목적지 URL을 사용하세요.</div>
      </div>
      <div class="checklist-item">
        <div class="checklist-box" onclick="(function(b){var c=b.dataset.checked==='true';var ci=b.closest('.checklist-item').querySelector('.ci-text');if(c){b.dataset.checked='false';b.style.background='';b.style.borderColor='';b.textContent='';b.style.color='';ci.style.opacity=''}else{b.dataset.checked='true';b.style.background='var(--green)';b.style.borderColor='var(--green)';b.textContent='✓';b.style.color='#fff';ci.style.opacity='0.5'}})(this)"></div>
        <div class="ci-text"><strong>iframe에 <code>allow</code> 속성을 포함했나요?</strong><br><code>autoplay; fullscreen; picture-in-picture</code>가 모두 포함되어야 합니다.</div>
      </div>
      <div class="checklist-item">
        <div class="checklist-box" onclick="(function(b){var c=b.dataset.checked==='true';var ci=b.closest('.checklist-item').querySelector('.ci-text');if(c){b.dataset.checked='false';b.style.background='';b.style.borderColor='';b.textContent='';b.style.color='';ci.style.opacity=''}else{b.dataset.checked='true';b.style.background='var(--green)';b.style.borderColor='var(--green)';b.textContent='✓';b.style.color='#fff';ci.style.opacity='0.5'}})(this)"></div>
        <div class="ci-text"><strong>부모 페이지에 브릿지 이벤트 리스너를 등록했나요?</strong><br><code>sauceflexMoveExit</code> 등 주요 이벤트를 처리하는 <code>message</code> 리스너가 필요합니다.</div>
      </div>
      <div class="checklist-item">
        <div class="checklist-box" onclick="(function(b){var c=b.dataset.checked==='true';var ci=b.closest('.checklist-item').querySelector('.ci-text');if(c){b.dataset.checked='false';b.style.background='';b.style.borderColor='';b.textContent='';b.style.color='';ci.style.opacity=''}else{b.dataset.checked='true';b.style.background='var(--green)';b.style.borderColor='var(--green)';b.textContent='✓';b.style.color='#fff';ci.style.opacity='0.5'}})(this)"></div>
        <div class="ci-text"><strong>스크롤이 필요한 경우 <code>unlockIframeScroll=true</code>를 적용했나요?</strong><br>기본값은 스크롤 잠금 상태입니다.</div>
      </div>
      <div class="checklist-item">
        <div class="checklist-box" onclick="(function(b){var c=b.dataset.checked==='true';var ci=b.closest('.checklist-item').querySelector('.ci-text');if(c){b.dataset.checked='false';b.style.background='';b.style.borderColor='';b.textContent='';b.style.color='';ci.style.opacity=''}else{b.dataset.checked='true';b.style.background='var(--green)';b.style.borderColor='var(--green)';b.textContent='✓';b.style.color='#fff';ci.style.opacity='0.5'}})(this)"></div>
        <div class="ci-text"><strong>성능 최적화를 위해 <code>preconnect</code>를 추가했나요?</strong><br>선택 사항이지만 플레이어 로딩 속도 향상에 효과적입니다.</div>
      </div>
    </div>
  </div>
</div>

<!-- 다음 단계 -->
<a href="/docs/saucelive-player-web-advanced-errors" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🚨 에러 가이드 — 오류 코드별 원인과 해결 방법</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
