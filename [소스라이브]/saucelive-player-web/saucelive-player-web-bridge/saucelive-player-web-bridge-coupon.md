---
title: 쿠폰 연동
excerpt: '소스라이브 쿠폰 기능을 자사몰의 쿠폰 시스템과 연동하는 가이드입니다. 어드민에서 쿠폰 클릭 이벤트 유형을 설정하면, 해당 유형에 맞는 브릿지 이벤트(`sauceflexMoveCoupon`)가 전송됩니다.'
icon: 🎟️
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
<title>쿠폰 연동 — 소스라이브 플레이어</title>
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
  display: inline-flex; align-items: center; gap: 5px;
  font-size: .78rem; font-weight: 600;
  background: var(--bg); border: 1px solid var(--border);
  border-radius: 20px; padding: 4px 12px; color: var(--text-mid);
}
.meta-chip a { color: var(--brand) !important; font-weight: 700; }

/* ── 섹션 ── */
.section { margin-bottom: 48px; }
.section-title {
  font-size: 1.1rem; font-weight: 800;
  color: var(--text-dark); margin-bottom: 6px;
  display: flex; align-items: center; gap: 8px;
}
.section-title::before {
  content: ''; display: inline-block;
  width: 3px; height: 18px;
  background: var(--brand);
  border-radius: 2px; flex-shrink: 0;
}
.section-sub {
  font-size: .92rem; color: var(--text-mid);
  margin-bottom: 16px; line-height: 1.7;
  padding-left: 11px;
}

/* ── 쿠폰 타입 카드 ── */
.coupon-types {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 10px;
  margin-bottom: 16px;
}
.coupon-type-card {
  border: 1.5px solid var(--border);
  border-radius: 10px;
  padding: 14px 16px;
  background: var(--surface);
}
.ct-type {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .75rem; font-weight: 700;
  color: var(--brand);
  background: var(--brand-light);
  border: 1px solid var(--brand-border);
  border-radius: 4px;
  padding: 2px 7px;
  display: inline-block;
  margin-bottom: 8px;
}
.ct-title { font-size: .88rem; font-weight: 700; color: var(--text-dark); margin-bottom: 4px; }
.ct-desc  { font-size: .78rem; color: var(--text-mid); line-height: 1.55; }

/* ── CSS-only 탭 ── */
.tab-inputs { display: none; }
#tab-link:checked  ~ .tab-panels #panel-link, #tab-new:checked   ~ .tab-panels #panel-new, #tab-code:checked  ~ .tab-panels #panel-code, #tab-meta:checked  ~ .tab-panels #panel-meta, #tab-api:checked   ~ .tab-panels #panel-api{ display: block; }
.tab-panels > div { display: none; }

.tab-nav {
  display: flex; gap: 0;
  border: 1.5px solid var(--border);
  border-radius: 10px 10px 0 0;
  overflow: hidden; border-bottom: none;
}
.tab-nav label {
  flex: 1; padding: 9px 10px;
  font-size: .8rem; font-weight: 700;
  color: var(--text-light);
  background: var(--bg);
  border-right: 1px solid var(--border);
  cursor: pointer;
  transition: background .15s, color .15s;
  text-align: center;
  user-select: none;
  white-space: nowrap;
}
.tab-nav label:last-child { border-right: none; }
.tab-nav label:hover { color: var(--text-dark); background: var(--surface); }

#tab-link:checked  ~ .tab-nav label[for="tab-link"], #tab-new:checked   ~ .tab-nav label[for="tab-new"], #tab-code:checked  ~ .tab-nav label[for="tab-code"], #tab-meta:checked  ~ .tab-nav label[for="tab-meta"], #tab-api:checked   ~ .tab-nav label[for="tab-api"]{
  color: var(--brand);
  background: var(--surface);
  border-bottom: 2px solid var(--brand);
}

.tab-panel-content {
  border: 1.5px solid var(--border);
  border-top: none;
  border-radius: 0 0 10px 10px;
  overflow: hidden;
}

