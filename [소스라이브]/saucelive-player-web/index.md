---
title: WEB 개발 가이드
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
<title>WEB 개발 가이드 — 소스라이브 플레이어</title>
<style>
@import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css');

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
}

html { scroll-behavior: smooth; }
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

/* ── STEP ── */
.step { margin-bottom: 48px; }
.step-label { display: flex; align-items: center; gap: 10px; margin-bottom: 6px; }
.step-badge {
  font-size: 13px; font-weight: 800; letter-spacing: .5px;
  color: var(--brand); text-transform: uppercase;
}
.step-title { font-size: 1.25rem; font-weight: 800; color: var(--text-dark); }
.step-sub { font-size: .95rem; color: var(--text-mid); margin-bottom: 20px; line-height: 1.7; }

/* ── 카드 ── */
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(230px, 1fr));
  gap: 14px;
  margin-bottom: 24px;
}
.cards.two { grid-template-columns: repeat(2, 1fr); }

.card {
  position: relative;
  display: block;
  padding: 22px 20px 18px;
  border-radius: 12px;
  border: 1.5px solid var(--border);
  background: var(--surface);
  transition: border-color .18s, box-shadow .18s, transform .18s;
  cursor: pointer;
}
.card:hover {
  border-color: var(--c, var(--brand));
  box-shadow: 0 4px 18px rgba(0,0,0,.07);
  transform: translateY(-2px);
}
.card.featured {
  border-color: var(--c, var(--brand));
  background: var(--brand-light);
}
.featured-tag {
  position: absolute; top: 14px; right: 14px;
  font-size: 10px; font-weight: 800;
  color: var(--brand); background: rgba(255,95,0,.12);
  padding: 2px 8px; border-radius: 20px;
  letter-spacing: .4px; text-transform: uppercase;
}
.card-emoji { font-size: 22px; margin-bottom: 10px; }
.card h3 { font-size: 1rem; font-weight: 800; margin-bottom: 6px; }
.card p  { font-size: .875rem; color: var(--text-mid); line-height: 1.65; }
.card-arrow {
  display: inline-block; margin-top: 12px;
  font-size: .8rem; font-weight: 700; color: var(--c, var(--brand));
}

/* ── 비교 테이블 ── */
.compare-table {
  width: 100%;
  table-layout: fixed;
  border-collapse: collapse;
  font-size: .9rem;
  margin-bottom: 24px;
  border-radius: 10px;
  overflow: hidden;
  border: 1.5px solid var(--border);
}
.compare-table th:first-child, .compare-table td:first-child{ width: 22%; }
.compare-table th:nth-child(2), .compare-table th:nth-child(3){ width: 39%; min-width: 160px; }
.compare-table th {
  padding: 12px 16px;
  background: var(--bg);
  font-weight: 700;
  color: var(--text-dark);
  text-align: left;
  border-bottom: 1.5px solid var(--border);
}
.compare-table th.brand { color: var(--brand); }
.compare-table td {
  padding: 11px 16px;
  border-bottom: 1px solid var(--border);
  color: var(--text-mid);
  vertical-align: top;
  line-height: 1.6;
}
.compare-table tr:last-child td { border-bottom: none; }
.compare-table td:first-child {
  font-weight: 600;
  color: var(--text-dark);
  background: var(--bg);
  white-space: nowrap;
}
.badge {
  display: inline-block;
  font-size: 10px; font-weight: 700;
  padding: 2px 8px; border-radius: 20px;
  vertical-align: middle; margin-left: 4px;
}
.badge.yes { background: var(--green-light); color: var(--green); }
.badge.no  { background: var(--bg); color: var(--text-light); border: 1px solid var(--border); }

