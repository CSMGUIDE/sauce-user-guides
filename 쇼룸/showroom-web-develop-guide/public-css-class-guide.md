---
title: 공개 CSS 클래스명 가이드
deprecated: false
hidden: true
link:
  url: https://docs.sauce.im/docs/public-css-class-guide
metadata:
  robots: index
---
## 1. 목적

쇼룸은 외부 고객사가 UI를 테마 설정에서 하기 어려운 부분을 커스터마이징할 수 있도록 **공개 클래스명**을 제공합니다.

고객사는 이 문서에 명시된 클래스에 한해 **안정적으로 스타일 오버라이드**할 수 있습니다.

## 2. 적용 원칙

### 2.1 스코프는 “기능별 루트 기준”으로 제한

전역(`.some-class {}`) 오버라이드는 충돌 위험이 있으므로 **각 기능(모듈)의 루트 클래스 아래로만** 오버라이드하는 것을 권장합니다.

예:

```css
/* ✅ 헤더 기능 커스텀 */
.sauce-showroom-header.sauce-showroom-search-text-input {}

/* ✅ 최근 라이브 기능 커스텀 */
.sauce-showroom-recent-live.sauce-showroom-recent-live-title {}

/* ❌ 비권장: 전역 오버라이드 */
.sauce-showroom-search-text-input {}

```

### 2.2 `{index}` 클래스 규칙

`{index}`는 **렌더된 순서 기반 인덱스(0부터 시작)** 입니다.

* `...-card-0` = 첫 번째 카드
* `...-slide-2` = 세 번째 슬라이드

주의: `{index}`는 “특정 콘텐츠를 지칭”하는 용도로는 비권장입니다(정렬/데이터가 바뀌면 0번째 대상이 바뀔 수 있음).

**n번째만 다른 스타일** 같은 목적에만 제한적으로 사용하세요.

***

## 3. 예제

### 3.1 색상 변경

```css
.sauce-showroom-recent-live.sauce-showroom-recent-live-title {
  color: #111;
}
```

### 3.2 여백/간격 변경

```css
.sauce-showroom-scheduled-live {
  padding: 16px;
}
```

### 3.3 폰트 크기 변경

```css
.sauce-showroom-vod-curation.sauce-showroom-vod-curation-title {
  font-size: 18px;
}
```

### 3.4 폰트 굵기 변경

```css
.sauce-showroom-clip-curation.sauce-showroom-clip-curation-title {
  font-weight: 700;
}
```

### 3.5 요소 숨기기

```css
.sauce-showroom-clip-curation.sauce-showroom-clip-curation-title {
  display: none;
}
```

***

## 4. 공개 클래스명

### 4.1 레이아웃

| 클래스명                    | 설명/용도           | 커스텀 예          |
| ----------------------- | --------------- | -------------- |
| `sauce-showroom-page`   | 페이지(전체) 루트 컨테이너 | 전체 폰트/배경/기본 간격 |
| `sauce-showroom-module` | 모듈(섹션) 단위 컨테이너  | 모듈 간 간격/구분선    |

예:

```css
/* 페이지 폰트 사이즈 변경 */
.sauce-showroom-page { 
  font-size: 14px; 
}
/* 모듈 하단 마진 */
.sauce-showroom-module { 
  margin-bottom: 24px; 
}
```

***

### 4.2 헤더 영역

| 클래스명                                                         | 설명/용도          | 커스텀 예       |
| ------------------------------------------------------------ | -------------- | ----------- |
| `sauce-showroom-header`                                      | 헤더 루트          | 헤더 높이/배경/여백 |
| `sauce-showroom-partner-logo`                                | 파트너 로고 영역      | 크기/정렬       |
| `sauce-showroom-search-icon`                                 | 검색 아이콘         | 색/크기        |
| `sauce-showroom-search-close-icon`                           | 검색 닫기 아이콘      | 색/크기        |
| `sauce-showroom-search-text-input`                           | 검색 입력창         | 폰트/테두리/패딩   |
| `sauce-showroom-search-content-no-data`                      | 검색 결과 없음 영역    | 색/여백/문구 스타일 |
| `sauce-showroom-search-content-recent-keyword-area`          | 최근 검색어 영역      | 레이아웃/간격     |
| `sauce-showroom-search-content-recent-keyword-delete-button` | 최근 검색어 삭제 버튼   | 숨김/색        |
| `sauce-showroom-search-content-recent-keyword-{index}`       | 최근 검색어 n번째     | n번째만 강조     |
| `sauce-showroom-search-content-recent-keyword-no-data`       | 최근 검색어 없음      | 색/여백        |
| `sauce-showroom-search-content-live`                         | 검색: 라이브 섹션     | 섹션 간격       |
| `sauce-showroom-search-content-live-title`                   | 검색: 라이브 타이틀    | 폰트/굵기       |
| `sauce-showroom-search-content-live-card-{index}`            | 검색: 라이브 카드 n번째 | n번째만 테두리    |
| `sauce-showroom-search-content-clip`                         | 검색: 클립 섹션      | 섹션 간격       |
| `sauce-showroom-search-content-clip-title`                   | 검색: 클립 타이틀     | 폰트          |
| `sauce-showroom-search-content-clip-card-{index}`            | 검색: 클립 카드 n번째  | n번째만 숨김     |
| `sauce-showroom-search-content-vod`                          | 검색: VOD 섹션     | 섹션 간격       |
| `sauce-showroom-search-content-vod-title`                    | 검색: VOD 타이틀    | 폰트          |
| `sauce-showroom-search-content-vod-card-{index}`             | 검색: VOD 카드 n번째 | n번째만 스타일    |

