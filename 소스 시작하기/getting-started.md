---
title: 소스 통합 가이드
excerpt: >-
  모비두에서 제공하는 솔루션(소스라이브, 소스클립, 소스링크, 소스애드)의 사용자 가이드 페이지 입니다. 각 솔루션별로 어드민 사용과 운영
  방법을 안내합니다.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: 소스라이브-시작
      title: 소스라이브 시작하기
---

<Image src="https://files.readme.io/fa682274d251cef1c2082332b9ffbf9c9877ef263def83e3a5f96684745445b5-_.png" align="center" width="700px" />


소스에서 제공하는 다양한 솔루션 가이드를 한 곳에서 확인할 수 있습니다.

사용 중이거나 도입 예정인 솔루션을 선택하면, 해당 가이드로 바로 이동합니다.

<br />

<HTMLBlock>{`
<style>
  /* [폰트] Pretendard 설정 */
  @import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css');

  :root {
    --brand-orange: #FF5F00; /* 소스 브랜드 주황 */
    --brand-orange-light: rgba(255, 95, 0, 0.05); 
    --dev-indigo: #6366f1; /* 개발자 인디고 */
    --dev-indigo-light: rgba(99, 102, 241, 0.08); 
    --card-bg: #ffffff;
    --border-color: #eef2f6;
    --text-dark: #1e293b;
    --text-light: #64748b;
  }

  .sauce-wrapper {
    max-width: 1200px;
    margin: 0 auto;
    font-family: 'Pretendard', -apple-system, sans-serif;
    padding-bottom: 100px;
    line-height: 1.5;
    color: var(--text-dark);
  }

  /* 섹션 헤더 - 아이콘 정렬 및 크기 개선 */
  .section-header {
    font-size: 1.6rem;
    font-weight: 800;
    margin: 60px 0 25px 0;
    display: flex;
    align-items: center;
    gap: 12px;
  }
  .section-header svg {
    width: 26px;
    height: 26px;
    fill: var(--brand-orange);
    display: block;
  }
  .section-header b { color: var(--brand-orange); }

  /* 그룹 타이틀 */
  .group-title {
    font-size: 1.35rem;
    font-weight: 700;
    margin: 40px 0 20px 4px;
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .group-title::before {
    content: '';
    width: 4px;
    height: 18px;
    border-radius: 2px;
    background: var(--brand-orange);
  }

  /* 그리드 설정: 기본적으로 옆 카드와 높이를 맞춤 (Stretch) */
  .card-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 24px;
    align-items: stretch; 
  }

  /* 카드 공통 스타일 */
  .guide-card {
    background: var(--card-bg);
    border: 1px solid var(--border-color);
    border-radius: 20px;
    padding: 30px;
    text-decoration: none !important;
    display: flex;
    flex-direction: column;
    box-sizing: border-box;
    transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
    box-shadow: 0 2px 4px rgba(0,0,0,0.02);
  }

  /* [예외 처리] 버튼이 없는 카드는 옆 카드와 상관없이 높이를 짧게 유지 */
  .guide-card.short-card {
    align-self: start;
    height: auto;
  }

  .icon-container {
    width: 42px;
    height: 42px;
    background: var(--brand-orange-light);
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 20px;
  }
  .icon-container svg { width: 20px; height: 20px; fill: var(--brand-orange); }

  .guide-card:not(.no-link):hover {
    transform: translateY(-5px);
    border-color: var(--brand-orange);
    box-shadow: 0 12px 24px rgba(255, 95, 0, 0.08);
  }

  .title-main { font-weight: 700; font-size: 1.4rem; color: var(--text-dark) !important; margin-bottom: 10px; display: block; }

  /* 설명문 영역 높이 고정 (가이드 라벨 라인을 맞추기 위함) */
  .desc-sub { 
    font-size: 1.05rem; 
    color: var(--text-light); 
    line-height: 1.6; 
    margin: 0 0 20px 0; 
    min-height: 5.5em; /* 연두색 선 정렬의 핵심 */
  }
  
  /* 버튼 없는 짧은 카드는 설명문 높이 제약 해제 */
  .short-card .desc-sub {
    min-height: 0; 
    margin-bottom: 0;
  }

  /* 가이드 태그 그룹 */
  .link-tag-group {
    padding-top: 20px;
    border-top: 1px solid #f8fafc;
  }
  .tag-label {
    font-size: 11px;
    font-weight: 700;
    margin-bottom: 10px;
    display: block;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }
  .tag-label.user { color: var(--brand-orange); }
  .tag-label.dev { color: var(--dev-indigo); margin-top: 15px; }

  .link-tag-container { display: flex; flex-wrap: wrap; gap: 8px; }

  .link-tag, .dev-tag {
    font-size: 12.5px;
    padding: 6px 14px;
    border-radius: 8px;
    text-decoration: none;
    font-weight: 600;
    transition: all 0.2s;
  }

  .link-tag {
    background: #f8fafc;
    color: var(--text-dark);
    border: 1px solid var(--border-color);
  }
  .link-tag:hover { background: var(--brand-orange); color: white; border-color: var(--brand-orange); }

  .dev-tag {
    background: var(--dev-indigo-light);
    color: var(--dev-indigo);
    border: 1px solid transparent;
  }
  .dev-tag:hover { background: var(--dev-indigo); color: white; }

  /* 문의/업데이트 섹션 */
  .support-section { margin-top: 80px; text-align: center; }
  .support-header { font-size: 1.4rem; font-weight: 800; margin-bottom: 25px; color: var(--text-dark); }
  .update-grid { max-width: 800px; margin: 0 auto 40px auto; }
  .contact-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 20px; max-width: 800px; margin: 0 auto; }

  .img-style-card {
    background: #ffffff;
    border: 1px solid #eef2f6;
    border-radius: 16px;
    padding: 30px;
    text-decoration: none !important;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 12px;
    transition: all 0.2s;
  }
  .img-style-card:hover { border-color: var(--brand-orange); box-shadow: 0 8px 20px rgba(0,0,0,0.04); transform: translateY(-2px); }
  .card-icon-circle { width: 48px; height: 48px; background: #fff5f0; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 24px; margin-bottom: 5px; }
  .card-text-label { font-size: 1.05rem; font-weight: 700; color: #334155; }

  @media (max-width: 850px) {
    .card-grid, .contact-grid { grid-template-columns: 1fr; }
    .sauce-wrapper { padding: 0 20px; }
    .guide-card.short-card { align-self: stretch; }
  }
</style>

<div class="sauce-wrapper">

  <div class="section-header">
    <svg viewBox="0 0 512 512"><path d="M0 256a256 256 0 1 1 512 0A256 256 0 1 1 0 256zM188.3 147.1c-7.6 4.2-12.3 12.3-12.3 20.9V344c0 8.7 4.7 16.7 12.3 20.9s16.8 4.1 24.3-.5l144-88c7.1-4.4 11.5-12 11.5-20.4s-4.4-16-11.5-20.4l-144-88c-7.4-4.6-16.7-4.7-24.3-.5z"></path></svg>
    <span><b>소스 솔루션</b> 통합 가이드</span>
  </div>
  
  <div class="group-title"><b>솔루션별 상세 가이드</b></div>
  <div class="card-grid">
    <div class="guide-card no-link">
      <div class="icon-container"><svg viewBox="0 0 576 512"><path d="M0 128C0 92.7 28.7 64 64 64H320c35.3 0 64 28.7 64 64V384c0 35.3-28.7 64-64 64H64c-35.3 0-64-28.7-64-64V128zM559.1 99.8c10.4 5.6 16.9 16.4 16.9 28.2V384c0 11.8-6.5 22.6-16.9 28.2s-23 5-32.9-1.6l-96-64L416 337.1V174.9l14.2-9.5 96-64c9.9-6.6 22.6-7.1 32.9-1.6z"></path></svg></div>
      <span class="title-main">소스라이브</span>
      <p class="desc-sub">자사몰에서 <b>라이브 커머스</b>를 진행할 수 있는 솔루션입니다. 상품 등록부터 방송 진행, 데이터 분석까지 안내합니다.</p>
      <div class="link-tag-group">
        <span class="tag-label user">User Guide</span>
        <div class="link-tag-container">
          <a href="https://docs.sauce.im/docs/saucelive-quickuserguide" class="link-tag">퀵가이드</a>
          <a href="https://docs.sauce.im/docs/live-intro" target="_blank" class="link-tag">어드민 가이드</a>
        </div>
        <span class="tag-label dev">Development Guide</span>
        <div class="link-tag-container">
          <a href="https://docs.sauce.im/docs/saucelive-web-develop-guide" target="_blank" class="dev-tag">WEB</a>
          <a href="https://docs.sauce.im/docs/saucelive-app-develop-guide" target="_blank" class="dev-tag">APP</a>
          <a href="https://docs.sauce.im/docs/saucelive-android-sdk" target="_blank" class="dev-tag">AOS SDK</a>
          <a href="https://docs.sauce.im/docs/saucelive-ios-sdk" target="_blank" class="dev-tag">iOS SDK</a>
        </div>
      </div>
    </div>

    <div class="guide-card no-link">
      <div class="icon-container"><svg viewBox="0 0 512 512"><path d="M448 96c0-35.3-28.7-64-64-64H64C28.7 32 0 60.7 0 96V416c0 35.3 28.7 64 64 64H448c35.3 0 64-28.7 64-64V96zM320 160H192L256 32h128L320 160zM128 32l64 128H64c-17.7 0-32-14.3-32-32V96c0-17.7 14.3-32 32-32H128zM32 416V192H480V416c0 17.7-14.3 32-32 32H64c-17.7 0-32-14.3-32-32z"></path></svg></div>
      <span class="title-main">소스클립</span>
      <p class="desc-sub">짧은 영상에 상품을 연동하는 커머스 최적화 <b>숏폼 솔루션</b>입니다. 콘텐츠 관리와 전시 설정을 안내합니다.</p>
      <div class="link-tag-group">
        <span class="tag-label user">User Guide</span>
        <div class="link-tag-container">
          <a href="https://docs.sauce.im/docs/sauceclip-quickuserguide" class="link-tag">퀵가이드</a>
          <a href="https://docs.sauce.im/docs/sauceclip-intro" target="_blank" class="link-tag">어드민 가이드</a>
        </div>
        <span class="tag-label dev">Development Guide</span>
        <div class="link-tag-container">
          <a href="https://docs.sauce.im/docs/sauceclip-web-develop-guide" target="_blank" class="dev-tag">WEB</a>
          <a href="https://docs.sauce.im/docs/sauceclip-app-develop-guide" target="_blank" class="dev-tag">APP</a>
          <a href="https://docs.sauce.im/docs/sauceclip-android-sdk" target="_blank" class="dev-tag">AOS SDK</a>
          <a href="https://docs.sauce.im/docs/sauceclip-ios-sdk" target="_blank" class="dev-tag">iOS SDK</a>
        </div>
      </div>
    </div>

    <div class="guide-card no-link">
      <div class="icon-container"><svg viewBox="0 0 640 512"><path d="M579.8 267.7c56.5-56.5 56.5-148 0-204.5c-50-50-128.8-56.5-186.3-15.4l-1.6 1.1c-14.4 10.3-17.7 30.3-7.4 44.6s30.3 17.7 44.6 7.4l1.6-1.1c32.1-22.9 76-19.3 103.8 8.6c31.5 31.5 31.5 82.5 0 114L422.3 334.8c-31.5 31.5-82.5 31.5-114 0c-27.9-27.9-31.5-71.8-8.6-103.8l1.1-1.6c10.3-14.4 6.9-34.4-7.4-44.6s-34.4-6.9-44.6 7.4l-1.1 1.6C206.5 251.2 213 330 263 380c56.5 56.5 148 56.5 204.5 0L579.8 267.7zM60.2 244.3c-56.5 56.5-56.5 148 0 204.5c50 50 128.8 56.5 186.3 15.4l1.6-1.1c14.4-10.3 17.7-30.3 7.4-44.6s-30.3-17.7-44.6-7.4l-1.6 1.1c-32.1 22.9-76 19.3-103.8-8.6C74 372 74 321 105.5 289.5L217.7 177.2c31.5-31.5 82.5-31.5 114 0c27.9 27.9 31.5 71.8 8.6 103.8l-1.1 1.6c-10.3 14.4-6.9-34.4-7.4-44.6s-34.4-6.9-44.6 7.4l-1.1 1.6C433.5 260.8 427 182 377 132c-56.5-56.5-148-56.5-204.5 0L60.2 244.3z"></path></svg></div>
      <span class="title-main">소스링크</span>
      <p class="desc-sub">자사몰 전용 <b>어필리에이트 시스템</b>입니다. 크리에이터별 매출 성과 추적과 정산 관리를 지원합니다.</p>
      <div class="link-tag-group">
        <span class="tag-label user">User Guide</span>
        <div class="link-tag-container">
          <a href="https://docs.sauce.im/docs/saucelink-userflow" class="link-tag">퀵가이드</a>
          <a href="https://docs.sauce.im/docs/saucelink-getting-started" target="_blank" class="link-tag">어드민 가이드</a>
        </div>
        <span class="tag-label user" style="margin-top:12px;">Integration Guide</span>
        <div class="link-tag-container">
          <a href="https://docs.sauce.im/docs/saucelink-cafe24" target="_blank" class="link-tag">카페24</a>
          <a href="https://docs.sauce.im/docs/saucelink-godomall" target="_blank" class="link-tag">고도몰</a>
          <a href="https://docs.sauce.im/docs/saucelink-airbridge" target="_blank" class="link-tag">에어브릿지</a>
        </div>
        <span class="tag-label dev">Development Guide</span>
        <div class="link-tag-container">
          <a href="https://docs.sauce.im/docs/sauce-link-billing-guide" target="_blank" class="dev-tag">정산 - SFTP 연동</a>
          <a href="https://docs.sauce.im/docs/saucelink-web-sdk" target="_blank" class="dev-tag">Web SDK</a>
          <a href="https://docs.sauce.im/docs/saucelink-android-sdk" target="_blank" class="dev-tag">AOS SDK</a>
          <a href="https://docs.sauce.im/docs/saucelink-ios-sdk" target="_blank" class="dev-tag">iOS SDK</a>
        </div>
      </div>
    </div>

    <div class="guide-card no-link">
      <div class="icon-container"><svg viewBox="0 0 448 512"><path d="M160 80c0-26.5 21.5-48 48-48h32c26.5 0 48 21.5 48 48V432c0 26.5-21.5 48-48 48H208c-26.5 0-48-21.5-48-48V80zM0 272c0-26.5 21.5-48 48-48H80c26.5 0 48 21.5 48 48V432c0 26.5-21.5 48-48 48H48c-26.5 0-48-21.5-48-48V272zM368 176c0-26.5 21.5-48 48-48h32c26.5 0 48 21.5 48 48V432c0 26.5-21.5 48-48 48H416c-26.5 0-48-21.5-48-48V176z"></path></svg></div>
      <span class="title-main">소스애드</span>
      <p class="desc-sub">라이브 방송으로 <b>트래픽 유입</b>을 극대화하는 광고 솔루션입니다. 광고 캠페인 설정과 성과 분석을 안내합니다.</p>
      <div class="link-tag-group">
        <span class="tag-label user">User Guide</span>
        <div class="link-tag-container">
          <a href="https://docs.sauce.im/docs/saucead-intro" target="_blank" class="link-tag">어드민 가이드</a>
        </div>
      </div>
    </div>
  </div>

  <div class="group-title"><b>그 외 기능 및 공통 가이드</b></div>
  <div class="card-grid">
    <div class="guide-card no-link">
      <div class="icon-container"><svg viewBox="0 0 576 512"><path d="M528 32H48C21.5 32 0 53.5 0 80v352c0 26.5 21.5 48 48 48h480c26.5 0 48-21.5 48-48V80c0-26.5-21.5-48-48-48zm-352 96h224v64H176v-64zm224 256H176v-64h224v64zm0-96H176v-64h224v64z"></path></svg></div>
      <span class="title-main">쇼룸</span>
      <p class="desc-sub">라이브와 VOD 콘텐츠를 모아 자사몰 내 전용 페이지로 구성하는 <b>전시형 페이지</b>입니다.</p>
      <div class="link-tag-group">
        <span class="tag-label user">User Guide</span>
        <div class="link-tag-container"><a href="https://docs.sauce.im/docs/showroom" target="_blank" class="link-tag">어드민 가이드</a></div>
        <span class="tag-label dev">Development Guide</span>
        <div class="link-tag-container"><a href="https://docs.sauce.im/docs/showroom-web-develop-guide" target="_blank" class="dev-tag">WEB</a></div>
      </div>
    </div>

    <div class="guide-card no-link">
      <div class="icon-container"><svg viewBox="0 0 512 512"><path d="M256 0c-9.1 0-18.1 3.2-25.3 9.6L12.4 199.1C4.5 206.2 0 216.2 0 226.7V464c0 26.5 21.5 48 48 48H464c26.5 0 48-21.5 48-48V226.7c0-10.5-4.5-20.5-12.4-27.6L281.3 9.6C274.1 3.2 265.1 0 256 0zM256 48l184 163.5V464H72V211.5L256 48z"></path></svg></div>
      <span class="title-main">웹빌더 연동</span>
      <p class="desc-sub">카페24, 아임웹 등 주요 <b>웹빌더 솔루션</b>과 소스를 연동하는 설정 방법입니다.</p>
      <div class="link-tag-group">
        <span class="tag-label user">Integration Guide</span>
        <div class="link-tag-container">
          <a href="https://docs.sauce.im/docs/cafe24-intro" target="_blank" class="link-tag">카페24</a>
          <a href="https://docs.sauce.im/docs/imweb-intro" target="_blank" class="link-tag">아임웹</a>
          <a href="https://docs.sauce.im/docs/makeshop-intro" target="_blank" class="link-tag">메이크샵</a>
          <a href="https://docs.sauce.im/docs/shopby-intro" target="_blank" class="link-tag">샵바이</a>
          <a href="https://docs.sauce.im/docs/godomall-intro" target="_blank" class="link-tag">고도몰</a>
        </div>
      </div>
    </div>

    <a href="https://docs.sauce.im/docs/%ED%81%B4%EB%A6%BD%EB%B6%80%EC%8A%A4%ED%84%B0%EC%8B%A0%EC%B2%AD" target="_blank" class="guide-card short-card">
      <div class="icon-container"><svg viewBox="0 0 512 512"><path d="M156.6 384.9L125.7 354c-8.5-8.5-11.5-20.8-7.7-32.2c3-8.9 7-20.5 11.8-33.8L24 288c-8.6 0-16.6-4.6-20.9-12.1s-4.2-16.7 .2-24.1l52.5-88.5c13-21.9 36.5-35.3 61.9-35.3l82.3 0c2.4-4 4.8-7.7 7.2-11.3C289.1-4.1 411.1-8.1 483.9 5.3c11.6 2.1 20.6 11.2 22.8 22.8c13.4 72.9 9.3 194.8-111.4 276.7c-3.5 2.4-7.3 4.8-11.3 7.2l0 82.3c0 25.4-13.4 49-35.3 61.9l-88.5 52.5c-7.4 4.4-16.6 4.5-24.1 .2s-12.1-12.3-12.1-20.9l0-105.8c-13.3 4.9-24.9 8.9-33.8 11.8c-11.4 3.8-23.7 .8-32.2-7.7z"></path></svg></div>
      <span class="title-main">클립 부스터</span>
      <p class="desc-sub">숏폼 콘텐츠를 <b>외부 광고 매체</b>에 노출하여 효율적인 유입과 전환을 이끌어냅니다.</p>
    </a>

    <a href="https://docs.sauce.im/reference/api-%EC%9D%B8%EC%A6%9D" target="_blank" class="guide-card short-card">
       <div class="icon-container" style="background:var(--dev-indigo-light);"><svg viewBox="0 0 640 512" style="fill:var(--dev-indigo);"><path d="M0 256a256 256 0 1 1 512 0A256 256 0 1 1 0 256zm256 96a96 96 0 1 0 0-192 96 96 0 1 0 0 192zM128 256a128 128 0 1 1 256 0 128 128 0 1 1-256 0z"></path></svg></div>
      <span class="title-main">API Reference</span>
      <p class="desc-sub">서버 간 연동을 위한 <b>인증 방식 및 전체 API</b> 상세 규격을 확인하실 수 있습니다.</p>
    </a>
  </div>

  <div class="support-section">
    <div class="support-header">업데이트 소식을 알려드려요.</div>
    <div class="update-grid">
      <a href="https://docs.sauce.im/changelog" target="_blank" class="img-style-card">
        <div class="card-icon-circle">🔔</div>
        <div class="card-text-label">소스 솔루션 업데이트 소식</div>
      </a>
    </div>

    <div class="support-header">도움이 필요하신가요?</div>
    <div class="contact-grid">
      <a href="mailto:csm@mobidoo.co.kr" class="img-style-card">
        <div class="card-icon-circle">✉️</div>
        <div class="card-text-label">메일로 문의</div>
      </a>
      <a href="https://pf.kakao.com/_CKxeSG" target="_blank" class="img-style-card">
        <div class="card-icon-circle">💬</div>
        <div class="card-text-label">카카오톡 채널로 문의</div>
      </a>
    </div>
  </div>

</div>
`}</HTMLBlock>

<br />

<br />

<br />

> 📘
>
> - 이용 중인 솔루션 또는 계정 권한에 따라 일부 메뉴는 사용이 제한될 수 있습니다.
>   - 본 가이드에서 라이브, 클립, 링크를 통합 관리하는 운영 사이트를 **어드민**으로 설명합니다.
>   - 어드민에서는 모비두가 제공하는 **소스라이브**, **소스클립**, **클립부스터**, **소스링크**, **쇼킷**을 하나의 계정으로 통합해 사용할 수 있습니다.
>   - 어드민은 Chrome에 최적화되어 있습니다.

<br />

> 🚦본 문서는 부정 경쟁 방지 및 영업 비밀 보호에 관한 법령에 따라 보호의 대상이 되는 영업 비밀, 산업 기술을 포함합니다.
>
> 🚦본 문서에 포함된 정보의 전부 또는 일부를 무단으로 제 3자에게 공개, 배포, 복사 또는 사용하는 것은 엄격히 금지됩니다.

<br />