/* ── 코드 블록 ── */
.code-block {
  background: var(--code-bg);
  border-radius: 10px; overflow: hidden; margin-bottom: 16px;
}
.code-block-flat {
  background: var(--code-bg); overflow: hidden; margin-bottom: 0;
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
  border-radius: 6px; padding: 3px 10px;
  cursor: pointer; transition: background .15s, color .15s;
  font-family: inherit;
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
.p  { color: #94a3b8; }

.panel-desc {
  padding: 14px 20px; background: var(--surface);
  font-size: .88rem; color: var(--text-mid); line-height: 1.7;
  border-bottom: 1px solid var(--border);
}
.panel-desc strong { color: var(--text-dark); }

/* ── 파라미터 테이블 ── */
.table-scroll {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  margin-bottom: 16px;
}
.param-table {
  width: 100%; border-collapse: collapse;
  border: 1.5px solid var(--border);
  border-radius: 10px; overflow: hidden;
  font-size: .88rem; margin-bottom: 0;
  min-width: 480px;
}
.param-table thead tr { background: var(--bg); }
.param-table th {
  padding: 10px 14px; text-align: left;
  font-size: .78rem; font-weight: 700; letter-spacing: .4px;
  text-transform: uppercase; color: var(--text-light);
  border-bottom: 1.5px solid var(--border);
}
.param-table td {
  padding: 11px 14px; border-bottom: 1px solid var(--border);
  color: var(--text-mid); vertical-align: top; line-height: 1.6;
}
.param-table tr:last-child td { border-bottom: none; }
.param-table tr:hover td { background: var(--bg); }
.param-table td:first-child {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .82rem; color: var(--brand); font-weight: 600; white-space: nowrap;
}
.param-table td:nth-child(2) {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .8rem; color: var(--dev); white-space: nowrap;
}
.badge-opt {
  display: inline-block; font-size: .7rem; font-weight: 700;
  padding: 2px 7px; border-radius: 20px;
  background: var(--bg); border: 1px solid var(--border); color: var(--text-light);
}

/* ── 상태코드 테이블 ── */
.status-table {
  width: 100%; border-collapse: collapse;
  border: 1.5px solid var(--border);
  border-radius: 10px; overflow: hidden;
  font-size: .86rem; margin-bottom: 16px;
}
.status-table thead tr { background: var(--bg); }
.status-table th {
  padding: 10px 14px; text-align: left;
  font-size: .78rem; font-weight: 700; letter-spacing: .4px;
  text-transform: uppercase; color: var(--text-light);
  border-bottom: 1.5px solid var(--border);
}
.status-table td {
  padding: 10px 14px; border-bottom: 1px solid var(--border);
  color: var(--text-mid); vertical-align: middle; line-height: 1.6;
}
.status-table tr:last-child td { border-bottom: none; }
.status-table td:first-child {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .82rem; font-weight: 700; white-space: nowrap;
}
.status-200 { color: var(--green); }
.status-409 { color: var(--amber); }
.status-410 { color: var(--brand); }
.status-etc { color: var(--text-light); }

/* ── 콜아웃 ── */
.note {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--amber-light);
  border: 1px solid rgba(245,158,11,.2);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note strong { color: var(--text-dark); }
.note-info {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--dev-light);
  border: 1px solid rgba(99,102,241,.18);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-info strong { color: var(--dev); }

/* ── nav-next ── */
.nav-next {
  display: flex; align-items: center; justify-content: space-between; gap: 16px;
  padding: 16px 20px;
  border: 1.5px solid var(--border); border-radius: 10px;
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


/* ── 환경 탭 ── */
.env-tab-nav {
  display: flex;
  border: 1.5px solid var(--border);
  border-radius: 8px 8px 0 0;
  overflow: hidden;
  border-bottom: none;
}
.env-tab-label {
  flex: 1; text-align: center;
  padding: 10px 16px;
  font-size: .82rem; font-weight: 700;
  cursor: pointer;
  background: var(--bg);
  color: var(--text-light);
  border-right: 1.5px solid var(--border);
  transition: background .15s, color .15s;
  user-select: none;
}
.env-tab-label:last-child { border-right: none; }
.env-panel {
  display: none;
  border: 1.5px solid var(--border);
  border-top: none;
  border-radius: 0 0 8px 8px;
  padding: 20px;
}
.env-panel .code-block { margin-bottom: 12px; }
.env-panel .code-block:last-child { margin-bottom: 0; }
.env-panel .note, .env-panel .note-info { margin-top: 12px; margin-bottom: 0; }
#cenv-web:checked ~ .env-tab-nav .env-tab-label[for="cenv-web"], #cenv-aos:checked ~ .env-tab-nav .env-tab-label[for="cenv-aos"], #cenv-ios:checked ~ .env-tab-nav .env-tab-label[for="cenv-ios"]{
  background: var(--surface); color: var(--brand);
  border-bottom: 2px solid var(--brand);
}
#cenv-web:checked ~ #cpanel-web, #cenv-aos:checked ~ #cpanel-aos, #cenv-ios:checked ~ #cpanel-ios{ display: block; }
@media (max-width: 640px) {
  .env-tab-label { font-size: .75rem; padding: 9px 8px; }
}
@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
  .coupon-types { grid-template-columns: 1fr 1fr; }
  .tab-nav label { font-size: .72rem; padding: 8px 6px; }
}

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
.sl-wrap.sl-wrap .tab-nav label.is-active {
  color: var(--brand) !important;
  background: var(--surface) !important;
  border-bottom: 2px solid var(--brand) !important;
}
.sl-wrap.sl-wrap .env-tab-label.is-active {
  background: var(--surface) !important;
  color: var(--brand) !important;
  border-bottom: 2px solid var(--brand) !important;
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
/* ── R29 방어: ReadMe .markdown-body table { display:block } 무력화 ──
   main.css 가 모든 <table> 을 display:block 으로 만든다. 그러면 내부에
   anonymous table box 가 생겨 **셀이 내용 크기로 축소**되고, width:100% 는
   block 인 <table> 에만 적용돼 표가 좁게 그려진다.
   내용이 긴 표는 우연히 넓어 보여 눈에 안 띄지만, 셀이 짧은 표에서 바로 드러난다.
   ReadMe 자신도 .rdmd-table table { display:table } 로 되돌린다. */
.sl-wrap.sl-wrap .param-table{ display: table !important; width: 100% !important; }
.sl-wrap.sl-wrap .status-table{ display: table !important; width: 100% !important; }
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

    <div class="meta-chip"><span>📋</span> 선행 조건: <a class="sl-link" href="/docs/saucelive-player-web-bridge">브릿지 이벤트 연동</a> 완료</div>
    <div class="meta-chip"><span>⚙️</span> 어드민 또는 라이브콘솔 설정 필요</div>
</div>

<div class="sl-shot" style="margin:0 0 30px;text-align:center;">
    <img src="data:image/png;base64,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33wExDAMMjIy7OendogdDgd33nknn3/+OVdccQWXXXZZ2jl98cUX3HHHHeTk5HD//ffTt2/ftBCwbt066urqWnSyWwsImqZRVFREWVmZHVR2F4q2bt3KHXfcQV1dHddffz0HHXRQ2mO/+uorbrzxRrKzs3nooYfo06dPu8e2vvfRRx/x7LPPMnz4cK666ipmzpzJgw8+yODBg3nsscdwuVxtHmd30+w6MgJlteFTTz3FtGnTOPjgg3nkkUfSztF6jYaGBjZv3syWLVsoKCigV69edjDWNA2n08krr7zCc889R79+/Xj00UfJyMhotx2s++jyyy+nvLycW265hV//+tdp358xYwYPPvggPXr04MUXXyQQCKQFdev9a5pmB2KHw2G3jxXaX3vtNf7f//t/DBw4kAcffJDMzMw2z03XdUKhUIeDuWma+P3+tOtVXl7OnDlzcLvd6Lre5s+E9XXrGOPGjdsnHygIIYQQQgKX+B5EIhFWrVqFrusoimL/bnVeA4EAxcXFfPTRR+zatYuzzz6beDzO9u3b6dKli91BBLj//vt58cUXyc/Pt0ernE6nPbqTSCRIJBKoqoqqqtTW1nLeeecxdepUNE3j888/JxKJ4HA4iEQiVFVVoSgKq1ev5oMPPsA0TWKxGP369bNHwGKxGIlEIq2jqygK99xzD++++y45OTl257Y1Pp+PSCTCxIkTue2229oNA9FolHg8jtvtpqqqisWLF1NVVcWOHTuIxWLE43EURSEQCBCLxdixYwfRaNQ+P6vTbrVxagddVVVycnLYtGkTb775ph0OQqEQ5eXllJaWtjs6lTqCs3TpUqLRKG63m/79++PxeOygsmrVKjweT4tQHIlE6N69ux1u6urq2L59OzU1NS0CnWmavPLKKzz++ONUVVWh6zqqquL3+5k4cSKXXnopGRkZANTX17N161ZycnJanL/V1pWVlTz66KOEQiGcTifhcJjq6moMw+C1115j0aJF6LpOMBjk0ksvxTRNdu3aRW5uLrqup92DqqqyceNGXn/9ddauXUssFqNTp04cccQRHHPMMWmhxjq3wsLCtGO0FkDXrFnDxIkTcbvdrT7WCkiKouD1egkGg/z1r39l7NixJBIJ3G43S5YsYfLkyeTn5+N0OlEUxf6ZsI7h8XhwOBxomkZjYyNdu3Zl5MiRuN3u3QZVIYQQQvxCA5dpgtXNkq7CXmxXq4P5LRvV6khu27aNSZMm0dDQgMvlsj9JTyQSNDY2MnjwYJ566imys7OJx+O4XC67Y+h0pt9KJSUlDBw4kJycHBKJBA6Hg5qaGqqrqzFNk4KCAvLy8tB1HafTSX19PSUlJXZguPrqq9m2bRtOpxPTNPH5fDgcDt58801effVVXC4Xu3bt4rrrrmP8+PE4HA47zDWfFjls2DBUVSUjI8P+nrV+xgobpmmyYsWKFqNybbXXXXfdxfz58/H7/XYwLCws5NFHH+X5558nFouRlZXFSy+9ZAdNa4QDklPYrrvuOrZs2YLL5bJDUn19PUcddRS33XYbTqeT3Nxc/H4/kBzpa62tm3M4HGzbto2///3vfPrppyQSCXJzc3n++ecpLS0F4O233+att97C7XbT2NhoPzczM5NoNMro0aM588wzk39JOJ326zZfp/Wvf/2LW2+9lfz8fE444QQGDRrEpk2bmDVrFo8//jj19fXceeedacexrlNrgSsYDPLBBx9QW1uL2+3G7XaTnZ1NXl4e27dvZ82aNUBymuMJJ5yA2+222zcjIyPt2i1YsIA///nPrF69GlVVcTqdxONxpk+fzqRJk7j00kvtx7d3bi3+0nQ66dy5c4v2aN42mqZRXV1NJBJJG60C6NatGxdffDGGYTB79mwaGxs58MAD7dFZwzCYO3cuO3bsoH///gwaNIjs7Gw7MAshhBBCAleLQGCaJqqiSND6HlhtapjJP+/pB99WJ9Dv93PwwQcTi8UIhUIsXrwYVVUZPHgwHo+Hrl272oEoNdQ0DzimaTJ58mQmT56c9jo33XQT06dPB2DkyJFMnTq1zcBw4YUXUldXh8/nw+12E4vFMAzD7lxHIhEaGho44ogjiEQi9qiC1+u1R80szc+jrRB1/vnns2nTJrxe724fX1FRwaZNm/D5fHYn3AoClZWVaJqWNpLTfM2UYRjs2LGDzZs3EwgEcDgcOBwOamtr7QBkGEbaqI0VFFsb3bICi6ZpTJs2jaeeeoqNGzeSlZVlrzFLlZmZid/v58ADD+SUU06xn//WW2/x+eefk52dnXbs5oHB+v29995D0zROOeUUbrjhBvs5Q4YM4cYbb+SLL75g165dFBUV2UGitfO3rlfnzp156qmncDqdJBIJ1q1bx9atW4lGo5SWltKjRw8KCwupq6ujf//+vP766/bo0Lx58/D5fPTu3ZtIJMJVV11FRUUFBx98MKeffjoZGRl8/vnnvPPOOzzyyCMEAgF+97vf7bZtm59jnz59mD59uj36m9omqX+uqKjglFNOwel02iOO1jEGDBjA1KlT2bVrF19//TWVlZUcd9xxnH322fbrXXzxxaxZs4YhQ4Zw6623tvozK4QQQggJXBhmcuRFURRqIxqrqqNsrI1RE9WRch3fnd+l0i3HTd88L92y3WltvqeBq3PnzvzlL3/B4XCwatUqTj/9dLxeL1deeSUHHHAAkFxTs9uAbZr2iI117HfffZf333/f7pS+8847HHbYYfbUrtTnOJ1OLrnkEiA51ev9999n1apVVFVV0bNnT/r378/YsWPt13vnnXfsqVfTpk2jqKiIAQMGMGLEiLTAY9mxYwdbt24lEAjQp08fXC4XtbW1RKNRnE7nbgOXqqo89NBDRKNRHA4HX3zxBddeey2qqnLOOedw6aWXomkaqqraa3Ra6yB7vV50Xefss8/mwgsvtEfdrMemjmTtLgwYhoHD4WDlypVMmTKFSCTCAQccQGNjIzt27Gixfs2aOtilSxdOO+00++tLly7lww8/bDFVzgpzjY2N9oijVWBC13U2btzI8uXLKS4upr6+nq+//pp4PI7f77enFHaE1+tl0KBB7Ny5k/vuu4/58+cTCoXQNA2/30+XLl34wx/+wLhx4+zw73A4CIfDXH755QSDQR5++GGi0Shbt26lR48e3HnnnfTt2xeAE044gUgkwowZM5g5cyann366vV6ro8LhMJqmYRgGmqah63raL+t7O3futKdYNh81lSmBQgghhASuvRq2IprBq8tr+WhTA1sa4phGUyCQ/sZ3ZppgmCYFGS4O6pzBxP3z6Zbt3uPQlRomIDnlTVEUIpEI8XgcwzCIRqMEg8EOVbezjtPQ0GAXJKisrGTixIkAvPLKK9x2221s27aN008/naysLDtgWFMc58yZwx133MHKlSvJysoiIyODt956C13XOfnkk7n55pvJz8+3g0oikeDvf/87VVVV/PnPf2b48OF2hzf1uG+88Qb3338/I0aM4OmnnyY3N5fKyko2btxILBajpKRktwEnEAgQCASA5NQ1K5R8+eWXXHPNNXZhhvaOYY2qeL1eu1hI83CY2p4dKZYQiUTIyMjg4osv5te//jV//vOf2bRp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erNixQp8Pp89XdDqlDz55JOMHTuW7t27p5WMtzpxBxxwgD1yZHVmVFWloaGB+++/nzPOOIPjjz/e7pxnZWVx/vnn2+f15ZdftjmFzDpet27duPbaa3n22WdZsGABsViMvLw8rrrqKjweT5sdYquTVV5ezr333ks0GmXs2LEMHjyYjIwMGhoaWLt2LU8++SRz5szh2muvTTsX5TsuuLPaa8aMGWzdupVhw4alhRjr927dujF69OgWoVFVVZ577jmysrI4/vjj0XXdXnOUOvoRDoft/dbaakdIlpmfNGlSi0CUek47duxoUenPGmn88MMPqaqqYuTIka129P1+P2PHjm2xlcCeGDFiBH/729/Ytm2bPdKmqirLly8nGo2y//772+dsmiZLly7lb3/7GwceeKDdMU+9bpmZmRx55JFphSMgOQr28ccfs2jRIi6++GJ+9atf2VMIU0eCPvjgA2bMmNHq+03tvF944YVEIhHuuususrOzqa2t5Xe/+x1jxoxpd8ql9b2PP/6YJ554gr59+3LQQQdxyCGH2NMfFy5cyFtvvcXvf/97jjvuuN3uvZV63A8//JB33nnH3gsu9Vzi8bjdjqnBadasWXz44Yc89thjaRsKW39fuFwuunXrZrepda+GQiFuvPFGrr32Wk444QR7RKxTp072z7y17q69UWPr/EaOHMnw4cNbXFPrPNatW8eqVavaHH187bXXGDp0KH369Gm1vTp16sSRRx4po1xCCCH2beCy/j3qneuhT76XLfVx3A7lB3ljZvONkTt47uzlx37b0PhdheIGffO9jOoS+NYv5XA47M6EtaDc6XTy2OOPU1BYyLBhw4jH47z77ru88847nHfeefj9/rROWXZ2Nj6fr83iFGeccUZaRyl1tKOuro6GhgaOO+64tE6y1eE3TZMbb7zRnsrXXqf24IMPZtCgQaxYsYKMjIy0jnd7HU9rnUwwGOT//u//Wjz2iCOO4MQTT+RPf/oTX3zxhd1BtvaMKi8vT1vv1tZrWZ+6p37f6uT5/X4yMzNbtKH13kaMGMGIESPSPsVPnVYVj8cpKyuzRxysNrQec9ppp7V7H1jXs6Kigvvvv594PG6vz2re0d25c6c91bK1QBWLxdq8FwoKCpg8eXKLjnN716Z5x3vMmDG8+uqrPPzww9xwww2UlJSwZs0annrqKQ444AD69++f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" alt="플레이어 쿠폰 탭" style="max-width:760px;width:100%;height:auto;border-radius:12px;border:1px solid var(--border);box-shadow:0 6px 20px rgba(26,35,50,.12);">
    <div style="margin-top:10px;font-size:.85rem;color:var(--text-mid);font-weight:600;">▲ 플레이어의 쿠폰 탭 — 쿠폰 클릭 시 sauceflexMoveCoupon 이벤트가 전송됩니다</div>
  </div>


<!-- 쿠폰 클릭 이벤트 유형 -->
<div class="section">
  <div class="section-title">쿠폰 클릭 이벤트 유형</div>
  <p class="section-sub">어드민에서 라이브 편성 시 또는 라이브콘솔에서 쿠폰의 <strong>클릭 이벤트</strong> 항목을 설정합니다. 선택한 유형에 따라 <code>couponType</code> 값이 달라지며, 브릿지 이벤트에서 이를 분기 처리합니다.</p>

  <div class="coupon-types">
    <div class="coupon-type-card">
      <div class="ct-type">link</div>
      <div class="ct-title">링크 이동</div>
      <div class="ct-desc">클릭 시 현재 창에서 지정된 URL로 이동</div>
    </div>
    <div class="coupon-type-card">
      <div class="ct-type">newWindow</div>
      <div class="ct-title">새 창 열기</div>
      <div class="ct-desc">클릭 시 새 탭으로 지정된 URL을 오픈</div>
    </div>
    <div class="coupon-type-card">
      <div class="ct-type">download</div>
      <div class="ct-title">쿠폰 코드 다운로드</div>
      <div class="ct-desc">쿠폰 코드로 자사몰 API 호출하여 발급</div>
    </div>
    <div class="coupon-type-card">
      <div class="ct-type">custom</div>
      <div class="ct-title">사용자 정의</div>
      <div class="ct-desc">JSON metadata로 임의 값을 전달하여 처리</div>
    </div>
    <div class="coupon-type-card">
      <div class="ct-type">apiDownload</div>
      <div class="ct-title">API 다운로드</div>
      <div class="ct-desc">고객사 API URL 등록 시 브릿지 이벤트 없이 자동 처리</div>
    </div>
  </div>

  <div class="note">
    ⚠️ <span><code>download</code>, <code>custom</code> 유형은 <strong>브릿지 이벤트가 구현된 환경에서만</strong> 동작합니다. 브릿지 이벤트가 없으면 쿠폰 버튼이 동작하지 않을 수 있습니다.</span>
  </div>
</div>

<!-- Payload -->
<div class="section">
  <div class="section-title">이벤트 데이터</div>
  <p class="section-sub"><code>sauceflexMoveCoupon</code> 수신 시 <code>jsonData.params</code>에 아래 필드가 전달됩니다. <code>couponType</code>을 기준으로 분기 처리합니다.</p>

  <div class="table-scroll">
  <table class="param-table">
    <thead>
      <tr><th>필드</th><th>타입</th><th>설명</th></tr>
    </thead>
    <tbody>
      <tr>
        <td>couponType</td>
        <td>String</td>
        <td><code>'link'</code> | <code>'newWindow'</code> | <code>'download'</code> | <code>'custom'</code> | <code>'apiDownload'</code> — 어드민에서 설정한 클릭 이벤트 유형</td>
      </tr>
      <tr>
        <td>linkUrl</td>
        <td>String | null</td>
        <td>링크 이동 URL. <code>link</code> / <code>newWindow</code> 유형에서 사용</td>
      </tr>
      <tr>
        <td>couponCode</td>
        <td>String | null</td>
        <td>쿠폰 코드. <code>download</code> 유형에서 사용</td>
      </tr>
      <tr>
        <td>couponId</td>
        <td>String | null</td>
        <td>등록된 쿠폰 ID</td>
      </tr>
      <tr>
        <td>couponName</td>
        <td>String | null</td>
        <td>등록된 쿠폰명</td>
      </tr>
      <tr>
        <td>metaData</td>
        <td>String | null</td>
        <td>사용자 정의 데이터(JSON 문자열). <code>custom</code> 유형에서 사용</td>
      </tr>
      <tr>
        <td>broadcastIdx</td>
        <td>String</td>
        <td>이벤트가 발생한 라이브 ID</td>
      </tr>
    </tbody>
  </table>
  </div>
</div>

<div class="divider"></div>

<!-- 구현 방법 탭 -->
<div class="section">
  <div class="section-title">유형별 구현 예시</div>
  <p class="section-sub">환경을 선택한 뒤 <code>couponType</code>에 맞는 탭을 확인하세요.</p>

  <!-- 환경 탭 -->
  <input type="radio" id="cenv-web" name="cenv" checked style="display:none">
  <input type="radio" id="cenv-aos" name="cenv" style="display:none">
  <input type="radio" id="cenv-ios" name="cenv" style="display:none">
  <div class="env-tab-nav">
    <label class="env-tab-label is-active" for="cenv-web" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">웹</label>
    <label class="env-tab-label" for="cenv-aos" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">Android</label>
    <label class="env-tab-label" for="cenv-ios" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">iOS</label>
  </div>

  <!-- 웹 패널: 기존 5-탭 구조 포함 -->
  <div class="env-panel" id="cpanel-web" style="padding:0;display:block;">

    <input class="tab-inputs" type="radio" name="coupon-tab" id="tab-link" checked>
    <input class="tab-inputs" type="radio" name="coupon-tab" id="tab-new">
    <input class="tab-inputs" type="radio" name="coupon-tab" id="tab-code">
    <input class="tab-inputs" type="radio" name="coupon-tab" id="tab-meta">
    <input class="tab-inputs" type="radio" name="coupon-tab" id="tab-api">

    <div class="tab-nav" style="border-radius:0; border-left:none; border-right:none; border-top:none;">
      <label for="tab-link" class="is-active" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var pc=n.parentElement.querySelector('.tab-panels');if(!pc)return;var ps=pc.children;for(var i=0;i<ps.length;i++)ps[i].style.display=i===idx?'block':'none'})(this)">link</label>
      <label for="tab-new" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var pc=n.parentElement.querySelector('.tab-panels');if(!pc)return;var ps=pc.children;for(var i=0;i<ps.length;i++)ps[i].style.display=i===idx?'block':'none'})(this)">newWindow</label>
      <label for="tab-code" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var pc=n.parentElement.querySelector('.tab-panels');if(!pc)return;var ps=pc.children;for(var i=0;i<ps.length;i++)ps[i].style.display=i===idx?'block':'none'})(this)">download</label>
      <label for="tab-meta" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var pc=n.parentElement.querySelector('.tab-panels');if(!pc)return;var ps=pc.children;for(var i=0;i<ps.length;i++)ps[i].style.display=i===idx?'block':'none'})(this)">custom</label>
      <label for="tab-api" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var pc=n.parentElement.querySelector('.tab-panels');if(!pc)return;var ps=pc.children;for(var i=0;i<ps.length;i++)ps[i].style.display=i===idx?'block':'none'})(this)">apiDownload</label>
    </div>

    <div class="tab-panels">

      <!-- link -->
      <div id="panel-link" style="display:block;">
        <div class="tab-panel-content" style="border-radius:0; border-left:none; border-right:none; border-bottom:none;">
          <div class="panel-desc"><strong>현재 창에서 지정된 URL로 이동</strong>합니다. <code>linkUrl</code>이 있고 <code>couponType</code>이 <code>'link'</code>인 경우에만 동작합니다.</div>
          <div class="code-block-flat">
            <div class="code-header"><span class="code-lang">JavaScript</span><button class="copy-btn" onclick="(function(b){var p=b.closest('.code-header').nextElementSibling;if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button></div>
            <pre><span class="k">case</span> <span class="s">'sauceflexMoveCoupon'</span>: {
  <span class="k">const</span> { linkUrl, couponType } = jsonData.params
  <span class="k">if</span> (linkUrl && couponType === <span class="s">'link'</span>) {
    window.location.href = linkUrl
  }
  <span class="k">break</span>
}</pre>
          </div>
        </div>
      </div>

      <!-- newWindow -->
      <div id="panel-new">
        <div class="tab-panel-content" style="border-radius:0; border-left:none; border-right:none; border-bottom:none;">
          <div class="panel-desc"><strong>새 탭으로 지정된 URL을 엽니다.</strong> 라이브 시청을 끊지 않고 쿠폰 페이지를 확인할 때 적합합니다.</div>
          <div class="code-block-flat">
            <div class="code-header"><span class="code-lang">JavaScript</span><button class="copy-btn" onclick="(function(b){var p=b.closest('.code-header').nextElementSibling;if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button></div>
            <pre><span class="k">case</span> <span class="s">'sauceflexMoveCoupon'</span>: {
  <span class="k">const</span> { linkUrl, couponType } = jsonData.params
  <span class="k">if</span> (linkUrl && couponType === <span class="s">'newWindow'</span>) {
    window.<span class="fn">open</span>(linkUrl, <span class="s">'_blank'</span>)
  }
  <span class="k">break</span>
}</pre>
          </div>
        </div>
      </div>

      <!-- download -->
      <div id="panel-code">
        <div class="tab-panel-content" style="border-radius:0; border-left:none; border-right:none; border-bottom:none;">
          <div class="panel-desc"><strong>쿠폰 코드(<code>couponCode</code>)로 자사몰 API를 호출하여 쿠폰을 발급</strong>합니다. <code>YOUR_COUPON_API</code>를 실제 API URL로 교체하세요.</div>
          <div class="code-block-flat">
            <div class="code-header"><span class="code-lang">JavaScript — 구조 참고용</span><button class="copy-btn" onclick="(function(b){var p=b.closest('.code-header').nextElementSibling;if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button></div>
            <pre><span class="k">case</span> <span class="s">'sauceflexMoveCoupon'</span>: {
  <span class="k">const</span> { couponCode, couponType } = jsonData.params
  <span class="k">if</span> (couponType !== <span class="s">'download'</span>) <span class="k">break</span>

  <span class="k">if</span> (YOUR_COUPON_API) {
    <span class="fn">fetch</span>(<span class="s">\`<span class="v">${YOUR_COUPON_API}</span>/<span class="v">${couponCode}</span>\`</span>)
      .<span class="fn">then</span>((res) => res.<span class="fn">json</span>())
      .<span class="fn">then</span>((res) => {
        <span class="k">if</span> (res.success) {
          window.<span class="fn">alert</span>(<span class="s">\`<span class="v">${res.percent}</span>% 쿠폰을 다운로드 받았습니다.\`</span>)
        } <span class="k">else</span> {
          window.<span class="fn">alert</span>(<span class="s">'쿠폰이 모두 소진되었습니다.'</span>)
        }
      })
      .<span class="fn">catch</span>(() => window.<span class="fn">alert</span>(<span class="s">'쿠폰 다운로드 중 오류가 발생했습니다.'</span>))
  } <span class="k">else</span> {
    location.href = <span class="s">\`/coupon/download/<span class="v">${couponCode}</span>\`</span>
  }
  <span class="k">break</span>
}</pre>
          </div>
        </div>
      </div>

      <!-- custom -->
      <div id="panel-meta">
        <div class="tab-panel-content" style="border-radius:0; border-left:none; border-right:none; border-bottom:none;">
          <div class="panel-desc"><strong>어드민에서 JSON 형태로 저장한 <code>metaData</code>를 파싱</strong>하여 쿠폰 ID, 할인율 등 임의 데이터를 처리합니다. metaData 예시: <code>{"couponId":"1","title":"쿠폰1","discount":"10"}</code></div>
          <div class="code-block-flat">
            <div class="code-header"><span class="code-lang">JavaScript — 구조 참고용</span><button class="copy-btn" onclick="(function(b){var p=b.closest('.code-header').nextElementSibling;if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button></div>
            <pre><span class="k">case</span> <span class="s">'sauceflexMoveCoupon'</span>: {
  <span class="k">const</span> { metaData, couponType } = jsonData.params
  <span class="k">if</span> (couponType !== <span class="s">'custom'</span> || !metaData) <span class="k">break</span>

  <span class="k">const</span> { couponId, title, discount } = JSON.<span class="fn">parse</span>(metaData)

  <span class="k">if</span> (YOUR_COUPON_API) {
    <span class="fn">fetch</span>(<span class="s">\`<span class="v">${YOUR_COUPON_API}</span>/<span class="v">${couponId}</span>\`</span>, {
      method: <span class="s">'POST'</span>,
      body: JSON.<span class="fn">stringify</span>({ discount })
    })
      .<span class="fn">then</span>((res) => res.<span class="fn">json</span>())
      .<span class="fn">then</span>((res) => {
        <span class="k">if</span> (res.success) {
          window.<span class="fn">alert</span>(<span class="s">\`<span class="v">${discount}</span>% <span class="v">${title}</span> 쿠폰을 다운로드 받았습니다.\`</span>)
        } <span class="k">else</span> {
          window.<span class="fn">alert</span>(<span class="s">'쿠폰이 모두 소진되었습니다.'</span>)
        }
      })
      .<span class="fn">catch</span>(() => window.<span class="fn">alert</span>(<span class="s">'오류가 발생했습니다.'</span>))
  }
  <span class="k">break</span>
}</pre>
          </div>
        </div>
      </div>

      <!-- apiDownload -->
      <div id="panel-api">
        <div class="tab-panel-content" style="border-radius:0; border-left:none; border-right:none; border-bottom:none;">
          <div class="panel-desc"><strong>API URL을 어드민에 등록하면 브릿지 이벤트 구현 없이 소스라이브 플레이어가 자동으로 API를 호출</strong>합니다. 고객사 API가 아래 응답 규격을 준수하면 플레이어가 결과를 UI에 직접 표시합니다.</div>
          <div class="code-block-flat" style="background:transparent; border-top: 1px solid var(--border);">
            <div class="table-scroll" style="margin-bottom:0;">
            <table class="status-table" style="border-radius:0; border:none; margin-bottom:0; min-width:480px;">
              <thead><tr><th>HTTP 상태</th><th>상황</th><th>플레이어 표시 문구</th></tr></thead>
              <tbody>
                <tr><td class="status-200">200 OK</td><td>정상 다운로드</td><td>"쿠폰이 다운로드 되었습니다."</td></tr>
                <tr><td class="status-409">409 Conflict</td><td>이미 다운로드한 쿠폰</td><td>"쿠폰이 이미 다운로드 되었습니다."</td></tr>
                <tr><td class="status-410">410 Gone</td><td>쿠폰 소진</td><td>"쿠폰이 소진 되었습니다."</td></tr>
                <tr><td class="status-etc">기타</td><td>오류 발생</td><td>"관리자에게 문의하세요."</td></tr>
              </tbody>
            </table>
            </div>
          </div>
        </div>
      </div>

    </div>
  </div><!-- /cpanel-web -->

  <!-- Android 패널 -->
  <div class="env-panel" id="cpanel-aos">
    <div class="code-block" style="margin-bottom:12px;">
      <div class="code-header">
        <span class="code-lang">Kotlin — SauceflexBridge.kt</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-header').nextElementSibling;if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="k">class</span> <span class="fn">SauceflexBridge</span>(
    <span class="k">private val</span> context: Context,
    <span class="k">private val</span> activity: Activity?
) {
    <span class="p">@</span><span class="fn">JavascriptInterface</span>
    <span class="k">fun</span> <span class="fn">sauceflexMoveCoupon</span>(payload: String?) {
        <span class="k">val</span> params     = JSONObject(payload ?: <span class="s">"{}"</span>)
        <span class="k">val</span> couponType = params.<span class="fn">optString</span>(<span class="s">"couponType"</span>, <span class="s">""</span>)
        <span class="k">val</span> linkUrl    = params.<span class="fn">optString</span>(<span class="s">"linkUrl"</span>, <span class="s">""</span>)
        <span class="k">val</span> couponCode = params.<span class="fn">optString</span>(<span class="s">"couponCode"</span>, <span class="s">""</span>)

        <span class="k">when</span> (couponType) {
            <span class="s">"link"</span>, <span class="s">"newWindow"</span> -> {
                <span class="k">if</span> (linkUrl.<span class="fn">isEmpty</span>()) <span class="k">return</span>
                activity?.<span class="fn">runOnUiThread</span> {
                    <span class="k">val</span> intent = Intent(Intent.ACTION_VIEW, Uri.<span class="fn">parse</span>(linkUrl))
                    context.<span class="fn">startActivity</span>(intent)
                }
            }
            <span class="s">"download"</span> -> {
                <span class="k">if</span> (couponCode.<span class="fn">isEmpty</span>()) <span class="k">return</span>
                <span class="c">// 자사몰 쿠폰 API 호출 후 결과 처리</span>
                activity?.<span class="fn">runOnUiThread</span> {
                    Toast.<span class="fn">makeText</span>(context, <span class="s">"쿠폰이 발급되었습니다."</span>, Toast.LENGTH_SHORT).<span class="fn">show</span>()
                }
            }
            <span class="s">"custom"</span> -> {
                <span class="k">val</span> metaStr = params.<span class="fn">optString</span>(<span class="s">"metaData"</span>, <span class="s">""</span>)
                <span class="k">if</span> (metaStr.<span class="fn">isEmpty</span>()) <span class="k">return</span>
                <span class="k">val</span> meta     = JSONObject(metaStr)
                <span class="k">val</span> couponId = meta.<span class="fn">optString</span>(<span class="s">"couponId"</span>, <span class="s">""</span>)
                <span class="c">// couponId로 자사몰 쿠폰 API 호출</span>
            }
            <span class="s">"apiDownload"</span> -> {
                <span class="c">// 플레이어가 자동 처리 — 브릿지 이벤트 구현 불필요</span>
            }
        }
    }
}</pre>
    </div>
    <div class="code-block" style="margin-bottom:0;">
      <div class="code-header">
        <span class="code-lang">Kotlin — WebView 등록</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-header').nextElementSibling;if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre>webView.<span class="fn">addJavascriptInterface</span>(<span class="fn">SauceflexBridge</span>(context, activity), <span class="s">"sauceflex"</span>)</pre>
    </div>
    <div class="note-info" style="margin-top:12px; margin-bottom:0;">
      ⚡ <span><code>apiDownload</code> 유형은 플레이어가 직접 API를 호출하므로 <code>@JavascriptInterface</code> 구현이 필요 없습니다.</span>
    </div>
  </div><!-- /cpanel-aos -->

  <!-- iOS 패널 -->
  <div class="env-panel" id="cpanel-ios">
    <div class="code-block" style="margin-bottom:12px;">
      <div class="code-header">
        <span class="code-lang">Swift — WKWebView 등록</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-header').nextElementSibling;if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre>contentController.<span class="fn">add</span>(<span class="k">self</span>, name: <span class="s">"sauceflexMoveCoupon"</span>)</pre>
    </div>
    <div class="code-block" style="margin-bottom:0;">
      <div class="code-header">
        <span class="code-lang">Swift — ViewController.swift</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-header').nextElementSibling;if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="k">func</span> <span class="fn">userContentController</span>(
    _ userContentController: WKUserContentController,
    <span class="fn">didReceive</span> message: WKScriptMessage
) {
    <span class="k">switch</span> message.name {
    <span class="k">case</span> <span class="s">"sauceflexMoveCoupon"</span>:
        <span class="k">guard let</span> body = message.body <span class="k">as</span>? String,
              <span class="k">let</span> data = body.<span class="fn">data</span>(using: .utf8),
              <span class="k">let</span> params = <span class="k">try</span>? JSONSerialization.<span class="fn">jsonObject</span>(with: data) <span class="k">as</span>? [String: Any]
        <span class="k">else</span> { <span class="k">return</span> }

        <span class="k">let</span> couponType = params[<span class="s">"couponType"</span>] <span class="k">as</span>? String ?? <span class="s">""</span>
        <span class="k">let</span> linkUrl    = params[<span class="s">"linkUrl"</span>]    <span class="k">as</span>? String ?? <span class="s">""</span>
        <span class="k">let</span> couponCode = params[<span class="s">"couponCode"</span>] <span class="k">as</span>? String ?? <span class="s">""</span>

        <span class="k">switch</span> couponType {
        <span class="k">case</span> <span class="s">"link"</span>, <span class="s">"newWindow"</span>:
            <span class="k">guard</span> !linkUrl.<span class="fn">isEmpty</span>(), <span class="k">let</span> url = URL(<span class="fn">string</span>: linkUrl) <span class="k">else</span> { <span class="k">return</span> }
            DispatchQueue.main.<span class="fn">async</span> { UIApplication.shared.<span class="fn">open</span>(url) }

        <span class="k">case</span> <span class="s">"download"</span>:
            <span class="k">guard</span> !couponCode.<span class="fn">isEmpty</span>() <span class="k">else</span> { <span class="k">return</span> }
            <span class="c">// 자사몰 쿠폰 API 호출 후 결과 처리</span>
            DispatchQueue.main.<span class="fn">async</span> {
                <span class="c">// 발급 완료 Toast 또는 Alert 표시</span>
            }

        <span class="k">case</span> <span class="s">"custom"</span>:
            <span class="k">guard let</span> metaStr = params[<span class="s">"metaData"</span>] <span class="k">as</span>? String,
                  <span class="k">let</span> metaData = <span class="k">try</span>? JSONSerialization.<span class="fn">jsonObject</span>(
                      with: metaStr.<span class="fn">data</span>(using: .utf8)!) <span class="k">as</span>? [String: Any]
            <span class="k">else</span> { <span class="k">return</span> }
            <span class="k">let</span> couponId = metaData[<span class="s">"couponId"</span>] <span class="k">as</span>? String ?? <span class="s">""</span>
            <span class="c">// couponId로 자사몰 쿠폰 API 호출</span>

        <span class="k">case</span> <span class="s">"apiDownload"</span>:
            <span class="k">break</span> <span class="c">// 플레이어가 자동 처리</span>

        <span class="k">default</span>: <span class="k">break</span>
        }
    <span class="k">default</span>: <span class="k">break</span>
    }
}</pre>
    </div>
  </div><!-- /cpanel-ios -->

  <div class="note-info" style="margin-top:12px;">
    ⚡ <span><strong>API 다운로드 필수 파라미터:</strong> 플레이어가 API 호출 시 <code>couponCode</code>(쿠폰 식별값)와 <code>accessToken</code>(고객사에서 모비두에 전달한 토큰)을 자동으로 포함합니다. API 서버는 두 값을 검증해야 합니다.</span>
  </div>
</div>

<!-- 다음 단계 -->
<a href="/docs/saucelive-player-web-bridge-reward" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🎁 리워드 연동 — 리워드 달성 후 처리 흐름 구현하기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
