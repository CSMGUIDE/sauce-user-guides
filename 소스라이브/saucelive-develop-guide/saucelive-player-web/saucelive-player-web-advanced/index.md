---
title: 고급·문제해결
excerpt: 'iframe 연동, 에러 대응, 자주 묻는 질문, 릴리즈 노트 등 심화 설정과 문제 해결을 위한 가이드입니다.'
icon: 🔧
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
<title>고급·문제해결 — 소스라이브 플레이어</title>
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

.guide-cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(190px, 1fr));
  gap: 12px;
}
.guide-card {
  display: block;
  padding: 20px 18px;
  border-radius: 10px;
  border: 1.5px solid var(--border);
  background: var(--surface);
  transition: border-color .18s, box-shadow .18s, transform .18s;
}
.guide-card:hover {
  border-color: var(--brand);
  box-shadow: 0 4px 18px rgba(0,0,0,.07);
  transform: translateY(-2px);
}
.gc-emoji { font-size: 22px; margin-bottom: 10px; }
.gc-title { font-size: .95rem; font-weight: 800; margin-bottom: 5px; color: var(--text-dark); }
.gc-desc  { font-size: .82rem; color: var(--text-mid); line-height: 1.6; }
.gc-arrow { display: inline-block; margin-top: 10px; font-size: .78rem; font-weight: 700; color: var(--brand); }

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
  .guide-cards { grid-template-columns: 1fr 1fr; }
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


<div class="section">
  <div class="section-title">가이드 목록</div>
  <p class="section-sub">필요한 항목을 선택해 이동하세요.</p>
  <div class="guide-cards">
    <a href="/docs/saucelive-player-web-advanced-iframe" class="guide-card">
      <div class="gc-emoji">🖼️</div>
      <div class="gc-title">iframe 연동 가이드</div>
      <div class="gc-desc">iframe으로 플레이어를 삽입할 때의 속성 설정, 양방향 통신, 성능 최적화 방법입니다.</div>
      <div class="gc-arrow">가이드 보기 →</div>
    </a>
    <a href="/docs/saucelive-player-web-advanced-errors" class="guide-card">
      <div class="gc-emoji">🚨</div>
      <div class="gc-title">에러 가이드</div>
      <div class="gc-desc">iOS UI 깨짐, JWT 인증 오류, 브릿지 이벤트 미설정 등 자주 발생하는 오류의 원인과 해결 방법입니다.</div>
      <div class="gc-arrow">가이드 보기 →</div>
    </a>
    <a href="/docs/saucelive-player-web-advanced-faq" class="guide-card">
      <div class="gc-emoji">❓</div>
      <div class="gc-title">자주 묻는 질문</div>
      <div class="gc-desc">설치, 인증, 브릿지 이벤트, 일반 사항별로 자주 묻는 질문과 답변을 모아놓았습니다.</div>
      <div class="gc-arrow">가이드 보기 →</div>
    </a>
    <a href="/docs/saucelive-player-web-advanced-release-notes" class="guide-card">
      <div class="gc-emoji">📝</div>
      <div class="gc-title">릴리즈 노트</div>
      <div class="gc-desc">소스라이브 플레이어 웹 SDK와 구형 라이브러리의 버전별 변경사항과 신기능을 확인할 수 있습니다.</div>
      <div class="gc-arrow">가이드 보기 →</div>
    </a>
  </div>
</div>

<a href="/docs/saucelive-player-web-advanced-iframe" class="nav-next">
  <div>
    <div class="nav-next-label">첫 번째 가이드</div>
    <div class="nav-next-title">🖼️ iframe 연동 가이드</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>

</div>
</body>
</html>
`}</HTMLBlock>
