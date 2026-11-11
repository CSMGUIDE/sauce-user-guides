---
title: 라이브 알림 연동
excerpt: '예정 라이브의 알림 받기·해제를 자사몰 알림 기능과 잇는 연동입니다. 쇼룸은 결과를 콜백으로 회신받기 전까지 알림을 완료로 처리하지 않습니다.'
deprecated: false
hidden: false
icon: 🔔
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>라이브 알림 연동 — 쇼룸 WEB</title>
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
  --red-light: rgba(239,68,68,0.07);
  --purple: #8b5cf6;
  --purple-light: rgba(139,92,246,0.07);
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
@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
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

/* ── 페이지 메타 바 ──
   타이틀과 리드 문단은 ReadMe 네이티브(frontmatter title / excerpt)가 담당한다. */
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
.meta-chip code { font-size: .95em; padding: 0 3px; }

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

/* ── 코드 블록 ── */
.code-block {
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
.t  { color: #f9a8d4; }
.p  { color: #94a3b8; }

/* ── 콜아웃 ── */
.note, .note-info, .note-green, .note-warn {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note { background: var(--amber-light); border: 1px solid rgba(245,158,11,.2); }
.note strong { color: var(--text-dark); }
.note-info { background: var(--dev-light); border: 1px solid rgba(99,102,241,.18); }
.note-info strong { color: var(--dev); }
.note-green { background: var(--green-light); border: 1px solid rgba(16,185,129,.2); }
.note-green strong { color: var(--green); }
.note-warn { background: var(--red-light); border: 1px solid rgba(239,68,68,.2); }
.note-warn strong { color: var(--red); }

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
.param-table td:first-child {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .82rem; color: var(--brand); font-weight: 600;
}
.param-table td strong { color: var(--text-dark); }

/* ── 비교표 헤더 — 방식 이름 + 함수명 ──
   ⚠️ .param-table th 는 한글 라벨용으로 text-transform: uppercase 다.
   헤더에 함수명을 넣으면 SETMEMBERTOKEN 으로 변환되므로 이 셀만 예외로 둔다.
   (주석에 백틱을 쓰지 않는다 — HTMLBlock 템플릿 리터럴 안에서 escape 대상이 된다) */
.param-table th.th-method { text-transform: none; letter-spacing: 0; }
.th-method .th-name {
  display: block;
  font-size: .92rem; font-weight: 800; color: var(--text-dark);
}
.th-method .th-fn {
  display: block; margin-top: 3px;
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .78rem; font-weight: 600; color: var(--brand);
}

/* ── 필수·선택·폐기 뱃지 ── */
.req {
  display: inline-block; font-size: .72rem; font-weight: 700;
  color: var(--red); background: var(--red-light);
  border: 1px solid rgba(239,68,68,.25);
  border-radius: 4px; padding: 1px 6px; white-space: nowrap;
}
.opt-badge {
  display: inline-block; font-size: .72rem; font-weight: 700;
  color: var(--text-light); background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 4px; padding: 1px 6px; white-space: nowrap;
}
.dep-badge {
  display: inline-block; font-size: .72rem; font-weight: 700;
  color: var(--amber); background: var(--amber-light);
  border: 1px solid rgba(245,158,11,.25);
  border-radius: 4px; padding: 1px 6px; white-space: nowrap;
}

/* ── 번호 절차 ── */
.step-list {
  list-style: none;
  counter-reset: sl-step;
  margin-bottom: 16px;
}
.step-list > li {
  counter-increment: sl-step;
  position: relative;
  padding-left: 34px;
  margin-bottom: 12px;
  font-size: .92rem; color: var(--text-mid); line-height: 1.7;
}
.step-list > li::before {
  content: counter(sl-step);
  position: absolute; left: 0; top: 1px;
  width: 22px; height: 22px;
  border-radius: 50%;
  background: var(--brand-light);
  border: 1px solid var(--brand-border);
  color: var(--brand);
  font-size: .75rem; font-weight: 800;
  text-align: center; line-height: 20px;
}
.step-list > li strong { color: var(--text-dark); }

/* ── 호출 순서 칩 ── */
.flow {
  display: flex; flex-wrap: wrap; align-items: center;
  gap: 10px 0;
  margin-bottom: 16px;
}
.flow-item {
  font-size: .82rem; font-weight: 700;
  background: var(--bg); border: 1px solid var(--border);
  border-radius: 6px; padding: 6px 11px; color: var(--text-dark);
}
.flow-arrow { color: var(--text-light); margin: 0 8px; font-size: .82rem; }

/* ── 하위 가이드 카드 ── */
.guide-card-grid {
  display: grid; grid-template-columns: repeat(2, 1fr);
  gap: 12px; margin-bottom: 16px;
}
@media (max-width: 640px) {
  .guide-card-grid { grid-template-columns: 1fr; }
}
.guide-card {
  display: flex; gap: 12px; align-items: flex-start;
  padding: 16px;
  border: 1.5px solid var(--border); border-radius: 10px;
  background: var(--surface);
  transition: border-color .18s, box-shadow .18s;
}
.guide-card:hover { border-color: var(--brand); box-shadow: 0 4px 18px rgba(255,95,0,.08); }
.guide-card-icon { font-size: 20px; flex-shrink: 0; line-height: 1.3; }
.guide-card-title { font-size: .95rem; font-weight: 800; color: var(--text-dark); margin-bottom: 3px; }
.guide-card-desc { font-size: .84rem; color: var(--text-mid); line-height: 1.6; }

/* ── 레퍼런스 함수명 헤더 ── */
.fn-name {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .95rem; font-weight: 700;
  color: var(--text-dark);
  background: var(--bg);
  border: 1px solid var(--border);
  border-left: 3px solid var(--brand);
  border-radius: 6px;
  padding: 9px 13px;
  margin-bottom: 12px;
  min-width: 0;
  overflow-wrap: anywhere;
}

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

/* ── 섹션 구분선 ── */
.divider { height: 1px; background: var(--border); margin: 36px 0; }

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

/* ══════════ ReadMe 오버라이드 방어 — 지우지 말 것 ══════════
   ReadMe 의 .markdown-body 규칙이 우리 규칙을 specificity 로 이긴다.
   클래스를 두 번 써서(.sl-wrap.sl-wrap) 되받는다. 근거는 CLAUDE.md
   「ReadMe 임베딩 추가 체크리스트」의 R16·R23·R24·R29 항목. */
.sl-wrap.sl-wrap pre{                                    /* R16 — 코드 텍스트가 배경에 묻힘 */
  background: transparent !important;
  color: var(--code-text) !important;
}
.sl-wrap.sl-wrap .param-table{                           /* R29 — 표가 내용 크기로 축소됨 */
  display: table !important;
  width: 100% !important;
}
.sl-wrap.sl-wrap .step-list{                             /* R23 — 불릿 노출·2em 들여쓰기 */
  list-style: none !important; padding-left: 0 !important; margin-left: 0 !important;
}
.sl-wrap.sl-wrap .step-list > li + li{ margin-top: 0 !important; }
/* 긴 URL·API 이름이 본문을 가로로 밀지 않게 (2026-08-16 세션 37-5).
   ⚠️ span·code 까지 포함해야 한다 — .note* 는 flex 라 안쪽 <span> 래퍼가 줄어들지 않으면
   그 안의 긴 <code> 가 본문을 밀어낸다(쇼룸 착수 시 렌더 감사에서 실측). */
.sl-wrap.sl-wrap p, .sl-wrap.sl-wrap li, .sl-wrap.sl-wrap td,
.sl-wrap.sl-wrap span, .sl-wrap.sl-wrap code{
  overflow-wrap: anywhere;
}
.sl-wrap.sl-wrap .note > span, .sl-wrap.sl-wrap .note-info > span,
.sl-wrap.sl-wrap .note-green > span, .sl-wrap.sl-wrap .note-warn > span{
  min-width: 0;
}
.sl-wrap.sl-wrap pre span, .sl-wrap.sl-wrap pre code{
  overflow-wrap: normal;                                 /* 코드 블록은 자체 가로 스크롤이 정상 */
}

/* 표의 코드 토큰 열은 단어 중간에서 끊지 않는다 (2026-08-30 피드백).
   위의 overflow-wrap:anywhere 가 셀 최소 폭을 한 글자로 만들어
   파라미터·타입·기본값 열이 'wid/th'·'Num/ber' 로 쪼개지던 것을 막는다.
   마지막 열(설명)은 산문이라 제외한다 — 그쪽은 계속 끊겨야 표가 넓어지지 않는다. */
.sl-wrap.sl-wrap .param-table td:first-child,
.sl-wrap.sl-wrap .param-table td:first-child code,
.sl-wrap.sl-wrap .param-table td:nth-child(2),
.sl-wrap.sl-wrap .param-table td:nth-child(2) code,
.sl-wrap.sl-wrap .param-table td:nth-child(4):not(:last-child),
.sl-wrap.sl-wrap .param-table td:nth-child(4):not(:last-child) code{
  overflow-wrap: normal;
}

/* ── 한글 라벨 표 (2026-08-30) ──
   .param-table 은 첫 열이 mono + 브랜드색이라 파라미터·필드명 전용이다.
   한글 라벨을 그 컴포넌트로 그리면 자간이 벌어지고 코드처럼 보인다.
   ⚠️ 소스라이브(web2-02-4)와 달리 first-child 에 white-space:nowrap 을 두지 않는다 —
   쇼룸의 라벨에는 「배너 클릭 → 라이브 플레이어 이동」처럼 긴 문장이 있어 표를 가로로 민다. */
.info-table {
  width: 100%; border-collapse: collapse;
  border: 1.5px solid var(--border);
  border-radius: 10px; overflow: hidden;
  font-size: .88rem; margin-bottom: 0;
  min-width: 480px;
}
.info-table thead tr { background: var(--bg); }
.info-table th {
  padding: 10px 14px; text-align: left;
  font-size: .78rem; font-weight: 700; letter-spacing: .4px;
  text-transform: uppercase; color: var(--text-light);
  border-bottom: 1.5px solid var(--border);
}
.info-table td {
  padding: 11px 14px;
  border-bottom: 1px solid var(--border);
  color: var(--text-mid); vertical-align: top; line-height: 1.6;
}
.info-table tr:last-child td { border-bottom: none; }
.info-table td:first-child { color: var(--text-dark); font-weight: 700; }
.info-table td strong { color: var(--text-dark); }
.sl-wrap.sl-wrap .info-table{                            /* R29 — 표가 내용 크기로 축소됨 */
  display: table !important;
  width: 100% !important;
}
.sl-wrap.sl-wrap .info-table td:not(:last-child) code{   /* 코드 토큰은 단어 중간에서 끊지 않는다 */
  overflow-wrap: normal;
}
/* 한글은 어절 단위로만 줄을 바꾼다 (2026-10-16 · 쇼룸 먼저 적용).
   위의 overflow-wrap:anywhere 는 긴 URL·코드 방어로 남긴다. 표의 머리글과 라벨 열은
   anywhere 를 풀어야 열이 한 글자 폭으로 줄지 않는다. 마지막 열(설명)은 제외하고 최소 너비를 준다. */
.sl-wrap.sl-wrap { word-break: keep-all; }
.sl-wrap.sl-wrap .info-table th,
.sl-wrap.sl-wrap .param-table th,
.sl-wrap.sl-wrap .info-table td:not(:last-child){
  overflow-wrap: normal;
}
.sl-wrap.sl-wrap .info-table td:last-child,
.sl-wrap.sl-wrap .param-table td:last-child{           /* 앞 열이 줄지 않으니 설명 열이 한 단어 폭 아래로 눌리지 않게 */
  min-width: 8em;
}
</style>
</head>
<body>
<div class="sl-wrap" onclick="(function(e){if(e.button!==0)return;if(e.metaKey)return;if(e.ctrlKey)return;if(e.shiftKey)return;if(e.altKey)return;if(e.defaultPrevented)return;var t=e.target;if(!t)return;if(!t.closest)return;var a=t.closest('a');if(!a)return;var h=a.getAttribute('href');if(!h)return;if(h.indexOf('/docs/')!==0)return;if(h.indexOf('#')!==-1)return;if(a.target){if(a.target!=='_self')return}var ls=document.querySelectorAll('a.rm-Sidebar-link');for(var i=0;i!==ls.length;i++){if(ls[i].getAttribute('href')===h){var p=location.pathname;e.preventDefault();ls[i].click();setTimeout(function(){if(location.pathname===p){location.href=h}},400);return}}})(event)">

<div class="page-meta">
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 40분</div>
    <div class="meta-chip"><span>🔧</span> 필수/선택: 필수 — 알림 기능을 쓰려면 구현해야 합니다</div>
</div>

<div class="section">
  <div class="section-title">사전 준비</div>
  <p class="section-sub">다섯 가지가 모두 갖춰져야 알림 버튼이 표시되고 동작합니다.</p>
  <div class="table-scroll">
    <table class="info-table">
      <thead><tr><th>준비</th><th>내용</th></tr></thead>
      <tbody>
        <tr><td>자사몰 알림 기능</td><td>사용자에게 알림을 신청·해제하는 기능을 자사몰에 준비합니다</td></tr>
        <tr><td>회원 연동</td><td><a href="/docs/showroom-web-library-authentication" class="sl-link">사용자 인증</a>으로 회원 정보를 전달합니다</td></tr>
        <tr><td>브릿지 이벤트 구현</td><td>이 페이지의 이벤트 2종과 콜백 2종을 구현합니다</td></tr>
        <tr><td>테마 설정</td><td><a href="https://docs.sauce.im/docs/showroom-management" class="sl-link">테마 설정</a> &gt; <strong>라이브 예고</strong>에서 알림받기 기능을 <strong>사용</strong>으로 설정합니다</td></tr>
        <tr><td>라이브 설정</td><td>라이브 상세 &gt; <strong>라이브 방송 설정</strong>에서 라이브 알림을 <strong>사용함</strong>으로 설정합니다</td></tr>
      </tbody>
    </table>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">알림 버튼 노출 위치</div>
  <p class="section-sub"><a href="/docs/showroom-web-modules-live" class="sl-link">예정 라이브</a>·라이브 캘린더의 <strong>시작 전 카드</strong>와 라이브 배너에 표시됩니다.<br>라이브 알림을 켠 방송에만 표시됩니다.</p>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">동작 순서</div>
    <ol class="step-list">
    <li>사용자가 알림 버튼을 클릭합니다. 로그인 전이면 로그인 모달이 열립니다.</li>
    <li>쇼룸이 <code>sauceShowroomTurnOnNotification</code> 또는 <code>sauceShowroomTurnOffNotification</code> 을 전송합니다.</li>
    <li>자사몰이 알림을 신청·해제합니다.</li>
    <li>자사몰이 처리 결과(<code>result</code>)를 <strong>라이브 ID와 함께</strong> 콜백으로 회신합니다.</li>
    <li>쇼룸이 <code>result</code> 에 따라 버튼 상태를 정합니다.</li>
  </ol>
  <div class="table-scroll">
    <table class="info-table">
      <thead><tr><th>항목 · 결과값</th><th>동작</th></tr></thead>
      <tbody>
        <tr><td>콜백 대기 시간</td><td><strong>제한 없음</strong>. 그동안 버튼을 잠급니다</td></tr>
        <tr><td>콜백 대조</td><td><code>broadcastId</code> 가 요청한 라이브 ID와 같은 콜백만 받습니다</td></tr>
        <tr><td><code>'success'</code></td><td>알림 신청자 목록에 등록(해제면 삭제)하고 버튼 상태를 바꿉니다</td></tr>
        <tr><td><code>'fail'</code></td><td>에러 모달 · 버튼 유지</td></tr>
        <tr><td><code>'cancel'</code></td><td>버튼 유지(모달 없음) · 사용자 거절 시</td></tr>
        <tr><td><code>result</code> 생략</td><td><code>'success'</code> 로 처리</td></tr>
        <tr><td>브릿지 미구현</td><td>대기 없이 에러 모달</td></tr>
      </tbody>
    </table>
  </div>
  <div class="note-warn">
    ⚠️ <span><strong>콜백을 회신하지 않으면 알림 버튼이 잠긴 채 남습니다.</strong> 실패·취소도 회신합니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">동일 페이지 구현</div>
  <p class="section-sub">쇼룸이 보낸 알림 이벤트를 자사몰이 처리해 결과를 콜백으로 쇼룸에 회신합니다.</p>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">javascript</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="k">window</span>.sauceShowroom.sauceShowroomTurnOnNotification = <span class="k">async</span> (jsonStr) =&gt; {
  <span class="k">const</span> notificationInfo = <span class="k">JSON</span>.<span class="fn">parse</span>(jsonStr)

  <span class="c">// 자사몰 알림 신청 처리 — 'success' · 'fail' · 'cancel' 중 하나를 돌려준다</span>
  <span class="k">const</span> result = <span class="k">await</span> api.<span class="fn">postNotification</span>(notificationInfo)

  <span class="c">// 실패·취소도 회신한다 — 회신하지 않으면 버튼이 잠긴 채 남는다</span>
  <span class="k">window</span>.sauceShowroom.<span class="fn">sauceShowroomTurnOnNotificationCallback</span>({
    broadcastId: notificationInfo.broadcastId,
    result
  })
}

<span class="k">window</span>.sauceShowroom.sauceShowroomTurnOffNotification = <span class="k">async</span> (jsonStr) =&gt; {
  <span class="k">const</span> notificationInfo = <span class="k">JSON</span>.<span class="fn">parse</span>(jsonStr)

  <span class="k">const</span> result = <span class="k">await</span> api.<span class="fn">deleteNotification</span>(notificationInfo)

  <span class="k">window</span>.sauceShowroom.<span class="fn">sauceShowroomTurnOffNotificationCallback</span>({
    broadcastId: notificationInfo.broadcastId,
    result
  })
}</pre>
  </div>
  <div class="note-warn">
    ⚠️ <span>콜백 함수는 쇼룸이 <code>setInit</code> 시점에 <code>window.sauceShowroom</code> 에 등록합니다. 이벤트 함수를 정의할 때 객체를 통째로 덮어쓰면 콜백이 지워지므로, 위와 같이 <strong>속성만 더합니다</strong>.</span>
  </div>
  <div class="note-info">
    📘 <span>이벤트 함수는 JSON 문자열을 받지만, 콜백 인자는 <strong>객체</strong>로 넘깁니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">부모 페이지 구현</div>
  <p class="section-sub"><code>iframe</code> 구성에서는 콜백도 <code>postMessage</code> 로 회신합니다. 부모 페이지에는 <code>window.sauceShowroom</code> 이 없습니다.</p>
  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">javascript</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="k">const</span> showroomIframe = <span class="k">document</span>.<span class="fn">getElementById</span>(<span class="s">'showroom-iframe'</span>)

<span class="c">// result: 'success' · 'fail' · 'cancel'</span>
<span class="k">const</span> sendCallback = (key, broadcastId, result) =&gt; {
  showroomIframe.contentWindow.<span class="fn">postMessage</span>(
    <span class="k">JSON</span>.<span class="fn">stringify</span>({ key, params: { broadcastId, result } }),
    <span class="s">'*'</span>
  )
}

<span class="k">window</span>.<span class="fn">addEventListener</span>(<span class="s">'message'</span>, <span class="k">async</span> (e) =&gt; {
  <span class="k">if</span> (<span class="k">typeof</span> e.data !== <span class="s">'string'</span>) <span class="k">return</span>

  <span class="k">let</span> key
  <span class="k">let</span> params

  <span class="k">try</span> {
    <span class="k">const</span> data = <span class="k">JSON</span>.<span class="fn">parse</span>(e.data)
    key = data.key
    params = data.params
  } <span class="k">catch</span> (_error) {
    <span class="k">return</span>
  }

  <span class="k">if</span> (key === <span class="s">'sauceShowroomTurnOnNotification'</span>) {
    <span class="k">const</span> result = <span class="k">await</span> api.<span class="fn">postNotification</span>(params)
    <span class="fn">sendCallback</span>(<span class="s">'sauceShowroomTurnOnNotificationCallback'</span>, params.broadcastId, result)
  }

  <span class="k">if</span> (key === <span class="s">'sauceShowroomTurnOffNotification'</span>) {
    <span class="k">const</span> result = <span class="k">await</span> api.<span class="fn">deleteNotification</span>(params)
    <span class="fn">sendCallback</span>(<span class="s">'sauceShowroomTurnOffNotificationCallback'</span>, params.broadcastId, result)
  }
})</pre>
  </div>
  <div class="note-warn">
    ⚠️ <span>콜백은 <strong>쇼룸이 들어 있는 <code>iframe</code> 안으로</strong> 보냅니다. 부모 페이지의 <code>window</code> 에 보내면 쇼룸이 받지 못합니다.</span>
  </div>
</div>

<hr class="divider">

<div class="section">
  <div class="section-title">버튼 상태의 기준</div>
  <p class="section-sub">알림 버튼의 켜짐·꺼짐은 쇼룸이 관리하는 알림 신청자 목록으로 판정합니다.</p>
  <div class="table-scroll">
    <table class="info-table">
      <thead><tr><th>시점</th><th>동작</th></tr></thead>
      <tbody>
        <tr><td>모듈 표시</td><td>회원 ID로 알림 신청 목록을 조회해 버튼 상태를 정합니다</td></tr>
        <tr><td>해제 클릭</td><td>확인 모달을 표시하고, 확인 시 해제 이벤트를 전송합니다</td></tr>
      </tbody>
    </table>
  </div>
  <div class="note-warn">
    ⚠️ <span>자사몰 알림 목록과 쇼룸 알림 신청자 목록은 별개라, 자사몰에서만 해제하면 버튼이 켜진 상태로 남습니다.</span>
  </div>
</div>

<a href="/docs/showroom-web-bridge-login" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">로그인 연동 — 알림 버튼의 로그인 분기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
