---
title: 상품 클릭 연동
icon: 🛒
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
<title>상품 클릭 연동 — 소스라이브 플레이어</title>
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
  display: flex; gap: 8px; flex-wrap: wrap; margin-top: 14px;
}
.meta-chip {
  display: inline-flex; align-items: center; gap: 5px;
  font-size: .75rem; font-weight: 600;
  background: var(--bg); border: 1px solid var(--border);
  border-radius: 20px; padding: 4px 10px; color: var(--text-mid);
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
  content: '';
  display: inline-block;
  width: 3px; height: 18px;
  background: var(--brand);
  border-radius: 2px; flex-shrink: 0;
}
.section-sub {
  font-size: .92rem; color: var(--text-mid);
  margin-bottom: 16px; line-height: 1.7;
  padding-left: 11px;
}

/* ── CSS-only 탭 ── */
.tab-wrap { margin-bottom: 0; }
.tab-inputs { display: none; }
#tab-same:checked ~ .tab-wrap .tab-panels #panel-same, #tab-new:checked ~ .tab-wrap .tab-panels #panel-new, #tab-custom:checked ~ .tab-wrap .tab-panels #panel-custom{ display: block; }
.tab-panels > div { display: none; }

.tab-nav {
  display: flex; gap: 0;
  border: 1.5px solid var(--border);
  border-radius: 10px 10px 0 0;
  overflow: hidden;
  border-bottom: none;
}
.tab-nav label {
  flex: 1; padding: 10px 16px;
  font-size: .85rem; font-weight: 700;
  color: var(--text-light);
  background: var(--bg);
  border-right: 1px solid var(--border);
  cursor: pointer;
  transition: background .15s, color .15s;
  text-align: center;
  user-select: none;
}
.tab-nav label:last-child { border-right: none; }
.tab-nav label:hover { color: var(--text-dark); background: var(--surface); }

