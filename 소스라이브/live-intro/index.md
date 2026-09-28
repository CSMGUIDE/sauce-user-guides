---
title: 어드민 가이드
excerpt: 소스 어드민을 사용하는 방법에 대해 라이브 편성 준비 부터 실제 송출까지 순서대로 안내합니다.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  pages:
    - slug: 사용자-퀵-가이드
      title: 퀵 가이드
      type: basic
---
<br />

<Cards>
  <Card title="소스라이브 퀵가이드" href="https://docs.sauce.im/docs/saucelive-quickuserguide" icon="fa-bolt">
    소스라이브를 통해 라이브를 편성하는 과정에 대해 안내합니다.
  </Card>

  <Card title="자사몰 연동 퀵가이드" href="https://docs.sauce.im/docs/mall-integration" icon="fa-link">
    소스라이브와 자사몰을 연동해 플레이어 노출, 로그인 여부, 추가 인터렉션을 설정하는 방법에 대해 안내합니다.
  </Card>
</Cards>

<br />

**소스라이브**는 파트너의 자사몰에서 라이브를 진행할 수 있게 해주는 라이브 커머스 솔루션으로 아래의 구성으로 이뤄져있습니다. 어드민 가이드에서는 라이브를 진행하는 방법을 상세히 안내합니다.

- 라이브 편성 및 관리, 통계 데이터를 확인할 수 있는 관리자 페이지 **[어드민](https://space.sauceflex.com/#/dashboard)**
- 라이브 중 채팅, 상품, 이벤트를 운영하는 **[라이브콘솔](https://docs.sauce.im/docs/liveconsole-intro)** 과 **[프롬프터](https://docs.sauce.im/docs/liveconsole-prompter)**
- 모바일에서 라이브 송출을 하기 위한 앱(App) **[소스 스튜디오(Sauce Studio)](https://docs.sauce.im/docs/live-stream-mobile#%EC%86%8C%EC%8A%A4%EC%8A%A4%ED%8A%9C%EB%94%94%EC%98%A4%EB%A1%9C-%EC%86%A1%EC%B6%9C%ED%95%98%EA%B8%B0)**
- 라이브 미리보기부터 종료된 콘텐츠를 모아보는 페이지인 **[쇼룸](https://docs.sauce.im/docs/showroom)** (선택 사항)


<Image src="https://files.readme.io/5a96bd3-__.png" align="center" />


<br />

<br />

<br />

<HTMLBlock>{`
<style>
  /* [폰트] Pretendard 설정 */
  @import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css');

  .support-wrapper {
    max-width: 1200px;
    margin: 0 auto;
    font-family: 'Pretendard', -apple-system, sans-serif;
    padding-bottom: 60px;
  }

  .support-header-container {
    text-align: center;
    margin: 60px 0 30px 0;
  }

  /* 메인 타이틀: 도움이 필요하신가요? */
  .support-header {
    font-size: 1.35rem;
    font-weight: 800;
    color: #1e293b;
    margin-bottom: 8px;
    display: block;
  }

  /* 수정된 부분: 부연 설명 문구 스타일 */
  .support-subtext {
    font-size: 0.95rem;      /* 폰트 크기 축소 */
    font-weight: 400;       /* 글자 굵기 보통으로 변경 */
    color: #64748b;         /* 흐린 회색으로 톤다운 */
    line-height: 1.5;
    display: block;
  }

  .tip-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
    margin-top: 20px;
  }

  .tip-item {
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 12px;
    padding: 32px 24px;
    text-decoration: none !important;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    transition: all 0.2s ease-in-out;
    gap: 12px;
    box-sizing: border-box;
  }

  .tip-item:hover {
    transform: translateY(-3px);
    border-color: #FF5F00;
    box-shadow: 0 8px 16px rgba(255, 95, 0, 0.08);
  }

  .tip-icon {
    font-size: 24px;
    width: 48px;
    height: 48px;
    background: rgba(255, 95, 0, 0.08);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .tip-text {
    font-size: 1rem;
    font-weight: 700;
    color: #1e293b;
  }

  @media (max-width: 600px) {
    .tip-grid { grid-template-columns: 1fr; }
  }
</style>

<div class="support-wrapper">
  <div class="support-header-container">
    <b class="support-header">도움이 필요하신가요?</b>
    <span class="support-subtext">
      궁금하신 내용은 모비두 담당자에게 문의하세요.
    </span>
  </div>

  <div class="tip-grid">
    <a href="mailto:csm@mobidoo.co.kr" class="tip-item">
      <div class="tip-icon">✉️</div>
      <span class="tip-text">메일로 문의</span>
    </a>

    <a href="https://pf.kakao.com/_CKxeSG" target="_blank" class="tip-item">
      <div class="tip-icon">💬</div>
      <span class="tip-text">카카오톡 채널로 문의</span>
    </a>
  </div>
</div>
`}</HTMLBlock>

<br />