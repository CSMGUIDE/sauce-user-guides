---
title: 상품 클릭 연동
excerpt: '플레이어에서 상품을 클릭했을 때 `sauceflexMoveProduct` 이벤트가 전송됩니다. 이벤트를 수신하여 현재 창 이동, 새 창 열기, 상품 코드 기반 커스텀 라우팅 등 자사몰에 맞는 동작을 자유롭게 정의할 수 있습니다.'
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
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 15분</div>

    <div class="meta-chip"><span>📋</span> 사전 조건: <a class="sl-link" href="/docs/saucelive-player-web-bridge">브릿지 이벤트 연동</a> 완료</div>
</div>

<div class="sl-shot" style="margin:0 0 30px;text-align:center;">
    <img src="data:image/jpeg;base64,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L7alo1t3XN1RGoiMcFtS+/belfCIEUqBViRXyrEnNBfwnjN+kPUtgtfhPGb9IepbBAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQYuJ1jqGkMrGhziQ1t+AJ5laXx1X+zh+D/ANV0UsTJo3RyND2OFiDzWF4jw/2g/CO+dBqvHVf7OH4P/VPHVf7OH4P/AFW18R4f7QfhHfOniPD/AGg/tu+dBqvHVf7OH4P/AFTx1X+zh+D/ANVtfEeH+0H4R3zp4jw/2g/CO+dBqvHVf7OH4P8A1Tx1X+zh+D/1W18R4f7QfhHfOniPD/aD8I750Gq8d1/s4fg/9U8d1/s4fg/9VtfEeH+0H4R3zp4jw/2g/CO+dBqvHdf7OH4P/VPHdf7OH4P/AFW18R4f7QfhHfOniPD/AGg/tu+dBdwysdXUole0NcCWm3AkdSylTFEyCNscbQxjRYAclUgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiICIiAiIgIiINfi35HvPqWPGsjFvyPefUrEaC+EQIgFWJFfKsSc0F/CeM3ePUtgtfhPGb9IepbBAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERBr8W4w959SsRq/i35HvPqViPggvhECIBViRXyrEnNBfwnjN3j1LYLX4Txm7x6lsEBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREBERAREQEREGvxb8j3n1KxGr+Lfke8+pWI0F8IgRAKsSc1eKsyc0F/CeM3ePUtgtfhPGbvHqWwQEREBF5d9UDt1jGwmytFVYDXNpK6oq90CYmyZmCNxOjgRxA1XcYdiLsS2RpsQ3wkfUUDZjIzQOcY7ki3ag3KXHWvBPqctuaUUeJ0GO7QtdX1Ne1lLDV1N5HgttZgJ6+pZPTuNttlI6varC9s6mmw58sMMeHRNtuyW2Jzd4J99B7lcdYS4PNfOWL4Z0lYT0e/Xk7pIqpIvBY6nwYR2dZ5Gmbsv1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" alt="상품 목록과 구매 버튼이 열린 플레이어 화면" style="max-width:340px;width:100%;height:auto;border-radius:12px;border:1px solid var(--border);box-shadow:0 6px 20px rgba(26,35,50,.12);">
    <div style="margin-top:10px;font-size:.85rem;color:var(--text-mid);font-weight:600;">▲ 플레이어의 상품 목록 — 상품을 클릭하면 sauceflexMoveProduct 이벤트가 전송됩니다</div>
  </div>


<!-- Payload -->
<div class="section">
  <div class="section-title">이벤트 데이터</div>
  <p class="section-sub"><code>sauceflexMoveProduct</code> 이벤트 수신 시 <code>jsonData.params</code>에 아래 필드가 담겨 전달됩니다.</p>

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
    📘 <span><strong>방식 선택 기준</strong><br>
    단순한 쇼핑몰이라면 <strong>현재 창 이동</strong>만으로 동작합니다. 라이브를 보면서 상품을 구경하게 하려면 <strong>새 창 열기</strong>를 선택하세요. 자사몰의 라우팅 URL 체계가 있고, 어드민에서 외부 상품 코드를 등록했다면 <strong>상품코드 기반 라우팅</strong>이 가장 유연합니다.</span>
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

  <div class="note-info">
    📘 <span><strong>품절 상품 처리:</strong> <code>isSoldout</code>이 <code>true</code>인 경우 별도 안내 메시지를 표시하거나 클릭을 차단하려면 <code>if (jsonData.params.isSoldout) return</code> 조건을 추가하세요.</span>
  </div>
</div>

<!-- 실전 예시 -->
<div class="section">
  <div class="section-title">조건 분기 처리 예시</div>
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

  <div class="note" style="margin-top:12px;">
    📌 <span><strong>externalProductId 등록:</strong> 소스라이브 어드민에서 상품 추가 시 자사몰의 상품 코드를 <strong>외부 상품 코드</strong> 필드에 입력하면 <code>externalProductId</code>가 전달됩니다.</span>
  </div>
</div>

<!-- 다음 단계 -->
<a href="/docs/saucelive-player-web-bridge-coupon" class="nav-next">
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