#tab-same:checked ~ .tab-wrap .tab-nav label[for="tab-same"], #tab-new:checked ~ .tab-wrap .tab-nav label[for="tab-new"], #tab-custom:checked ~ .tab-wrap .tab-nav label[for="tab-custom"]{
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
  border-radius: 10px;
  overflow: hidden;
  margin-bottom: 16px;
}
.code-block-flat {
  background: var(--code-bg);
  overflow: hidden;
  margin-bottom: 0;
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
  padding: 18px 20px;
  overflow-x: auto;
  font-family: 'SF Mono', 'Fira Code', 'Cascadia Code', monospace;
  font-size: .84rem; line-height: 1.75;
  color: var(--code-text);
}
.c  { color: var(--code-comment); font-style: italic; }
.s  { color: var(--code-string); }
.k  { color: var(--code-key); }
.v  { color: var(--code-val); }
.fn { color: #fde68a; }
.p  { color: #94a3b8; }

/* ── 패널 내 설명 영역 ── */
.panel-desc {
  padding: 16px 20px;
  background: var(--surface);
  font-size: .88rem; color: var(--text-mid);
  line-height: 1.7;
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
  padding: 11px 14px;
  border-bottom: 1px solid var(--border);
  color: var(--text-mid); vertical-align: top; line-height: 1.6;
}
.param-table tr:last-child td { border-bottom: none; }
.param-table tr:hover td { background: var(--bg); }
.param-table td:first-child {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .82rem; color: var(--brand); font-weight: 600;
  white-space: nowrap;
}
.param-table td:nth-child(2) {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .8rem; color: var(--dev); white-space: nowrap;
}
.param-table td:nth-child(3) {
  font-size: .8rem; text-align: center;
}
.badge-opt {
  display: inline-block; font-size: .7rem; font-weight: 700;
  padding: 2px 7px; border-radius: 20px;
  background: var(--bg); border: 1px solid var(--border);
  color: var(--text-light);
}
.badge-req {
  display: inline-block; font-size: .7rem; font-weight: 700;
  padding: 2px 7px; border-radius: 20px;
  background: var(--brand-light); border: 1px solid var(--brand-border);
  color: var(--brand);
  white-space: nowrap;
}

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
#penv-web:checked ~ .env-tab-nav .env-tab-label[for="penv-web"], #penv-aos:checked ~ .env-tab-nav .env-tab-label[for="penv-aos"], #penv-ios:checked ~ .env-tab-nav .env-tab-label[for="penv-ios"]{
  background: var(--surface); color: var(--brand);
  border-bottom: 2px solid var(--brand);
}
#penv-web:checked ~ #ppanel-web, #penv-aos:checked ~ #ppanel-aos, #penv-ios:checked ~ #ppanel-ios{ display: block; }
@media (max-width: 640px) {
  .env-tab-label { font-size: .75rem; padding: 9px 8px; }
}
@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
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
[data-color-mode="dark"] .sl-wrap .intro p{ color:#c4d2e0; }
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
}
</style>
</head>
<body>
<div class="sl-wrap">
<!-- 인트로 -->
<div class="intro">
  <p>플레이어에서 상품을 클릭했을 때 <code>sauceflexMoveProduct</code> 이벤트가 전송됩니다. 이벤트를 수신하여 현재 창 이동, 새 창 열기, 상품 코드 기반 커스텀 라우팅 등 자사몰에 맞는 동작을 자유롭게 정의할 수 있습니다.</p>
  <div class="intro-meta">
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 15분</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: <a href="/docs/saucelive-player-web-bridge" style="color:var(--brand);font-weight:700;" target="_blank" rel="noopener noreferrer">브릿지 이벤트 연동</a> 완료</div>
  </div>
</div>

<div class="section">
  <div class="section-title">플레이어 상품 목록</div>
  <div class="sl-shot" style="margin:14px 0;text-align:center;">
    <img src="data:image/jpeg;base64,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MzjH/jRf9Cf5q7x/5mcY/wDGi/6EHQsjvTI71z3/ADV3j/zM4x/40X/Qn+au8f8AmZxj/wAaL/oQdCRQ/DtjrbDbG0U17rLs9r3O85r8OlOTnBLcDA5DZSemo+0i/If3QXUVrTUfaRfkP7ppqPtIvyH90F0jIwVb82g+xj/KFTTUfaRfkP7ppqPtIvyH90Ht0bHHLmtPiFVrGs9FoHgFb01H2kX5D+6aaj7SL8h/dB7kijlxrY1+DkahnCq5jXt0uaHDuIyremo+0i/If3TTUfaRfkP7oPTYImEObEwEciGhe1a01H2kX5D+6aaj7SL8h/dBdRWtNR9pF+Q/ummo+0i/If3QXUVrTUfaRfkP7ppqPtIvyH90F1Fa01H2kX5D+6aaj7SL8h/dBdRWtNR9pF+Q/ummo+0i/If3QXUVrTUfaRfkP7ppqPtIvyH90F1Fa01H2kX5D+6aaj7SL8h/dBdRWtNR9pF+Q/ummo+0i/If3QXUVrTUfaRfkP7ppqPtIvyH90F1Fa01H2kX5D+6aaj7SL8h/dBdRWtNR9pF+Q/ummo+0i/If3QXUVrTUfaRfkP7ppqPtIvyH90F1Fa01H2kX5D+6aaj7SL8h/dBdRWtNR9pF+Q/ummo+0i/If3QXUVrTUfaRfkP7ppqPtIvyH90F1ERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREEZxReHcP8O3K7MhEzqOnfMIy7AcWjOMrl3Cfl2uHEFXXwz2WliFLb6itaY53HUYm50nI5FdJ43npabhC8zVtJ55TMo5XS0+ss6VunduobjPeuHcAX/hKavuopeDHUrm2ire930nLL0kYYC5mCNtQ21cwg3Hyd+Wuv404op7NU2elpmTRSP6SOZziC1ueRC62vn/yP3vhes44pILbwi621ToJdFSblJNoAbkjS4AbjbK+gEBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERBiXa1016tlVbaxrn09VE6GQNcWktIwcEclqVl8jfClhmqZqSCsLqmmkpH9JUud9XIMOx3HHat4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ts4uttuElVcaaaQurG9MIY5iYvSe8u6hzp1DBc7AJXWhyQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERATCIgjrHYKHh2mmp6Bj2snqZauQveXOfJI8ucST7z+AwFIoiAqFocC0gEHYg9qqiDEjs9uikbJHQUjHtOWubC0EHvBwstEQEREBEWOzpZwZBKWAkgNDQdgcdqDIRWehl/wBZd+Vv7J0Mv+su/K39kF5FZ6GX/WXflb+ydDL/AKy78rf2QXkVnoZf9Zd+Vv7KsTniR0T3asAODsY2Of2QXUREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBQdbX3Wqu89vtbqKDzWFk0j6qNz+lLy4Na0NIwOocu35jbYqcUVerK+tfFXUEzaW6UwIhmIy17TzjkH8zDjlzBwRuEGC+6X23yUVRco7c2GqqGUzqWAudJEXnDSJCQH78xpG2SDtvsagrXaq2srWXi+NjbVMBFNSRv1x0gIwSDganntdgYGw7SZ1AREQEREBERAREQEREBWaP1A8XfMq8rNH6geLvmUGo8XcZXnhujudyhpLDU0NDG6UB9ycyd4aMkaRGQHZyAMqK4l8rs1jrK2njtEToaZ4j87fVDQXCKGV2WgZDQ2bnnmFM3bya2W5cS2u7NtNnbDTecmqidRsJqXSNAa47YJBBOT3qzffJPZLoaiajElDUylhboe4wRYEbSWwghoJZE1u3cghYfLDVPjsT/ouklbcnPc57axjBo6R8bCwOO2XBm78NOSASdlnx+U2rdwbVcRRW2iqzb5axlfCytERp+hkc1rcFrsvc0A423I7wsi1+Su3st9FFc5ppZ4NTZvN5XRxVUYqHzMZI3+YNc8n8T2HCybR5O6aK22+lu876wUNZU1ggY4tp5ZJJ3Ssc9n85ZqGM7Z3xywEhw1xHU3u6XqjqKRlMLfLTxtbkl31lPHKQ7syC8jbuU23/vb/AP02/NyibLYJbXfb/cXzRvZdKiKaNjQQYwyFkZB792k/ipZv/e3/APpt+bkF1ERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQFjxmSBpj6F7wCSHNI3BOe0rIRBa6Z/wDq8vxb+6dM/wD1eX4t/dXUQWumf/q8vxb+6dM//V5fi391dRBa6Z/+ry/Fv7pE17pXyvboyA0NJ32z+6uogIiICIhOASgoXNbzIHiVTpWe234rWayqdK98sr8NGeZ2AUay8U75NHWaCcBx5KyMcyhN28dKz22/FOlZ7bfitVyqrnA5tp6Vntt+KdKz22/FaqVROBzbX0rPbb8U6Vntt+K1RE4HNtfSs9tvxTpWe234rTqytprdSy1dZPHT08TdT5JHaWtHeSuR8QfxM8MW6uZS2ulqbkwOIln9WwDvbnd36JwOb6N6Vntt+KdKz22/FfKtF/FdTav9O4ckDNZBME+SG9+CNyut8G8f2PjqiNTaqg6mnS+CXAkYfeO738k4HN0/pWe234p0rPbb8VqhVE4HNtnSs9tvxTpWe234rU0Tgc22dKz22/FOlZ7bfitTyqpwOba+lZ7bfinSs9tvxWqKoKcDm2sOa7kQfAqq1inqH08rXscRvuO9bODkA96jMaSidi89Iz22/FRt6qHs0RNJaHDJx2rCpbdPVs1tIa3sLu1divrbk296T/Ss9tvxTpWe234rW6imlpZNEgwewjkVZK7wc5tq6Vntt+KdKz22/FaoicDm2vpWe234p0rPbb8VqionA5ts6Vntt+KdKz22/FaoqhOBzbV0rPbb8U6Vntt+K0e63mmtEbX1DvS7ARnHetUrOPql9YBb6Yvg7SRkj8FXe1adylXduodj6Vntt+KdKz22/FcxtPGMVa4xTDTI3c7Fv6FbGyRsjQ5pyCpU43jcS5aZr3Da+lZ7bfinSs9tvxWqFFLg5zbX0rPbb8U6Vntt+K1RVynA5tq6Vntt+KdKz22/FarlVynA5tp6Rh/nb8V6WqaiFO2iofPA5rySWHGSuTXTsW2zkRFFIVHeifBVVHeifBBp1fC6enljZ6R5e9QDaWZ79AjdqzjkvPlO4uk4F4Iu1/hibNPTMAhY4dUvc7S0n3AnK+SLZ/EJ5Q6C9tuU1+nq49eqSkmA6F7c7t04292OS0Rk4+lPDb7cjaWRtaTkgAL0sS0XBl2tVHcI2ljKqBkwaebQ5oOP1WWVxxQoiFAyiogKDg38TnGc1LBR8KU40sqGCqqX97QcNb8d1yrgzyT1HFNIblW1b4IXbxsYNyF1f+I3hKovnEPDEtOB/pZdROIO4OdWcd2Mq/ARwvHBa45bcxjcRsjfIRI7A+GVl8nLNYiK9tfi4otMzbpwvivhF/D1W+nZI6ZrCOs4b8srI8nPFc/CfGluuzOkMWsQzMY7GphIBHv78LrXGXCkFZRvqZJqan6VxIknJGNueVqsvkhrbfW2F2qnqILjWxwh0DiQ05yc59wKYM/KNT275GDjO69PqqKVs8LJWHLXgOB9xXpUawRsDG7NaMDwVVqYxERACqqJlBVAmUyg9DmFtTPQb4BaoDuFtbPQb4BV3WUQ999dF90/NZdsqonUrI9TWuYMEErEvvro/ulfH/ly8uPFlNxvX2GxXKa1UNtk6E9BgPmeANTnHuzyCf4n+T6/vNTHM9jI3B2jOSFGlcb/AIcvKjeOP7TcaG+yec1ttLC2q0gGVjs+ljbUCOfbldjUq9I27ERFJEVEKIKqoVFUIOb8XwSXK+6ZMvjjka3RnbA57K70kMJbG0NZ3ABX5C6urn1TwGvIc0tH8pzuP0UU20RWqskrJbhVSB5BLJ5ssaeWw7F5N53aZethpMRqUvE2mrmPp3kayCGntaewhbTw857rTAZB18YPvK0uG2mS+Q11PcJwwDeGJzTGXcjkY5reLQwx0hYWkBr3Y94zn+qv8ePrU+VH0s0qiqVQre88RUyq5QFXK85TfvQesqZsXq5fvD5KD371NWD1Uv3h8lG3SVe0qiIqloqO9E+CqqO9E+CDQuKLLbeIbDcLXd2tdQVMTmTZdp0t56s9hHPPuXzBw/5G/J1PxfHTTcdPrKISgMgNKYum32YZScb8sgbr6K8p1vrrpwPd6W3B7ql8WQxnN7QQXNHiF8rUtDV1tayjpoJZKqRwYyNrTq1eHYrZhXV9mwxR08McMTAyONoYxo5NAGAF7ysS1Qz01ro4ap2ueOBjJHd7g0A/qspSRkVCqqiOCBFUINR42tctXcbRViNphppS9zjzBwQB+qhqumpXRGSWCNzm75c3ke9dFlhZOwxyNDmu5grn97hliFRTwShkrSWhxbqx+C87y8ep5PT8PJExw/DChdQ3SCCMhs7idTWvYfR5E7j9FsYtPSfRoFO17o6xkpBOAxoByf1WscL0NwjriZa10rAes17Ac/iOS6VRNZIzpAAcHAPcq8FN29NHlXikflkFFUryV6rxAqiJlBVVXlVygqiplMoK9o8VtrPQb4BaiDuPFbcz0G+AVd1lEPffXR/dK+Y/L55OeBqziIXWr4n+hLtVgOngbTmoEoGweWtILTgfjhfTl99dH90r4z8uFruVu8ot1qK9kvRVcglp5SDpfHgYAPu5YUqxuHJn27n5D+D+FuFeFXScNXL6W88eHVFaRpc9w5N0/wAoGeR710VcR/hjtVzpbZeK+ojlioKp8YgDwQJHNzqcPduBlduXdIyIiLrihRVRAVQqKvJBrN3tbaGodNETonJJaRyctYvba2dmimjp3Abl0uTjwC3Pih7fNo2a+vqzpz2d61OZsr9LWOd1jjAXmeREVvqHreNeZrEyz+EqesYwOrKeBpwS18W2T7x3+9bpBH0MTWE5I5qLslH5s1kbnl+luRq7FLlafGr62y+Xk5W0oqFVVFqYxERAREQFM2D1Uv3h8lDKZsHqpfvD5KNukq9pVERVLRUd6J8FVUd6J8EGqSHTqPcsGOnpoql1Sylp2TO5yNjaHH8cZWa8atQ7yjrfUMZrdG8M78Kdt/ZzHx1Owbog2CKxVIiIjhhF4lmZA3U84CjZ7vJnTAxo/wATt12KzJMxCTnnipoXzTPDI2Auc4nkAudS1sd+MldGDGJXuwGu9+FstUZK5j2VDy5rmlvLYZGOS0a30FVYKya3vJkp5XGSJ2PRPa3+oWTzqTFIavCvHOUvaYfNxI4yPz79lO8PcRCe51lu0gwU4b9cD6LyMkHv7FrVRDWOj00/rJDpb7vep2yWiGz0fRsGXu3keebj7ys/hY7WtuOoafNyViup7lt4IIyCCO8LyVAhzozmN7m/dOFlU9xkacSO1D3816s0l5UWhJlUQO1NDh27qhUElVVeQqoKomU7EAcx4rb2eg3wC08cx4rcGeg3wChkWVQ999dF90/NardTDVu6CamgnYw8pow8Z/ELar766L7p+a16qoDLIXxuAJ5gqePX3Qyb36e7fOJIuj0NZ0YwA0YGPcOxZSsUlKKZhycuPMq+uz36Rjr2IiLjoqOcGjJVVbkIJwUHh1SR6Lc+Kt+cvc7Dth4L05nI96oV11rdfb3UVTK95c6KQ5a7mB7liU7NVXHpOzXZytvB2wWgg9hVo223SPEjqVmvvGR8lkv4szO6tePyNRqXq3Nc6TI7jq9w7FmkrxHpjYGRNDG+5ehpwcb4V+OnGNM+S3KdhRUBDuSFTQVVMqiI4rlFREHpTNg9VL94fJQim+H/AFU33h8lG3SVe0qiIqloqO9E+CqqO9E+CDW6HQK2PpMadR5962I4wdWMY3ytWPM+K9uqZnM0OleW9xKsmu1cW08yaekdp9HJx4LyiKaAhIaCTyCBY1xl6ODAO7kiNksCuqDO/wBw5BY2B3FVHWK96cLRHpVvbwCR2FY1ZQxVzA2QOBactcDgtKyyvJSYiY1JEzE7hYp6SOnAI3dy1Hmr+QqHZUylKVpGqxqC15tO7SqclGM62XcgCV6jZrcAThe63ELSTs1zcArriUpJBJAO8DP4K4o6nqPN3Q55YDHDxUidtlTeNTtZWfQiplMqCSqEoqFIdVb6QW4M9BvgFpzfSHitxZ6DfAKGROqGvvr4vun5qMUnffXxfdPzUYu16Rt2IiplSRVymVREFTyVhyunkrbhkIPIcHR47QV4klZEwvkcGtHaVRjus4fisevhkl6B8fW6GUSFmcahgj+ufwSBejqYXvDRKwuIJAzvtzXvpo3Y0Pa7PLBCj44qk1gnMZcMPaG5GQDjHyXian6N8wfHLhzj6EeTjRjIPYpm0zEdTchUc7o35/ldzUTRtkiiDXNwRLp6uW9INhrA7D3jxUpIMMx71yY07E7XI2nW0Dl6R+Kuzt0yeO6tRyNbgdrW9b47K/UDZp7cBckWUVEXHFUVEQVU3w/6qb7w+Sg1OcPepm+8Pko26Sr2lURFUtFR3onwVVR3onwQaoRufFUwvTh1j4qmFepUwq4TCI4EhoLicADJKiJ5fPiJGH6s8j7lc4grPNqPo2nrzdUe4dq11t6ZQwGCTO/okb/gq/n1rkikrfkWtjm8MqruEUFQ2KMajqAOFnlwc3I7Dg+4pw/aQxgrqhuZZOswH+Ud/ivLWES1Q7DM53xWqJj7M2pjt5JXklVLcHCoVJF5TIVDuNl5B3wVJxl0rNT1GXy5sffI7W0n6ljJ3/iDsp+liDJTHjk3IWnXiKVnGskzmno307GB3+LJ2+C5Hbs9JrpXSyDfluthzkA94BWtRvjhaS97Wn3lbBTSiSniPc0AqvLMdJ44ntdRUymVUmqiplMoKjmPFbiz0G+AWnA7jxW4s9BvgFXdZRDX318X3T81GKTv3r4vun5qLUq9I27ERFJEREQUdyVs8l7kMoaej0EjkHfuoiS/zRPdHNRsD2nBAf8A2UbXivadaTbpl5Dapo9sH4he3bBQknEEFVcqKnbHJHM+bYbEEaTlTTzslbRb3DlqzXtbkndS0ss4jdIWDIa0buPco2hvFdJc20VfSRROkj6Rjo35wO4jsU2zqMBUTw/RRNNVVdNHUzSSvBlaDsM+jura61KE72mYz9QHdzsJKNQx2gr1G3/RX+5wVi4TClpZZ87huB4nYKKUPNMeml0t5F2SVIz9b4LAtkZjawYOcblSDwcAo6xER4w4juVFxFVFTKZQVypzh71M33h8lBZU5w76mb7w+SjfpKvaXREVS0VHeifBVVHeifBBqbj1j4pqRw6x8VTCvUq6lVecL0g1fisv87j326Lb4qD4Ztxq7w2Std0sQzpafa7Fs3FUR0QTAbDLCoGzT+bV47g4FeXmjWbcvVwTvDqG9qE14rKlmOTg4fiP7KayCoWYaa1z/aGk/HI/qvXxvHuo8bk96tFXXEq0d1bCDyOa8yRkbqvarzXsceieMHsKk4kqV3Sxwzg9bGk+Kg+KqUuZXyR5DxAyQEdml37Eqbt0fQtfGTkF2WpUwMmqJWPGWvi0HwKqv1KyncS0mgc1z2E757Tut0ohiEBaHRxTUlXNTyDeCQsB78dq3yjPV0nmGheT4+4ye3reTETj9MhERei8sREQVHMeK3JnoN8AtNHMeK3JnoN8AoXWUQ1+9fF90/NRalL96+L7p+aiiu16Rt2qiplMqSKqKmUygqFrV5aW3CX3gH9FsoKguIIS2eOYcnN0n8Fn8mN0X+POrtUoWPbxjRdIMMDZHN97tOP3W9uydIK0m7sdiGthA6ekf0rPeO0fBbhQ1ArYYZx6LmB3xUfFn6dLPJj3Es17QY9J3BGCrVBQU1AxzaaJsTXnJDeRPerhJKusGGha/wBmXS9A0aXNPIqF4pc6ntM0jMF0LmSAHkTqHP4qWc+SOJ74mhzgNgeWVCX/AKSo4eqHu3kcA534OHJRtOqzpKn6oYVDxHVTVDWl0bWkcmtWydI97QS4nIytFooTGWyd5W7wE9Aw+5ZcGS1rTuWjyMcViJq9qhQotbIoiIgKd4c9TN94fJQRU7w56mb7w+SjfpKvaXREVS0VHeifBVVHeifBBqbj1j4qmVV3pHxVFaqMplFTKDHuVIK+ikg5OIy09xHJaHJqpagOcC1zXaXDuK6JlaxxTbgJhUMG0uzvvBZfJx7jnH2a/Eyatwn7tho5hPSQyg+kwFR0gzI8O7yP1VrhOrEtA6ncevA7BHuK1Pjfym2/g3iYW+vgkMEkLZHSx7ljjnbC2ePblWJZM9eNphth95Vt+3Ja1bvKdwnd2A012iBIzpk6pHiFOsraeoaHxTxSNcMghwOVo0z7ZGkSdYcxzC91MRIEjeYWC6rjifkyBjhvzWVBeqKRn1tTT6fa1gfouiVpZRUwNmYMOaeuAr8gBm1d4WuxcW2G3S1BfdaNjBv6wHbmdgprzgS0rqmJwMTo+kjI7RpyCq7+k6+2nGoFVdJ5RjS+Y/AHH9FuFEQ+PX3hc9tE3SsY4cyc/quiUTOjpmN9wXk4PqyzL1vI+nFEL6oiL0XmK5TKoiCoO48VubPQb4BaYPSHitzZ6DfAKu6yiGv3r4vun5qKUpf/AF0X3T81FKVekbdiIikiIiICxrnCKijezbWOs0duQslco8uHSPmtJgrpaOaAPkY9kmggkjl79k4cvpg5cfqbE9mvLSMhwwVLcNhzYBT46kQDQc9i1Hg69m9WWGWWVslVD9VOQebh/N+I3Uf5QfKRdPJ55jJbbVS1kdfqaZZ5HBsb242wO8HvWPDWaZJrLblmL44tDreANu1exkjbdcCvvlt4qdb2SWuK204dAHyvc3VJE/tADjjHcQtYrPK7f6q40kjLzchTyMiZI3UGDWW9fGOW+SFtiJljmX1DNBK6J2eqPecZWDc2hllqW7ECM7hfNTLhfqeR1z+mqmonwWhss79we8ZXeuDah108n1KXu1vNK6NxJycjK7fHMRuXK3jbHgbqdEwcshbfEMRNHcFqFm+vlhz2jK3AbABYfGj3Lb5M+ogKFUJTK2MQiZVMoKlTvDnqZvvD5KByp7hz1E33h8lG/SVe0uiIqloqO9E+CqqO9E+CDUnHrHxVMo49Y+JVMq1UrlUTKZQFi3SjNdRSRDGv0m57wslMrsxuNSRMxO4c4mlqaGeSSmfLBUgaSGnGfcVzzi/zTiiqkmuzdc7fqzIDg7bb9y7dxJZTWxec0rB5yzmB/OP3Xz3e6/oaupZoHSF5PWZkDf5rnhYpra0T0s8zLF6VmO2tvs1FZIKyppZD1onQsD3AkZI38D2H3L1Tx18FgjpqS5CkMUrpZCZXgFuBjONsgA/FZsTvPWOinaHMG4HcvYoqVzzFIwAEbnkt84In9mCMswhKziC8utVfHU8SGrD3RdHH0jyRh2TuWjGyvXK0VnElyNZR1fm1LPG3Q0k7kDDiMe/5q5JZqGtrqp0Do5Q52oNOwAwNlKsjmpYGthpyC32SDgdmFyMOvu7OTbL4ItLbA+tE1S2pNVA+ncJIyMNdsXA88r6E4Xk1cH0Osk6KXQSeeGgj5BcAtdXUTvGwDx2GHH9V2G2Xc0Hk2qauTAc1kjW42yXHA+a5nxxGPlDuG9pvxlG8JRecywtG7S79F0po0tAWh+TuLpDrx6tg+K31eP4tfc2er5dvUVETKLawiIiCo9IeK3NnoN8AtMb6Q8VubPQb4BV3WUQt/wDXxfdPzUUSpTiD18X3T81FKVekbdmUVMopIqoqIgquI+WaodPxGyJku0EbQW7Y5ZXbVw7yuwj/ACjndpzkN3/3QrsEbsry/pa1wLfmWDiSKOR+mnr8Qy5xs7+V23vXSOOeG28U8N1dt0jzln19M7ulaNh+O4/FcNlg+ub0TcPz1TqGxXZLHdbjxFQU0z45ImaQHSNcOsRsXZ9+OSo8ynC0ZIafDvFqzjlxG1wvr3yUUri1+kh0UmRjHu9yv0dshiDWOgaQ2Qkb5zg7LfvKNwS7h4/5X2tr5Y2sLK2HmRn/AMT91oFBc21NPFJpazJJ3GO1bfHyxkjbHnxWxzqUlW3PomlnRtDCMZ/uu2+ROvkreFKuB7SGwzuDDnOzm5wuCVTw5+NLD27A7rvfkbApeEah5AAa7Ucbdilnj6J/COKfqhN8NR6sHtaP6rZ8rX+G2ho7cnv+K2By8nBHqXpeTPuIFTKIdlo0zGVXmvOUymhVT3DfqJvvD5KAyp/hv1E33x8lG/SVO0wiIqloqO9E+CqqO9E+CDUXDrHxK84Xt3pHxK8kK1SomUVEdFTKIV1xXmvmm/0xhulXrAdmV2N8dpX0sDggrgPHlB5vf62IAaWzuOPcTn+q1+LPuYZ8/wBpanEdAxowfu7rxVPZpd1sdpwN17qGRwPDg058CFjVM9PuQ7DuYB5rSpY1HbGUdVpbKC55LyXDYe73Kdp6yaNupmhzRtgZK1rzjo6iQQ9G4uwHlztx+HZlTdsdUsjDmsYR27n+i5qdbdlLR1FNUvElRSyNd2uj2/RbS1tTceHo7dTVxkpXzZc0gEkjfdarb9ZlMcwEWDu4DYj8VvHB0MVTVeaxkuLjqJYMDZV5qzbFasfhPDaK5azP5bb5P7e+hoZGPa8b4Gr9+1bWrNJTilgbGMbK6vMw04109DPfnfcKoiBWqAoqlUC66q3mPFboz0G+AWmN9IeK3NnoN8Aq8idUJxD66H7p+aiVLcQ+vh+6fmojK7XpC/aqplMqikirlMqmUQelxHyu6BxJUNDzl0bHEc99K7auIeVkZ4pqARzbGcn7oC0eN+tVm/S5dUR6m5JOQfZyur+TO6sdwlBC5zdUMkjAOW2c/wBVzqppMMLsA+BWZwpxPT2R76WrJZC5+prxyBLcHP6J51Jvj+ntb4OStMkcunYKy6Qy2qoZKQYHhrJARnLXHSfmvmmtgkttzqba0nRSTPgBA56SRldlmuMVXT3GCPOiroDKx4dsHBp3B8cFcchNRXVMlTUzGaeU6nvcd3HvWL4dFtzLb8S46qkINThFrbJjYb7LuXBlaafhiKkYdDHPL3+/kAPBcZpaYydG0nUPiu0cPWhlytj2kyMZR0wm6p05k5tB92x2W3zLTGLUdyw+HWs5d26hvFiaA3UMYIypcla9wrLI9joy04jAy7s35fithKw+P+lr8uNZNKFU3QlAtDMIiLjgtg4a9RN98fJa+VP8Neom++Pko36Sp2mURFSuFR3onwVUIyMINSJ6x8V5V+ro5aaZzXMcRnZwGxVjQ72XfBWqdPJVF60O9l3wVDG/2XfBB5yir0b/AGHfAquh/sO+C6KLjXlSpjFxJM8D10bHHb3Y/ouzaH+w74LnXlSs9TUVNLUwU00pdGWHRG52MH3D3rR49tXVZo3VyGuhJYcNbscLWbjkzNGdJB54W9VNpubmuAt1cc//ALd+36LWblYLu6YBtpuBA7RSyfste4Z4iWHZrI+o13UtGh84pnE8nEM1YWwUtM2EYj1NHaAeS3OxcHVcHkpbKKGfzptwNSYzE4PxjRyxnktfZZ7rG92q21m7jnED/wBkraNS5MTt6pvWaRpdjt7VtfCDxS3GF4DmkPGR3ha8LPcXBrvo2s5Y3gf+y2CxW2tjliLqOsb3h0Ttv0UqzCNol13IO4OQVQqlK2R9LC50bw4saSC0jGy9mN/sP+BXmfdvh5CqFURv9h3wKdG/2HfArjoEIVRG/PoO+BVdD/Yd8CuwKN9IeK3NnoN8FqlHRTVUzWtY4DO7iMABbYBgAdyrySsqguIvXw/dPzUQp6+0ck7WTRtLtGQQOeFBmN/sO+BXa9K79vOVReujf7DvgU6N/sO+BUkXlF66N/sO+BTo3+w74FBQFcU8qhLuKpsZ6oZ/yhds6N/sO+C4z5TLdWy8VzyRUVXIwhnWZC5wPVHaAtHjerqs2+LR62MOY7A3IWqXaAvnDMdRm595XQPoW4OcP/h9YRvzp3/soubha4VNfTRC21p6adjSTTvwAXDnstk6mGf3CR8s9A+yUvCEFM51OBazA/Rtq9EkHHPmtDt9LkgtXaP4hLJVVlJYjS0dRUGKSWN3RQueQNIwdh7lzG1WG7NGDbLgBz3pX/sqMMRra7LM70zLTQ6qhueQI+a7JSRX2opGW+hoooaCRg1T6QDIe057uxc9tFkuIki1W6rGp4BJgeO3wXdrZSvp7dTRlj8hgzkHbO+Fzy6xNIiJS8W81vvW1m02/wCjqQROLXSnd7m8ifcswr0WP9h/wKp0b/Yf8CsVaxWNQvvabTyl5TK9dHJ7DvgU6J/sO+BUkXjKL10T/Yd8CnRv9h/wKCmVsHDXqJvvj5KAEUjjgRvJ+6Vs1jo5KSlJlGl0h1Y7lC/SdO0iiIqloiIgYymB3Badb71XPitN0qrq5rLlM0ea+al0DGPdhrA9rctfkjdxwTnYdl+mvtfJw/Yqt04M9XVxRTO0DrNc5wIx2bBBtWB3BMDuC0mw3O+XKxyVcNRcJq+SlL421VPHHTl5I9BwAye7Jwe1Xm3G7yUdRFSVddPURyxGWGemjjq4Yjq1FvKN+dOx3GzuZAQbhgdwTA7govhysNZQPLqySrdHK6NzpYOhlZyOh7dusM8wACMFSiBgdwTACIgJhEQMBERAREQMDuTA7giIGB3BMDuCIgYHcEwO4IiAiIgJgdwUDeKysmvMNsp6uWiibSyVcssMYfK8NcGhjQQR25OxPIDmsew3uqrrjSUz6xtTH5tU9I4U5hLpI5mMBLXDLXAEgjlnOOxBs2B3BMDuC0V1+ulTXQQGruLWOFaT5hTRyPPR1JjbnU04Abt7ypCsuFzo7tmrrKqlohJC2GUU7JIHtOkOEpHWY8uJGdmjq89wg2rA7gmB3BavQV9zjvbIbnV1FOZZ5GRwup2mmmZ1iwRyN3D9IBIccnDtuWNoQMDuCYREBERAwEwiICYHcERAwO4JgdwREDA7gmB3BEQMDuCYHcERAwO5ERAREQERCgioeF7VBWtq46d4c2R0zIzK8xMkOcvbHnSHHJ3A7T3pT8L2umrW1ccDw5kjpY4zK8xRvdnLmxk6Wk5O4Hae8rSrc+g82tVTHUuPFUlfGyqb0hM5d0mJ2PZnaNrNeMjSAGkdixqCqrLbZrZDLNPNRXG6xOglLi4wyis60RPYxzQS3uIc3tCDeY+FrPRUklO4VHmbozEYZquR0TWk52DnYbvyIwR2L03ha1Ohe0snkdI9knTvqZHS6m50kSF2oYycYPae8qK4xbL9J2t7KB1U4udBE2VkckD3uaXbtc9pDgIzh3cSO1R1okmZardWQUFw83FzdUPZFG0gNMcjSGRsc7SwOxsTzOUG5W+horUzzSm6rnl0rg+QvkkJO7nFxJJ5bn3LLc9rAXOIaB2nYLW6Ws8+4up5vNqin/8Ah0wDZ2aHH62PfHctdvlPUvqrnVvhfRuEjodLaKTRNH00ZD3SF2kkhu2BtkoOgurqVjWvdUwta7Okl4AOOeFcimjnZrikZI32mkELnM1TPBbrTFEyhna905dFNTNkexglfqc3Lh2lgxjHv5LxaYaw2WPzm3RPbUXGR07Ta3SxwHoz1o2MdktJDQHe8oOk9IzpOj1t1katOd8d+EfIyMtD3tbqOluTjJ7gtBorTUmobbWPjqGusktPC2qgfA4fWNB1glxxncbDbHisfh+3CG6/R0Btr56aup6iZtM47NZCY3YLgA7DhkhuSDJug6Qi0/iqU09+pqiO6U1K5lK+N8Zro6d/We0g4e12R1T3KOpIBNQB1VKLtRm5vnrIqWXzt2h0RDNYYBqAcAS0N7jvgoN/6WPpOi1t6TGrTnfHfhUfPFG4NfIxrnHABcASufwWitri23PL6eoktDxH5wS50bfOMsa7BzkN0g75SaOrm4hoK6tgq4XTVEUf1jH9G0h+oBuonTkD3DKDoa8CeJwJEjCA4tJDhsRzHite4jnuJudA+hoaieG2v87qdLcdM0tczo4841PAc5+P8IHNwUQymraq2XEMo6Kqidc6nQX03TSwZe7Lgw7Odk9pAHbnkg3kSsc8sD2l4AcWg7gHkf0PwQyxtc1he0OfnSCd3Y5471oIt8Lzc6aCS426GntlJSNhkgc4uaHy4Lmsy5wOC06SNi73FY9mZUOudpmjoo6F89RNK6ifTSxRQtEOktbqAy52MkgY35d4dFlmjhbrlkZG3vccDvXvI55XJRwtcnUNV5tTwv6KR0EsNK8yEvbDMDnU0dsjQMHcrc+KqWpMlnqYJ+hMUph0iYxOc6RuloBDHdveEGyiRjnujD2l7QCWg7gHl8j8F6WrcK2OvtNw01MjtEVtpKdxaAWTSNMuTqI1bZHd6XJbSgwbnZqO6mJ1Q2QSwkmKaGV0UjMjBw5pBwe0cirEvDFrkpqanZDJAKXV0L4JnxyM1el12kOOrtydzud1EcTmhl4ioKe+yRstLqaV0bZ36IX1Ac3Z5yASGZLQf8R5ha/Ri4VVZa5bTVTP81bcZbe2SUltVTtlhDY3E82lpcGuPLqnxDdH8J2oinEUVRTebxGGM01TJEQwnJBLXAnJGcnJyjuHbRU1jpiJHyNex8kYqHlj3txpc9mrDnDSNyOwdyieFq03bhy7VEDKt/T1tWGxtcI5mZeQQNRw1zd/AhQ3DmqW42cRWt0bYmySRSQQQwvlYwiJ5lcJTkZeCWgbkA9iDco+HrVQ1Xn4Y9nROfM0PneYonOzqe1hOlpOTuB2nvKlQQRkbhaM+tng4KudtqaC4tmbS1gfJJCRGB9YQdR5jGOWeYUzxOytqrAygt0T31dVoYx+CGRgYcXPcOQw3HvJCCdE0Rk6ISM6Tfq6hnbGdvxHxCq+RkenW9rdR0tycZPcFzKZtZX1V7+qmfVT01WREItEgJjo+ppBPWA22O+M9qkW0zIbtG+mop6Sjku9MYWyQuiBxA8OIa73oN+yM4zui5rWTW19XPQed2SSpqnS1Md6dWASwDWMDvD2hwDWhwaQ3s3Cy7hDdam9TeYyVHQzXSmqYnCjMkLoxFHmTpAQNOx2yOXvQb7HIyVuqN7XtyRlpyMg4P6o2VjnuY17S5mNTQd255ZXN6yyTXDhWmqJnWxsdK6vE09SXMwXySty1oB5EhwGc5AHvWxcFsMoqrhG2EU1TFTiLojgDRHpLdJ3aWnYggEFBs0k0cTHPkkYxreZcQAPFV1t1adQz3ZXNbnJVvor6+WSoeytk6OpeymPRQSsc1g6NxOdIDcElpyRkY3CnK+3FnEFNVVNrfUMpC2SOampw+ad4aWh0knVxjfqgHsOexBtscrJWCSN7XscMhzTkFesrSbG3h+Lhi1Q3msppHGHpYm1bw0ta7saNttsb9yxQaZ9FW01uhpaqlkugdojjfVCCIwAB+iN2Rl7D2/zEoN96aLpBH0jNZz1dQztgnb8R8VV8jIwC97W5IaMnGSeQXObRRTi9ikaWVEbYJYGsqonRvkeKSlaTJnJAIxtjPisa02yW0mlhnohT9LV0DekbSysBdGWtOXFoHWIJ8T+KDqK8tljdq0yNOg6XYPI88Fadxjaa6uujYqSqETq+glo2N6d0eXDLiThjsgA+4rGvNoqIrfeZ6owCD6TgqI4qqFrmPDWxDLdwes4adzyyAN0G9CWMydGJGF+NWnO+O/C9Ln3AdE5l2iaY5om0VG5gLIujik1Sk74JBI/uugoCIiAiIeSDW3cZWSJ9TUmGqY+GN7pZHUjmdVj9Dus4AbO259ikGXy2y1XmUAmnc1zAXQ0z3xtLgHNJeG6RsQc57crQK+zVAr66Omoa1jDNJEDUR1ErXsMmpxyAchxy7OVtknDtbHf6q407KNzJ5YpGF88rTGGxtZjQ3qn0Sd+9BJtutsrqOmr5W4jFV0UJlZktl1mIY54ycjPcVao79ZIY6uGlmgjp6BzWSOjx0bXP3wC3tyd/eVDUvDlfdbPS0kspoYYKiepGWnpemE73ROxsNIyHY/m2HLnSjtt3opbw3/T5KiodTl01OYwfV9fozIANIO3aRlBN2i+2S+1JmoZYpamMSRatGHhrX4d2csgH4K9JerTK65QSVML3W1odWRubkxAt1gkY3GN9u7vCi+HrdPa6zo6egudHRyBxfFNURSxiQ7mT0i8Occ5xsSSSM5Ki77wrc6gcRV9vhaK+Z72wNc8NFXA6mjY6Mns6zSWk8nN7ichJXG4cHxPihrI6VwhjDw4UznMp2SHIL3BuIw479YjvWfDdbDZqsWmB0dPI57QWRxO0Ne/0Q5wGlrnbYBIJ27wtbrIL9YqC6U1LYXXNtfpkL2SNw1pgbE9rhnOWlgIADtQ2GCsvzS4srrba5bZXTWuhbTuNRD0QFXM0Nw9+XhwYwtBxgkkDsbghNPvFilfBUOlhfJUtmgjd0ZLnNYT0g5ZDQWnJO2cd4Vuz1NgvEVO230QMNMGzU5fQviZGDydGXNA+C1+zcMXazGonMLqp1xFVBKyR7dVIDJI6IsP2ZDus3nkg9+PVos96fwybVH9LUdUaaGF77jJG+IAYD2xmJxcCRkA9mx5oNjHFdlkoXV0dY2aBtQaQOjY55fKDgsa0DLjseQPLPJUk4rs8cFLMyeSZlW174RBTySucGEBxLWtJGCQDkDB2WtW+xXy1mOsmt8Eoo7pLUMpaNwBdC+Ex5ZqIGRkYBI2B7cI/h+uZTx1U9quUlVM6ska2hrxE6ldNKHta7Dmg8hl2SAQdiDlBu8cNPLK2sbE3pXR6RIWYfoO+N9xv2L1NTQ1GjpYmSdG8SM1NzpcORHvVq2Mq4rbSsr5GyVbYWCd7eTpNI1Ee7OVkoCtw08NOHCGJkYe9z3BoxlxOST7yVcRBbbTwsnfO2Ngle1rHPA3cBnAJ7hk/EpJTQyyxzPiY6SLOh5GSzIwcHsyFcRBHVHDdlqpnzz2qhllkOp73QtJce8nG6yqugpK+n82qqaGeHIPRyMDm5HLY9yvogxKG0W+2F7qKip6YvADjFGG6scs4WWiII663OgpZI6OrilnfM10jYY6Z8xLWkZJDWnYFw596rFeKKSSrbpfGaKNr5HPjxpa5urYc+Q3GFH8Q2CpudypKyBtPI2GGWJzJZ5It3OYQQWbn0Dse9YTLRdKue8UrhHTirFNFLNh2kx9GRJ0ZPM42BPLOezCCZi4htb62CihnY+WeB1UAzHVYA05cOYyHgjI3WDbeIeGJbi2ioZaZtRC0Mj0R42kOS1px2luT78KPprDcbPeaJzZKirip6Sqhp9AGGMHRdG06tteARknB0523XqjtldSVza6OgvYrJHDzmofU07vOW52a9urSAN8aQC3JxzOQ2Ksr7Y6tjstXLCaithkcynkHro24D/cfSGR3FY9RxPaKSKMmoc7XJJDHHDC+R7nRkteAxoJIaRucY+IUff+HJ7zfoJ26oWw0Ughqm4JgqOljcwgczsHZ7CMg81D2y38SWforq+0MqKx7KyKWmhmaRE99QZWOaSRljs4O+QNOxwUGxS8Q8PU8dNdOmieamN7opYYXSPcwadZIaCQBpaHE8sAFXau+2J0b5qipgkbRuik1aS7S54+rLcDrFwO2nJOVrEMd9ZZY447RXRSXOpqZ6wwGPpaJj3kmJmtzcuPtjbm4Z2VXcL3Cnvkl7oqOQRUraY0ttkczS9oiLHgbnTK0HDXE42I5OJQbRBxFa6mvfQQmaSaOUwv00shY14GSC/TpGPFXXX+1x1lZROrYmz0MDaipadhDGc4c48hsCfDxWuWi33Ohvtwe6nvDGz1ss0ThLEaTS5o0lzdWvnzAHNRn+RnETvpGnnNBL5zbXMdUMLh09QZC86s8snn2AYA5INjjvXDU9MySOnMraafU2NtBI58MjgXh+jRqbqySHYwc81J2ae13CB9ztkcemqceklERjdI5pLTqBAOQQRuoF0V9rZ7ncaa3S2+orIKehhbLIwviw55fM7S4jDekOBkk6eW62e30MFsooKKmZohgYI2D3AY37ygxJeGbJPO6oltVE+V7+kc90LSXOznJ9+VJYREFunp4aWFkEETIomDDWMGA0dwCuIiC15nTmcVHQRdM3OJNI1DIAO/vDWj8AqzU0NQGiaJkgY8SN1DOHA5BHvBVxEGNXWuhubWNrqOnqWsOpoljDtJxjIzyVplitcdHJRMt9K2mlIc+ERAMcRjBI79h8FnIgw6Kz2+3SOlpKOCB7hpLmNwSO5ZiIgIiIPEUmrLXEdI30gPmvax609HAZW7PbycOfNX2EljSeZCCqIhQEyqIgrlMqiIK5TKoiCuUyqIgrlMqiIK5TKoiCuUyqIgrlMqiIK5TKoiCuUyqIgrlMqiIK5TKoiCuUyqIgrlMqiIK5TKoiCuUyqIgrlMqiIK5TKoiCuUyqIgrlMqiIK5TKoiCuUyqIg//9k=" alt="플레이어 상품 목록 패널" style="max-width:320px;width:100%;height:auto;border-radius:12px;border:1px solid var(--border);box-shadow:0 6px 20px rgba(26,35,50,.12);">
    <div style="margin-top:10px;font-size:.85rem;color:var(--text-mid);font-weight:600;">▲ 플레이어의 상품 목록 — 상품을 클릭하면 sauceflexMoveProduct 이벤트가 전송됩니다</div>
  </div>
</div>

<!-- Payload -->
<div class="section">
  <div class="section-title">이벤트 데이터</div>
  <p class="section-sub"><code>sauceflexMoveProduct</code> 이벤트 수신 시 <code>jsonData.params</code>에 아래 필드가 담겨 전달됩니다. 상황에 맞는 필드를 선택하여 활용하세요.</p>

  <div style="overflow-x:auto;-webkit-overflow-scrolling:touch;margin-bottom:16px;"><table class="param-table" style="margin-bottom:0;min-width:640px;">
    <thead>
      <tr>
        <th>필드</th>
        <th>타입</th>
        <th>필수</th>
        <th style="min-width:260px;">설명</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>linkUrl</td>
        <td>String</td>
        <td><span class="badge-req">필수</span></td>
        <td>어드민에 등록된 상품 페이지 링크 URL</td>
      </tr>
      <tr>
        <td>broadcastIdx</td>
        <td>String</td>
        <td><span class="badge-req">필수</span></td>
        <td>이벤트가 발생한 라이브 ID</td>
      </tr>
      <tr>
        <td>price</td>
        <td>String | Number</td>
        <td><span class="badge-req">필수</span></td>
        <td>상품 가격</td>
      </tr>
      <tr>
        <td>externalProductId</td>
        <td>String | null</td>
        <td><span class="badge-opt">선택</span></td>
        <td>자사몰에서 등록한 상품 코드. 커스텀 라우팅에 활용합니다.</td>
      </tr>
      <tr>
        <td>isSoldout</td>
        <td>Boolean</td>
        <td><span class="badge-req">필수</span></td>
        <td>품절 여부. <code>true</code>이면 품절 상태입니다.</td>
      </tr>
    </tbody>
  </table>
  </div></div>

<div class="divider"></div>

<!-- 구현 방법 탭 -->
<div class="section">
  <div class="section-title">구현 방법</div>
  <p class="section-sub">자사몰의 상품 이동 방식에 맞는 탭을 선택하세요. 세 가지 패턴 중 하나를 선택하거나 조합하여 사용할 수 있습니다.</p>

  <div class="note-info" style="margin-bottom:16px; margin-top:0;">
    🧭 <span><strong>어떤 방식을 선택해야 하나?</strong><br>
    단순한 쇼핑몰이라면 <strong>현재 창 이동</strong>이 가장 간단합니다. 라이브를 보면서 상품을 구경하게 하려면 <strong>새 창 열기</strong>를 선택하세요. 자사몰의 라우팅 URL 체계가 있고, 어드민에서 외부 상품 코드를 등록했다면 <strong>상품코드 기반 라우팅</strong>이 가장 유연합니다.</span>
  </div>

  <!-- CSS-only 탭 -->
  <input class="tab-inputs" type="radio" name="product-tab" id="tab-same" checked>
  <input class="tab-inputs" type="radio" name="product-tab" id="tab-new">
  <input class="tab-inputs" type="radio" name="product-tab" id="tab-custom">

  <div class="tab-wrap">
    <div class="tab-nav">
      <label for="tab-same" class="is-active" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var pc=n.parentElement.querySelector('.tab-panels');if(!pc)return;var ps=pc.children;for(var i=0;i<ps.length;i++)ps[i].style.display=i===idx?'block':'none'})(this)">현재 창 이동</label>
      <label for="tab-new" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var pc=n.parentElement.querySelector('.tab-panels');if(!pc)return;var ps=pc.children;for(var i=0;i<ps.length;i++)ps[i].style.display=i===idx?'block':'none'})(this)">새 창 열기</label>
      <label for="tab-custom" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var pc=n.parentElement.querySelector('.tab-panels');if(!pc)return;var ps=pc.children;for(var i=0;i<ps.length;i++)ps[i].style.display=i===idx?'block':'none'})(this)">상품코드 기반 라우팅</label>
    </div>

    <div class="tab-panels">
      <!-- 탭 1: 현재 창 이동 -->
      <div id="panel-same" style="display:block;">
        <div class="tab-panel-content">
          <div class="panel-desc">
            <strong>현재 창에서 상품 페이지로 이동</strong>합니다. 가장 기본적인 패턴으로, 어드민에 등록된 <code>linkUrl</code>을 그대로 사용합니다.
          </div>
          <div class="code-block-flat">
            <div class="code-header">
              <span class="code-lang">JavaScript</span>
              <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block, .code-block-flat, .tab-panel-content').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
            </div>
            <pre>window.<span class="fn">addEventListener</span>(<span class="s">'message'</span>, (e) => {
  <span class="k">if</span> (<span class="k">typeof</span> e.data !== <span class="s">'string'</span>) <span class="k">return</span>
  <span class="k">const</span> jsonData = JSON.<span class="fn">parse</span>(e.data)

  <span class="k">switch</span> (jsonData.<span class="k">key</span>) {
    <span class="k">case</span> <span class="s">'sauceflexMoveProduct'</span>: {
      <span class="k">const</span> { linkUrl } = jsonData.params
      <span class="k">if</span> (!linkUrl) <span class="k">return</span>

      <span class="c">// 현재 창에서 상품 페이지로 이동</span>
      window.location.href = linkUrl
      <span class="k">break</span>
    }
  }
})</pre>
          </div>
        </div>
      </div>

      <!-- 탭 2: 새 창 열기 -->
      <div id="panel-new">
        <div class="tab-panel-content">
          <div class="panel-desc">
            <strong>새 창(탭)에서 상품 페이지를 엽니다.</strong> 라이브 시청을 끊지 않고 상품을 확인할 때 유용합니다.
          </div>
          <div class="code-block-flat">
            <div class="code-header">
              <span class="code-lang">JavaScript</span>
              <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block, .code-block-flat, .tab-panel-content').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
            </div>
            <pre>window.<span class="fn">addEventListener</span>(<span class="s">'message'</span>, (e) => {
  <span class="k">if</span> (<span class="k">typeof</span> e.data !== <span class="s">'string'</span>) <span class="k">return</span>
  <span class="k">const</span> jsonData = JSON.<span class="fn">parse</span>(e.data)

  <span class="k">switch</span> (jsonData.<span class="k">key</span>) {
    <span class="k">case</span> <span class="s">'sauceflexMoveProduct'</span>: {
      <span class="k">const</span> { linkUrl } = jsonData.params
      <span class="k">if</span> (!linkUrl) <span class="k">return</span>

      <span class="c">// 새 창(탭)에서 상품 페이지 열기</span>
      window.<span class="fn">open</span>(linkUrl, <span class="s">'_blank'</span>)
      <span class="k">break</span>
    }
  }
})</pre>
          </div>
        </div>
      </div>

      <!-- 탭 3: 상품코드 기반 라우팅 -->
      <div id="panel-custom">
        <div class="tab-panel-content">
          <div class="panel-desc">
            <strong>자사몰의 상품 코드(<code>externalProductId</code>)를 기반으로 원하는 URL을 직접 구성합니다.</strong> 자사몰 라우팅 규칙에 따라 URL을 동적으로 생성할 때 사용합니다.
          </div>
          <div class="code-block-flat">
            <div class="code-header">
              <span class="code-lang">JavaScript</span>
              <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block, .code-block-flat, .tab-panel-content').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
            </div>
            <pre>window.<span class="fn">addEventListener</span>(<span class="s">'message'</span>, (e) => {
  <span class="k">if</span> (<span class="k">typeof</span> e.data !== <span class="s">'string'</span>) <span class="k">return</span>
  <span class="k">const</span> jsonData = JSON.<span class="fn">parse</span>(e.data)

  <span class="k">switch</span> (jsonData.<span class="k">key</span>) {
    <span class="k">case</span> <span class="s">'sauceflexMoveProduct'</span>: {
      <span class="k">const</span> { externalProductId } = jsonData.params

      <span class="c">// externalProductId가 없으면 처리하지 않음</span>
      <span class="k">if</span> (!externalProductId) <span class="k">return</span>

      <span class="c">// 상품 코드를 이용해 자사몰 URL 구성</span>
      window.location.href = <span class="s">\`/products/<span class="v">${externalProductId}</span>\`</span>
      <span class="k">break</span>
    }
  }
})</pre>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="note">
    💡 <span><strong>품절 상품 처리:</strong> <code>isSoldout</code>이 <code>true</code>인 경우 별도 안내 메시지를 표시하거나 클릭을 차단하려면 <code>if (jsonData.params.isSoldout) return</code> 조건을 추가하세요.</span>
  </div>
</div>

<!-- 실전 예시 -->
<div class="section">
  <div class="section-title">실전 예시 — 조건 분기 처리</div>
  <p class="section-sub"><code>externalProductId</code>가 있으면 자사몰 라우팅을, 없으면 <code>linkUrl</code>로 폴백하는 방어적 패턴입니다. 실제 서비스에서 가장 많이 사용하는 구현 방식입니다.</p>

  <!-- 환경별 탭 -->
  <input type="radio" id="penv-web" name="penv" checked style="display:none">
  <input type="radio" id="penv-aos" name="penv" style="display:none">
  <input type="radio" id="penv-ios" name="penv" style="display:none">
  <div class="env-tab-nav">
    <label class="env-tab-label is-active" for="penv-web" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">웹</label>
    <label class="env-tab-label" for="penv-aos" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">Android</label>
    <label class="env-tab-label" for="penv-ios" onclick="(function(b){var n=b.parentElement,ls=n.querySelectorAll('.env-tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var ps=n.parentElement.querySelectorAll('.env-panel');ps.forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">iOS</label>
  </div>

  <!-- 웹 패널 -->
  <div class="env-panel" id="ppanel-web" style="display:block;">
    <div class="code-block" style="margin-bottom:0;">
      <div class="code-header">
        <span class="code-lang">JavaScript — 조건 분기 + 폴백</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block, .code-block-flat, .tab-panel-content').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre>window.<span class="fn">addEventListener</span>(<span class="s">'message'</span>, (e) => {
  <span class="k">if</span> (<span class="k">typeof</span> e.data !== <span class="s">'string'</span>) <span class="k">return</span>
  <span class="k">const</span> jsonData = JSON.<span class="fn">parse</span>(e.data)

  <span class="k">switch</span> (jsonData.<span class="k">key</span>) {
    <span class="k">case</span> <span class="s">'sauceflexMoveProduct'</span>: {
      <span class="k">const</span> { linkUrl, externalProductId, isSoldout } = jsonData.params

      <span class="c">// 품절 상품 클릭 시 얼리 리턴</span>
      <span class="k">if</span> (isSoldout) {
        <span class="fn">alert</span>(<span class="s">'현재 품절된 상품입니다.'</span>)
        <span class="k">return</span>
      }

      <span class="c">// externalProductId가 있으면 자사몰 라우팅 우선</span>
      <span class="k">if</span> (externalProductId) {
        window.location.href = <span class="s">\`/products/<span class="v">${externalProductId}</span>\`</span>
      } <span class="k">else if</span> (linkUrl) {
        <span class="c">// 없으면 어드민 등록 linkUrl로 폴백</span>
        window.location.href = linkUrl
      }
      <span class="k">break</span>
    }
  }
})</pre>
    </div>
  </div>

  <!-- Android 패널 -->
  <div class="env-panel" id="ppanel-aos">
    <div class="code-block" style="margin-bottom:12px;">
      <div class="code-header">
        <span class="code-lang">Kotlin — SauceflexBridge.kt</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block, .code-block-flat, .tab-panel-content').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="k">class</span> <span class="fn">SauceflexBridge</span>(
    <span class="k">private val</span> context: Context,
    <span class="k">private val</span> activity: Activity?,
    <span class="k">private val</span> webView: WebView
) {
    <span class="p">@</span><span class="fn">JavascriptInterface</span>
    <span class="k">fun</span> <span class="fn">sauceflexMoveProduct</span>(payload: String?) {
        <span class="k">val</span> params = JSONObject(payload ?: <span class="s">"{}"</span>)
        <span class="k">val</span> isSoldout      = params.<span class="fn">optBoolean</span>(<span class="s">"isSoldout"</span>, <span class="k">false</span>)
        <span class="k">val</span> externalId     = params.<span class="fn">optString</span>(<span class="s">"externalProductId"</span>, <span class="s">""</span>)
        <span class="k">val</span> linkUrl        = params.<span class="fn">optString</span>(<span class="s">"linkUrl"</span>, <span class="s">""</span>)

        <span class="c">// 품절 상품 — 안내 후 리턴</span>
        <span class="k">if</span> (isSoldout) {
            activity?.<span class="fn">runOnUiThread</span> {
                Toast.<span class="fn">makeText</span>(context, <span class="s">"현재 품절된 상품입니다."</span>, Toast.LENGTH_SHORT).<span class="fn">show</span>()
            }
            <span class="k">return</span>
        }

        <span class="k">val</span> targetUrl = <span class="k">if</span> (externalId.<span class="fn">isNotEmpty</span>()) {
            <span class="s">"https://myshop.com/products/<span class="v">$externalId</span>"</span>    <span class="c">// 자사몰 라우팅</span>
        } <span class="k">else</span> {
            linkUrl                                         <span class="c">// 폴백</span>
        }

        <span class="k">if</span> (targetUrl.<span class="fn">isEmpty</span>()) <span class="k">return</span>
        activity?.<span class="fn">runOnUiThread</span> {
            <span class="k">val</span> intent = Intent(Intent.ACTION_VIEW, Uri.<span class="fn">parse</span>(targetUrl))
            context.<span class="fn">startActivity</span>(intent)
        }
    }
}</pre>
    </div>
    <div class="code-block" style="margin-bottom:0;">
      <div class="code-header">
        <span class="code-lang">Kotlin — WebView 등록</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block, .code-block-flat, .tab-panel-content').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre>webView.<span class="fn">addJavascriptInterface</span>(<span class="fn">SauceflexBridge</span>(context, activity, webView), <span class="s">"sauceflex"</span>)</pre>
    </div>
  </div>

  <!-- iOS 패널 -->
  <div class="env-panel" id="ppanel-ios">
    <div class="code-block" style="margin-bottom:12px;">
      <div class="code-header">
        <span class="code-lang">Swift — WKWebView 등록</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block, .code-block-flat, .tab-panel-content').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre>contentController.<span class="fn">add</span>(<span class="k">self</span>, name: <span class="s">"sauceflexMoveProduct"</span>)</pre>
    </div>
    <div class="code-block" style="margin-bottom:0;">
      <div class="code-header">
        <span class="code-lang">Swift — ViewController.swift</span>
        <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block, .code-block-flat, .tab-panel-content').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
      </div>
      <pre><span class="k">func</span> <span class="fn">userContentController</span>(
    _ userContentController: WKUserContentController,
    <span class="fn">didReceive</span> message: WKScriptMessage
) {
    <span class="k">switch</span> message.name {
    <span class="k">case</span> <span class="s">"sauceflexMoveProduct"</span>:
        <span class="k">guard let</span> body = message.body <span class="k">as</span>? String,
              <span class="k">let</span> data = body.<span class="fn">data</span>(using: .utf8),
              <span class="k">let</span> params = <span class="k">try</span>? JSONSerialization.<span class="fn">jsonObject</span>(with: data) <span class="k">as</span>? [String: Any]
        <span class="k">else</span> { <span class="k">return</span> }

        <span class="k">let</span> isSoldout    = params[<span class="s">"isSoldout"</span>] <span class="k">as</span>? Bool ?? <span class="k">false</span>
        <span class="k">let</span> externalId   = params[<span class="s">"externalProductId"</span>] <span class="k">as</span>? String ?? <span class="s">""</span>
        <span class="k">let</span> linkUrl      = params[<span class="s">"linkUrl"</span>] <span class="k">as</span>? String ?? <span class="s">""</span>

        <span class="c">// 품절 상품 — 얼리 리턴</span>
        <span class="k">if</span> isSoldout {
            DispatchQueue.main.<span class="fn">async</span> {
                <span class="k">let</span> alert = UIAlertController(title: <span class="k">nil</span>, message: <span class="s">"현재 품절된 상품입니다."</span>, preferredStyle: .alert)
                alert.<span class="fn">addAction</span>(UIAlertAction(title: <span class="s">"확인"</span>, style: .default))
                <span class="k">self</span>.<span class="fn">present</span>(alert, animated: <span class="k">true</span>)
            }
            <span class="k">return</span>
        }

        <span class="k">let</span> targetUrl = !externalId.<span class="fn">isEmpty</span>
            ? <span class="s">"https://myshop.com/products/<span class="v">\(externalId)</span>"</span>   <span class="c">// 자사몰 라우팅</span>
            : linkUrl                                              <span class="c">// 폴백</span>

        <span class="k">guard</span> !targetUrl.<span class="fn">isEmpty</span>(), <span class="k">let</span> url = URL(<span class="fn">string</span>: targetUrl) <span class="k">else</span> { <span class="k">return</span> }
        DispatchQueue.main.<span class="fn">async</span> {
            UIApplication.shared.<span class="fn">open</span>(url)
        }
    <span class="k">default</span>: <span class="k">break</span>
    }
}</pre>
    </div>
  </div>

  <div class="note-info" style="margin-top:12px;">
    ⚡ <span><strong>externalProductId 등록:</strong> 소스라이브 어드민에서 상품 추가 시 자사몰의 상품 코드를 <strong>외부 상품 코드</strong> 필드에 입력하면 <code>externalProductId</code>가 전달됩니다.</span>
  </div>
</div>

<!-- 다음 단계 -->
<a href="/docs/saucelive-player-web-bridge-coupon" class="nav-next" target="_blank" rel="noopener noreferrer">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🎟️ 쿠폰 연동 — 쿠폰 타입별 발급·다운로드 흐름 구현하기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
