---
title: 릴리즈 노트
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
.intro p  { font-size: 1.05rem; color: #3d4a60; max-width: 580px; line-height: 1.7; }

/* ── 인트로 메타 ── */
.intro-meta { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 14px; }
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
  <p>소스라이브 플레이어 Web 라이브러리 버전별 변경 이력입니다. 새 버전을 적용하기 전에 주요 변경 사항을 확인하세요.</p>
  <div class="intro-meta">
    <span class="meta-chip">🌐 최신 버전: v1.11.2</span>
    <span class="meta-chip">📅 2026-05-20</span>
  </div>
</div>



<div class="changelog">

  <div class="version-block latest">
    <div class="version-meta">
      <div class="version-num">v1.11.2</div>
      <div class="version-date">2026-05-20</div>
      <span class="version-badge badge-latest">Latest</span>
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
              <span class="sub">플로팅 닫기·확대·음소거·재생 버튼에 <code>data-action</code>을 부여해 Adobe Analytics 등으로 인터랙션을 태깅할 수 있습니다. 자세한 내용은 <a href="/docs/saucelive-player-web-library-floating" target="_blank" rel="noopener noreferrer">플로팅 기능</a>을 참고하세요.</span>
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
              <span class="sub">WebView 환경의 앱 전용 링크 이벤트는 <a href="/docs/saucelive-player-web-bridge-payload" target="_blank" rel="noopener noreferrer">브릿지 이벤트 레퍼런스</a>에서 확인할 수 있습니다.</span>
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
              <span class="sub">닫기·음소거·확대 버튼 중 원하는 버튼만 노출할 수 있습니다. 자세한 내용은 <a href="/docs/saucelive-player-web-library-floating" target="_blank" rel="noopener noreferrer">플로팅 기능</a>을 참고하세요.</span>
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
              <span class="sub">쿠폰 버튼 클릭 시 쿠폰 코드·타입·링크 등을 고객사로 전달합니다. <a href="/docs/saucelive-player-web-bridge-coupon" target="_blank" rel="noopener noreferrer">쿠폰 연동</a> 가이드가 함께 신설되었습니다.</span>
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
