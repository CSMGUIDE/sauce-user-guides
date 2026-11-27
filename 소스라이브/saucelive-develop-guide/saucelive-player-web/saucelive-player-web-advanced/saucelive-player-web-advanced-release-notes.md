---
title: 릴리즈 노트
excerpt: '소스라이브 플레이어 웹 SDK와 구형 라이브러리(`SauceLiveLib.js`)의 버전별 변경 이력입니다. 웹 SDK는 설치 코드를 고치지 않아도 새 버전이 적용되므로, 바뀐 동작을 아래 기록에서 확인하세요.'
icon: 📝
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
<title>릴리즈 노트 — 소스라이브 플레이어</title>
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

/* ── 인트로 메타 ── */
.meta-chip {
  display: inline-flex; align-items: center; gap: 5px;
  font-size: .78rem; font-weight: 600;
  color: var(--text-mid); background: var(--bg);
  border: 1px solid var(--border); border-radius: 20px;
  padding: 3px 10px;
}

/* ── 버전 타임라인 ── */
.changelog { display: flex; flex-direction: column; gap: 0; }

.version-block {
  display: grid;
  grid-template-columns: 100px minmax(0, 1fr);
  gap: 0 24px;
  position: relative;
}

/* 왼쪽 타임라인 레일 */
.version-block::before {
  content: '';
  position: absolute;
  left: 99px;
  top: 0; bottom: 0;
  width: 2px;
  background: var(--border);
}
.version-block:last-child::before {
  bottom: 50%;
}

.version-meta {
  padding: 20px 16px 0 0;
  text-align: right;
  position: relative;
  flex-shrink: 0;
}
/* 타임라인 점 */
.version-meta::after {
  content: '';
  position: absolute;
  right: -5px;
  top: 28px;
  width: 10px; height: 10px;
  border-radius: 50%;
  background: var(--border);
  border: 2px solid var(--surface);
  z-index: 1;
}
.version-block.latest .version-meta::after {
  background: var(--brand);
  box-shadow: 0 0 0 3px var(--brand-border);
}

.version-num {
  font-size: .95rem; font-weight: 800; color: var(--text-dark);
  font-family: 'SF Mono', 'Fira Code', monospace;
}
.version-date {
  font-size: .75rem; color: var(--text-light);
  margin-top: 2px;
}
.version-badge {
  display: inline-block;
  margin-top: 6px;
  font-size: .68rem; font-weight: 700; letter-spacing: .3px;
  padding: 2px 8px; border-radius: 20px;
}
.badge-latest  { background: var(--brand-light);  color: var(--brand);  border: 1px solid var(--brand-border); }
.badge-stable  { background: var(--green-light);  color: var(--green);  border: 1px solid rgba(16,185,129,.2); }
.badge-minor   { background: var(--dev-light);    color: var(--dev);    border: 1px solid rgba(99,102,241,.18); }
.badge-patch   { background: var(--bg);           color: var(--text-light); border: 1px solid var(--border); }
.badge-deprecated { background: var(--red-light); color: var(--red);    border: 1px solid rgba(239,68,68,.2); }

.version-content {
  padding: 20px 0 36px;
  border: none;
}

.version-title {
  font-size: 1rem; font-weight: 800; color: var(--text-dark);
  margin-bottom: 14px;
  line-height: 1.4;
}

/* ── 변경 항목 카드 ── */
.change-list { display: flex; flex-direction: column; gap: 8px; }

.change-item {
  border: 1.5px solid var(--border);
  border-radius: 10px;
  overflow: hidden;
  min-width: 0;
}
.change-header {
  display: flex; align-items: flex-start; gap: 10px;
  padding: 12px 14px;
  background: var(--surface);
}
.change-tag {
  flex-shrink: 0;
  margin-top: 1px;
  font-size: .68rem; font-weight: 700; letter-spacing: .3px;
  padding: 2px 8px; border-radius: 20px;
  white-space: nowrap;
}
.tag-new       { background: var(--brand-light);  color: var(--brand);  border: 1px solid var(--brand-border); }
.tag-improved  { background: var(--green-light);  color: var(--green);  border: 1px solid rgba(16,185,129,.2); }
.tag-fixed     { background: var(--dev-light);    color: var(--dev);    border: 1px solid rgba(99,102,241,.18); }
.tag-changed   { background: var(--amber-light);  color: var(--amber);  border: 1px solid rgba(245,158,11,.2); }
.tag-removed   { background: var(--red-light);    color: var(--red);    border: 1px solid rgba(239,68,68,.2); }
.tag-security  { background: var(--purple-light); color: var(--purple); border: 1px solid rgba(139,92,246,.18); }

