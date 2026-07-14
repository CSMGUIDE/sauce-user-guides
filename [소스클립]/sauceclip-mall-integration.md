---
title: 자사몰 연동 퀵가이드
excerpt: 자사몰 사이트와 소스클립 플레이어를 연동하는 방법과, 연동 이후 커스텀 설정 절차를 안내합니다.
deprecated: false
hidden: true
icon: ⚡
metadata:
  robots: index
---
<HTMLBlock>{`
<div class="sauceclip-integration-layout">

  <style>
    .sauceclip-integration-layout {
      max-width: 900px;
      margin: 40px auto;
      font-family: 'Pretendard', -apple-system, sans-serif;
      color: #1e293b;
      line-height: 1.6;
    }

    .sauceclip-integration-layout .map-header {
      font-size: 1.5rem;
      font-weight: 800;
      margin: 40px 0 25px 0;
      display: flex;
      align-items: center;
      gap: 12px;
      color: #1e293b;
    }

    .sauceclip-integration-layout .step-card {
      display: block;
      padding: 30px;
      margin-bottom: 24px;
      background: #fff;
      border: 1px solid #e2e8f0;
      border-radius: 20px;
      transition: all 0.3s ease;
    }

    .sauceclip-integration-layout .method-item {
      padding: 22px 0;
      border-bottom: 1px dashed #f1f5f9;
    }
    .sauceclip-integration-layout .method-item:last-child {
      border-bottom: none;
      padding-bottom: 0;
    }

    .sauceclip-integration-layout .step-name {
      font-size: 1.35rem;
      font-weight: 800;
      margin-bottom: 12px;
      display: block;
    }

    .sauceclip-integration-layout .badge-req {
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

    .sauceclip-integration-layout .badge-opt {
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

    .sauceclip-integration-layout .main-desc {
      font-size: 1.05rem;
      color: #475569;
      margin-bottom: 20px;
      display: block;
      line-height: 1.6;
      font-weight: 500;
    }

    .sauceclip-integration-layout .method-title {
      font-size: 1.1rem;
      font-weight: 700;
      color: #334155;
      display: block;
      margin-bottom: 8px;
    }

    .sauceclip-integration-layout .method-desc {
      font-size: 0.95rem;
      color: #64748b;
      margin-bottom: 12px;
      display: block;
    }

    .sauceclip-integration-layout .tag-container {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 12px;
    }

    .sauceclip-integration-layout .sauce-tag {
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

    .sauceclip-integration-layout .sauce-tag:hover {
      background: #FF5F00;
      color: white !important;
      border-color: #FF5F00;
      transform: translateY(-2px);
    }

    .sauceclip-integration-layout .meta-info {
      display: flex;
      flex-wrap: wrap;
      gap: 15px;
      font-size: 13.5px;
      font-weight: 600;
    }
    .sauceclip-integration-layout .info-work { color: #f59e0b; }
    .sauceclip-integration-layout .info-check { color: #94a3b8; }
    .sauceclip-integration-layout .info-check-emphasis { color: #FF5F00; font-weight: 700; }

    @media (max-width: 600px) {
      .sauceclip-integration-layout .step-card { padding: 22px; }
      .sauceclip-integration-layout .step-name { font-size: 1.15rem; }
    }
  </style>

  <div class="map-header">
    <svg width="26" height="26" viewBox="0 0 24 24" fill="#FF5F00"><path d="M12 2L4.5 20.29l.71.71L12 18l6.79 3 .71-.71L12 2z"/></svg>
    자사몰 연동 퀵 가이드 ⚡
  </div>

  <!-- STEP 1: 플레이어 기본 설치 -->
  <div class="step-card">
    <span class="step-name"><span class="badge-req">필수</span> 플레이어 기본 설치</span>
    <span class="main-desc">
      소스클립 플레이어를 자사몰에 노출하는 방식은 네 가지입니다. 환경에 맞는 방식을 선택하세요.
    </span>

    <div class="method-item">
      <span class="method-title">1) 링크 이동 방식</span>
      <span class="method-desc">별도 라이브러리 설치 없이 클립마다 자동 생성되는 URL을 자사몰 내 버튼이나 배너로 연결하여 사용합니다. 빠른 적용이 필요하거나 JavaScript 삽입이 어려운 환경에 적합합니다.</span>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/sauceclip-player-setting-guide" target="_blank" class="sauce-tag">링크 이동 방식 가이드</a>
      </div>
      <div class="meta-info">
        <span class="info-work">⏱ 예상 공수: 1일</span>
      </div>
    </div>

    <div class="method-item">
      <span class="method-title">2) 플레이어 라이브러리 연동</span>
      <span class="method-desc">소스에서 제공하는 JavaScript 라이브러리를 자사몰 페이지에 삽입해 플레이어를 구성합니다. 플로팅 등 부가 기능을 함께 사용할 수 있어 가장 많이 사용하는 방식입니다.</span>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/sauceclip-library-manual" target="_blank" class="sauce-tag">플레이어 Library 가이드</a>
        <a href="https://docs.sauce.im/docs/sauceclip-library-exam" target="_blank" class="sauce-tag">사용 예시</a>
      </div>
      <div class="meta-info">
        <span class="info-work">⏱ 예상 공수: 3일</span>
      </div>
    </div>

    <div class="method-item">
      <span class="method-title">3) iframe 연동 방식</span>
      <span class="method-desc">플레이어 링크를 iframe 태그로 자사몰 페이지에 삽입합니다. window message 이벤트를 통해 브릿지를 연동할 수 있습니다.</span>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/sauceclip-player-setting-guide" target="_blank" class="sauce-tag">iframe 연동 가이드</a>
      </div>
      <div class="meta-info">
        <span class="info-work">⏱ 예상 공수: 2일</span>
        <span class="info-check">💡 브릿지 연동 시 message 이벤트 핸들러 구현 필요</span>
      </div>
    </div>

    <div class="method-item">
      <span class="method-title">4) 앱 내 WebView 연동 (Android/iOS)</span>
      <span class="method-desc">모바일 앱의 WebView 환경에서 클립 플레이어를 로드합니다. 상품 이동·공유·닫기 등 링크 관련 동작은 반드시 브릿지 구현이 필요합니다.</span>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/sauceclip-webview" target="_blank" class="sauce-tag">Webview 연동 가이드</a>
        <a href="https://docs.sauce.im/docs/%EB%84%A4%EC%9D%B4%ED%8B%B0%EB%B8%8C-%EC%97%B0%EB%8F%99-2" target="_blank" class="sauce-tag">Android SDK 연동</a>
        <a href="https://docs.sauce.im/docs/%EB%84%A4%EC%9D%B4%ED%8B%B0%EB%B8%8C-%EC%97%B0%EB%8F%99-1" target="_blank" class="sauce-tag">iOS SDK 연동</a>
      </div>
      <div class="meta-info">
        <span class="info-work">⏱ 예상 공수: iOS/AOS 각 3~5일</span>
        <span class="info-check">💡 앱 플랫폼별 권한 및 정책 확인 필요</span>
        <span class="info-check">💡 iOS: SafeArea 영역 설정 필수 / AOS: 재생 아이콘 미표시 처리 권장</span>
      </div>
    </div>
  </div>

  <!-- STEP 2: 플레이어 인터랙션 확대 (브릿지) -->
  <div class="step-card">
    <span class="step-name"><span class="badge-opt">선택</span> 플레이어 브릿지 연동</span>
    <span class="main-desc">
      ▫️ 플레이어 내 특정 동작(상품 클릭, 공유, 닫기 등)을 자사몰 또는 앱에서 직접 제어할 수 있습니다.<br>
      ▫️ iframe 또는 WebView 방식으로 설치한 경우 브릿지 연동이 필요합니다.<br>
      ▫️ 라이브러리 방식에서는 payload 정의를 참고하세요.
    </span>

    <div class="method-item">
      <span class="method-title">1) 브릿지 개요 및 payload 정의</span>
      <span class="method-desc">플레이어에서 발생하는 이벤트의 브릿지 명과 payload 구조를 확인합니다.</span>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/sauceclip-bridge-guide" target="_blank" class="sauce-tag">브릿지 가이드</a>
        <a href="https://docs.sauce.im/docs/sauceclip-payload-guide" target="_blank" class="sauce-tag">payload 가이드</a>
        <a href="https://docs.sauce.im/docs/sauceclip-library-payload" target="_blank" class="sauce-tag">라이브러리 payload 정의</a>
      </div>
      <div class="meta-info">
        <span class="info-work">⏱ 예상 공수: 1일</span>
      </div>
    </div>

    <div class="method-item">
      <span class="method-title">2) 상품 클릭 동작 제어</span>
      <span class="method-desc">클립 플레이어에서 상품을 클릭했을 때 자사몰 상품 상세 페이지로 이동하거나 장바구니에 담는 동작을 제어합니다.</span>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/sauceclip-product-bridge" target="_blank" class="sauce-tag">상품 클릭 브릿지 가이드</a>
      </div>
      <div class="meta-info">
        <span class="info-work">⏱ 예상 공수: 1~2일</span>
        <span class="info-check">💡 플레이어 설치 타입에 따라 브릿지 구현 방식이 다름</span>
      </div>
    </div>

    <div class="method-item">
      <span class="method-title">3) 공유하기 동작 제어</span>
      <span class="method-desc">클립 공유 버튼 클릭 시 자사몰 또는 앱 자체 공유 기능과 연동합니다.</span>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/sauceclip-share-bridge" target="_blank" class="sauce-tag">공유하기 브릿지 가이드</a>
      </div>
      <div class="meta-info">
        <span class="info-work">⏱ 예상 공수: 1일</span>
      </div>
    </div>

    <div class="method-item">
      <span class="method-title">4) 닫기 동작 제어</span>
      <span class="method-desc">클립 플레이어 닫기 버튼 클릭 시 자사몰 내 화면 전환이나 히스토리 이동 등을 제어합니다.</span>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/sauceclip-exit-bridge" target="_blank" class="sauce-tag">닫기 브릿지 가이드</a>
      </div>
      <div class="meta-info">
        <span class="info-work">⏱ 예상 공수: 0.5일</span>
      </div>
    </div>
  </div>

  <!-- STEP 3: 플로팅 -->
  <div class="step-card">
    <span class="step-name"><span class="badge-opt">선택</span> 플로팅(PIP) 기능 연동</span>
    <span class="main-desc">페이지 이탈 시에도 작은 창에서 클립 시청이 지속되도록 플로팅(PIP) 기능을 구현합니다. 라이브러리 연동 방식에서 사용 가능합니다.</span>

    <div class="method-item">
      <span class="method-title">플로팅 기능 설정</span>
      <span class="method-desc">소스클립 라이브러리의 플로팅 옵션을 활성화하여 페이지 전환 시에도 클립이 계속 재생되도록 구현합니다.</span>
      <div class="tag-container">
        <a href="https://docs.sauce.im/docs/sauceclip-library-floating-guide" target="_blank" class="sauce-tag">플로팅 기능 가이드</a>
      </div>
      <div class="meta-info">
        <span class="info-work">⏱ 예상 공수: 1~2일</span>
        <span class="info-check">💡 라이브러리 연동 방식에서만 사용 가능</span>
        <span class="info-check">💡 WEB/APP 샘플 코드를 제공</span>
      </div>
    </div>
  </div>

  <!-- STEP 4: 전시 및 운영 편의 기능 -->
  <div class="step-card">
    <span class="step-name"><span class="badge-opt">선택</span> 전시 및 운영 편의 기능 확장</span>
    <span class="main-desc">고객사 웹/앱 영역에 클립 콘텐츠를 큐레이션 별로 전시하고, 상품 정보 및 결제 데이터를 연동하여 운영 효율을 높입니다.</span>

    <div class="method-item">
      <span class="method-title">1) 전시 (소스클립 전시 라이브러리)</span>

      <div style="margin-bottom: 20px;">
        <span class="method-desc"><strong>[전체 페이지 방식]</strong> 기본 템플릿과 라이브러리를 통해 간단한 코드 삽입만으로 클립 전시 페이지를 구현합니다. 빠른 적용이 필요한 경우 적합합니다.</span>
        <div class="tag-container">
          <a href="https://docs.sauce.im/docs/sauceclip-showcase-library-guide" target="_blank" class="sauce-tag">전시 기본 사용법 (전체 페이지)</a>
        </div>
        <div class="meta-info">
          <span class="info-work">⏱ 예상 공수: 1~2일</span>
        </div>
      </div>

      <div style="margin-bottom: 20px;">
        <span class="method-desc"><strong>[모듈화 방식]</strong> 원하는 큐레이션을 선택해 자사몰 내 특정 영역에 삽입할 수 있습니다. 홈, 카테고리 등 다양한 페이지에 부분 적용이 가능합니다.</span>
        <div class="tag-container">
          <a href="https://docs.sauce.im/docs/sauceclip-showcase-module-guide" target="_blank" class="sauce-tag">전시 모듈화 사용법</a>
          <a href="https://docs.sauce.im/docs/sauceclip-showcase-example" target="_blank" class="sauce-tag">전시 사용 예시</a>
        </div>
        <div class="meta-info">
          <span class="info-work">⏱ 예상 공수: 2~3일</span>
        </div>
      </div>

      <div>
        <span class="method-desc"><strong>[전시 브릿지 연동]</strong> 전시 영역에서 클립 플레이어 이동 등 특정 이벤트 동작을 직접 제어합니다.</span>
        <div class="tag-container">
          <a href="https://docs.sauce.im/docs/sauceclip-showcase-bridge-guide" target="_blank" class="sauce-tag">전시 브릿지 가이드</a>
          <a href="https://docs.sauce.im/docs/sauceclip-showcase-payload" target="_blank" class="sauce-tag">전시 브릿지 payload 정의</a>
        </div>
        <div class="meta-info">
          <span class="info-work">⏱ 예상 공수: 1일</span>
          <span class="info-check">💡 iframe으로 된 클립 플레이어 페이지 이동 시 브릿지 설정 필요</span>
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
        <span class="info-check">💡 상품 페이지 크롤링 기능을 통한 상품 등록도 가능 (별도 문의), 쇼피파이 등 일부 웹빌더사는 즉시 사용 가능</span>
      </div>
    </div>

    <div class="method-item">
      <span class="method-title">3) 결제 트래킹 연동</span>
      <span class="method-desc">클립 영상을 통한 매출 트래킹을 위해 QueryString 기반의 결제 데이터를 연동합니다.</span>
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
        <div style="font-size:0.88rem; color:#64748b; line-height:1.6;">플레이어 설치부터 브릿지 이벤트 제어, 전시 구현까지 단계별로 안내합니다.</div>
      </div>
    </div>
    <a href="https://docs.sauce.im/docs/sauceclip-web-develop-guide" target="_blank" style="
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