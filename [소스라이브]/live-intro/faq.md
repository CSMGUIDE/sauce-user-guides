---
title: FAQ
excerpt: 소스라이브 사용 중 자주 발생하는 질문에 대한 답변을 모아 제공하는 FAQ 페이지입니다.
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
      slug: 모아보기
      title: 모아보기
---
소스라이브를 사용 중 궁금하신 내용이 있으신가요? 아래는 자주 질문하시는 내용과 답변입니다. 궁금한 내용을 확인해보세요.

***

<br />

<HTMLBlock>{`
<style>
  /* 다크모드 대응: 텍스트는 color:inherit, 배경/보더는 반투명 회색 */
  .sfaq{--sfaq-orange:#FF6B00;--sfaq-surface:rgba(148,163,184,.07);--sfaq-surface-strong:rgba(148,163,184,.13);--sfaq-border:rgba(148,163,184,.30);--sfaq-divider:rgba(148,163,184,.22);font-family:'Pretendard',-apple-system,BlinkMacSystemFont,system-ui,sans-serif;max-width:850px;margin:40px auto;padding:0 20px;color:inherit;scroll-behavior:smooth}
  .sfaq *,.sfaq *::before,.sfaq *::after{box-sizing:border-box}
  .sfaq a{text-decoration:none!important}
  .sfaq-nav{display:flex;flex-wrap:wrap;gap:10px;margin-bottom:50px;padding:24px;background:var(--sfaq-surface);border:1px solid var(--sfaq-border);border-radius:16px}
  .sfaq-nav-title{width:100%;font-weight:800;font-size:1rem;margin-bottom:12px;color:inherit;display:flex;align-items:center;gap:8px}
  .sfaq-btn{display:inline-block;padding:10px 20px;background:var(--sfaq-surface-strong);border:1px solid var(--sfaq-border);border-radius:50px;color:inherit;font-size:.9rem;font-weight:600;transition:all .2s ease-in-out}
  .sfaq-btn:hover{border-color:var(--sfaq-orange);color:var(--sfaq-orange);background:rgba(255,107,0,.12);transform:translateY(-2px)}
  .sfaq-section{margin-top:60px}
  .sfaq-section-title{font-size:1.4rem;font-weight:800;margin:0 0 15px 5px;color:var(--sfaq-orange);border-bottom:2px solid rgba(255,107,0,.28);display:inline-block;padding-bottom:4px}
  .sfaq-item{border:1px solid var(--sfaq-border);border-radius:12px;margin-bottom:15px;overflow:hidden;background:var(--sfaq-surface);transition:border-color .18s ease}
  .sfaq-item:hover{border-color:var(--sfaq-orange)}
  .sfaq-q{padding:22px 26px;list-style:none;cursor:pointer;display:flex;align-items:center;font-weight:700;font-size:1.1rem;color:inherit;outline:none}
  .sfaq-q::-webkit-details-marker{display:none}
  .sfaq-q::marker{content:''}
  .sfaq-a{padding:20px 26px 26px;line-height:1.8;color:inherit;opacity:.85;border-top:1px solid var(--sfaq-divider);font-size:1rem}
  .sfaq-hl{color:var(--sfaq-orange);font-weight:700}
  .sfaq-em{color:inherit;font-weight:700}
  .sfaq-i{font-style:italic}
  .sfaq-code{font-family:'SF Mono',monospace;font-size:.85em;background:var(--sfaq-surface-strong);border:1px solid var(--sfaq-border);padding:1px 5px;border-radius:4px;color:var(--sfaq-orange)}
  .sfaq-mark{background:rgba(245,158,11,.22);color:inherit;padding:0 3px;border-radius:3px}
  .sfaq-li{display:block;padding-left:1em;text-indent:-1em}
  .sfaq-img{display:block;width:100%;max-width:600px;height:auto;border-radius:8px;margin:20px auto;border:1px solid var(--sfaq-border)}
  .sfaq-link{display:inline-flex;align-items:center;margin-top:15px;margin-right:10px;padding:6px 14px;background:rgba(255,107,0,.13);color:var(--sfaq-orange)!important;border-radius:20px;font-size:.85rem;font-weight:600;transition:.2s}
  .sfaq-link:hover{background:var(--sfaq-orange);color:#fff!important}
</style>

<div class="sfaq">

  <div class="sfaq-nav">
    <div class="sfaq-nav-title">📍 궁금한 주제를 선택해 주세요</div>
    <a href="#cat-1" class="sfaq-btn">⚙️ 계정 및 기본설정</a>
    <a href="#cat-2" class="sfaq-btn">🎥 라이브 방송준비</a>
    <a href="#cat-3" class="sfaq-btn">🎙️ 라이브 방송진행</a>
    <a href="#cat-4" class="sfaq-btn">🤖 AI 챗봇 사용</a>
    <a href="#cat-5" class="sfaq-btn">🚨 송출 이상대응</a>
    <a href="#cat-6" class="sfaq-btn">📊 사후관리 및 데이터</a>
    <a href="#cat-7" class="sfaq-btn">💻 개발연동 및 기타</a>
  </div>

  <div id="cat-1" class="sfaq-section">
    <div class="sfaq-section-title">⚙️ 계정 및 기본설정</div>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 소스 솔루션에서 계정별 차이는 무엇인가요?</summary>
    <div class="sfaq-a">
      소스는 관리자, 매니저, 운영자 등 계정 구조를 가지고 있습니다. 관리자 계정은 계약한 솔루션의 모든 메뉴에 접근이 가능하며 하위 계정을 생성할 권한을 가집니다. <strong class="sfaq-hl">계층 구조에 따라 콘텐츠 생성 및 승인 권한에 차이가 있으므로</strong> 운영 상황에 맞게 활용하세요.
    <img src="https://files.readme.io/416535f-_.png" alt="계정 구조 예시" class="sfaq-img">
    <a href="https://docs.sauce.im/docs/account-overview" class="sfaq-link" target="_blank" rel="noopener noreferrer">계정 이해하기 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 처음 로그인했는데 무엇부터 설정해야 하나요?</summary>
    <div class="sfaq-a">
      라이브를 진행하려면 사전에 <strong class="sfaq-hl">계정 기본 정보 → 상점 정보 → 상품 등록</strong> 순으로 설정이 필요합니다. 이후 라이브를 편리하게 편성할 수 있습니다.
    <a href="https://docs.sauce.im/docs/account-setup" class="sfaq-link" target="_blank" rel="noopener noreferrer">계정 설정 ↗</a>
    <a href="https://docs.sauce.im/docs/live-prep-store-info" class="sfaq-link" target="_blank" rel="noopener noreferrer">상점 정보 설정 ↗</a>
    <a href="https://docs.sauce.im/docs/product-management" class="sfaq-link" target="_blank" rel="noopener noreferrer">상품 등록 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 상점 정보는 라이브마다 설정하나요?</summary>
    <div class="sfaq-a">
      아닙니다. 스토어 정보는 최초 1회 설정 후, 필요 시에만 수정하면 이후 모든 라이브에 동일하게 적용됩니다.
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 통계 데이터를 엑셀로 받았는데 비밀번호를 설정하라는 팝업이 뜹니다.</summary>
    <div class="sfaq-a">
      개인정보 보호를 위해 관리자는 다운로드한 엑셀 파일에 비밀번호를 입력하도록 설정을 할 수 있고, 이 경우 모든 엑셀 파일은 암호를 설정해야 다운로드 할 수 있습니다.
    <a href="https://docs.sauce.im/docs/excel-password" class="sfaq-link" target="_blank" rel="noopener noreferrer">엑셀 다운로드 비밀번호 설정 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 비밀번호를 잊었어요. 비밀번호를 재발급 받거나 재설정 할 수 있나요?</summary>
    <div class="sfaq-a">
      <span class="sfaq-li">• 로그인 시 비밀번호를 5회 연속 잘못 입력한 경우, <strong class="sfaq-em">비밀번호 찾기</strong> 클릭 후 정보를 입력 후 <strong class="sfaq-em">임시 비밀번호를 발급</strong> 받을 수 있습니다. 이때, 이메일 주소의 경우, 계정 등록 시 사용한 이메일을 입력합니다. 해당 이메일로 임시 비밀번호가 발송됩니다.</span><span class="sfaq-li">• 로그인 이후 직접 비밀 번호 재설정을 위해서는 <strong class="sfaq-em">마이 페이지</strong> &gt; <strong class="sfaq-em">내 정보</strong>에서 내용을 변경하고 <strong class="sfaq-em">저장</strong>을 클릭합니다.</span>
    <img src="https://files.readme.io/0fd06e3e8475293eb55cb3236f89407ff8ea1d77eb9c30a2a17007794fa4d279-.png" alt="https://files.readme.io/0fd06e3e8475293eb55cb3236f89407ff8ea1d77eb9c30a2a17007794fa4d279-.png" class="sfaq-img">
    <img src="https://files.readme.io/b0c2ecb-_.png" alt="https://files.readme.io/b0c2ecb-_.png" class="sfaq-img">
    <a href="https://docs.sauce.im/docs/account-setup#%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8-%EC%B0%BE%EA%B8%B0" class="sfaq-link" target="_blank" rel="noopener noreferrer">비밀번호 찾기 ↗</a>
    </div>
  </details>
  </div>

  <div id="cat-2" class="sfaq-section">
    <div class="sfaq-section-title">🎥 라이브 방송준비</div>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 라이브 편성만 하면 바로 송출되나요?</summary>
    <div class="sfaq-a">
      아닙니다. 라이브 편성은 라이브 정보를 입력하는 단계입니다. 편성 이후 반드시 <strong class="sfaq-hl">승인 완료 상태</strong>이어야 하고, 실제 송출은 사용하는 송출 프로그램에서 시작 (또는 방송 시작) 버튼을 눌러야 진행됩니다.
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: '테스트 방송'과 '본 방송'의 차이는 무엇인가요?</summary>
    <div class="sfaq-a">
      '테스트 방송'은 외부에 노출되지 않는 리허설용입니다. 본방송 진행 전 테스트 방송으로 라이브 상태를 미리 확인할 수 있습니다. 또한, 테스트 방송은 90분 후 자동 종료되어 별도의 종료를 하지 않아도 되지만, 일반 본방송은 설정된 시간이 지나도 자동으로 종료되지 않기 때문에 <strong class="sfaq-hl">반드시 라이브 콘솔에서 '종료' 버튼</strong>을 눌러야 최종 종료됩니다.
    <a href="https://docs.sauce.im/docs/live-scheduling-basic" class="sfaq-link" target="_blank" rel="noopener noreferrer">라이브 편성 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 라이브 송출 정보는 어디서 확인하나요?</summary>
    <div class="sfaq-a">
      승인 완료된 라이브는 송출 정보 항목에서 라이브 ID, 라이브 URL, 스트림 URL, 스트림 키, 채널 ID를 확인할 수 있습니다.
    <img src="https://files.readme.io/6cf3f8f14011755cf653439c2577733ae66334cb48707c2a7c27915cbb4a3bf7-_ID.png" alt="송출 정보 확인" class="sfaq-img">
    <a href="https://docs.sauce.im/docs/live-list-edit#%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EC%86%A1%EC%B6%9C-%EC%A0%95%EB%B3%B4-%ED%99%95%EC%9D%B8" class="sfaq-link" target="_blank" rel="noopener noreferrer">라이브 송출 정보 확인 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 쇼룸은 꼭 사용해야 하나요?</summary>
    <div class="sfaq-a">
      필수는 아닙니다. 다만 쇼룸을 사용하면 라이브 예고, 지난 라이브(VOD) 노출, 큐레이션이 가능해 라이브 전·후 사용자 유입에 도움이 됩니다.
    <a href="https://docs.sauce.im/docs/showroom" class="sfaq-link" target="_blank" rel="noopener noreferrer">쇼룸 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 상품을 등록할 땐 하나씩 등록해야 하나요?</summary>
    <div class="sfaq-a">
      상품 등록 방법에는 하나씩 등록하는 개별 등록이 있고, 여러 상품을 한번에 등록하는 일괄 등록 기능이 있습니다. 일괄 등록 기능을 사용하면 <strong class="sfaq-hl">한번에 500개까지</strong> 등록이 가능합니다.
    <a href="https://docs.sauce.im/docs/product-management" class="sfaq-link" target="_blank" rel="noopener noreferrer">상품 등록 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 라이브 편성표에는 상품을 몇 개까지 등록할 수 있나요?</summary>
    <div class="sfaq-a">
      편성표에는 <strong class="sfaq-hl">99개까지</strong> 상품을 등록할 수 있습니다.
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 가로 영상 라이브도 송출과 진행이 가능한가요?</summary>
    <div class="sfaq-a">
      라이브 편성 시 화면 비율을 <strong class="sfaq-hl">16:9</strong>로 설정한다면 가로 모드 라이브가 가능합니다.
    </div>
  </details>
  </div>

  <div id="cat-3" class="sfaq-section">
    <div class="sfaq-section-title">🎙️ 라이브 방송진행</div>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 라이브콘솔이 무엇인가요?</summary>
    <div class="sfaq-a">
      라이브 중 관리자를 위한 라이브 운영 어드민이라고 생각하면 됩니다. <strong class="sfaq-hl">라이브콘솔에서는 시청자에게 노출되는 플레이어를 확인할 수 있고, 라이브 중 상품 운영, 이벤트 운영, 채팅 대응, 추후 라이브 종료까지 한 곳에서 가능합니다.</strong>
    <a href="https://docs.sauce.im/docs/liveconsole-layout" class="sfaq-link" target="_blank" rel="noopener noreferrer">라이브콘솔 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 라이브 중 지금 소개하는 상품을 표시할 수 있나요?</summary>
    <div class="sfaq-a">
      라이브콘솔 &gt; 상품 영역에서 노출을 원하는 상품의 Now표시에 체크합니다. 그 외 품절 표시, 노출 중단, 상품 연결 등도 자유롭게 할 수 있습니다.
    <img src="https://files.readme.io/6db14949574ea062dc8bb265529d49e17b806b2750797dd44721c32cff938c8e-NOW.png" alt="Now표시" class="sfaq-img">
    <a href="https://docs.sauce.im/docs/liveconsole-product" class="sfaq-link" target="_blank" rel="noopener noreferrer">라이브콘솔 - 상품 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 이벤트나 쿠폰은 라이브 중 등록할 수 있나요?</summary>
    <div class="sfaq-a">
      <strong class="sfaq-hl">아니요</strong>, 이벤트와 쿠폰은 라이브 전 미리 설정해야 하며, 라이브 중에는 라이브콘솔에서 이벤트 시작과 종료, 노출 제어만 가능합니다.
    <a href="https://docs.sauce.im/docs/liveconsole-events" class="sfaq-link" target="_blank" rel="noopener noreferrer">라이브콘솔 - 이벤트 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 라이브를 실수로 종료했어요. 다시 라이브를 진행할 수 있나요?</summary>
    <div class="sfaq-a">
      한번 종료된 라이브는 <strong class="sfaq-hl">동일한 편성표로 재시작 할 수 없습니다.</strong> 따라서, 종료 시에는 주의가 필요합니다.
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 소스 스튜디오는 무엇인가요?</summary>
    <div class="sfaq-a">
      모비두가 제작한 송출 전용 앱으로 1인 라이브에 적합합니다.
    <a href="https://docs.sauce.im/docs/live-stream-mobile" class="sfaq-link" target="_blank" rel="noopener noreferrer">모바일 가이드 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 라이브 중에 악성 댓글을 다는 시청자가 있으면 어떻게 하죠?</summary>
    <div class="sfaq-a">
      라이브 콘솔의 [채팅 관리] 탭에서 해당 사용자를 <strong class="sfaq-hl">'뮤트(차단)'</strong> 할 수 있습니다. 차단된 사용자는 본인 채팅만 보일 뿐 다른 시청자에게는 노출되지 않아 방송 분위기를 보호할 수 있습니다.
    <a href="https://docs.sauce.im/docs/liveconsole-chat" class="sfaq-link" target="_blank" rel="noopener noreferrer">뮤트하기 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 이번 라이브에서만 금칙어를 추가할 수 있는 방법이 있을까요?</summary>
    <div class="sfaq-a">
      <strong class="sfaq-hl">해당 라이브에만 금칙어를 추가</strong>할 수 있습니다. 별도로 등록한 금칙어는 다른 라이브에서는 적용되지 않습니다. 기본적으로 모비두에서는 약 3,000개의 공통 금칙어를 등록해두었습니다. 지정된 금칙어를 사용하는 경우, 채팅창에 ***표시로 해당 단어가 비공개 됩니다.
    <a href="https://docs.sauce.im/docs/liveconsole-chat#%EA%B8%88%EC%B9%99%EC%96%B4-%EA%B4%80%EB%A6%AC" class="sfaq-link" target="_blank" rel="noopener noreferrer">금칙어 관리 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 시청자에게 꼭 안내해야 하는 혜택에 대해서 어떻게 알릴까요?</summary>
    <div class="sfaq-a">
      라이브 콘솔의 [공지관리] 탭에서 공지를 등록할 수 있습니다. 공지는 고정 상태로 둘 수도 있고, 채팅으로 동시 보내기를 체크하면 채팅창으로도 안내됩니다.
    <a href="https://docs.sauce.im/docs/getting-started?isFramePreview=true#%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EA%B3%B5%EC%A7%80-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0" class="sfaq-link" target="_blank" rel="noopener noreferrer">라이브공지 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 타 채널에서 동시에 송출할 수 있나요?</summary>
    <div class="sfaq-a">
      소스라이브에서 라이브를 편성하고 송출 프로그램을 통해 진행하면서, 유튜브 채널에도 동시에 송출할 수 있습니다.
    <a href="https://docs.sauce.im/docs/live-stream-youtube" class="sfaq-link" target="_blank" rel="noopener noreferrer">다중송출-유튜브 ↗</a>
    </div>
  </details>
  </div>

  <div id="cat-4" class="sfaq-section">
    <div class="sfaq-section-title">🤖 AI 챗봇 사용</div>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: AI 챗봇 사용 시 사전 학습은 어떤 정보를 바탕으로 이뤄지나요?</summary>
    <div class="sfaq-a">
      AI챗봇의 기본 학습범위는 편성표의 <strong class="sfaq-hl">라이브 소개영역</strong>을 학습합니다. 만약, 재방송이라면 원본 방송의 쇼호스트 멘트와 채팅 내용을 추가적으로 학습합니다.
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 추가 학습에 대해 알고 싶어요. 추가 학습량에 제한이 있나요?</summary>
    <div class="sfaq-a">
      현재는 텍스트를 이용한 추가 학습만 가능하며, 라이브 편성 시 편성표에서 추가 학습 가능한 범위는 <strong class="sfaq-hl">1천 자씩 5회</strong>입니다.<br>다만, 라이브 채널이 생성되는 시점(라이브 시작 약 30분전)부터는 라이브콘솔이 활성화되어 라이브콘솔의 추가 학습 영역을 활용하여 제한 없이 추가 학습을 진행할 수 있습니다.
    <img src="https://files.readme.io/435ff30151def74dc049ad389aff931df913fb5360aeed9f834dfea92fb65c36-_AI_.png" alt="편성표에서 학습 내용 추가" class="sfaq-img">
    <img src="https://files.readme.io/bbd1efdb72e110b46d810940175f67bcf98ecdb41bda79b20425e7d9005d55d2-_.png" alt="라이브콘솔에서 학습 내용 추가" class="sfaq-img">
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 응답 정확도는 별도로 조절할 수 있나요?</summary>
    <div class="sfaq-a">
      <strong class="sfaq-hl">아니요</strong>, 모비두 내부에서 설정된 기준에 따라 점수가 매겨지는 형태이므로 별도의 설정은 불가능합니다.
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 어떤 답변이 전송되는 건가요?</summary>
    <div class="sfaq-a">
      내부 기준에 따라 답변은 0~3점으로 분류되며, <strong class="sfaq-hl">3점의 답변만 자동으로 전송</strong>됩니다. (0~2점은 전송되지 않습니다.) 답변의 분류는 평균 약 5초 내외 소요됩니다.
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 라이브 종료 후에는 챗봇 정보는 유지되나요?</summary>
    <div class="sfaq-a">
      <strong class="sfaq-hl">아니요</strong>, 라이브 종료 후 학습 내용은 <strong class="sfaq-hl">초기화</strong>됩니다. 따라서 신규로 편성 시 라이브 소개 영역과 라이브콘솔에서의 추가 학습이 필요합니다.
    </div>
  </details>
  </div>

  <div id="cat-5" class="sfaq-section">
    <div class="sfaq-section-title">🚨 송출 이상대응</div>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 송출 이상으로 라이브 진행을 못하게 되었습니다. 새로운 라이브의 편성을 쉽고 빠르게 할 수 있나요?</summary>
    <div class="sfaq-a">
      가능합니다. <strong class="sfaq-hl">편성표 복사</strong> 기능을 사용하면 라이브 일시, 라이브 타입 정보를 제외한 모든 정보는 기존 편성표와 동일하게 복사됩니다. 이 때, 송출 정보(라이브 ID, 라이브 URL, 스트림 URL, 스트림 키)는 신규로 생성되며, 승인 완료 이후 라이브를 진행할 수 있습니다.
    <img src="https://files.readme.io/174879cd30dc36e16695f15845c6b4a88dc24363d8ac4f89c717a1f73fea379c-image.png" alt="편성표 복사" class="sfaq-img">
    <a href="https://docs.sauce.im/docs/live-tips-schedule-copy" class="sfaq-link" target="_blank" rel="noopener noreferrer">편성표 복사 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 라이브 유입을 위한 마케팅을 진행 중이었는데 새롭게 라이브를 편성하게 됐어요. 고객들이 기존 URL로 들어올 수 있게 할 수 있나요?</summary>
    <div class="sfaq-a">
      <strong class="sfaq-hl">라이브 URL 변경</strong> 기능은 라이브 중 송출 문제로 새로운 편성표로 라이브를 진행하더라도 최초로 생성한 라이브 URL을 통해 시청자가 유입되고 시청할 수 있게 하는 기능입니다. 즉, 기존에 마케팅을 집행한 라이브의 URL 그대로 라이브를 진행하고 시청할 수 있습니다.
    <img src="https://files.readme.io/714ae341e7eae1a6b76f575024ebb5924b93d39a7f06e98788157cae2f6e1193-Group_1171275401.png" alt="편성표 복사와 URL 변경" class="sfaq-img">
    <a href="https://docs.sauce.im/docs/live-tips-urlchange" class="sfaq-link" target="_blank" rel="noopener noreferrer">라이브 URL 변경 ↗</a>
    </div>
  </details>
  </div>

  <div id="cat-6" class="sfaq-section">
    <div class="sfaq-section-title">📊 사후관리 및 데이터</div>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 방송이 끝난 후 VOD는 언제 생성되나요?</summary>
    <div class="sfaq-a">
      방송 종료 버튼 클릭 시 시스템에서 자동으로 VOD 변환을 시작합니다. 완료 후 [VOD 관리] 메뉴에서 불필요한 구간을 <strong class="sfaq-hl">편집(트리밍)</strong>하거나 하이라이트를 설정할 수 있습니다.
    <a href="https://docs.sauce.im/docs/vod-upload" class="sfaq-link" target="_blank" rel="noopener noreferrer">VOD 가이드 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 실시간으로 라이브 성과를 볼 수 있나요?</summary>
    <div class="sfaq-a">
      네, 라이브 콘솔의 <strong class="sfaq-hl">'실시간 분석 위젯'</strong>에 원하는 지표(예를 들어, 시청자 수, 좋아요, 상품 클릭)를 선택할 수 있고, 라이브 중 바로 확인 가능합니다. 상세 데이터는 [분석 &gt; 라이브] 메뉴에서 확인하세요.
    <img src="https://files.readme.io/5ab239736400e045e57f9180a3bf10719432b9182198354940ed2fbea68e8dd0-___4.png" alt="실시간 위젯 표시" class="sfaq-img">
    <a href="https://docs.sauce.im/docs/liveconsole-analytics-widget" class="sfaq-link" target="_blank" rel="noopener noreferrer">실시간 위젯 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 라이브 종료 후 자동으로 VOD가 생성되나요?</summary>
    <div class="sfaq-a">
      네. 라이브 종료 후 VOD 목록에 자동 등록됩니다. 이후 업로드, 편집, 재라이브(VOD → Live) 설정이 가능합니다.
    <a href="https://docs.sauce.im/docs/vod-relive" class="sfaq-link" target="_blank" rel="noopener noreferrer">VOD 관리 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 지난 라이브를 다시 라이브로 활용할 수 있나요?</summary>
    <div class="sfaq-a">
      네. 가능합니다. VOD를 라이브로 전환(Relive)해 재송출할 수 있습니다. 한번에 <strong class="sfaq-hl">10개까지</strong> ReLive를 설정할 수 있습니다. 또한, 라이브 편성 시점에 미리 재방송으로 전환되도록 사전 설정도 가능합니다.
    <a href="https://docs.sauce.im/docs/vod-relive" class="sfaq-link" target="_blank" rel="noopener noreferrer">ReLive ↗</a>
    <a href="https://docs.sauce.im/docs/getting-started?isFramePreview=true#relive-%EC%82%AC%EC%A0%84-%ED%8E%B8%EC%84%B1" class="sfaq-link" target="_blank" rel="noopener noreferrer">ReLive 사전 편성 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 라이브 성과는 어디서 확인하나요?</summary>
    <div class="sfaq-a">
      라이브 분석은 분석 &gt; 라이브 &gt; 라이브 타이틀 클릭, VOD 분석은 분석 &gt; VOD &gt; VOD 타이틀 클릭으로 확인합니다. 메인화면인 대시보드에서는 전체 라이브 운영 현황을 확인할 수 있습니다.
    <a href="https://docs.sauce.im/docs/live-analysis-intro" class="sfaq-link" target="_blank" rel="noopener noreferrer">분석하기 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 채팅 데이터를 다운 받을 수 있나요?</summary>
    <div class="sfaq-a">
      분석 &gt; 라이브 또는 분석 &gt; VOD에서 타이틀을 눌러 상세 내용으로 진입합니다. 카테고리 항목의 채팅 수 탭 내 데이터 다운로드 클릭 시 데이터를 확인할 수 있습니다. 회원/비회원 선택이 가능하며, 엑셀 파일로 다운로드 됩니다.
    </div>
  </details>
  </div>

  <div id="cat-7" class="sfaq-section">
    <div class="sfaq-section-title">💻 개발연동 및 기타</div>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: API를 활용하여 개발 연동 후 사용할 수 있는 기능에는 어떤 것이 있나요?</summary>
    <div class="sfaq-a">
      회원 연동, 라이브 알림 기능, 구매 인증 기능, 쿠폰 연동 기능, 상품 연동 등이 있습니다.
    <a href="https://docs.sauce.im/reference/api-%EC%9D%B8%EC%A6%9D" class="sfaq-link" target="_blank" rel="noopener noreferrer">API 가이드 ↗</a>
    </div>
  </details>
  <details class="sfaq-item">
    <summary class="sfaq-q">Q: 자사몰에 소스라이브 연동 과정을 알고 싶어요</summary>
    <div class="sfaq-a">
      자사몰 연동 퀵 가이드를 통해 소스라이브를 더 쉽고 빠르게 시작해볼 수 있습니다. 아래 링크에서 각 버튼을 클릭하면 상세 가이드를 확인하실 수 있습니다.
    <a href="https://docs.sauce.im/docs/mall-integration" class="sfaq-link" target="_blank" rel="noopener noreferrer">자사몰 연동 ↗</a>
    </div>
  </details>
  </div>

</div>
`}</HTMLBlock>

