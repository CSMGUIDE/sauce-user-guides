---
title: 플레이어 설치·회원 연동
excerpt: '메이크샵 스킨 편집기에 소스라이브 전용 HTML 파일을 추가하고, 서버 치환 태그로 메이크샵 회원을 자동 연동합니다. PC와 모바일 각각 동일한 과정으로 진행합니다.'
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
<title>메이크샵 플레이어 설치·회원 연동 — 소스라이브 플레이어</title>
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
<div class="meta-chip"><span>🛒</span> 메이크샵</div>
<div class="meta-chip"><span>📦</span> SauceLiveLib.js</div>
<div class="meta-chip"><span>🔑</span> platform: MAKESHOP</div>
</div>

<div class="section" id="install">
  <div class="section-title">플레이어 설치·회원 연동</div>
  <p class="section-sub">메이크샵 스킨 편집기에서 소스라이브 전용 페이지를 추가하고, 서버 치환 태그를 통해 메이크샵 회원 정보를 자동으로 플레이어에 전달합니다.</p>

  <div class="note-limit">
    ❗ <span><strong>이지팩 스킨은 지원되지 않습니다.</strong> 메이크샵 이지팩 스킨은 HTML 직접 편집이 불가합니다. 반드시 <strong>일반 스킨(직접제작 또는 기본 스킨)</strong>을 사용해야 합니다. 이지팩 스킨을 사용 중이라면 스킨 변경이 필요합니다.</span>
  </div>

  <div class="diff-box" style="margin-bottom: 20px;">
    <div class="diff-title">🔑 메이크샵 회원 연동 방식</div>
    <p>메이크샵은 서버 치환 태그를 사용합니다. <code>{$MEMBER_MID}</code>, <code>{$MEMBER_NAME}</code> 등의 태그를 HTML에 삽입하면 서버가 페이지를 내려보내기 전에 실제 회원 데이터로 자동 치환합니다. API 호출이 필요 없습니다.</p>
  </div>

  <!-- CSS-only 탭 -->
  <div class="tab-wrap">
    <input type="radio" name="install-tab" id="tab-pc" checked>
    <input type="radio" name="install-tab" id="tab-mob">
    <div class="tabs">
      <label class="tab-label is-active" for="tab-pc" onclick="(function(b){var t=b.parentElement,ls=t.querySelectorAll('.tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var pc=t.parentElement.querySelector('.panels');if(!pc)return;pc.querySelectorAll('.panel').forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">💻 PC 스킨</label>
      <label class="tab-label" for="tab-mob" onclick="(function(b){var t=b.parentElement,ls=t.querySelectorAll('.tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var pc=t.parentElement.querySelector('.panels');if(!pc)return;pc.querySelectorAll('.panel').forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">📱 모바일 스킨</label>
    </div>
    <div class="panels">

      <!-- PC 패널 -->
      <div class="panel" id="p-pc" style="display:block;">
        <ul class="step-list">
          <li class="step-item">
            <div class="step-num">1</div>
            <div class="step-body">
              <strong>메이크샵 관리자로 로그인합니다.</strong>
            </div>
          </li>
          <li class="step-item">
            <div class="step-num">2</div>
            <div class="step-body">
              <strong>현재 PC 스킨을 복사합니다.</strong>
              <p><strong>쇼핑몰 꾸미기</strong> &gt; <strong>PC 스킨 관리</strong>에서 현재 적용 중인 스킨을 선택 후 <strong>복사</strong>합니다. 복사본에서 작업해야 운영 중인 쇼핑몰에 영향을 주지 않습니다.</p>
            </div>
          </li>
          <li class="step-item">
            <div class="step-num">3</div>
            <div class="step-body">
              <strong>복사된 스킨의 HTML 편집 화면으로 이동합니다.</strong>
              <p>복사된 스킨의 <strong>편집</strong> 버튼을 클릭하면 스킨 편집기가 열립니다.</p>
            </div>
          </li>
          <li class="step-item">
            <div class="step-num">4</div>
            <div class="step-body">
              <strong>새 페이지 파일을 추가합니다.</strong>
              <p>편집기 왼쪽 파일 목록에서 <strong>파일 추가</strong>를 클릭 → 파일명 <code>saucelive-player.html</code> 입력 → <strong>저장</strong>.</p>
            </div>
          </li>
          <li class="step-item">
            <div class="step-num">5</div>
            <div class="step-body">
              <strong>아래 코드를 붙여넣고 저장합니다.</strong>
              <p>파일에 자동 생성된 기존 코드를 모두 삭제한 뒤, 아래 공통 코드를 그대로 붙여넣고 저장합니다.</p>
              <div class="note-green" style="margin-top:10px;">
                ✅ <span>적용 확인 URL: <code>쇼핑몰도메인/saucelive-player.html</code></span>
              </div>
            </div>
          </li>
          <li class="step-item">
            <div class="step-num">6</div>
            <div class="step-body">
              <strong>복사한 스킨을 대표 스킨으로 설정합니다.</strong>
              <p>PC 스킨 관리 화면으로 돌아가 복사한 스킨을 <strong>대표 스킨</strong>으로 설정하면 연동이 완료됩니다.</p>
            </div>
          </li>
        </ul>
      </div>

      <!-- 모바일 패널 -->
      <div class="panel" id="p-mob">
        <ul class="step-list">
          <li class="step-item">
            <div class="step-num">1</div>
            <div class="step-body">
              <strong>메이크샵 관리자로 로그인합니다.</strong>
            </div>
          </li>
          <li class="step-item">
            <div class="step-num">2</div>
            <div class="step-body">
              <strong>현재 모바일 스킨을 복사합니다.</strong>
              <p><strong>쇼핑몰 꾸미기</strong> &gt; <strong>모바일 스킨 관리</strong>에서 현재 적용 중인 스킨을 선택 후 <strong>복사</strong>합니다.</p>
            </div>
          </li>
          <li class="step-item">
            <div class="step-num">3</div>
            <div class="step-body">
              <strong>복사된 스킨의 HTML 편집 화면으로 이동합니다.</strong>
            </div>
          </li>
          <li class="step-item">
            <div class="step-num">4</div>
            <div class="step-body">
              <strong>새 페이지 파일을 추가합니다.</strong>
              <p>편집기 왼쪽 파일 목록에서 <strong>파일 추가</strong>를 클릭 → 파일명 <code>saucelive-player.html</code> 입력 → <strong>저장</strong>.</p>
            </div>
          </li>
          <li class="step-item">
            <div class="step-num">5</div>
            <div class="step-body">
              <strong>PC와 동일한 코드를 붙여넣고 저장합니다.</strong>
              <p><code>platform: 'MAKESHOP'</code>과 서버 치환 태그는 PC·모바일 공통으로 동일하게 사용합니다.</p>
              <div class="note-green" style="margin-top:10px;">
                ✅ <span>적용 확인 URL: <code>쇼핑몰도메인/saucelive-player.html</code></span>
              </div>
            </div>
          </li>
          <li class="step-item">
            <div class="step-num">6</div>
            <div class="step-body">
              <strong>복사한 스킨을 대표 스킨으로 설정합니다.</strong>
            </div>
          </li>
        </ul>
      </div>

    </div><!-- /panels -->
  </div><!-- /tab-wrap -->

  <!-- 공통 코드 -->
  <div class="sub-title" style="margin-top: 8px;">saucelive-player.html 전체 코드</div>
  <div class="note-info">
    📘 <span><code>partner_id</code>를 모비두에서 발급받은 <strong>파트너 ID</strong>로 교체하세요. 메이크샵 서버가 <code>{$MEMBER_MID}</code>, <code>{$MEMBER_NAME}</code>을 실제 회원 데이터로 자동 치환합니다. 로그인 하지 않은 상태에서는 빈 문자열로 치환됩니다.</span>
  </div>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">HTML — saucelive-player.html</span>
      <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
    </div>
    <pre><span class="t">&lt;!DOCTYPE html&gt;</span>