/* ── 순서 리스트 ── */
.order-list { list-style: none; }
.order-list .order-item {
  display: flex; align-items: flex-start; gap: 14px;
  padding: 12px 14px;
  border: 1.5px solid var(--border);
  border-radius: 10px;
  margin-bottom: 8px;
  font-size: .95rem;
  background: var(--surface);
  transition: border-color .18s, box-shadow .18s, background .18s;
}
.order-list a.order-item:hover {
  border-color: var(--brand);
  box-shadow: 0 3px 14px rgba(255,95,0,.1);
  background: var(--brand-light);
}
.order-list a.order-item:hover .order-num { background: var(--brand); }
.order-num {
  flex-shrink: 0; margin-top: 2px;
  width: 26px; height: 26px;
  border-radius: 50%;
  background: var(--brand);
  color: #fff;
  font-size: .8rem; font-weight: 800;
  display: flex; align-items: center; justify-content: center;
  transition: background .18s;
}
.order-num.opt { background: var(--text-light); }
.order-list a.order-item:hover .order-num.opt { background: var(--text-mid); }
.order-text { flex: 1; min-width: 0; }
.order-text strong { font-weight: 700; display: block; margin-bottom: 3px; }
.order-text > span { color: var(--text-mid); font-size: .88rem; }
.order-arrow { margin-left: auto; font-size: 16px; color: var(--brand); flex-shrink: 0; align-self: center; }
.opt-tag {
  display: inline-block;
  font-size: 10px; font-weight: 700;
  color: var(--text-light);
  border: 1px solid var(--border);
  border-radius: 20px;
  padding: 1px 8px;
  margin-left: 6px;
  vertical-align: middle;
}
.sub-links {
  display: flex; flex-wrap: wrap; gap: 6px;
  margin-top: 8px;
}
.sub-link {
  display: inline-flex; align-items: center; gap: 4px;
  font-size: .78rem; font-weight: 600;
  color: var(--brand) !important;
  background: rgba(255,95,0,.07);
  border: 1px solid rgba(255,95,0,.18);
  border-radius: 20px;
  padding: 3px 10px;
  transition: background .15s, border-color .15s;
  white-space: nowrap;
}
.sub-link:hover {
  background: rgba(255,95,0,.18) !important;
  border-color: var(--brand) !important;
}
.sub-link.opt {
  color: var(--text-mid) !important;
  background: var(--bg);
  border-color: var(--border);
}
.sub-link.opt:hover {
  color: var(--brand) !important;
  background: rgba(255,95,0,.07) !important;
  border-color: rgba(255,95,0,.3) !important;
}

/* ── note ── */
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

/* ── info note (파란 계열) ── */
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

/* ── API 배너 ── */
.api-bar {
  display: flex; align-items: center; gap: 14px;
  padding: 16px 20px; border-radius: 10px;
  background: var(--dev-light);
  border: 1px solid rgba(99,102,241,.18);
  margin-top: 48px;
  transition: all .18s;
}
.api-bar:hover { border-color: var(--dev); }
.api-bar-icon { font-size: 20px; flex-shrink: 0; }
.api-bar strong { display: block; font-size: 1rem; font-weight: 700; color: var(--dev) !important; margin-bottom: 2px; }
.api-bar span { font-size: .9rem; color: var(--text-mid) !important; }
.api-bar-arrow { margin-left: auto; font-size: 16px; color: var(--dev) !important; flex-shrink: 0; }

.divider { height: 1px; background: var(--border); margin: 36px 0; }

@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
  .param-table, .compare-table { display: block; overflow-x: auto; -webkit-overflow-scrolling: touch; }

  .cards, .cards.two { grid-template-columns: 1fr; }
  .compare-table { font-size: .82rem; }
}


/* ── 연동 방식 선택 탭 ── */
#method-lib, #method-url { display: none; }

/* 카드(label) 선택 상태 — onclick IIFE 가 .featured 클래스 토글로 단독 처리 (2026-05-26) */
/* CSS :checked ~ 룰은 시뮬레이터에서 onclick과 충돌(specificity가 더 높아 featured 스타일을 덮음) — 제거 */
/* URL 선택 시 적용되는 featured 스타일: 위 .card.featured 룰 (line 92) 사용 */

/* 패널 전환 */
.method-panel { display: none; }
#method-lib:checked ~ .method-step2 .panel-lib { display: block; }
#method-url:checked ~ .method-step2 .panel-url { display: block; }