<br />

<HTMLBlock>{`
<!--
  [문의 블록 - 다크모드 대응 수정본]
  변경 요약
  1) @import 제거 (폰트는 프로젝트 Custom CSS에서 1회만 로드 권장)
  2) 모든 선택자를 .support-wrapper 하위로 스코프 + sup- 프리픽스로 클래스명 충돌 제거
     (기존 .tip-grid/.tip-item/.tip-text/.tip-icon 는 퀵가이드 블록과 이름이 겹쳤음)
  3) 텍스트 색상 하드코딩(#1e293b, #64748b) 제거 → color: inherit + opacity
     ReadMe 테마 텍스트 색을 그대로 따라가므로 라이트/다크 모두 안전
  4) 카드 배경/보더를 반투명 회색으로 → 다크모드에서도 자연스럽게 보임
  5) 전역 * / body 선택자 사용 안 함 (페이지 전체 오염 방지)
-->
<style>
  .support-wrapper {
    --sup-orange: #FF5F00;
    --sup-surface: rgba(148, 163, 184, 0.07);
    --sup-border: rgba(148, 163, 184, 0.32);

    max-width: 1200px;
    margin: 0 auto;
    padding-bottom: 60px;
    font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    color: inherit;
  }
  .support-wrapper * { box-sizing: border-box; }

  .support-wrapper .sup-header-container {
    text-align: center;
    margin: 60px 0 30px 0;
  }

  /* 메인 타이틀 */
  .support-wrapper .sup-header {
    display: block;
    font-size: 1.35rem;
    font-weight: 800;
    color: inherit;
    margin-bottom: 8px;
  }

  /* 부연 설명 문구 */
  .support-wrapper .sup-subtext {
    display: block;
    font-size: 0.95rem;
    font-weight: 400;
    line-height: 1.5;
    color: inherit;
    opacity: 0.65;
  }

  .support-wrapper .sup-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
    margin-top: 20px;
  }

  .support-wrapper .sup-card {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 12px;
    padding: 32px 24px;
    background: var(--sup-surface);
    border: 1px solid var(--sup-border);
    border-radius: 12px;
    text-decoration: none !important;
    color: inherit !important;
    transition: transform 0.2s ease-in-out,
                border-color 0.2s ease-in-out,
                box-shadow 0.2s ease-in-out;
  }
  .support-wrapper .sup-card:hover {
    transform: translateY(-3px);
    border-color: var(--sup-orange);
    box-shadow: 0 8px 16px rgba(255, 95, 0, 0.14);
  }

  .support-wrapper .sup-icon {
    width: 48px;
    height: 48px;
    font-size: 24px;
    line-height: 1;
    background: rgba(255, 95, 0, 0.12);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .support-wrapper .sup-text {
    font-size: 1rem;
    font-weight: 700;
    color: inherit;
  }

  @media (max-width: 600px) {
    .support-wrapper .sup-grid { grid-template-columns: 1fr; }
  }
</style>

<div class="support-wrapper">
  <div class="sup-header-container">
    <b class="sup-header">도움이 필요하신가요?</b>
    <span class="sup-subtext">

      궁금하신 내용은 모비두 담당자에게 문의해 주세요.
    </span>
  </div>
  <div class="sup-grid">
    <a href="mailto:csm_sol@mobidoo.co.kr" class="sup-card">
      <div class="sup-icon">✉️</div>
      <span class="sup-text">메일로 문의</span>
    </a>
    <a href="https://pf.kakao.com/_CKxeSG" target="_blank" rel="noopener" class="sup-card">
      <div class="sup-icon">💬</div>
      <span class="sup-text">카카오톡 채널로 문의</span>
    </a>
  </div>
</div>
`}</HTMLBlock>