<span class="t">&lt;html</span> <span class="k">lang</span>=<span class="s">"ko"</span><span class="t">&gt;</span>
<span class="t">&lt;head&gt;</span>
  <span class="t">&lt;meta</span> <span class="k">charset</span>=<span class="s">"UTF-8"</span><span class="t">&gt;</span>
  <span class="t">&lt;meta</span> <span class="k">name</span>=<span class="s">"viewport"</span> <span class="k">content</span>=<span class="s">"width=device-width, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0, user-scalable=no"</span><span class="t">&gt;</span>
  <span class="t">&lt;script</span> <span class="k">src</span>=<span class="s">"https://player.sauceflex.com/static/js/SauceLiveLib.js"</span><span class="t">&gt;&lt;/script&gt;</span>
  <span class="t">&lt;title&gt;</span>소스라이브<span class="t">&lt;/title&gt;</span>
<span class="t">&lt;/head&gt;</span>
<span class="t">&lt;body&gt;</span>
  <span class="t">&lt;div</span> <span class="k">id</span>=<span class="s">"player"</span><span class="t">&gt;&lt;/div&gt;</span>
  <span class="t">&lt;script&gt;</span>
    <span class="c">/* ① 라이브 ID 자동 조회 — partnerId만 입력하면 최신 라이브를 가져옵니다 */</span>
    <span class="k">const</span> <span class="fn">getBroadcastId</span> = <span class="k">async</span> () =&gt; {
      <span class="k">const</span> partnerId = <span class="s">"partner_id"</span>; <span class="c">// ← 파트너 ID로 교체하세요</span>
      <span class="k">if</span> (!partnerId) { <span class="k">console</span>.<span class="fn">warn</span>(<span class="s">'파트너 ID가 설정되지 않았습니다.'</span>); <span class="k">return null</span>; }
      <span class="k">try</span> {
        <span class="k">const</span> res  = <span class="k">await</span> <span class="fn">fetch</span>(<span class="s">\`https://api.sauceflex.com/V1/front/broadcast?partnerId=${partnerId}\`</span>);
        <span class="k">const</span> data = <span class="k">await</span> res.<span class="fn">json</span>();
        <span class="k">return</span> data?.response?.items?.[<span class="v">0</span>]?.broadcastId ?? <span class="k">null</span>;
      } <span class="k">catch</span> (e) { <span class="k">console</span>.<span class="fn">error</span>(e); <span class="k">return null</span>; }
    }

    <span class="c">/* ② 메이크샵 회원 정보 — 서버 치환 태그로 자동 주입 */</span>
    <span class="c">// 서버가 페이지 응답 시 실제 값으로 치환합니다. 게스트 모드이면 빈 문자열.</span>
    <span class="hl"><span class="k">const</span> memberId   = <span class="s">"{$MEMBER_MID}"</span>;   <span class="c">// 회원 ID</span></span>
    <span class="hl"><span class="k">const</span> memberName = <span class="s">"{$MEMBER_NAME}"</span>;  <span class="c">// 회원명</span></span>

    <span class="c">/* ③ (선택) 브릿지 이벤트 커스터마이징 — 사용하려면 이 블록과 아래 ④의 setPlatformBridge 호출을 함께 주석 해제 */</span>
    <span class="c">// const config = {</span>
    <span class="c">//   sauceflexMoveBanner:   () =&gt; {},</span>
    <span class="c">//   sauceflexMoveProduct:  () =&gt; {},</span>
    <span class="c">//   sauceflexOnShare:      () =&gt; {},</span>
    <span class="c">//   sauceflexMoveReward:   () =&gt; {},</span>
    <span class="c">//   sauceflexMoveExit:     () =&gt; {},</span>
    <span class="c">//   sauceflexMoveLogin:    () =&gt; {},</span>
    <span class="c">// };</span>

    <span class="c">/* ④ 메인 실행 */</span>
    window.<span class="fn">addEventListener</span>(<span class="s">'DOMContentLoaded'</span>, <span class="k">async</span> () =&gt; {
      <span class="k">const</span> url = <span class="k">new</span> <span class="fn">URL</span>(location.href);

      <span class="c">// 라이브 ID: URL 파라미터 우선, 없으면 API 자동 조회</span>
      <span class="k">const</span> broadcastId = url.searchParams.<span class="fn">get</span>(<span class="s">'broadcastId'</span>) ?? <span class="k">await</span> <span class="fn">getBroadcastId</span>();
      <span class="k">if</span> (!broadcastId) { <span class="k">console</span>.<span class="fn">warn</span>(<span class="s">'broadcastId를 찾을 수 없습니다.'</span>); <span class="k">return</span>; }

      <span class="c">// 플레이어 초기화</span>
      <span class="hl">window.SauceLiveLib.<span class="fn">setInit</span>({ broadcastId, id: <span class="s">'player'</span>, platform: <span class="s">'MAKESHOP'</span> });</span>

      <span class="c">// 회원 연동 (로그인 상태)</span>
      <span class="k">if</span> (memberId) window.SauceLiveLib.<span class="fn">setMemberObject</span>({ nickName: memberName || memberId, memberId });

      <span class="c">// 게스트 모드 처리</span>
      <span class="k">if</span> (!memberId) window.SauceLiveLib.<span class="fn">setMemberToken</span>(<span class="s">'guest'</span>);

      <span class="c">// if (config) window.SauceLiveLib.setPlatformBridge(config); // 브릿지 이벤트 커스텀</span>

      window.SauceLiveLib.<span class="fn">load</span>();
    });
  <span class="t">&lt;/script&gt;</span>
<span class="t">&lt;/body&gt;</span>
<span class="t">&lt;/html&gt;</span></pre>
  </div>

  <div class="note-info">
    📘 <span><strong>라이브 ID를 직접 지정하는 경우:</strong> 소스 어드민에서 라이브를 편성하고 발급된 라이브 ID를 URL에 추가합니다.<br>
    예) <code>쇼핑몰도메인/saucelive-player.html?broadcastId=라이브ID</code></span>
  </div>

  <div class="note-green">
    ✅ <span><strong>연동 완료 후:</strong> 소스라이브 플레이어가 정상 노출되면 설치가 완료된 것입니다. 이후 <strong>라이브 편성하기</strong>로 라이브를 편성하고, 운영은 <strong>라이브콘솔</strong>에서 진행합니다.</span>
  </div>
</div>

<hr class="divider">

<!-- ──────────────────────────────────────── -->
<!-- ③ 플로팅 플레이어 -->
<!-- ──────────────────────────────────────── -->

<a href="/docs/saucelive-player-web-platform-makeshop-floating" class="nav-next">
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
