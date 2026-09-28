---
title: URL 연동
excerpt: '스크립트 설치 없이 어드민에서 발급된 라이브 URL 하나로 플레이어를 실행하는 연동 방식입니다. 개발 리소스가 제한적이거나 외부 채널 공유·빠른 검증이 목적인 경우 가장 빠르게 시작할 수 있습니다.'
icon: 🔗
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
<title>URL 연동 가이드 — 소스라이브 플레이어</title>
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
  margin-bottom: 16px; line-height: 1.7;
  padding-left: 11px;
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
  border-radius: 6px;
  padding: 3px 10px;
  cursor: pointer;
  transition: background .15s, color .15s;
  font-family: inherit;
}
.copy-btn:hover { background: rgba(255,255,255,.12); color: #fff; }
.copy-btn.copied { color: var(--green); border-color: var(--green); }
.sl-wrap pre{
  padding: 18px 20px;
  overflow-x: auto;
  font-family: 'SF Mono', 'Fira Code', 'Cascadia Code', monospace;
  font-size: .84rem;
  line-height: 1.75;
  color: var(--code-text);
}
.c  { color: var(--code-comment); font-style: italic; }
.s  { color: var(--code-string); }
.k  { color: var(--code-key); }
.v  { color: var(--code-val); }
.t  { color: #f0abfc; }
.p  { color: #94a3b8; }
.fn { color: #fde68a; }

/* ── 선택 기준 카드 ── */
.when-to-use {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-bottom: 20px;
}
.when-card {
  border: 1.5px solid var(--border);
  border-radius: 10px;
  padding: 16px 18px;
  background: var(--surface);
  display: flex; gap: 12px; align-items: flex-start;
}
.when-card.good { border-color: var(--green); background: var(--green-light); }
.when-icon {
  font-size: 18px; flex-shrink: 0; margin-top: 1px;
}
.when-title {
  font-size: .88rem; font-weight: 700; color: var(--text-dark);
  margin-bottom: 3px;
}
.when-card.good .when-title { color: #0d9e72; }
.when-desc {
  font-size: .82rem; color: var(--text-mid); line-height: 1.6;
}

/* ── 비교 테이블 ── */
.compare-table {
  width: 100%;
  border-collapse: collapse;
  margin-bottom: 16px;
  font-size: .87rem;
}
.compare-table th {
  padding: 10px 14px;
  font-size: .78rem; font-weight: 700; letter-spacing: .4px;
  text-transform: uppercase;
  color: var(--text-light);
  background: var(--bg);
  border-bottom: 1.5px solid var(--border);
  text-align: left;
}
.compare-table th.col-url { color: var(--brand); min-width: 140px; }
.compare-table th.col-lib { color: var(--dev); min-width: 140px; }
.compare-table td:first-child { min-width: 100px; }
.compare-table td {
  padding: 11px 14px;
  border-bottom: 1px solid var(--border);
  vertical-align: middle;
  color: var(--text-mid);
  line-height: 1.55;
}
.compare-table td:first-child {
  font-weight: 600; color: var(--text-dark);
  background: var(--bg);
  white-space: nowrap;
}
.compare-table tr:last-child td { border-bottom: none; }
.badge-good {
  display: inline-flex; align-items: center; gap: 4px;
  font-size: .78rem; font-weight: 700;
  color: var(--green);
  background: var(--green-light);
  border: 1px solid rgba(16,185,129,.2);
  border-radius: 20px;
  padding: 2px 9px;
}
.badge-limit {
  display: inline-flex; align-items: center; gap: 4px;
  font-size: .78rem; font-weight: 700;
  color: var(--text-light);
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 20px;
  padding: 2px 9px;
}
.badge-warn {
  display: inline-flex; align-items: center; gap: 4px;
  font-size: .78rem; font-weight: 700;
  color: var(--amber);
  background: var(--amber-light);
  border: 1px solid rgba(245,158,11,.2);
  border-radius: 20px;
  padding: 2px 9px;
}

/* ── URL 변환 시각화 ── */
.url-transform {
  background: var(--bg);
  border: 1.5px solid var(--border);
  border-radius: 12px;
  overflow: hidden;
  margin-bottom: 16px;
}
.url-row {
  display: flex; align-items: center; gap: 0;
  padding: 14px 20px;
}
.url-row + .url-row {
  border-top: 1px solid var(--border);
  background: var(--surface);
}
.url-label {
  flex-shrink: 0;
  width: 80px;
  font-size: .78rem; font-weight: 700; letter-spacing: .4px;
  text-transform: uppercase;
  color: var(--text-light);
}
.url-value {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .84rem;
  color: var(--text-dark);
  line-height: 1.5;
}
.url-value .highlight { color: var(--brand); font-weight: 700; }
.url-arrow-row {
  display: flex; justify-content: center; align-items: center;
  padding: 8px 0;
  font-size: 18px; color: var(--text-light);
  background: var(--bg);
}

/* ── 시나리오 탭 ── */
.scenario-tabs input[type=radio] { display: none; }
.scenario-tabs { margin-bottom: 16px; }
.tab-labels {
  display: flex; gap: 2px;
  border-bottom: 2px solid var(--border);
  margin-bottom: 20px;
}
.tab-label {
  padding: 9px 18px;
  font-size: .88rem; font-weight: 700;
  color: var(--text-light);
  cursor: pointer;
  border-bottom: 2px solid transparent;
  margin-bottom: -2px;
  transition: color .15s, border-color .15s;
  user-select: none;
}
#tab-guest:checked ~ .tab-labels label[for=tab-guest], #tab-member:checked ~ .tab-labels label[for=tab-member], #tab-inplayer:checked ~ .tab-labels label[for=tab-inplayer]{
  color: var(--brand);
  border-bottom-color: var(--brand);
}
.tab-panel { display: none; }
#tab-guest:checked ~ .tab-panel-guest, #tab-member:checked ~ .tab-panel-member, #tab-inplayer:checked ~ .tab-panel-inplayer{ display: block; }

/* ── 스텝 ── */
.steps { margin-top: 4px; }
.step {
  display: flex; gap: 16px;
  margin-bottom: 0;
  position: relative;
}
.step:not(:last-child)::after {
  content: '';
  position: absolute;
  left: 18px;
  top: 40px;
  bottom: 0;
  width: 2px;
  background: var(--border);
  z-index: 0;
}
.step-num {
  flex-shrink: 0;
  width: 36px; height: 36px;
  background: var(--brand);
  color: #fff;
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-size: .85rem; font-weight: 800;
  position: relative; z-index: 1;
  margin-top: 2px;
}
.step-num.green { background: var(--green); }
.step-body {
  flex: 1;
  min-width: 0;
  padding-bottom: 28px;
}
.step-title {
  font-size: .97rem; font-weight: 700;
  color: var(--text-dark);
  margin-bottom: 6px;
}
.step-desc {
  font-size: .88rem; color: var(--text-mid);
  line-height: 1.7;
}
.step-desc strong { color: var(--text-dark); font-weight: 700; }

/* ── 콜아웃 ── */
.note {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px;
  border-radius: 8px;
  background: var(--amber-light);
  border: 1px solid rgba(245,158,11,.2);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note strong { color: var(--text-dark); }
.note-info {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px;
  border-radius: 8px;
  background: var(--dev-light);
  border: 1px solid rgba(99,102,241,.18);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-info strong { color: var(--dev); }
.note-green {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px;
  border-radius: 8px;
  background: var(--green-light);
  border: 1px solid rgba(16,185,129,.2);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-green strong { color: var(--green); }
.note-warn,.note-limit {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px;
  border-radius: 8px;
  background: var(--red-light);
  border: 1px solid rgba(239,68,68,.18);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-warn strong,.note-limit strong { color: var(--red); }

/* ── 업그레이드 트리거 카드 ── */
.upgrade-triggers {
  display: flex; flex-direction: column; gap: 8px;
  margin-bottom: 16px;
}
.upgrade-trigger {
  display: flex; align-items: flex-start; gap: 12px;
  padding: 14px 16px;
  background: var(--surface);
  border: 1.5px solid var(--border);
  border-radius: 10px;
}
.upgrade-trigger:hover { border-color: var(--dev); }
.ut-icon { font-size: 18px; flex-shrink: 0; margin-top: 1px; }
.ut-text { font-size: .88rem; color: var(--text-mid); line-height: 1.6; }
.ut-text strong { color: var(--text-dark); font-weight: 700; }

/* ── 흐름 다이어그램 ── */
.flow-diagram {
  background: var(--bg);
  border: 1.5px solid var(--border);
  border-radius: 12px;
  padding: 20px 24px;
  margin-bottom: 16px;
  overflow-x: auto;
}
.flow-row {
  display: flex; align-items: center;
  flex-wrap: wrap; gap: 10px 0;
}
.flow-box {
  display: flex; flex-direction: column; align-items: center;
  gap: 4px;
  background: var(--surface);
  border: 1.5px solid var(--border);
  border-radius: 8px;
  padding: 10px 14px;
  min-width: 110px;
  text-align: center;
}
.flow-box.brand { border-color: var(--brand); background: var(--brand-light); }
.flow-box.dev   { border-color: var(--dev);   background: var(--dev-light); }
.flow-box.green { border-color: var(--green);  background: var(--green-light); }
.flow-box-label {
  font-size: .68rem; font-weight: 700; letter-spacing: .4px;
  text-transform: uppercase; color: var(--text-light);
}
.flow-box.brand .flow-box-label { color: var(--brand); }
.flow-box.dev   .flow-box-label { color: var(--dev); }
.flow-box.green .flow-box-label { color: var(--green); }
.flow-box-text {
  font-size: .82rem; font-weight: 700; color: var(--text-dark);
  line-height: 1.3;
}
.flow-arrow { font-size: 18px; color: var(--text-light); margin: 0 8px; flex-shrink: 0; }

/* ── nav-next ── */
.nav-next {
  display: flex; align-items: center; justify-content: space-between; gap: 16px;
  padding: 16px 20px;
  border-radius: 10px;
  border: 1.5px solid var(--border);
  background: var(--surface);
  margin-top: 48px;
  transition: border-color .18s, box-shadow .18s;
}
.nav-next:hover { border-color: var(--brand); box-shadow: 0 4px 18px rgba(255,95,0,.08); }
.nav-next-label { font-size: .82rem; color: var(--text-light); margin-bottom: 3px; }
.nav-next-title { font-size: 1rem; font-weight: 800; color: var(--text-dark); }
.nav-next-arrow { font-size: 20px; color: var(--brand); flex-shrink: 0; }

.divider { height: 1px; background: var(--border); margin: 36px 0; }

@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
  .param-table, .compare-table { display: block; overflow-x: auto; -webkit-overflow-scrolling: touch; }
  .url-transform { overflow-x: auto; -webkit-overflow-scrolling: touch; }
  .url-value { white-space: nowrap; }

  .when-to-use { grid-template-columns: 1fr; }
  .flow-row { flex-direction: column; gap: 4px; }
  .flow-arrow { transform: rotate(90deg); margin: 4px 0; }
}

/* ── 콜아웃 ── */
.fit-callout {
  padding: 14px 16px; border-radius: 8px;
  font-size: .9rem; line-height: 1.65;
  margin-bottom: 20px;
}
.fit-callout.inplayer-fit { background: rgba(99,102,241,.06); border: 1.5px solid rgba(99,102,241,.25); }
.fit-callout.inplayer-fit strong { color: var(--dev); }
.note-warn,.note-limit {
  padding: 13px 16px; border-radius: 8px;
  background: rgba(239,68,68,.06); border: 1.5px solid rgba(239,68,68,.2);
  font-size: .88rem; line-height: 1.65; margin-bottom: 12px;
}
.note-warn strong,.note-limit strong { color: var(--red); }
.note-limit { border-left: 3px solid var(--red); }

/* ── ReadMe.io main.css 'pre' override defense (2026-05-26) ── */
.sl-wrap.sl-wrap pre{
  background: transparent !important;
  color: var(--code-text) !important;
}

/* ── ReadMe.io CSS-only radio 탭 노출 방어 (2026-05-26 · R17) ── */
.sl-wrap.sl-wrap input[type="radio"]{
  display: none !important;
  position: absolute !important;
  opacity: 0 !important;
  pointer-events: none !important;
}

/* 라이브 환경 fallback (onclick IIFE가 .is-active 토글) */
.sl-wrap.sl-wrap .tab-label.is-active {
  color: var(--brand) !important;
  border-bottom-color: var(--brand) !important;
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
[data-color-mode="dark"] .sl-wrap .when-card.good .when-title{ color:#34d399; }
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
  [data-color-mode="system"] .sl-wrap .when-card.good .when-title{ color:#34d399; }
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
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 30분</div>

    <div class="meta-chip"><span>⚠️</span> 사전 협의 필요: 고객성공팀</div>
    <div class="meta-chip"><span>🔐</span> 회원 연동 시 JWT 필요</div>
</div>

<!-- ① 언제 URL 방식을 선택하나요 -->
<div class="section">
  <div class="section-title">URL 방식 선택 기준</div>
  <p class="section-sub">아래 상황 중 하나라도 해당하면 URL 방식이 적합합니다. 모두 해당하지 않으면 라이브러리 방식이 적합합니다.</p>

  <div class="when-to-use">
    <div class="when-card good">
      <div class="when-icon">🚀</div>
      <div>
        <div class="when-title">빠른 시작이 필요할 때</div>
        <div class="when-desc">스크립트 설치나 코드 작성 없이 URL 하나로 당일 운영이 가능합니다.</div>
      </div>
    </div>
    <div class="when-card good">
      <div class="when-icon">📢</div>
      <div>
        <div class="when-title">외부 채널 공유가 목적일 때</div>
        <div class="when-desc">SNS, 이메일, 문자 등 자사몰 밖에서 라이브 URL을 직접 공유해야 할 때 적합합니다.</div>
      </div>
    </div>
    <div class="when-card good">
      <div class="when-icon">🧪</div>
      <div>
        <div class="when-title">기능 검증·파일럿 단계일 때</div>
        <div class="when-desc">라이브 커머스 도입 여부를 결정하기 전, 최소 비용으로 실제 라이브를 테스트합니다.</div>
      </div>
    </div>
    <div class="when-card good">
      <div class="when-icon">💻</div>
      <div>
        <div class="when-title">개발 리소스가 제한적일 때</div>
        <div class="when-desc">프론트엔드 개발자 없이 운영팀 단독으로 라이브를 진행해야 하는 경우에 적합합니다.</div>
      </div>
    </div>
  </div>
</div>

<!-- ② 전체 비교는 진입점(WEB 개발 가이드)으로 안내 — 중복 제거, 단일 출처화 -->
<div class="note-info" style="margin-top:8px;">
  📘 <span><strong>URL 방식과 라이브러리 방식의 전체 비교표</strong>는 <a class="sl-link" href="/docs/saucelive-player-web">WEB 개발 가이드</a>에서 확인할 수 있습니다. 이 페이지는 URL 방식 연동에 집중합니다.</span>
</div>

<div class="divider"></div>

<!-- ③ URL 구조 -->
<div class="section">
  <div class="section-title">URL 구조</div>
  <p class="section-sub">어드민 송출 정보에서 확인하는 링크는 단축 URL(short link)입니다. 접속 시 아래 형태의 플레이어 URL로 자동 전환됩니다.</p>

  <div class="url-transform">
    <div class="url-row">
      <div class="url-label">단축 URL</div>
      <div class="url-value">https://sflex.us/<span class="highlight">{단축코드}</span></div>
    </div>
    <div class="url-row">
      <div class="url-label">플레이어 URL</div>
      <div class="url-value">https://player.sauceflex.com/broadcast/<span class="highlight">{라이브 ID}</span></div>
    </div>
  <div class="note-info">
    📘 <span><strong>스테이지 환경</strong>. 운영 도메인 앞에 <code>stage.</code> 를 붙입니다 — <code>https://stage.player.sauceflex.com/broadcast/{라이브 ID}</code></span>
  </div>
    <div class="url-row">
      <div class="url-label">인증 URL</div>
      <div class="url-value">https://player.sauceflex.com/broadcast/<span class="highlight">{라이브 ID}</span>?accessToken=<span class="highlight">{JWT}</span></div>
    </div>
  </div>

  <div class="note-info">
    📘 <span><strong>라이브 ID</strong>는 소스라이브 어드민 → 라이브 편성 → 송출 정보에서 확인할 수 있습니다. 고객성공팀에 문의하면 라이브별 전체 URL을 전달받을 수 있습니다.</span>
  </div>
</div>

<div class="divider"></div>

<!-- ④ 시나리오별 연동 가이드 -->
<div class="section">
  <div class="section-title">시나리오별 연동 가이드</div>
  <p class="section-sub">목적에 따라 시나리오를 선택하세요.</p>

  <div class="scenario-tabs">
    <input type="radio" name="scenario" id="tab-guest" checked>
    <input type="radio" name="scenario" id="tab-member">
    <input type="radio" name="scenario" id="tab-inplayer">
    <div class="tab-labels">
      <label class="tab-label is-active" for="tab-guest" onclick="(function(b){var t=b.parentElement,ls=t.querySelectorAll('.tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var parent=t.parentElement;var panels=parent.querySelectorAll('.tab-panel');panels.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">시나리오 A — 게스트 모드 시청</label>
      <label class="tab-label" for="tab-member" onclick="(function(b){var t=b.parentElement,ls=t.querySelectorAll('.tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var parent=t.parentElement;var panels=parent.querySelectorAll('.tab-panel');panels.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">시나리오 B — 회원 인증 연동</label>
      <label class="tab-label" for="tab-inplayer" onclick="(function(b){var t=b.parentElement,ls=t.querySelectorAll('.tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var parent=t.parentElement;var panels=parent.querySelectorAll('.tab-panel');panels.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">시나리오 C — 플레이어 내 로그인</label>
    </div>

    <!-- 시나리오 A: 게스트 모드 -->
    <div class="tab-panel tab-panel-guest" style="display:block;">
      <p style="font-size:.9rem;color:var(--text-mid);line-height:1.7;margin-bottom:20px;">
        로그인 없이 URL에 접속하면 누구나 라이브를 시청할 수 있습니다. <strong>별도 개발 작업이 필요 없으며</strong>, 어드민에서 URL을 확인하면 운영할 수 있습니다.
      </p>

      <div class="flow-diagram">
        <div class="flow-row">
          <div class="flow-box brand">
            <div class="flow-box-label">시청자</div>
            <div class="flow-box-text">라이브 URL<br>접속</div>
          </div>
          <div class="flow-arrow">→</div>
          <div class="flow-box brand">
            <div class="flow-box-label">플레이어</div>
            <div class="flow-box-text">라이브 자동<br>시작</div>
          </div>
          <div class="flow-arrow">→</div>
          <div class="flow-box green">
            <div class="flow-box-label">완료</div>
            <div class="flow-box-text">게스트 모드로<br>시청</div>
          </div>
        </div>
      </div>

      <div class="steps">
        <div class="step">
          <div class="step-num green">1</div>
          <div class="step-body">
            <div class="step-title">어드민에서 URL 확인</div>
            <div class="step-desc">소스라이브 어드민 → 라이브 편성 → 송출 정보에서 단축 URL을 복사합니다.</div>
          </div>
        </div>
        <div class="step">
          <div class="step-num green">2</div>
          <div class="step-body">
            <div class="step-title">URL 배포</div>
            <div class="step-desc">
              SNS, 문자, 이메일, 자사몰 공지 등 원하는 채널에 URL을 공유합니다.
            </div>
          </div>
        </div>
        <div class="step">
          <div class="step-num green">3</div>
          <div class="step-body">
            <div class="step-title">라이브 확인</div>
            <div class="step-desc">
              라이브 시작 후 URL로 접속하여 정상 재생되는지 확인합니다.
            </div>
            <div class="note-info" style="margin-top:10px;">
              📘 <span>게스트 모드 시청은 별도 개발 없이 운영할 수 있습니다. 채팅·쿠폰·구매 등 <strong>회원 기능은 비활성화</strong>된 상태로 제공됩니다.</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 시나리오 B: 회원 인증 -->
    <div class="tab-panel tab-panel-member">
      <p style="font-size:.9rem;color:var(--text-mid);line-height:1.7;margin-bottom:20px;">
        채팅·구매 등 회원 기능을 활성화하려면 로그인 후 JWT 토큰을 쿼리 파라미터로 전달하는 리다이렉트 흐름을 구현합니다. <strong>사전에 고객성공팀과 PEM 키(RS256 개인키) 발급, 로그인 링크·리다이렉트 URL을 협의</strong>해야 합니다.
      </p>

      <div class="flow-diagram">
        <div class="flow-row">
          <div class="flow-box brand">
            <div class="flow-box-label">시청자</div>
            <div class="flow-box-text">라이브 URL<br>접속</div>
          </div>
          <div class="flow-arrow">→</div>
          <div class="flow-box brand">
            <div class="flow-box-label">플레이어</div>
            <div class="flow-box-text">로그인 버튼<br>표시</div>
          </div>
          <div class="flow-arrow">→</div>
          <div class="flow-box">
            <div class="flow-box-label">고객사</div>
            <div class="flow-box-text">로그인<br>페이지 이동</div>
          </div>
          <div class="flow-arrow">→</div>
          <div class="flow-box dev">
            <div class="flow-box-label">고객사 서버</div>
            <div class="flow-box-text">JWT 생성<br>&amp; 리다이렉트</div>
          </div>
          <div class="flow-arrow">→</div>
          <div class="flow-box brand">
            <div class="flow-box-label">플레이어</div>
            <div class="flow-box-text">토큰 검증<br>인증 완료</div>
          </div>
        </div>
      </div>

      <div class="steps">
        <div class="step">
          <div class="step-num">1</div>
          <div class="step-body">
            <div class="step-title">사전 편성 및 로그인 링크 세팅</div>
            <div class="step-desc">
              라이브를 사전 편성하고, 플레이어에서 로그인 버튼 클릭 시 이동할 <strong>로그인 링크</strong>와 로그인 후 돌아올 <strong>리다이렉트 URL</strong>을 고객성공팀에 전달하여 설정합니다.
            </div>
            <div class="note" style="margin-top:10px;">
              📌 <span>고객성공팀에 <strong>메일</strong> 또는 <strong>카카오 채널</strong>로 문의하세요. 설정은 라이브별로 적용됩니다.</span>
            </div>
          </div>
        </div>
        <div class="step">
          <div class="step-num">2</div>
          <div class="step-body">
            <div class="step-title">라이브 송출 확인</div>
            <div class="step-desc">
              라이브 편성이 완료되면 어드민 <strong>송출 정보</strong>에 노출된 링크로 접속하여 라이브가 정상 송출되는지 확인합니다.
            </div>
          </div>
        </div>
        <div class="step">
          <div class="step-num">3</div>
          <div class="step-body">
            <div class="step-title">시청자가 로그인이 필요한 기능을 사용하려 할 때</div>
            <div class="step-desc">
              시청자가 채팅 입력 또는 로그인이 필요한 기능을 시도하면 <strong>로그인 유도 버튼</strong>이 표시됩니다.
            </div>
          </div>
        </div>
        <div class="step">
          <div class="step-num">4</div>
          <div class="step-body">
            <div class="step-title">로그인 페이지로 이동</div>
            <div class="step-desc">
              버튼 클릭 시 Step 1에서 설정한 <strong>로그인 링크</strong>로 이동합니다. 이때 플레이어 URL이 <code>returnUrl</code> 파라미터로 함께 전달됩니다.
            </div>
            <div class="code-block" style="margin-top:12px;">
              <div class="code-header">
                <span class="code-lang">이동 URL 예시</span>
                <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
              </div>
              <pre>https://example.com/login?returnUrl=https://player.sauceflex.com/broadcast/<span class="v">{라이브ID}</span></pre>
            </div>
          </div>
        </div>
        <div class="step">
          <div class="step-num">5</div>
          <div class="step-body">
            <div class="step-title">로그인 완료 후 JWT 생성 및 리다이렉트</div>
            <div class="step-desc">
              시청자가 로그인을 완료하면 <strong>고객사 서버에서 JWT 토큰을 생성</strong>하고, 플레이어 URL(<code>returnUrl</code>)에 <code>accessToken</code> 쿼리 파라미터를 추가하여 리다이렉트합니다.
            </div>
            <div class="code-block" style="margin-top:12px;">
              <div class="code-header">
                <span class="code-lang">리다이렉트 URL 예시</span>
                <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
              </div>
              <pre>https://player.sauceflex.com/broadcast/<span class="v">{라이브ID}</span>?accessToken=<span class="s">{JWT토큰}</span></pre>
            </div>
            <div class="note" style="margin-top:10px;">
              📌 <span>JWT 토큰은 소스라이브 어드민에서 발급받은 <strong>PEM 키</strong>로 서명해야 합니다. 토큰 생성 방법은 <a class="sl-link" href="/docs/saucelive-player-web-library-authentication">사용자 인증 가이드</a>에 있습니다.</span>
            </div>
          </div>
        </div>
        <div class="step">
          <div class="step-num">6</div>
          <div class="step-body">
            <div class="step-title">연동 확인</div>
            <div class="step-desc">
              리다이렉트 이후 채팅이 활성화되고, 닉네임이 설정한 값으로 표시되면 <strong>회원 인증 연동이 완료</strong>된 것입니다.
            </div>
            <div class="note-green" style="margin-top:10px;">
              ✅ <span>채팅창에 설정한 닉네임이 표시되는지 확인하세요. 표시되지 않는다면 JWT 페이로드의 <code>nickname</code> 필드를 확인하세요.</span>
            </div>
          </div>
        </div>
      </div>

      <div class="divider" style="margin:28px 0;"></div>

      <!-- 전체 URL 흐름 예시 -->
      <div style="margin-bottom:16px;">
        <div style="font-size:.95rem;font-weight:700;color:var(--text-dark);margin-bottom:8px;">전체 URL 흐름 예시</div>
        <div class="code-block">
          <div class="code-header">
            <span class="code-lang">URL 흐름 요약</span>
            <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
          </div>
          <pre><span class="c">// 1. 시청자가 접속하는 라이브 URL (단축 or 전체)</span>
https://player.sauceflex.com/broadcast/<span class="v">lkxxxx-xxxxxx</span>

<span class="c">// 2. 로그인 버튼 클릭 → 고객사 로그인 페이지로 이동</span>
https://example.com/login?returnUrl=https://player.sauceflex.com/broadcast/<span class="v">lkxxxx-xxxxxx</span>

<span class="c">// 3. 로그인 완료 → JWT를 포함한 플레이어 URL로 리다이렉트</span>
https://player.sauceflex.com/broadcast/<span class="v">lkxxxx-xxxxxx</span>?accessToken=<span class="s">eyJhbGciOiJSUzI1NiJ9...</span></pre>
        </div>
        <div class="note-warn">
          ⚠️ <span><strong>accessToken 유효 기간:</strong> JWT 토큰은 발급 후 짧은 시간 내에 사용해야 합니다. 만료된 토큰으로 접속하면 인증에 실패합니다. 토큰은 서버에서 리다이렉트 시점에 생성합니다.</span>
        </div>
        <div class="note-info">
          📘 <span><strong>로그아웃한 사용자</strong>는 <code>accessToken</code> 을 비우는 대신 예약값 <code>accessToken=guest</code> 로 접속시킵니다. 파라미터를 생략하면 플레이어에 남은 회원 토큰으로 이전 회원 상태로 진입합니다 — <a class="sl-link" href="/docs/saucelive-player-web-library-authentication-logout">로그아웃 처리</a></span>
        </div>
      </div>

    </div>
    <!-- 시나리오 C: 플레이어 내 로그인 -->
    <div class="tab-panel tab-panel-inplayer">
      <p style="font-size:.9rem;color:var(--text-mid);line-height:1.7;margin-bottom:20px;">
        리다이렉트 흐름 없이 플레이어 내부에서 로그인을 처리합니다. 시청자가 로그인이 필요한 기능을 시도하면 플레이어 안에 로그인 모달이 자동으로 표시됩니다. <strong>별도 개발 작업이 필요 없으며</strong>, 사전에 고객성공팀과 활성화 설정을 협의해야 합니다.
      </p>

      <div class="flow-diagram">
        <div class="flow-row">
          <div class="flow-box brand">
            <div class="flow-box-label">시청자</div>
            <div class="flow-box-text">라이브 URL<br>접속</div>
          </div>
          <div class="flow-arrow">→</div>
          <div class="flow-box brand">
            <div class="flow-box-label">플레이어</div>
            <div class="flow-box-text">로그인 필요<br>기능 시도</div>
          </div>
          <div class="flow-arrow">→</div>
          <div class="flow-box brand">
            <div class="flow-box-label">플레이어</div>
            <div class="flow-box-text">로그인<br>모달 표시</div>
          </div>
          <div class="flow-arrow">→</div>
          <div class="flow-box green">
            <div class="flow-box-label">완료</div>
            <div class="flow-box-text">로그인 후<br>기능 사용</div>
          </div>
        </div>
      </div>

      <div class="steps">
        <div class="step">
          <div class="step-num">1</div>
          <div class="step-body">
            <div class="step-title">사전 설정 요청</div>
            <div class="step-desc">
              플레이어 내 로그인 기능을 활성화하려면 소스라이브 어드민에서 별도 설정이 필요합니다. <strong>고객성공팀에 문의</strong>하여 설정을 먼저 완료하세요.
            </div>
            <div class="note-limit" style="margin-top:10px;">
              ❗ <span><strong>지원되지 않는 기능 확인</strong> — 상품 찜하기 등 일부 기능은 플레이어 내 로그인에서 사용할 수 없습니다. 문의 시 함께 확인하세요.</span>
            </div>
          </div>
        </div>
        <div class="step">
          <div class="step-num">2</div>
          <div class="step-body">
            <div class="step-title">URL로 라이브 접속</div>
            <div class="step-desc">
              시청자가 플레이어 URL로 접속합니다. <code>accessToken</code> 파라미터 없이도 라이브를 시청할 수 있습니다.
            </div>
          </div>
        </div>
        <div class="step">
          <div class="step-num">3</div>
          <div class="step-body">
            <div class="step-title">로그인이 필요한 기능 시도 시 모달 자동 표시</div>
            <div class="step-desc">
              채팅 참여, 쿠폰 다운로드, 리워드 응모 등을 시도하면 플레이어 내 로그인 모달이 자동으로 표시됩니다.
            </div>
          </div>
        </div>
        <div class="step">
          <div class="step-num green">4</div>
          <div class="step-body">
            <div class="step-title">로그인 완료 후 기능 사용</div>
            <div class="step-desc">
              모달에서 로그인이 완료되면 모달이 닫히고, 시도했던 기능을 이어서 사용할 수 있습니다.
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- ⑤ 라이브러리 방식으로 전환할 때 -->
<div class="section">
  <div class="section-title">라이브러리 방식으로 전환할 때</div>
  <p class="section-sub">URL 방식으로 시작했더라도, 아래 상황에서는 라이브러리 방식으로 전환이 필요합니다. URL 방식에서 구현한 JWT 인증은 그대로 재사용합니다.</p>

  <div class="upgrade-triggers">
    <div class="upgrade-trigger">
      <div class="ut-icon">🛒</div>
      <div class="ut-text"><strong>상품 클릭 시 자사몰 상품 페이지로 이동시키고 싶을 때</strong> — URL 방식에서는 플레이어의 상품 클릭 이벤트를 가로채서 커스텀 라우팅을 적용할 수 없습니다.</div>
    </div>
    <div class="upgrade-trigger">
      <div class="ut-icon">🎟</div>
      <div class="ut-text"><strong>쿠폰 발급·다운로드를 자사몰 쿠폰 시스템과 연결하고 싶을 때</strong> — 브릿지 이벤트(<code>sauceflexMoveCoupon</code>)를 처리하려면 라이브러리 방식이 필요합니다.</div>
    </div>
    <div class="upgrade-trigger">
      <div class="ut-icon">🪟</div>
      <div class="ut-text"><strong>자사몰 페이지 안에 플레이어를 인라인으로 삽입하고 싶을 때</strong> — URL 방식은 전체 페이지 이동 방식입니다. 기존 자사몰 레이아웃을 유지하면서 플레이어를 넣으려면 라이브러리가 필요합니다.</div>
    </div>
    <div class="upgrade-trigger">
      <div class="ut-icon">📱</div>
      <div class="ut-text"><strong>플로팅(PIP) 기능을 붙이고 싶을 때</strong> — 페이지 스크롤 시 작은 창으로 계속 재생되는 플로팅 기능은 라이브러리 방식에서만 지원됩니다.</div>
    </div>
  </div>

  <div class="note-info">
    📘 <span><strong>두 방식 사이 전환.</strong> URL 방식에서 구현한 JWT 생성 로직은 라이브러리 방식의 <code>setMemberToken()</code>에서 그대로 재사용합니다. <a class="sl-link" href="/docs/saucelive-player-web-library">라이브러리 연동 가이드</a></span>
  </div>
</div>

<!-- 다음 단계 -->
<a href="/docs/saucelive-player-web-bridge" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🌉 브릿지 이벤트 연동 — 플레이어와 자사몰 간 이벤트 연동하기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
