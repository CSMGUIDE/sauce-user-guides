---
title: 라이브러리 연동
excerpt: 'JS 라이브러리를 삽입해 자사몰 페이지에 소스라이브 플레이어를 직접 구성하는 방식입니다. 사용자 인증·플로팅·브릿지 이벤트 등 부가 기능을 모두 활용할 수 있습니다.'
icon: 📦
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
<title>라이브러리 연동 — 소스라이브 플레이어</title>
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
  margin-bottom: 20px; line-height: 1.7;
  padding-left: 11px;
}

.order-list { list-style: none; display: flex; flex-direction: column; gap: 8px; }
.order-item {
  display: flex; align-items: flex-start; gap: 14px;
  padding: 16px 18px;
  border: 1.5px solid var(--border);
  border-radius: 10px;
  background: var(--surface);
  transition: border-color .18s, box-shadow .18s, background .18s;
}
a.order-item:hover {
  border-color: var(--brand);
  box-shadow: 0 3px 14px rgba(255,95,0,.1);
  background: var(--brand-light);
}
a.order-item:hover .order-num { background: var(--brand); }
.order-num {
  flex-shrink: 0; margin-top: 2px;
  width: 28px; height: 28px;
  border-radius: 50%;
  background: var(--brand);
  color: #fff;
  font-size: .8rem; font-weight: 800;
  display: flex; align-items: center; justify-content: center;
  transition: background .18s;
}
.order-num.opt { background: var(--text-light); }
a.order-item:hover .order-num.opt { background: var(--text-mid); }
.order-text { flex: 1; min-width: 0; }
.order-text strong { font-weight: 700; display: block; margin-bottom: 3px; font-size: .98rem; }
.order-text span { color: var(--text-mid); font-size: .88rem; }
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
.order-arrow { margin-left: auto; font-size: 16px; color: var(--brand); flex-shrink: 0; align-self: center; }

.compare-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}
.compare-box {
  padding: 18px 20px;
  border-radius: 10px;
  border: 1.5px solid var(--border);
  background: var(--surface);
}
.compare-box.highlight {
  border-color: var(--brand-border);
  background: var(--brand-light);
}
.compare-box-label {
  font-size: .72rem; font-weight: 700; letter-spacing: .5px;
  text-transform: uppercase; margin-bottom: 8px;
}
.compare-box.highlight .compare-box-label { color: var(--brand); }
.compare-box .compare-box-label { color: var(--text-light); }
.compare-box h3 { font-size: .98rem; font-weight: 800; margin-bottom: 6px; }
.compare-box p { font-size: .85rem; color: var(--text-mid); line-height: 1.65; }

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

@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
  .compare-grid { grid-template-columns: 1fr; }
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


/* ── ReadMe .markdown-body ul/ol/li+li 오버라이드 방어 (R23) ── */
.sl-wrap.sl-wrap .order-list{
  list-style: none !important;
  padding-left: 0 !important;
  margin: 0 !important;
}
.sl-wrap.sl-wrap .order-list > li + li{ margin-top: 0 !important; }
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


<div class="section">
  <div class="section-title">권장 작업 순서</div>
  <p class="section-sub">아래 순서대로 진행하면 연동이 완료됩니다. 선택 항목은 서비스 요구사항에 따라 추가하세요.</p>
  <ul class="order-list">
    <a href="/docs/saucelive-player-web-library-installation" class="order-item">
      <div class="order-num">1</div>
      <div class="order-text">
        <strong>라이브러리 설치</strong>
        <span>라이브러리 스크립트 삽입 및 기본 표시 확인</span>
      </div>
      <span class="order-arrow">→</span>
    </a>
    <a href="/docs/saucelive-player-web-library-authentication" class="order-item">
      <div class="order-num">2</div>
      <div class="order-text">
        <strong>사용자 인증</strong>
        <span>게스트 모드·간편 인증·JWT·플레이어 내 로그인 중 서비스에 맞는 방식 선택. 로그아웃 처리 포함</span>
      </div>
      <span class="order-arrow">→</span>
    </a>
    <a href="/docs/saucelive-player-web-library-floating" class="order-item">
      <div class="order-num opt">3</div>
      <div class="order-text">
        <strong>플로팅 플레이어 <span class="opt-tag">선택</span></strong>
        <span>페이지 이동 시에도 플레이어를 작은 화면으로 계속 시청할 수 있도록 구현</span>
      </div>
      <span class="order-arrow">→</span>
    </a>
    <a href="/docs/saucelive-player-web-library-payload" class="order-item">
      <div class="order-num opt">4</div>
      <div class="order-text">
        <strong>라이브러리 파라미터 레퍼런스 <span class="opt-tag">참고</span></strong>
        <span>setInit · setMemberObject · setMemberToken · setFloatingType 전체 파라미터 확인</span>
      </div>
      <span class="order-arrow">→</span>
    </a>
  </ul>
  <div class="note-info" style="margin-top:20px;">
    📘 <span><strong>브릿지 이벤트 연동.</strong> 라이브러리 연동을 마치면 <a class="sl-link" href="/docs/saucelive-player-web-bridge">브릿지 이벤트 연동</a>으로 이어집니다. 상품 클릭, 쿠폰 발급, 로그인 요청 등 플레이어↔자사몰 간 이벤트를 처리할 수 있습니다.</span>
  </div>
</div>

<a href="/docs/saucelive-player-web-library-installation" class="nav-next">
  <div>
    <div class="nav-next-label">첫 번째 단계</div>
    <div class="nav-next-title">📦 라이브러리 설치</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>

</div>
</body>
</html>
`}</HTMLBlock>