예:

```css
/* 입력창 라운드/패딩 */
.sauce-showroom-header.sauce-showroom-search-text-input {
  padding:10px12px;
  border-radius:10px;
}

/* 최근 검색어 0번째만 강조 */
.sauce-showroom-header.sauce-showroom-search-content-recent-keyword-0 {
  font-weight:700;
}

```

***

### 4.3 배너 영역

| 클래스명                                  | 설명/용도      | 커스텀 예     |
| ------------------------------------- | ---------- | --------- |
| `sauce-showroom-banner-image-type`    | 이미지형 배너 영역 | 비율/여백     |
| `sauce-showroom-banner-strip-type`    | 스트립형 배너 영역 | 높이/간격     |
| `sauce-showroom-banner-slide-{index}` | n번째 슬라이드   | n번째만 오버레이 |
| `sauce-showroom-banner-play-button`   | 재생 버튼      | 숨김/크기     |
| `sauce-showroom-banner-pause-button`  | 일시정지 버튼    | 숨김/크기     |
| `sauce-showroom-banner-order`         | 현재 순서 표시   | 폰트        |
| `sauce-showroom-banner-total-count`   | 전체 개수 표시   | 폰트        |

예:

```css
/* 재생/정지 버튼 숨김 */
.sauce-showroom-banner-play-button,
.sauce-showroom-banner-pause-button {
  display: none;
}
```

***

### 4.4 모두보기 모달

| 클래스명                                         | 설명/용도  | 커스텀 예   |
| -------------------------------------------- | ------ | ------- |
| `sauce-showroom-all-view-modal-title`        | 모달 타이틀 | 폰트/굵기   |
| `sauce-showroom-all-view-modal-description`  | 설명     | 색/크기    |
| `sauce-showroom-all-view-modal-close-button` | 닫기 버튼  | 숨김/크기   |
| `sauce-showroom-all-view-modal-total-count`  | 총 개수   | 폰트      |
| `sauce-showroom-all-view-modal-card-{index}` | 카드 n번째 | n번째만 강조 |
| `sauce-showroom-all-view-modal-no-data`      | 데이터 없음 | 여백/정렬   |

예:

```css
.sauce-showroom-all-view-modal-title {
  font-weight:700; 
}
```

***

### 4.5 최근 라이브

| 클래스명                                         | 설명/용도   | 커스텀 예    |
| -------------------------------------------- | ------- | -------- |
| `sauce-showroom-recent-live`                 | 섹션 루트   | 섹션 여백    |
| `sauce-showroom-recent-live-title`           | 섹션 타이틀  | 폰트       |
| `sauce-showroom-recent-live-all-view-button` | 전체보기 버튼 | 숨김/색     |
| `sauce-showroom-recent-live-card-{index}`    | 카드 n번째  | n번째만 테두리 |

***

### 4.6 예정된 라이브

| 클래스명                                             | 설명/용도   | 커스텀 예   |
| ------------------------------------------------ | ------- | ------- |
| `sauce-showroom-scheduled-live`                  | 섹션 루트   | 여백      |
| `sauce-showroom-scheduled-live-title`            | 섹션 타이틀  | 폰트      |
| `sauce-showroom-scheduled-live-all-view-button`  | 전체보기 버튼 | 숨김      |
| `sauce-showroom-scheduled-live-card-{index}`     | 카드 n번째  | n번째만 강조 |
| `sauce-showroom-scheduled-live-current-page`     | 현재 페이지  | 폰트      |
| `sauce-showroom-scheduled-live-total-page`       | 전체 페이지  | 폰트      |
| `sauce-showroom-scheduled-live-next-page-button` | 다음 버튼   | 크기/숨김   |
| `sauce-showroom-scheduled-live-prev-page-button` | 이전 버튼   | 크기/숨김   |

예:

```css
/* 페이지네이션 버튼 숨기기 */
.sauce-showroom-scheduled-live-prev-page-button,
.sauce-showroom-scheduled-live-next-page-button {
  display: none;
}
```

***

### 4.7 라이브 캘린더

| 클래스명                                            | 설명/용도  | 커스텀 예    |
| ----------------------------------------------- | ------ | -------- |
| `sauce-showroom-live-calendar`                  | 섹션 루트  | 여백       |
| `sauce-showroom-live-calendar-title`            | 섹션 타이틀 | 폰트       |
| `sauce-showroom-live-calendar-date-{index}`     | 날짜 n번째 | 주말만 강조 등 |
| `sauce-showroom-live-calendar-card-{index}`     | 카드 n번째 | n번째만 강조  |
| `sauce-showroom-live-calendar-no-data`          | 데이터 없음 | 정렬/여백    |
| `sauce-showroom-live-calendar-prev-view-button` | 이전 보기  | 크기/숨김    |
| `sauce-showroom-live-calendar-next-view-button` | 다음 보기  | 크기/숨김    |

