---
title: '[보관v1] 자사몰 연동 퀵가이드'
deprecated: false
hidden: true
icon: ⚡
metadata:
  robots: index
next:
  pages:
    - slug: live-prep
      title: 라이브 준비하기
      type: basic
---
모비두 관리자가 계정 발급 진행을 완료했다면, 파트너의 자사몰 사이트와 소스라이브 연동을 시작할 수 있습니다.

<br />

<Cards>
  <Card title="어드민 사이트" href="https://admin.sauce.im/signin" icon="fa-rocket">
    실제 운영 사이트로 고객 운영 시스템과 연동을 위한 환경을 제공합니다.
  </Card>

  <Card title="Stage 사이트" href="https://stage.admin.sauce.im/signin#/" icon="fa-code">
    테스트 등을 해볼 수 있는 사이트로 고객 개발 환경 테스트와 연동을 위한 환경을 제공합니다.
  </Card>
</Cards>

<br />

***

# 자사몰 연동

자사몰 연동 퀵 가이드를 통해 소스라이브 플레이어를 더 쉽고 빠르게 연동해 보세요. 각 버튼을 클릭🖱️하면 상세 가이드를 확인하실 수 있습니다.

<HTMLBlock>{`
<div class="sauce-integration-layout">

  

  <style>

    /* 전용 레이아웃 스코핑 (스타일 간섭 방지) */

    .sauce-integration-layout {

      max-width: 900px;

      margin: 40px auto;

      font-family: 'Pretendard', -apple-system, sans-serif;

      color: #1e293b;

      line-height: 1.6;

    }



    .sauce-integration-layout .map-header {

      font-size: 1.5rem;

      font-weight: 800;

      margin: 40px 0 25px 0;

      display: flex;

      align-items: center;

      gap: 12px;

      color: #1e293b;

    }



    .sauce-integration-layout .step-card {

      display: block;

      padding: 30px;

      margin-bottom: 24px;

      background: #fff;

      border: 1px solid #e2e8f0;

      border-radius: 20px;

      transition: all 0.3s ease;

    }



    /* 상세 연동 방식(Method) 구분 스타일 */

    .sauce-integration-layout .method-item {

      padding: 22px 0;

      border-bottom: 1px dashed #f1f5f9;

    }

    .sauce-integration-layout .method-item:last-child {

      border-bottom: none;

      padding-bottom: 0;

    }



    /* 제목 및 배지 스타일 */

    .sauce-integration-layout .step-name {

      font-size: 1.35rem;

      font-weight: 800;

      margin-bottom: 12px;

      display: block;

    }



    .sauce-integration-layout .badge-req { 

      display: inline-block;

      font-size: 12px; 

      padding: 3px 10px; 

      border-radius: 6px; 

      background: #fee2e2; 

      color: #ef4444; 

      margin-right: 12px;

      font-weight: 800;

      vertical-align: middle;

      margin-top: -4px;

    }

    

    .sauce-integration-layout .badge-opt { 

      display: inline-block;

      font-size: 12px; 

      padding: 3px 10px; 

      border-radius: 6px; 

      background: #e0f2fe; 

      color: #0ea5e9; 

      margin-right: 12px;

      font-weight: 800;

      vertical-align: middle;

      margin-top: -4px;

    }



    /* 본문 텍스트 스타일 */

    .sauce-integration-layout .main-desc {

      font-size: 1.05rem;

      color: #475569;

      margin-bottom: 20px;

      display: block;

      line-height: 1.6;

      font-weight: 500;

    }



    .sauce-integration-layout .method-title {

      font-size: 1.1rem;

      font-weight: 700;

      color: #334155;

      display: block;

      margin-bottom: 8px;

    }



    .sauce-integration-layout .method-desc {

      font-size: 0.95rem;

      color: #64748b;

      margin-bottom: 12px;

      display: block;

    }



    /* 하위 버튼 스타일: 13px 최적화 */

    .sauce-integration-layout .tag-container {

      display: flex;

      flex-wrap: wrap;

      gap: 6px;

      margin-bottom: 12px;

    }



    .sauce-integration-layout .sauce-tag {

      display: inline-flex;

      align-items: center;

      font-size: 13px;

      background: #f8fafc;

      padding: 6px 14px;

      border-radius: 8px;

      color: #1e293b !important;

      text-decoration: none !important;

      border: 1px solid #e2e8f0;

      font-weight: 600;

      transition: all 0.2s ease;

      cursor: pointer;

    }



    .sauce-integration-layout .sauce-tag:hover {

      background: #FF5F00;

      color: white !important;

      border-color: #FF5F00;

      transform: translateY(-2px);

    }



    /* 하단 정보 스타일 */

    .sauce-integration-layout .meta-info {

      display: flex;

      flex-wrap: wrap;

      gap: 15px;

      font-size: 13.5px;

      font-weight: 600;

    }

    .sauce-integration-layout .info-work { color: #f59e0b; }

    .sauce-integration-layout .info-check { color: #94a3b8; }
    .sauce-integration-layout .info-check-emphasis { color: #FF5F00; font-weight: 700; }



    @media (max-width: 600px) {

      .sauce-integration-layout .step-card { padding: 22px; }

      .sauce-integration-layout .step-name { font-size: 1.15rem; }

    }

  </style>



  <div class="map-header">

    <svg width="26" height="26" viewBox="0 0 24 24" fill="#FF5F00"><path d="M12 2L4.5 20.29l.71.71L12 18l6.79 3 .71-.71L12 2z"/></svg>

    자사몰 연동 퀵 가이드 ⚡

  </div>



  <div class="step-card">

    <span class="step-name"><span class="badge-req">필수</span> 플레이어 기본 설치</span>

    <span class="main-desc">
      소스라이브 플레이어를 자사몰에 노출하는 방식은 세 가지입니다. 환경에 맞는 방식을 선택하세요.
    </span>

    

    <div class="method-item">

      <span class="method-title">1) 라이브 URL 연동 방식</span>

      <span class="method-desc">별도 라이브러리 설치 없이 라이브마다 자동 생성되는 URL을 자사몰 내 버튼이나 배너로 연결하여 사용합니다. 빠른 적용이 필요하거나 JavaScript 삽입이 어려운 환경에 적합합니다.</span>

      <div class="tag-container">

        <a href="https://docs.sauce.im/docs/saucelive-self-linked-use-guide" target="_blank" class="sauce-tag">라이브 URL 연동 가이드</a>

      </div>

      <div class="meta-info">

        <span class="info-work">⏱ 예상 공수: 1일</span>

        <span class="info-check">💡아래 '로그인 연동 방식' 우선 확인 필요</span>

      </div>

    </div>



    <div class="method-item">

      <span class="method-title">2) 플레이어 라이브러리 연동</span>

      <span class="method-desc">소스에서 제공하는 JavaScript 라이브러리를 자사몰 페이지에 삽입해 플레이어를 구성합니다. 회원 인증·플로팅·모아보기 등 부가 기능을 함께 사용할 수 있어 가장 많이 사용하는 방식입니다.</span>

      <div class="tag-container">

        <a href="https://docs.sauce.im/docs/saucelive-library" target="_blank" class="sauce-tag">플레이어 Library 가이드</a>

      </div>

      <div class="meta-info">

        <span class="info-work">⏱ 예상 공수: 3일</span>

        <span class="info-check">💡 아래 '로그인 연동 방식' 우선 확인 필요</span>

        <span class="info-check-emphasis">💡 iframe으로 삽입하는 경우 <a href="https://docs.sauce.im/docs/saucelive-player-iframe-integration-guide" target="_blank" style="color:#FF5F00; text-decoration:underline;">iframe 연동 시 주의사항</a>을 먼저 확인하세요.</span>

      </div>

    </div>



    <div class="method-item">

      <span class="method-title">3) 앱 내 WebView 로드 (Android/iOS)</span>

      <span class="method-desc">모바일 앱의 WebView 환경에서 라이브 페이지를 로드하여 네이티브 앱 경험을 제공합니다.</span>

      <div class="tag-container">

        <a href="https://docs.sauce.im/docs/saucelive-app-aos-guide" target="_blank" class="sauce-tag">AOS 웹뷰 가이드</a>

        <a href="https://docs.sauce.im/docs/saucelive-app-ios-guide" target="_blank" class="sauce-tag">iOS 웹뷰 가이드</a>

      </div>

      <div class="meta-info">

        <span class="info-work">⏱ 예상 공수: iOS/AOS 각 3~5일</span>

        <span class="info-check">💡앱 플랫폼별 권한 및 정책 확인 필요</span>

      </div>

    </div>

  </div>



  <div class="step-card">

    <span class="step-name"><span class="badge-req">필수</span> 로그인 및 회원 연동</span>

    <span class="method-desc">소스라이브 플레이어에 자사몰 회원의 로그인 상태를 연동합니다.</span>

    

    <div class="method-item">

      <span class="method-title">1) 비회원 기반 (게스트)</span>

      <span class="method-desc">로그인 없이 누구나 라이브 참여를 허용하며, 필요 시 게스트 정보 입력 필드 선택이 가능합니다.</span>

      <div class="tag-container">

        <a href="https://docs.sauce.im/docs/saucelive-library-verification" target="_blank" class="sauce-tag">비회원 기반(게스트) 가이드</a>

      </div>

      <div class="meta-info">

        <span class="info-work">⏱ 예상 공수: 1일</span>

      </div>

    </div>



    <div class="method-item">

      <span class="method-title">2) 간편인증 연동</span>

      <span class="method-desc">사용자 닉네임, ID 등을 코드에 추가하여 빠르고 간편하게 정보를 연동하는 방식입니다.</span>

      <div class="tag-container">

        <a href="https://docs.sauce.im/docs/saucelive-library-verification" target="_blank" class="sauce-tag">간편인증 가이드</a>

      </div>

      <div class="meta-info">

        <span class="info-work">⏱ 예상 공수: 1일</span>

        <span class="info-check">💡 로그인 이후 리다이렉트 처리는 고객사 대응 필요</span>

      </div>

    </div>



    <div class="method-item">

      <span class="method-title">3) JWT 인증 연동</span>

      <span class="method-desc">보안 강화 및 어뷰징 방지를 위해 회원 로그인 상태를 안전하게 연동합니다.</span>

      <div class="tag-container">

        <a href="https://docs.sauce.im/reference/jwt-token-%EC%83%9D%EC%84%B1" target="_blank" class="sauce-tag">JWT Token 가이드</a>

      </div>

      <div class="meta-info">

        <span class="info-work">⏱ 예상 공수: 5~7일</span>

        <span class="info-check">💡 고객사 백엔드 개발 필요 (개발 상황에 따라 단축 가능)</span>

      </div>

    </div>

  </div>



  <div class="step-card">

    <span class="step-name"><span class="badge-opt">선택</span> 플레이어 인터랙션 확대</span>

    <span class="method-desc">

      ▫️ 기본 동작 이외에도 시청자의 참여를 유도하기 위한 인터랙션 기능을 제공합니다.<br>

      ▫️ 플레이어 설치 방식에 따라 브릿지 연결 검토가 필요합니다.<br>

      ▫️ 구매인증, 메시지, 퀴즈, 투표 등 기본 인게이지먼트 킷은 별도 정합 없이 사용 가능합니다.

    </span>

    

    <div class="method-item">

      <span class="method-title">1) PIP (플로팅 화면)</span>

      <span class="method-desc">페이지 이탈 시에도 작은 창에서 시청을 지속하게 하거나 영역 접속 시 자동 재생 기능을 구현합니다.</span>

      <div class="tag-container">

        <a href="https://docs.sauce.im/docs/saucelive-app-aos-guide" target="_blank" class="sauce-tag">AOS PIP 가이드</a>

        <a href="https://docs.sauce.im/docs/saucelive-app-ios-guide" target="_blank" class="sauce-tag">iOS PIP 가이드</a>

      </div>

      <div class="meta-info">

        <span class="info-work">⏱ 예상 공수: 각 3~5일 (웹 1~2일)</span>

        <span class="info-check">💡 iframe 삽입 시 확대 버튼 링크 이동 별도 작업 필요</span>

        <span class="info-check">💡 WEB/APP 샘플 코드를 제공</span>

      </div>

    </div>



    <div class="method-item">

      <span class="method-title">2) 홈플로팅 연동</span>

      <span class="method-desc">홈 영역 접속 시 자동으로 On-Air 상태의 라이브가 노출되도록 구현합니다.</span>

      <div class="meta-info">

        <span class="info-work">⏱ 예상 공수: 2일</span>

        <span class="info-check">💡 Library 혹은 iframe 삽입 시 확대 버튼 링크 이동 별도 작업 필요</span>

        <span class="info-check">💡 WEB/APP 샘플 코드를 제공</span>

      </div>

    </div>



    <div class="method-item">

      <span class="method-title">3) 쿠폰 시스템 연동</span>

      <span class="method-desc">라이브 혜택을 노출합니다. 클릭 시 쿠폰 번호 연결 또는 링크 이동을 지원합니다.</span>

      <div class="tag-container">

        <a href="https://docs.sauce.im/docs/saucelive-coupon-bridge" target="_blank" class="sauce-tag">쿠폰 연동 가이드</a>

      </div>

      <div class="meta-info">

        <span class="info-work">⏱ 예상 공수: 1~5일</span>

        <span class="info-check">💡고객사 쿠폰 API 연동 사용 선택 시 별도 테스트 필요</span>

      </div>

    </div>



    <div class="method-item">

      <span class="method-title">4) 리워드 시스템 연동</span>

      <span class="method-desc">시청 시간과 몰입도를 높이는 보상 시스템을 연동합니다.</span>

      <div class="tag-container">

        <a href="https://docs.sauce.im/docs/saucelive-payload" target="_blank" class="sauce-tag">리워드 클릭 가이드</a>

        <a href="https://docs.sauce.im/docs/saucelive-reward-bridge" target="_blank" class="sauce-tag">리워드 브릿지 가이드</a>

      </div>

      <div class="meta-info">

        <span class="info-work">⏱ 예상 공수: 1일</span>

        <span class="info-check">💡플레이어 설치 타입에 따라 브릿지 연동 작업 필요</span>

      </div>

    </div>

  </div>



  <div class="step-card">

    <span class="step-name"><span class="badge-opt">선택</span> 전시 및 운영 편의 기능 확장</span>

    <span class="main-desc">고객사 웹/앱 영역에 라이브 및 VOD 노출과 라이브 알림이 가능하도록 지원합니다.</span>

    

    <div class="method-item">

      <span class="method-title">1) 전시 (쇼룸 및 커스텀 구현)</span>

      

      <div style="margin-bottom: 20px;">

        <span class="method-desc"><strong>[쇼룸]</strong> 기본 템플릿과 라이브러리를 통해 간단한 코드 삽입만으로 페이지를 구현합니다. 전체 페이지를 구현하거나 모듈별로 원하는 위치에 삽입할 수 있습니다.</span>

        <div class="tag-container">

          <a href="https://docs.sauce.im/docs/showroom-library-manual" target="_blank" class="sauce-tag">쇼룸 전체페이지 및 모듈별 가이드</a>

        </div>

        <div class="meta-info">

          <span class="info-work">⏱ 예상 공수: 2일</span>

          <span class="info-check">💡 플레이어를 Library, iframe 삽입한 경우 브릿지 설정 필수, 플레이어 로그인 연동 방식과 동일 방식 연동 필요</span>

        </div>

      </div>



      <div style="margin-bottom: 20px;">

        <span class="method-desc"><strong>[쇼룸 확장]</strong> 플레이어 이동, 배너, 상품, 라이브 알림 등 특정 이벤트 동작을 직접 구현하여 기능을 확장합니다.</span>

        <div class="tag-container">

          <a href="https://docs.sauce.im/docs/showroom-bridge-guide" target="_blank" class="sauce-tag">쇼룸 브릿지 가이드</a>

        </div>

        <div class="meta-info">

          <span class="info-work">⏱ 예상 공수: 1일</span>

          <span class="info-check">💡실제 사용 쇼룸 기능에 맞는 브릿지 체크 및 웹/앱별 처리 필요</span>

        </div>

      </div>



      <div>

        <span class="method-desc"><strong>[커스텀]</strong> 라이브 정보 API를 활용하여 라이브 전/중/후의 정보를 제공하며 고객사 UI/UX에 특화된 자체 전시 지면을 제작합니다.</span>

        <div class="tag-container">

          <a href="https://docs.sauce.im/reference/%EC%B5%9C%EC%8B%A0-%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EB%B0%8F-vod-%EC%A1%B0%ED%9A%8C" target="_blank" class="sauce-tag">최신 라이브 조회 API</a>

          <a href="https://docs.sauce.im/reference/%EC%98%88%EC%A0%95%EB%9D%BC%EC%9D%B4%EB%B8%8C%EC%A1%B0%ED%9A%8C" target="_blank" class="sauce-tag">예정 라이브 조회 API</a>

          <a href="https://docs.sauce.im/reference/%ED%8A%B9%EC%A0%95%EB%9D%BC%EC%9D%B4%EB%B8%8C%EC%A1%B0%ED%9A%8C" target="_blank" class="sauce-tag">특정 라이브 조회 API</a>

        </div>

        <div class="meta-info">

          <span class="info-work">⏱ 예상 공수: 5일+</span>

          <span class="info-check">💡자체 기획 및 QA 등 플랫폼별 처리에 따라 공수 추가 가능</span>

        </div>

      </div>

    </div>



    <div class="method-item">

      <span class="method-title">2) 상품 정보 연동</span>

      <span class="method-desc">상품 API를 통해 고객사 시스템과 상품 정보를 실시간으로 동기화해 운영 효율을 높입니다.</span>

      <div class="tag-container">

        <a href="https://docs.sauce.im/reference/%EC%83%81%ED%92%88-%EC%9D%BC%EA%B4%84-%EB%93%B1%EB%A1%9D" target="_blank" class="sauce-tag">상품 일괄 등록 API</a>

        <a href="https://docs.sauce.im/reference/%EC%83%81%ED%92%88-%EC%9D%BC%EA%B4%84-%EC%88%98%EC%A0%95" target="_blank" class="sauce-tag">상품 일괄 수정 API</a>

        <a href="https://docs.sauce.im/reference/%EC%83%81%ED%92%88-%EC%9D%BC%EA%B4%84-%EC%82%AD%EC%A0%9C" target="_blank" class="sauce-tag">상품 일괄 삭제 API</a>

      </div>

      <div class="meta-info">

        <span class="info-work">⏱ 예상 공수: 2~3일</span>

        <span class="info-check">💡상품 페이지 크롤링 기능을 통한 상품 등록도 가능(별도 문의), 카페24, 고도몰 등 일부 웹빌더사는 즉시 사용 가능</span>

      </div>

    </div>



    <div class="method-item">

      <span class="method-title">3) 결제 트래킹 연동</span>

      <span class="method-desc">라이브 매출 트래킹을 위해 QueryString 기반의 결제 데이터를 연동합니다.</span>

      <div class="tag-container">

        <a href="https://docs.sauce.im/reference/%EA%B2%B0%EC%A0%9C%ED%8A%B8%EB%9E%98%ED%82%B9%EC%97%B0%EB%8F%99%ED%95%98%EA%B8%B0" target="_blank" class="sauce-tag">결제 트래킹 가이드</a>

      </div>

      <div class="meta-info">

        <span class="info-work">⏱ 예상 공수: TBD</span>

      </div>

    </div>

  </div>

  <!-- WEB 개발 가이드 연결 배너 -->
  <div style="
    margin-top: 40px;
    background: linear-gradient(135deg, rgba(255,95,0,0.06) 0%, rgba(255,95,0,0.02) 100%);
    border: 1.5px solid rgba(255,95,0,0.2);
    border-radius: 16px;
    padding: 24px 28px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 16px;
  ">
    <div style="display:flex; align-items:flex-start; gap:14px;">
      <div style="
        width: 44px; height: 44px;
        background: #fff;
        border-radius: 12px;
        display: flex; align-items: center; justify-content: center;
        font-size: 22px;
        flex-shrink: 0;
        box-shadow: 0 2px 8px rgba(0,0,0,0.07);
      ">🛠</div>
      <div>
        <div style="font-size:1rem; font-weight:800; color:#1e293b; margin-bottom:4px;">연동 방식을 선택했다면, WEB 개발 가이드에서 시작하세요</div>
        <div style="font-size:0.88rem; color:#64748b; line-height:1.6;">라이브러리 설치부터 회원 인증, 브릿지 이벤트 제어까지 단계별로 안내합니다.</div>
      </div>
    </div>
    <a href="https://docs.sauce.im/docs/saucelive-web-develop-guide" target="_blank" style="
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: #FF5F00;
      color: #fff !important;
      text-decoration: none !important;
      font-size: 0.9rem;
      font-weight: 700;
      padding: 10px 20px;
      border-radius: 10px;
      white-space: nowrap;
      transition: opacity 0.15s;
      flex-shrink: 0;
    " onmouseover="this.style.opacity='0.85'" onmouseout="this.style.opacity='1'">
      WEB 개발 가이드 바로가기 →
    </a>
  </div>

</div>
`}</HTMLBlock>

<br />

<br />

***

# 자사몰 연동 이후 커스텀 설정

파트너의 자사몰 사이트와 연동 후, 플레이어와 모아보기 페이지에서 일부 항목을 커스텀하여 파트너사만의 플레이어를 사용할 수 있습니다.

커스텀 항목은 초기 연동과 온보딩 진행 이후 모비두 담당자가 설문 형태로 안내합니다.

<br />

<br />