/* URL 방식 단순 시작 카드 */
.url-start-card {
  display: flex; align-items: center; gap: 16px;
  padding: 24px 24px;
  border-radius: 12px;
  border: 1.5px solid var(--brand-border);
  background: var(--brand-light);
  transition: border-color .18s, box-shadow .18s;
  margin-bottom: 16px;
}
.url-start-card:hover {
  border-color: var(--brand);
  box-shadow: 0 4px 18px rgba(255,95,0,.12);
}
.url-start-icon { font-size: 32px; flex-shrink: 0; }
.url-start-card h3 { font-size: 1.05rem; font-weight: 800; margin-bottom: 4px; }
.url-start-card p  { font-size: .88rem; color: var(--text-mid); line-height: 1.65; }
.url-start-arrow { margin-left: auto; font-size: 20px; color: var(--brand); flex-shrink: 0; }

/* ── ReadMe.io CSS-only radio 탭 노출 방어 (2026-05-26 · R17) ── */
.sl-wrap.sl-wrap input[type="radio"]{
  display: none !important;
  position: absolute !important;
  opacity: 0 !important;
  pointer-events: none !important;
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
  <p>자사몰 웹 환경에 소스라이브 플레이어를 연동하기 위한 가이드입니다.<br>
  연동 방식을 선택하고 아래 권장 순서대로 진행하면 빠르게 연동을 완료할 수 있습니다.</p>
</div>

<!-- STEP 1: 연동 방식 선택 -->
<input type="radio" name="method" id="method-lib" checked>
<input type="radio" name="method" id="method-url">
<div class="step">
  <div class="step-label">
    <span class="step-badge">Step 1</span>
    <span class="step-title">연동 방식을 선택하세요</span>
  </div>
  <p class="step-sub">소스라이브 웹 플레이어는 두 가지 방식으로 연동할 수 있습니다. 대부분의 경우 <strong>라이브러리 방식</strong>을 권장합니다.</p>

  <div class="cards two method-cards">
    <label for="method-lib" class="card featured" style="--c:var(--brand);" onclick="(function(b){var cards=document.querySelectorAll('.method-cards .card');cards.forEach(function(c){c.classList.remove('featured')});b.classList.add('featured');var s2=document.querySelector('.method-step2');if(s2){s2.querySelectorAll('.method-panel').forEach(function(p){p.style.display='none'});var rid=b.getAttribute('for');var pcls=rid==='method-lib'?'panel-lib':'panel-url';var pn=s2.querySelector('.method-panel.'+pcls);if(pn)pn.style.display='block'}setTimeout(function(){var e=document.getElementById('step2');if(e)e.scrollIntoView({block:'start'})},50)})(this)">
      <span class="featured-tag">추천</span>
      <div class="card-emoji">📦</div>
      <h3>라이브러리 방식</h3>
      <p>JS 라이브러리를 삽입해 자사몰 페이지에 플레이어를 직접 구성합니다. 인증·플로팅·브릿지 이벤트 등 부가 기능을 함께 사용할 수 있습니다.</p>
      <span class="card-arrow">작업 순서 확인 ↓</span>
    </label>
    <label for="method-url" class="card" style="--c:var(--brand);" onclick="(function(b){var cards=document.querySelectorAll('.method-cards .card');cards.forEach(function(c){c.classList.remove('featured')});b.classList.add('featured');var s2=document.querySelector('.method-step2');if(s2){s2.querySelectorAll('.method-panel').forEach(function(p){p.style.display='none'});var rid=b.getAttribute('for');var pcls=rid==='method-lib'?'panel-lib':'panel-url';var pn=s2.querySelector('.method-panel.'+pcls);if(pn)pn.style.display='block'}setTimeout(function(){var e=document.getElementById('step2');if(e)e.scrollIntoView({block:'start'})},50)})(this)">
      <div class="card-emoji">🔗</div>
      <h3>URL 방식</h3>
      <p>어드민에서 발급된 라이브 URL로 사용자를 이동시켜 플레이어를 실행합니다. JS 삽입 없이 빠르게 시작할 수 있습니다.</p>
      <span class="card-arrow">작업 순서 확인 ↓</span>
    </label>
  </div>

  <!-- 비교 테이블 -->
  <table class="compare-table">
    <thead>
      <tr>
        <th></th>
        <th class="brand">📦 라이브러리 방식</th>
        <th>🔗 URL 방식</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>플레이어 위치</td>
        <td>자사몰 페이지 내 직접 삽입</td>
        <td>플레이어 기본 화면으로 이동</td>
      </tr>
      <tr>
        <td>개발 난이도</td>
        <td>보통</td>
        <td>낮음</td>
      </tr>
      <tr>
        <td>사용자 인증</td>
        <td>게스트 모드 / 간편 인증 / JWT / 플레이어 내 로그인 선택 가능</td>
        <td>게스트 모드 / JWT (쿼리 파라미터 방식) / 플레이어 내 로그인 선택 가능</td>
      </tr>
      <tr>
        <td>브릿지 이벤트</td>
        <td>지원 <span class="badge yes">✓</span></td>
        <td>미지원 <span class="badge no">✗</span></td>
      </tr>
      <tr>
        <td>플로팅 기능</td>
        <td>지원 <span class="badge yes">✓</span></td>
        <td>미지원 <span class="badge no">✗</span></td>
      </tr>
      <tr>
        <td>적합한 상황</td>
        <td>자사몰 내 플레이어 임베드, 상품·쿠폰 이벤트 처리 필요 시</td>
        <td>빠른 연동, 외부 채널 링크 공유 시</td>
      </tr>
    </tbody>
  </table>

  <div class="note">
    💡 <span><strong>두 방식을 함께 사용할 수 있습니다.</strong> 자사몰 내에는 라이브러리 방식으로 플레이어를 삽입하고, SNS·이메일 등 외부 공유용으로는 URL 방식을 병행하는 것이 일반적입니다.</span>
  </div>
</div>

<!-- STEP 2: 권장 작업 순서 (method radio 형제 요소) -->
<div class="step method-step2" id="step2">
  <div class="step-label">
    <span class="step-badge">Step 2</span>
    <span class="step-title">권장 작업 순서</span>
  </div>

  <!-- ── 라이브러리 방식 패널 ── -->
  <div class="method-panel panel-lib" style="display:block;">
    <p class="step-sub">라이브러리 방식 기준 권장 순서입니다. 선택 항목은 서비스 요구사항에 따라 추가하세요.</p>
    <ul class="order-list">
      <a href="/docs/saucelive-player-web-library-installation" class="order-item" target="_blank" rel="noopener noreferrer">
        <div class="order-num">1</div>
        <div class="order-text">
          <strong>라이브러리 설치</strong>
          <span>라이브러리 스크립트 삽입 및 기본 표시 확인</span>
        </div>
        <span class="order-arrow">→</span>
      </a>
      <a href="/docs/saucelive-player-web-library-authentication" class="order-item" target="_blank" rel="noopener noreferrer">
        <div class="order-num">2</div>
        <div class="order-text">
          <strong>사용자 인증</strong>
          <span>게스트 모드·간편 인증·JWT·플레이어 내 로그인 중 서비스에 맞는 방식 선택</span>
        </div>
        <span class="order-arrow">→</span>
      </a>
      <li class="order-item">
        <div class="order-num opt">3</div>
        <div class="order-text">
          <strong>브릿지 이벤트 연동 <span class="opt-tag">선택</span></strong>
          <span>플레이어 ↔ 자사몰 간 이벤트 핸들링 — 상품 클릭, 쿠폰 발급, 리워드 처리</span>
          <div class="sub-links">
            <a href="/docs/saucelive-player-web-bridge" class="sub-link" target="_blank" rel="noopener noreferrer">브릿지 이벤트 연동</a>
            <a href="/docs/saucelive-player-web-bridge-login" class="sub-link" target="_blank" rel="noopener noreferrer">로그인 연동</a>
            <a href="/docs/saucelive-player-web-bridge-product-click" class="sub-link" target="_blank" rel="noopener noreferrer">상품 클릭 연동</a>
            <a href="/docs/saucelive-player-web-bridge-coupon" class="sub-link" target="_blank" rel="noopener noreferrer">쿠폰 연동</a>
            <a href="/docs/saucelive-player-web-bridge-reward" class="sub-link" target="_blank" rel="noopener noreferrer">리워드 연동</a>
            <a href="/docs/saucelive-player-web-bridge-payload" class="sub-link" target="_blank" rel="noopener noreferrer">브릿지 이벤트 레퍼런스</a>
          </div>
        </div>
      </li>
      <a href="/docs/saucelive-player-web-library-floating" class="order-item" target="_blank" rel="noopener noreferrer">
        <div class="order-num opt">4</div>
        <div class="order-text">
          <strong>플로팅 플레이어 <span class="opt-tag">선택</span></strong>
          <span>페이지 이동 시에도 플레이어를 작은 화면으로 계속 시청할 수 있도록 구현</span>
        </div>
        <span class="order-arrow">→</span>
      </a>
    </ul>
    <div class="note-info">
      ⚡ <span><strong>문제가 발생했나요?</strong> 연동 중 오류가 생겼다면 <a href="/docs/saucelive-player-web-advanced-errors" style="color:var(--dev);font-weight:700;" target="_blank" rel="noopener noreferrer">에러 가이드</a>와 <a href="/docs/saucelive-player-web-advanced-faq" style="color:var(--dev);font-weight:700;" target="_blank" rel="noopener noreferrer">자주 묻는 질문</a>을 먼저 확인해 주세요.</span>
    </div>
  </div>

  <!-- ── URL 방식 패널 ── -->
  <div class="method-panel panel-url">
    <p class="step-sub">URL 방식은 별도 설치 없이 가이드만 따라하면 바로 시작할 수 있습니다.</p>
    <a href="/docs/saucelive-player-web-url" class="url-start-card" target="_blank" rel="noopener noreferrer">
      <span class="url-start-icon">🔗</span>
      <div>
        <h3>URL 연동 바로 시작하기</h3>
        <p>단축 URL / 풀 URL 구성 방법, 파라미터 설정, 시나리오별 예시를 한 페이지에서 확인할 수 있습니다.</p>
      </div>
      <span class="url-start-arrow">→</span>
    </a>
    <div class="note">
      💡 <span><strong>나중에 라이브러리 방식으로 전환할 수 있습니다.</strong> URL 방식으로 빠르게 시작하고, 인증·브릿지 이벤트·플로팅 기능이 필요해지면 라이브러리 방식으로 전환하세요. 전환 부담은 낮습니다.</span>
    </div>
    <div class="note-info">
      ⚡ <span><strong>문제가 발생했나요?</strong> 연동 중 오류가 생겼다면 <a href="/docs/saucelive-player-web-advanced-errors" style="color:var(--dev);font-weight:700;" target="_blank" rel="noopener noreferrer">에러 가이드</a>와 <a href="/docs/saucelive-player-web-advanced-faq" style="color:var(--dev);font-weight:700;" target="_blank" rel="noopener noreferrer">자주 묻는 질문</a>을 먼저 확인해 주세요.</span>
    </div>
  </div>

</div>

<div class="divider"></div>

<!-- 릴리즈노트 배너 -->
<a href="/docs/saucelive-player-web-advanced-release-notes" class="api-bar" target="_blank" rel="noopener noreferrer">
  <span class="api-bar-icon">📋</span>
  <div>
    <strong>라이브러리 릴리즈노트</strong>
    <span>라이브러리 버전별 변경사항을 확인하세요.</span>
  </div>
  <span class="api-bar-arrow">→</span>
</a>

<!-- API 배너 -->
<a href="https://docs.sauce.im/reference/api-%EC%9D%B8%EC%A6%9D" target="_blank" class="api-bar" style="margin-top:12px;">
  <span class="api-bar-icon">⚡</span>
  <div>
    <strong>API 문서</strong>
    <span>서버 간 연동을 위한 인증 방식 및 전체 API 규격을 확인할 수 있습니다.</span>
  </div>
  <span class="api-bar-arrow">→</span>
</a>


</div>
</body>
</html>

`}</HTMLBlock>