***

### 4.8 VOD 큐레이션

| 클래스명                                       | 설명/용도  | 커스텀 예   |
| ------------------------------------------ | ------ | ------- |
| `sauce-showroom-vod-curation`              | 섹션 루트  | 여백      |
| `sauce-showroom-vod-curation-title`        | 섹션 타이틀 | 폰트      |
| `sauce-showroom-vod-curation-card-{index}` | 카드 n번째 | n번째만 강조 |

***

### 4.9 CLIP 큐레이션

| 클래스명                                        | 설명/용도  | 커스텀 예   |
| ------------------------------------------- | ------ | ------- |
| `sauce-showroom-clip-curation`              | 섹션 루트  | 여백      |
| `sauce-showroom-clip-curation-title`        | 섹션 타이틀 | 폰트      |
| `sauce-showroom-clip-curation-card-{index}` | 카드 n번째 | n번째만 강조 |

***

### 4.10 LIVE/VOD 카드

| 클래스명                                                | 설명/용도       | 커스텀 예  |
| --------------------------------------------------- | ----------- | ------ |
| `sauce-showroom-broadcast-card-thumbnail-area`      | 썸네일 영역 컨테이너 | 비율/라운드 |
| `sauce-showroom-broadcast-card-thumbnail`           | 썸네일 이미지     | 라운드/필터 |
| `sauce-showroom-broadcast-card-video`               | 비디오 영역      | 숨김/비율  |
| `sauce-showroom-broadcast-card-date`                | 날짜 텍스트      | 폰트/색   |
| `sauce-showroom-broadcast-card-name`                | 제목/이름       | 폰트/줄바꿈 |
| `sauce-showroom-broadcast-card-shop-info`           | 샵 정보        | 폰트/색   |
| `sauce-showroom-broadcast-card-pv-badge`            | PV 뱃지       | 숨김/색   |
| `sauce-showroom-broadcast-card-type-badge`          | 타입 뱃지       | 숨김/색   |
| `sauce-showroom-broadcast-card-purchase-auth-badge` | 구매인증 뱃지     | 숨김/색   |
| `sauce-showroom-broadcast-card-play-icon`           | 재생 아이콘      | 크기/숨김  |
| `sauce-showroom-broadcast-card-notification-button` | 알림 버튼       | 숨김/색   |

예:

```css
/* 썸네일 라운드 */
.sauce-showroom-broadcast-card-thumbnail {
  border-radius:12px;
}

/* 뱃지 숨김 */
.sauce-showroom-broadcast-card-pv-badge,
.sauce-showroom-broadcast-card-type-badge,
.sauce-showroom-broadcast-card-purchase-auth-badge {
  display: none;
}
```

***

### 4.11 CLIP 카드

| 클래스명                                      | 설명/용도   | 커스텀 예  |
| ----------------------------------------- | ------- | ------ |
| `sauce-showroom-clip-card-thumbnail-area` | 썸네일 영역  | 비율/라운드 |
| `sauce-showroom-clip-card-thumbnail`      | 썸네일     | 라운드    |
| `sauce-showroom-clip-card-video`          | 비디오     | 숨김     |
| `sauce-showroom-clip-card-name`           | 클립 제목   | 폰트     |
| `sauce-showroom-clip-card-shop-info`      | 채널/샵 정보 | 폰트/색   |
| `sauce-showroom-clip-card-pv-badge`       | PV 뱃지   | 숨김     |
| `sauce-showroom-clip-card-type-badge`     | 타입 뱃지   | 숨김     |
| `sauce-showroom-clip-card-play-icon`      | 재생 아이콘  | 크기/숨김  |
| `sauce-showroom-clip-card-tag-list`       | 태그 리스트  | 간격/숨김  |

***

### 4.12 상품

| 클래스명                               | 설명/용도    | 커스텀 예   |
| ---------------------------------- | -------- | ------- |
| `sauce-showroom-product`           | 상품 영역 루트 | 레이아웃/간격 |
| `sauce-showroom-product-thumbnail` | 상품 썸네일   | 라운드/크기  |
| `sauce-showroom-product-name`      | 상품명      | 폰트      |
| `sauce-showroom-product-price`     | 가격       | 폰트/색    |

예:

```css
.sauce-showroom-product.sauce-showroom-product-price {
  font-weight:700;
  font-size:16px;
}
```

***

## 5. 주의사항

* 문서에 없는 클래스 또는 DOM 구조에 의존한 선택자(`.a > .b > .c`)는 업데이트 시 깨질 수 있습니다.
* `{index}`는 순서 기반이므로, 특정 아이템 “고정 지칭” 용도로 사용하지 마세요.
* 전역 리셋/과도한 `!important` 사용은 예기치 않은 UI 깨짐을 유발할 수 있습니다.