.change-text {
  font-size: .9rem; color: var(--text-dark); line-height: 1.55; font-weight: 500; flex: 1; min-width: 0;
}
.change-text .sub {
  display: block; margin-top: 3px;
  font-size: .82rem; color: var(--text-mid); font-weight: 400; line-height: 1.6;
}

/* ── 인라인 코드 블록 ── */
.diff-block {
  background: var(--code-bg);
  border-radius: 8px; overflow-x: auto;
  margin: 10px 14px 14px;
}
.diff-label {
  font-size: .72rem; font-weight: 700; letter-spacing: .4px;
  padding: 6px 14px 0;
  color: #64748b; font-family: 'SF Mono', 'Fira Code', monospace;
}
.diff-block pre {
  padding: 8px 14px 14px;
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .82rem; line-height: 1.7; color: var(--code-text);
  overflow-x: auto;
}
.d-add { color: #86efac; }
.d-del { color: #fca5a5; text-decoration: line-through; opacity: .7; }
.d-key { color: var(--code-key); }
.d-val { color: var(--code-val); }
.d-str { color: var(--code-string); }
.d-cmt { color: #64748b; font-style: italic; }

/* ── 묶음 제목 · 참고 콜아웃 (다른 페이지의 같은 컴포넌트) ── */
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
.note-info {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--dev-light); border: 1px solid rgba(99,102,241,.18);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-info strong { color: var(--dev); }

/* ── 업그레이드 가이드 배너 ── */
.upgrade-banner {
  margin-top: 8px;
  background: var(--amber-light);
  border: 1.5px solid rgba(245,158,11,.25);
  border-radius: 8px;
  padding: 12px 14px;
  display: flex; align-items: flex-start; gap: 8px;
  font-size: .86rem; color: var(--text-dark); line-height: 1.6;
}
.upgrade-banner .icon { font-size: 1rem; flex-shrink: 0; margin-top: 1px; }
.upgrade-banner strong { font-weight: 700; }
.upgrade-banner a { color: var(--amber) !important; font-weight: 700; }


@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
  .version-block { display: block; }
  .version-block::before { display: none; }
  .version-meta {
    display: flex; align-items: center; gap: 10px;
    padding: 20px 0 4px; text-align: left;
  }
  .version-meta::after { display: none; }
  .version-content { padding: 8px 0 28px; }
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
    <span class="meta-chip">🌐 웹 SDK 최신: v1.5.0 · 2026-11-24</span>
    <span class="meta-chip">📦 구형 라이브러리 마지막 기록: v1.13.0 · 2026-08-26</span>
  </div>



<div class="section-title">소스라이브 플레이어 웹 SDK</div>
<div class="changelog">

  <div class="version-block latest">
    <div class="version-meta">
      <div class="version-num">웹 SDK v1.5.0</div>
      <div class="version-date">2026-11-24</div>
      <span class="version-badge badge-latest">Latest</span>
    </div>
    <div class="version-content">
      <div class="version-title">컨테이너가 있는 페이지로 들어오면 방송이 컨테이너로 옮겨 뜸</div>
      <div class="note-info" style="margin:0 0 10px;">📘 <span>1.3.1 · 1.3.2 · 1.4.0의 변경은 운영에 따로 나가지 않고 1.5.0과 함께 나갔습니다.</span></div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-changed">변경</span>
            <span class="change-text">
              플로팅으로 보던 방송이 컨테이너가 있는 페이지에서 컨테이너로 옮겨 뜸
              <span class="sub">플로팅 플레이어로 방송을 보던 시청자가 컨테이너가 있는 페이지에 들어오면, 방송이 컨테이너로 옮겨 뜹니다. 지금까지는 플로팅으로 남고 컨테이너는 비어 있었습니다. 옮길 때 플레이어를 다시 불러오므로 영상이 1~3초 멈춥니다. 끊기지 않는 플로팅을 켠 몰에서는 시청자가 그 탭에서 처음 들어가는 컨테이너 페이지를 한 번 더 불러오고, 그 뒤 뒤로 · 앞으로 가기도 페이지를 새로 불러옵니다. 방문 수 집계 도구에 그 페이지가 두 번 잡힐 수 있습니다. 옵션 · 명령 · 이벤트는 바뀌지 않습니다.</span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              닫은 방송을 다시 띄우는 페이지 — <code>reopenClosedPathList</code>
              <span class="sub">적은 페이지에서 컨테이너의 방송을 닫고 나가면 주소창의 방송 쿼리를 남겨, 뒤로 가기로 돌아올 때 그 방송이 컨테이너에 다시 뜹니다. 이 페이지에서는 플로팅이나 모달을 닫고 새로고침해도 라이브 중인 방송이 다시 뜹니다. 브라우저가 뒤로 가기 캐시로 화면을 되살리면 다시 띄우지 않습니다. 방송이 페이지 본문인 페이지에만 넣으세요. <a class="sl-link" href="/docs/saucelive-player-web-library-payload#sl-options">라이브러리 파라미터 레퍼런스</a></span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-changed">변경</span>
            <span class="change-text">
              <code>open</code> 바로 뒤에 부른 <code>setPosition</code>은 연결을 기다리지 않고 위치를 바꿈
              <span class="sub">컨테이너가 있는 페이지에서 <code>open</code> 뒤 <code>setPosition('inline')</code>을 부르면 모달이 먼저 보이지 않고 처음부터 컨테이너에 뜹니다. 조건은 <code>open</code> 앞과 <code>open</code> · <code>setPosition</code> 사이에 다른 명령이 없는 것입니다(이벤트 등록 <code>on</code>은 세지 않습니다). 위치는 먼저 바뀌어도 명령의 성공 · 실패는 플레이어 연결이 끝난 뒤에 정해집니다. 이때 <code>positionChange</code> 이벤트가 <code>open</code> · <code>ready</code>보다 먼저 올 수 있습니다. <a class="sl-link" href="/docs/saucelive-player-web-library-payload#sl-commands">라이브러리 파라미터 레퍼런스</a></span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-fixed">수정</span>
            <span class="change-text">
              처음 부른 <code>open</code> 명령에 <code>open</code> 이벤트가 두 번 오던 문제
              <span class="sub">플레이어를 띄우려고 처음 부른 <code>open</code> 명령에는 <code>open</code> 이벤트가 연결이 끝났을 때 한 번만 옵니다. <code>open</code>보다 앞서 다른 명령(<code>on</code>은 빼고)을 부르지 않았을 때입니다.</span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-improved">개선</span>
            <span class="change-text">
              비어 있는 컨테이너를 숨겨도 방송이 뜸
              <span class="sub">비어 있는 컨테이너 자체를 숨겨도(<code>#saucelive-player:empty { display: none; }</code>) Safari에서 방송이 컨테이너에 뜹니다. Chrome과 삼성 인터넷은 전에도 떴습니다. 컨테이너에 너비가 있어야 하고, 내용으로 너비가 정해지는 컨테이너(<code>inline-block</code>, 너비 없는 flex 자식)와 컨테이너를 감싼 요소를 숨긴 경우는 지금처럼 보이지 않습니다.</span>
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">웹 SDK v1.3.0</div>
      <div class="version-date">2026-11-18</div>
    </div>
    <div class="version-content">
      <div class="version-title">소스라이브 플레이어 웹 SDK 공개</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              설치 코드 3줄 — <code>SauceLive.Player('init', { partnerId })</code>
              <span class="sub">설치 주소(<code>https://player.sauceflex.com/static/web-sdk/saucelive-player.min.js</code>)에 버전이 없습니다. 웹 SDK 버전이 바뀌어도 설치 코드는 고치지 않습니다. <a class="sl-link" href="/docs/saucelive-player-web-library-installation">라이브러리 설치</a></span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              <code>on</code> 이벤트와 Promise를 돌려주는 명령
              <span class="sub">모든 호출은 <code>SauceLive.Player('이름', 인자)</code> 꼴입니다. 이벤트는 <code>SauceLive.Player('on', 이벤트 이름, 처리 함수)</code>로 받습니다. <a class="sl-link" href="/docs/saucelive-player-web-library-payload">라이브러리 파라미터 레퍼런스</a></span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              오류 코드 19개
              <span class="sub"><code>error</code> 이벤트와 명령의 Promise 실패로 받습니다. <a class="sl-link" href="/docs/saucelive-player-web-advanced-errors">에러 가이드</a></span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-changed">변경</span>
            <span class="change-text">
              공유 주소와 주소창의 방송 쿼리 — <code>slpBid</code>
              <span class="sub">방송을 열면 주소창 주소에 <code>slpBid</code>(큐레이션이면 <code>slpVcid</code>)가 붙고, 닫으면 빠집니다. 공유 경로 <code>share</code>는 <code>target</code>과 상관없이 <code>slpBid</code>를 붙입니다. 옛 쇼룸 쿼리(<code>ssBid</code> · <code>ssVcid</code>)가 든 주소는 열리지 않습니다. <a class="sl-link" href="/docs/saucelive-player-web-library-payload#sl-options">라이브러리 파라미터 레퍼런스</a></span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-changed">변경</span>
            <span class="change-text">
              구형 라이브러리가 같은 페이지에 있으면 웹 SDK가 멈춤 — <code>LEGACY_MODULE_PRESENT</code>
              <span class="sub">구형 코드가 남은 페이지에서는 웹 SDK가 플레이어를 띄우지 않고 멈추며, <code>error</code> 이벤트로 <code>LEGACY_MODULE_PRESENT</code>를 한 번 보냅니다. 구형 코드를 모든 페이지에서 지운 뒤 설치하세요. <a class="sl-link" href="/docs/saucelive-player-web-library-installation#sl-legacy-migration">구형 라이브러리에서 옮기기</a></span>
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

</div><!-- /.changelog 웹 SDK -->

<div class="section-title" style="margin-top:24px;">구형 라이브러리 (<code>SauceLiveLib.js</code>)</div>
<div class="note-info" style="margin:12px 0 16px;">
  📘 <span>아래는 구형 라이브러리의 변경 이력입니다. 구형 라이브러리를 쓰는 몰은 구형 코드를 모두 지운 뒤 웹 SDK를 설치하세요. <a class="sl-link" href="/docs/saucelive-player-web-library-installation#sl-legacy-migration">구형 라이브러리에서 옮기기</a></span>
</div>
<div class="changelog">

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.13.0</div>
      <div class="version-date">2026-08-26</div>
      <span class="version-badge badge-minor">Minor</span>
    </div>
    <div class="version-content">
      <div class="version-title">로그아웃 처리</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              <code>setMemberToken('guest')</code> — 저장된 회원 토큰 폐기
              <span class="sub">플레이어는 인증에 성공한 회원 토큰을 플레이어 도메인 쿠키에 저장합니다. 자사몰 로그아웃 시 예약값 <code>'guest'</code> 를 전달하면 이 토큰을 폐기하고 게스트로 진입합니다. <a class="sl-link" href="/docs/saucelive-player-web-library-authentication-logout">로그아웃 처리</a></span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              브릿지 이벤트 <code>sauceflexEnterAsGuest</code> 추가
              <span class="sub"><code>iframe</code>·앱 웹뷰처럼 라이브러리 호출을 제어할 수 없는 환경에서 같은 동작을 요청합니다. <code>sauceflexEnter</code> 수신 직후에 전송합니다.</span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-changed">변경</span>
            <span class="change-text">
              URL 파라미터 <code>accessToken=guest</code> 를 로그아웃 예약값으로 명시
              <span class="sub">URL 방식에서도 같은 동작을 사용합니다. 웹빌더 연동 예제의 게스트 처리도 <code>setMemberToken(' ')</code> 에서 <code>setMemberToken('guest')</code> 로 바뀌었습니다.</span>
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.12.0</div>
      <div class="version-date">2026-08-05</div>
      <span class="version-badge badge-minor">Minor</span>
    </div>
    <div class="version-content">
      <div class="version-title">홈 플로팅 · 플로팅 UI 레이아웃 추가</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              <code>setOnAirInit()</code> 추가 — 파트너 ID로 진행 중인 라이브 자동 선택
              <span class="sub">라이브 ID를 지정하지 않고, 진행 중인 라이브 중 가장 최근에 시작한 라이브를 자동으로 띄웁니다. 홈처럼 노출할 라이브가 정해져 있지 않은 화면에 사용합니다. <a class="sl-link" href="/docs/saucelive-player-web-library-floating">플로팅 플레이어 가이드</a></span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              <code>setFloatingType()</code>에 <code>layout</code> 옵션 추가 — 작은 창 UI 레이아웃 선택
              <span class="sub">기존 버튼 구성(<code>control</code>)에 더해, LIVE 뱃지와 닫기 버튼만 표시하는 <code>badge</code> 레이아웃을 선택할 수 있습니다. 뱃지 이미지도 교체할 수 있습니다. 기본값은 <code>control</code>이라 기존 설정은 그대로 동작합니다. <strong>노출할 버튼은 <code>layout.buttonList</code>로 지정</strong>합니다.</span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-changed">변경</span>
            <span class="change-text">
              플로팅 플레이어 위치 이동(드래그)을 기본 플로팅(<code>basic</code>)으로 제한
              <span class="sub">스크롤 플로팅(<code>scroll</code>)은 위치가 고정됩니다. <code>position</code>으로 노출 위치를 지정하는 것은 두 모드 모두 그대로 가능합니다.</span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-fixed">수정</span>
            <span class="change-text">
              스크롤 플로팅 전환 시 플레이어가 다시 로드되며 내부 UI가 잠시 노출되던 문제 수정
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.11.3</div>
      <div class="version-date">2026-06-17</div>
      <span class="version-badge badge-patch">Patch</span>
    </div>
    <div class="version-content">
      <div class="version-title">iOS 플로팅 표시 · 안정성 개선</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-fixed">수정</span>
            <span class="change-text">
              iOS 15·16에서 스크롤 플로팅 위치가 어긋나거나 투명한 UI가 노출되던 문제 수정
              <span class="sub">노치·홈 인디케이터 영역(safe area) 처리를 보완했습니다.</span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-fixed">수정</span>
            <span class="change-text">
              <code>env: 'stage'</code> 설정에도 일부 요청이 운영 환경으로 전송되던 문제 수정
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-fixed">수정</span>
            <span class="change-text">
              선언하지 않은 브릿지 이벤트가 처리되지 않던 문제 수정
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-improved">개선</span>
            <span class="change-text">
              스크롤 플로팅 감지 처리 정리로 성능 개선 및 이벤트 정리 누락 대응
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.11.2</div>
      <div class="version-date">2026-05-20</div>
      <span class="version-badge badge-patch">Patch</span>
    </div>
    <div class="version-content">
      <div class="version-title">메시지 이벤트 처리 안정화</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-improved">개선</span>
            <span class="change-text">
              브릿지 메시지·공유 메시지 처리 구조 통합 및 에러 핸들링 개선
              <span class="sub">메시지 이벤트 처리를 공통 기반으로 통합해 안정성을 높였습니다.</span>
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.11.1</div>
      <div class="version-date">2026-04-29</div>
      <span class="version-badge badge-patch">Patch</span>
    </div>
    <div class="version-content">
      <div class="version-title">플로팅 레이아웃 버그 수정</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-fixed">수정</span>
            <span class="change-text">
              플로팅 높이 처리 버그 수정
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-improved">개선</span>
            <span class="change-text">
              <code>aspect-ratio</code> 미지원 기기에서의 레이아웃 처리 개선
              <span class="sub">정지 이후 빈 영역의 레이어 위치 문제를 함께 수정했습니다.</span>
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.11.0</div>
      <div class="version-date">2026-03-18</div>
      <span class="version-badge badge-minor">Minor</span>
    </div>
    <div class="version-content">
      <div class="version-title">floatingLinkUrl 동작 · 이벤트 UI 처리 개선</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              <code>floatingLinkUrl</code> 값에 따른 플로팅 동작 분기 추가
              <span class="sub">플로팅 조건 적용 순서도 함께 정비되었습니다.</span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-improved">개선</span>
            <span class="change-text">
              재생 중일 때만 이벤트 UI가 표시되도록 처리
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.10.2</div>
      <div class="version-date">2026-02-12</div>
      <span class="version-badge badge-patch">Patch</span>
    </div>
    <div class="version-content">
      <div class="version-title">iframe 스크롤 이슈 대응</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-fixed">수정</span>
            <span class="change-text">
              iframe 환경에서 스크롤 시 부모 창이 스크롤되지 않던 이슈 대응
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.10.1</div>
      <div class="version-date">2026-01-07</div>
      <span class="version-badge badge-patch">Patch</span>
    </div>
    <div class="version-content">
      <div class="version-title">플로팅 브릿지 동작 조건 정리</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-changed">변경</span>
            <span class="change-text">
              플로팅 관련 브릿지 이벤트는 플로팅 플레이어가 노출된 경우에만 동작하도록 정리
              <span class="sub">scroll 모드에서 플로팅이 노출되지 않은 동안의 브릿지 미동작 로직을 정의했습니다.</span>
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.10.0</div>
      <div class="version-date">2025-12-03</div>
      <span class="version-badge badge-minor">Minor</span>
    </div>
    <div class="version-content">
      <div class="version-title">플로팅 분석 태깅(data-action) 추가</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              플로팅 컨트롤에 <code>data-action</code> 속성 추가
              <span class="sub">플로팅 닫기·확대·음소거·재생 버튼에 <code>data-action</code>을 부여해 Adobe Analytics 등으로 인터랙션을 태깅할 수 있습니다.</span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-improved">개선</span>
            <span class="change-text">
              음소거 상태를 실제 플레이어 상태(<code>isMute</code>)와 일치하도록 처리
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-fixed">수정</span>
            <span class="change-text">
              삼성 인터넷 브라우저의 당겨서 새로고침 동작 차단
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.9.0</div>
      <div class="version-date">2025-11-13</div>
      <span class="version-badge badge-minor">Minor</span>
    </div>
    <div class="version-content">
      <div class="version-title">아임웹 웹빌더 지원 · 플로팅 스냅 개선</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              아임웹 웹빌더 연동 지원
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-improved">개선</span>
            <span class="change-text">
              플로팅 드래그 종료 시 가장 가까운 모서리로 정렬(snap)되도록 동작 개선
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-improved">개선</span>
            <span class="change-text">
              라이브러리 로드 시 자동 <code>preconnect</code>로 초기 로딩 최적화
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.8.1</div>
      <div class="version-date">2025-10-28</div>
      <span class="version-badge badge-patch">Patch</span>
    </div>
    <div class="version-content">
      <div class="version-title">플로팅 노출 안정화</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-fixed">수정</span>
            <span class="change-text">
              이중 플로팅 노출 방지 (플로팅 동작 로직 정리)
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-fixed">수정</span>
            <span class="change-text">
              비정상 URL에서의 플로팅 노출 차단
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-fixed">수정</span>
            <span class="change-text">
              카페24 플로팅 시 기존 커스텀 토글 기능 초기화
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.8.0</div>
      <div class="version-date">2025-10-22</div>
      <span class="version-badge badge-minor">Minor</span>
    </div>
    <div class="version-content">
      <div class="version-title">쿠폰·슬롯배너 앱스킴 · 상품 data-action</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              쿠폰·슬롯배너 앱스킴(앱 전용 링크) 이벤트 추가
              <span class="sub">WebView 환경의 앱 전용 링크 이벤트는 <a class="sl-link" href="/docs/saucelive-player-web-bridge-payload">브릿지 이벤트 레퍼런스</a>에서 확인할 수 있습니다.</span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              상품 클릭 요소에 <code>data-action</code> 세팅
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-fixed">수정</span>
            <span class="change-text">
              상품 페이지 iframe 랜딩 시 이중 플로팅 방지
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.7.0</div>
      <div class="version-date">2025-09-30</div>
      <span class="version-badge badge-minor">Minor</span>
    </div>
    <div class="version-content">
      <div class="version-title">앱스킴(앱 전용 링크) 지원</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              앱스킴 기본 기능 추가 — 배너·상품·슬롯배너 클릭
              <span class="sub">WebView 환경에서 앱 전용 링크(앱스킴) 처리를 지원합니다.</span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-improved">개선</span>
            <span class="change-text">
              메이크샵 로그인 링크를 모바일/PC 환경에 따라 분리 처리
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.6.0</div>
      <div class="version-date">2025-09-10</div>
      <span class="version-badge badge-minor">Minor</span>
    </div>
    <div class="version-content">
      <div class="version-title">플로팅 첫 노출 위치 지정 · 단일 버튼 모드 추가</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              플로팅 첫 노출 위치 지정 — <code>setFloatingType</code>의 <code>position</code> 옵션
              <span class="sub">플로팅 플레이어가 처음 나타나는 모서리(<code>top left</code>·<code>top right</code>·<code>bottom left</code>·<code>bottom right</code>)를 지정할 수 있습니다.</span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              플로팅 버튼 단일 노출 — <code>buttonList</code> 옵션
              <span class="sub">닫기·음소거·확대 버튼 중 원하는 버튼만 노출할 수 있습니다. 자세한 내용은 <a class="sl-link" href="/docs/saucelive-player-web-library-floating">플로팅 플레이어</a>에 있습니다.</span>
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.5.0</div>
      <div class="version-date">2025-02-12</div>
      <span class="version-badge badge-minor">Minor</span>
    </div>
    <div class="version-content">
      <div class="version-title">플로팅 스냅(자동 정렬) 적용</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              플로팅 스냅 기능
              <span class="sub">플로팅 플레이어를 드래그하면 화면 모서리(상단 좌/우, 하단 좌/우) 중 가장 가까운 위치로 자동 정렬됩니다.</span>
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.3.0</div>
      <div class="version-date">2024-12-03</div>
      <span class="version-badge badge-minor">Minor</span>
    </div>
    <div class="version-content">
      <div class="version-title">쿠폰 클릭 브릿지 이벤트 추가</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              <code>sauceflexMoveCoupon</code> 브릿지 이벤트 추가
              <span class="sub">쿠폰 버튼 클릭 시 쿠폰 코드·타입·링크 등을 고객사로 전달합니다. <a class="sl-link" href="/docs/saucelive-player-web-bridge-coupon">쿠폰 연동</a> 가이드가 함께 신설되었습니다.</span>
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.2.0</div>
      <div class="version-date">2024-09-25</div>
      <span class="version-badge badge-minor">Minor</span>
    </div>
    <div class="version-content">
      <div class="version-title">라이브 상태 감지 브릿지 이벤트 추가</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              <code>sauceflexBroadcastStatus</code> 브릿지 이벤트 추가
              <span class="sub">방송 상태가 바뀔 때 자동으로 전송되어, 라이브 시작·종료 등 상태를 고객사 코드에서 감지할 수 있습니다.</span>
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.1.0</div>
      <div class="version-date">2024-03-21</div>
      <span class="version-badge badge-minor">Minor</span>
    </div>
    <div class="version-content">
      <div class="version-title">간이 세팅 모드 · 간편 인증 추가</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              간이 세팅 모드 추가
              <span class="sub">최소 설정만으로 플레이어를 빠르게 띄울 수 있는 모드가 추가되었습니다.</span>
            </span>
          </div>
        </div>

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              간편 인증 사용하기 추가
              <span class="sub">JWT 없이 회원 객체 기반으로 사용자를 식별하는 간편 인증을 지원합니다.</span>
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="version-block">
    <div class="version-meta">
      <div class="version-num">v1.0.0</div>
      <div class="version-date">—</div>
      <span class="version-badge badge-stable">Stable</span>
    </div>
    <div class="version-content">
      <div class="version-title">소스라이브 플레이어 Web 라이브러리 최초 릴리즈</div>
      <div class="change-list">

        <div class="change-item">
          <div class="change-header">
            <span class="change-tag tag-new">NEW</span>
            <span class="change-text">
              라이브러리 임베드 및 기본 플레이어 표시 지원
              <span class="sub">코드 삽입만으로 자사몰 페이지에 라이브 스트리밍 플레이어를 띄울 수 있습니다.</span>
            </span>
          </div>
        </div>

      </div>
    </div>
  </div>

</div><!-- /.changelog -->

</div>
</body>
</html>

`}</HTMLBlock>
