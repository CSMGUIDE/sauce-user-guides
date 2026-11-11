---
title: Event handler
excerpt: '플레이어가 앱에 알려 주는 콜백 15개의 전체 목록입니다. 각 콜백이 언제 호출되고 어떤 값이 오는지, 등록하지 않았을 때 플레이어가 무엇을 하는지, 앱 안 작은 창의 상태·닫힘 리스너를 함께 다룹니다.'
icon: 📡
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
<title>Event handler — 소스라이브 플레이어 Android SDK</title>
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
.p  { color: #94a3b8; }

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

.note-green {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--green-light);
  border: 1px solid rgba(16,185,129,.2);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-green strong { color: var(--green); }

.note-warn,.note-limit {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--red-light);
  border: 1px solid rgba(239,68,68,.2);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-warn strong,.note-limit strong { color: var(--red); }
.note-limit { border-left: 3px solid var(--red); }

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
  white-space: nowrap;
}
.param-table td:nth-child(2) {
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .8rem; color: var(--dev); white-space: nowrap;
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
/* ── 섹션 구분선 ── */
.divider { height: 1px; background: var(--border); margin: 36px 0; }
/* ── 레퍼런스 표 ── */
.sl-wrap .ref-scroll{ overflow-x:auto; -webkit-overflow-scrolling:touch; margin:0 0 20px; }
.sl-wrap .ref-table{ width:100%; border-collapse:collapse; font-size:.88rem; min-width:620px; }
.sl-wrap .ref-table th, .sl-wrap .ref-table td{ border:1px solid var(--border); padding:11px 13px; text-align:left; vertical-align:top; line-height:1.6; }
.sl-wrap .ref-table thead th{ background:var(--bg); font-weight:700; color:var(--text-dark); }
.sl-wrap .ref-table td:first-child{ white-space:nowrap; background:var(--bg); }
.sl-wrap .ref-table code{ white-space:nowrap; }
.ref-group { font-size:.82rem; font-weight:800; color:var(--brand); letter-spacing:.03em; margin:26px 0 10px; }
.ref-group:first-of-type { margin-top:0; }
.tag-req { display:inline-block; padding:1px 7px; border-radius:9px; font-size:.68rem; font-weight:800; background:var(--brand-light); color:var(--brand); }
.tag-opt { display:inline-block; padding:1px 7px; border-radius:9px; font-size:.68rem; font-weight:800; background:var(--bg); color:var(--text-light); border:1px solid var(--border); }
/* ── R29 방어: ReadMe .markdown-body table { display:block } 무력화 ──
   main.css 가 모든 <table> 을 display:block 으로 만든다. 그러면 내부에
   anonymous table box 가 생겨 **셀이 내용 크기로 축소**되고, width:100% 는
   block 인 <table> 에만 적용돼 표가 좁게 그려진다.
   내용이 긴 표는 우연히 넓어 보여 눈에 안 띄지만, 셀이 짧은 표에서 바로 드러난다.
   ReadMe 자신도 .rdmd-table table { display:table } 로 되돌린다. */
.sl-wrap.sl-wrap .ref-table{ display: table !important; width: 100% !important; }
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

/* 긴 API 이름이 든 인라인 code 가 본문을 가로로 미는 것을 막는다.
   .note 계열은 flex 라 안쪽 span 래퍼까지 줄어들 수 있어야 한다.
   코드 블록 안은 자체 가로 스크롤이 정본이므로 제외한다. */
.sl-wrap.sl-wrap code{ overflow-wrap: anywhere; word-break: break-word; }
.sl-wrap.sl-wrap pre code{ overflow-wrap: normal; word-break: normal; }
.sl-wrap.sl-wrap .note > span, .sl-wrap.sl-wrap .note-info > span,
.sl-wrap.sl-wrap .note-green > span, .sl-wrap.sl-wrap .note-warn > span,
.sl-wrap.sl-wrap .note-limit > span{ min-width: 0; }
/* 표의 코드 토큰 열은 단어 중간에서 끊지 않는다 (2026-08-30 세션 46).
   위의 overflow-wrap:anywhere 가 셀 최소 폭을 한 글자로 만들어
   파라미터·타입·기본값 열이 'wid/th'·'Num/ber' 로 쪼개지던 것을 막는다.
   마지막 열(설명)은 산문이라 제외한다. */
.sl-wrap.sl-wrap .param-table td:first-child,
.sl-wrap.sl-wrap .param-table td:first-child code,
.sl-wrap.sl-wrap .param-table td:nth-child(2),
.sl-wrap.sl-wrap .param-table td:nth-child(2) code,
.sl-wrap.sl-wrap .param-table td:nth-child(4):not(:last-child),
.sl-wrap.sl-wrap .param-table td:nth-child(4):not(:last-child) code{
  overflow-wrap: normal;
}
</style>
</head>
<body>
<div class="sl-wrap" onclick="(function(e){if(e.button!==0)return;if(e.metaKey)return;if(e.ctrlKey)return;if(e.shiftKey)return;if(e.altKey)return;if(e.defaultPrevented)return;var t=e.target;if(!t)return;if(!t.closest)return;var a=t.closest('a');if(!a)return;var h=a.getAttribute('href');if(!h)return;if(h.indexOf('/docs/')!==0)return;if(h.indexOf('#')!==-1)return;if(a.target){if(a.target!=='_self')return}var ls=document.querySelectorAll('a.rm-Sidebar-link');for(var i=0;i!==ls.length;i++){if(ls[i].getAttribute('href')===h){var p=location.pathname;e.preventDefault();ls[i].click();setTimeout(function(){if(location.pathname===p){location.href=h}},400);return}}})(event)">

<div class="page-meta">
    <div class="meta-chip"><span>📡</span> 콜백 15개 · 필수 1개</div>
</div>

<div class="section" id="sl-list">
  <div class="section-title">콜백 전체</div>
  <p class="section-sub">플레이어가 앱에 알려 주는 이벤트입니다.</p>

  <div class="note-info">
    📘 <span><strong>반환값이 있는 콜백</strong> — 이름이 <code>on…Click</code> · <code>onOpenLink</code> · <code>onShare</code> 인 콜백은 <code>Boolean</code> 을 돌려줍니다.<br>
    <code>true</code> 면 앱이 처리한 것으로 보고 플레이어는 기본 동작을 하지 않습니다. 단 <code>onProductClick</code> 은 <code>true</code> 면 플레이어를 앱 안 작은 창으로 줄입니다. <code>false</code> 면 아래 「등록하지 않았을 때」 동작을 합니다.</span>
  </div>

  <div class="note">
    📌 <span><strong>필수 구현은 <code>onLoginRequest()</code> 하나입니다.</strong> 나머지는 필요한 것만 override 합니다.</span>
  </div>

  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>콜백</th><th>전달값</th><th>언제 호출되나</th><th>등록하지 않았을 때</th></tr></thead>
      <tbody>
        <tr>
          <td><code>onLoginRequest()</code> <span class="tag-req">필수</span><br><code>onLoginRequest(context)</code></td>
          <td><code>context.feature</code><br><code>broadcastId</code><br><code>resumeId</code></td>
          <td>게스트가 회원 기능을 시도하고 로그인 안내를 확인했을 때. 플레이어는 유지됩니다<br>
              → <a class="sl-link" href="/docs/saucelive-player-android-quickstart-auth#sl-login-request">로그인이 필요한 순간 처리하기</a></td>
          <td>아무 동작 없음</td>
        </tr>
        <tr>
          <td><code>onClose(reason)</code></td>
          <td><code>USER</code> <code>SYSTEM</code> <code>UNAVAILABLE</code></td>
          <td>플레이어가 닫혔을 때</td>
          <td>—</td>
        </tr>
        <tr>
          <td><code>onProductClick(info)</code><br><code>: Boolean</code></td>
          <td><code>productId</code> <code>url</code><br><code>isAppScheme</code> <code>placement</code></td>
          <td>상품을 눌러 구매 페이지로 이동할 때. <code>true</code> 를 돌려주면 플레이어가 앱 안 작은 창으로 줄어듭니다<br>
              → <a class="sl-link" href="/docs/saucelive-player-android-quickstart-product">5. 상품 클릭 관리</a></td>
          <td>아무 동작 없음</td>
        </tr>
        <tr>
          <td><code>onProductLayerClick(info)</code><br><code>: Boolean</code></td>
          <td><code>productId</code> <code>externalProductId</code><br><code>url</code> <code>isAppScheme</code> <code>placement</code></td>
          <td>상품 시트 · 찜 목록에서 상품 정보나 대표 이미지를 누르면 <code>onProductClick</code> 보다 먼저 호출됩니다(상품 레이어 연동 파트너만)</td>
          <td>같은 클릭을 상품 클릭 콜백으로 넘김</td>
        </tr>
        <tr>
          <td><code>onCart(productId)</code></td>
          <td>상품 ID. <strong>비어 있을 수 있음</strong></td>
          <td>장바구니 담기<br>
              → <a class="sl-link" href="/docs/saucelive-player-android-quickstart-product">5. 상품 클릭 관리</a></td>
          <td>아무 동작 없음</td>
        </tr>
        <tr>
          <td><code>onBannerClick(info)</code><br><code>: Boolean</code></td>
          <td><code>bannerId</code> <code>url</code><br><code>isAppScheme</code> <code>placement</code><br><code>targetType</code></td>
          <td>상단 배너·슬롯 배너를 눌렀을 때</td>
          <td>슬롯 배너 <code>BLANK</code> 만 외부 브라우저. 그 밖은 아무 동작 없음</td>
        </tr>
        <tr>
          <td><code>onCouponDownload(couponCode)</code></td>
          <td>쿠폰 코드</td>
          <td><code>download</code> 타입 쿠폰<br>
              → <a class="sl-link" href="/docs/saucelive-player-android-features-coupon">A. 쿠폰 사용하기</a></td>
          <td>아무 동작 없음</td>
        </tr>
        <tr>
          <td><code>onCouponCustom(couponData)</code></td>
          <td>어드민에 등록한 데이터. <strong>형식이 정해져 있지 않습니다</strong></td>
          <td><code>custom</code> 타입 쿠폰</td>
          <td>아무 동작 없음</td>
        </tr>
        <tr>
          <td><code>onCouponLinkClick(info)</code><br><code>: Boolean</code></td>
          <td><code>couponId</code> <code>couponType</code> <code>url</code></td>
          <td><code>link</code>·<code>newWindow</code> 타입 쿠폰</td>
          <td>외부 브라우저</td>
        </tr>
        <tr>
          <td><code>onRewardClick(info)</code><br><code>: Boolean</code></td>
          <td><code>linkUrl</code></td>
          <td>리워드 보상 링크 이동<br>
              → <a class="sl-link" href="/docs/saucelive-player-android-features-reward">B. 리워드 사용하기</a></td>
          <td>앱 스킴은 외부 앱으로 엶. http(s) 는 아래 안내</td>
        </tr>
        <tr>
          <td><code>onShare(info)</code><br><code>: Boolean</code></td>
          <td><code>url</code> <code>title</code></td>
          <td>공유 버튼<br>
              → <a class="sl-link" href="/docs/saucelive-player-android-features-share">C. 방송 링크 공유하기</a></td>
          <td>기본 공유 시트</td>
        </tr>
        <tr>
          <td><code>onOpenLink(info)</code><br><code>: Boolean</code></td>
          <td><code>url</code> <code>isAppScheme</code><br><code>source</code>(<code>LOGO</code> <code>CONSULT</code> <code>INTRO_HTML</code> <code>NOTICE_HTML</code> <code>TEL</code> <code>UNKNOWN</code>)</td>
          <td>브랜드 로고, 상담하기, 소개·공지 안의 링크, 전화 링크</td>
          <td>외부 브라우저 (전화는 전화 앱)</td>
        </tr>
        <tr>
          <td><code>onTurnOnNotification(info)</code><br><code>onTurnOffNotification(info)</code></td>
          <td><code>broadcastId</code> <code>broadcastUrl</code><br><code>memberId</code> <code>accessToken</code><br><code>partnerUniqueId</code><br><code>programmingStartDt</code><br><code>programmingEndDt</code></td>
          <td>방송 예고 화면의 알림 신청·해제. 방송의 알림 채널이 <code>BRIDGE</code> 일 때만 호출됩니다.<br>결과를 돌려주는 <code>(info, completion)</code> 형태도 있습니다</td>
          <td>SDK 가 바로 신청·해지 API 를 부름</td>
        </tr>
        <tr>
          <td><code>onSdkAuthFailed(code, message)</code></td>
          <td><code>code</code>(String)<br><code>message</code>(String)</td>
          <td>appKey 검증이 거부됐거나 파트너 식별자를 확인할 수 없을 때<br>
              → <a class="sl-link" href="/docs/saucelive-player-android-reference-errors">Error codes</a></td>
          <td>아무 동작 없음</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="note-info">
    📘 <span><strong>모든 <code>info</code> 에 <code>broadcastId</code> 가 들어 있습니다.</strong></span>
  </div>

  <div class="note-info">
    📘 <span><strong>값 목록 · 덧붙임</strong> — 상품의 <code>placement</code> 는 <code>PLAYER_OVERLAY</code> · <code>BOTTOM_SHEET</code> · <code>DETAIL</code> · <code>IMAGE_VIEWER</code> · <code>SCHEDULE</code> · <code>VOD</code>, 배너의 <code>placement</code> 는 <code>TOP_ALWAYS</code> · <code>TOP_TIMED</code>(상단 배너) · <code>SLOT_PRODUCT_SHEET</code> · <code>SLOT_SCHEDULE</code>(슬롯 배너)입니다. 배너의 <code>targetType</code> 은 슬롯 배너만 <code>SELF</code> · <code>BLANK</code> 이고 상단 배너는 <code>null</code> 입니다. 상품 레이어 연동은 파트너 설정 <code>product.useBridgeSauceflexMoveProductLayer</code> 가 켜졌을 때만 동작하며, 구매 버튼과 플레이어 위 상품 카드는 이때도 <code>onProductClick</code> 입니다. <code>onRewardClick</code> 을 등록하지 않으면 http(s) 링크는 리워드 시트 설정이 켜졌을 때만 플레이어 안 시트로 열고, 꺼져 있으면 아무 동작도 하지 않습니다.</span>
  </div>

  <div class="note-info">
    📘 <span><strong>알림 신청·해제는 SDK 가 처리합니다.</strong> 알림 채널이 <code>BRIDGE</code> 인 방송에서 <strong>자사 푸시 시스템에도 반영</strong>하려면 <code>onTurnOnNotification</code>·<code>onTurnOffNotification</code> 을 등록하세요. 결과를 돌려주는 형태를 쓰면 SDK 는 결과가 올 때까지 API 를 부르지 않습니다. <code>SUCCESS</code> 면 API 를 부르고, <code>CANCEL</code> 이면 그대로 끝내고, <code>FAIL</code> 이면 실패 토스트를 띄웁니다. <code>BRIDGE</code> 가 아닌 채널은 SDK 가 자체 신청 창(이름 · 연락처)으로 처리합니다.</span>
  </div>
</div>

<div class="section" id="sl-code">
  <div class="section-title">등록 방법</div>
  <p class="section-sub">플레이어를 실행하기 전에 등록합니다.</p>

  <div class="code-block">
    <div class="code-header">
      <span class="code-lang">Kotlin</span>
      <button class="copy-btn" onclick="(function(b){var p=b.parentElement.parentElement.querySelector('pre');if(!p)return;navigator.clipboard.writeText(p.innerText).then(function(){b.textContent='복사됨 ✓';b.classList.add('copied');setTimeout(function(){b.textContent='복사';b.classList.remove('copied')},2000)},function(){b.textContent='복사 실패'})})(this)">복사</button>
    </div>
    <pre><span class="fn">SauceClient</span>.<span class="fn">setLivePlayerCallbackListener</span>(<span class="k">object</span> : LivePlayerCallbackListener {
    <span class="k">override</span> <span class="k">fun</span> <span class="fn">onLoginRequest</span>() { <span class="c">/* 필수 */</span> }
    <span class="k">override</span> <span class="k">fun</span> <span class="fn">onProductClick</span>(info: ProductClickInfo): Boolean { <span class="c">/* … */</span> <span class="k">return</span> <span class="k">true</span> }
    <span class="k">override</span> <span class="k">fun</span> <span class="fn">onCart</span>(productId: String) { }
    <span class="k">override</span> <span class="k">fun</span> <span class="fn">onSdkAuthFailed</span>(code: String, message: String) { <span class="fn">Log</span>.<span class="fn">w</span>(<span class="s">"MyApp"</span>, <span class="s">"$code: $message"</span>) }
})</pre>
  </div>
</div>

<div class="section" id="sl-onair">
  <div class="section-title">작은 창 리스너</div>
  <p class="section-sub">앱 안 작은 창의 상태와 닫힘을 받습니다. 위의 플레이어 콜백과 별개입니다.<br>
  <code>showFloatingPlayer()</code> · <code>setOnAirInit()</code> · 플레이어의 PIP 버튼 중 어느 쪽으로 띄웠든 받습니다. 전체 화면으로 시작한 플레이어도 작은 창이 된 뒤부터 통지가 옵니다.<br>
  <code>SauceClient.setFloatingListener()</code> 로 등록하고 <code>null</code> 로 해제합니다(<code>SauceFloatingListener</code>) → <a class="sl-link" href="/docs/saucelive-player-android-features-pip-direct">E. PIP로 바로 시작하기</a></p>

  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>콜백</th><th>설명</th></tr></thead>
      <tbody>
        <tr><td><code>onStateChanged(state, broadcastId)</code></td><td>상태가 바뀔 때마다 호출됩니다</td></tr>
        <tr><td><code>onFloatingClosed(broadcastId, reason)</code></td><td>닫힘 원인을 전달합니다.<br>호출 순서: 플레이어 닫힘 콜백 → <code>onStateChanged(CLOSED)</code> → <code>onFloatingClosed</code></td></tr>
        <tr><td><code>onFloatingExit(broadcastId): Boolean</code></td><td>작은 창 닫기 버튼. <code>true</code> 를 반환하면 SDK 가 닫지 않습니다</td></tr>
        <tr><td><code>onFloatingFullscreen(broadcastId): Boolean</code></td><td>작은 창을 전체 화면으로 키울 때. <code>BADGE</code> 는 영상을 누를 때, <code>CONTROL</code> 은 확대 버튼을 누를 때입니다.<br><code>true</code> 를 반환하면 SDK 가 전체 화면으로 바꾸지 않습니다</td></tr>
      </tbody>
    </table>
  </div>
  <p class="section-sub"><code>SauceFloatingState</code></p>
  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>값</th><th>의미</th></tr></thead>
      <tbody>
        <tr><td><code>MINI</code></td><td>앱 화면 위 작은 창</td></tr>
        <tr><td><code>FULL</code></td><td>전체 플레이어</td></tr>
        <tr><td><code>OS_PIP</code></td><td>시스템 PIP</td></tr>
        <tr><td><code>CLOSED</code></td><td>닫힘</td></tr>
      </tbody>
    </table>
  </div>
  <p class="section-sub"><code>SauceFloatingCloseReason</code></p>
  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>값</th><th>의미</th></tr></thead>
      <tbody>
        <tr><td><code>USER</code></td><td>사용자가 닫음 — 작은 창 닫기 버튼, 전체 플레이어·OS PIP 닫기</td></tr>
        <tr><td><code>HOST</code></td><td>앱 쪽에서 닫음 — <code>closePIPMode()</code> 호출, <code>closeOnBackground</code> 로 백그라운드에서 닫힘, 새 플레이어 실행으로 기존 창이 닫힘</td></tr>
        <tr><td><code>BROADCAST_ENDED</code></td><td>작은 창으로 보는 중에 방송을 더 재생할 수 없게 됨(취소 등).<br>VOD 로 바뀐 방송은 닫지 않고 VOD 로 이어서 재생합니다</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="section" id="sl-none">
  <div class="section-title">콜백으로 오지 않는 것</div>
  <p class="section-sub">아래는 콜백 자체가 없습니다. 플레이어가 자체 처리하거나 앱이 개입할 수 없습니다.</p>

  <div class="ref-scroll">
    <table class="ref-table">
      <thead><tr><th>이벤트</th><th>현재 동작</th></tr></thead>
      <tbody>
        <tr><td>채팅 메시지</td><td>플레이어가 자체 처리. 송·수신 모두 불가 → <a class="sl-link" href="/docs/saucelive-player-android-quickstart-chat">4. 채팅 사용하기</a></td></tr>
        <tr><td>쿠폰 <code>apiDownload</code></td><td>플레이어가 자체 처리 → <a class="sl-link" href="/docs/saucelive-player-android-features-coupon">A. 쿠폰 사용하기</a></td></tr>
        <tr><td>닉네임 변경</td><td>플레이어가 자체 처리</td></tr>
      </tbody>
    </table>
  </div>
</div>

<hr class="divider">

<a href="/docs/saucelive-player-android-reference-errors" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🚨 Error codes — 오류를 확인하는 방법</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
