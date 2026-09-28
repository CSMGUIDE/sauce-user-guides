---
title: 모아보기 화면 구성
excerpt: 모아보기 화면의 헤더, 상단 배너, 최신 라이브, 라이브 캘린더, 큐레이션 등 각 영역의 구성 요소를 안내합니다.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
# 모아보기 화면 구성

모아보기 화면 구성은 아래와 같습니다.

![](https://files.readme.io/adf99bd86106b65c00dccff9a0fc67d093620e6a7970838194afcba942671679-image.png)

## 1. 헤더 영역 - 로고 및 검색

* **로고** : 파트너사 로고를 적용합니다.

> 📘
>
> 로고는 .ai 또는 .svg 형식입니다.

* **검색** : 방송명, 브랜드명, 상품명을 검색할 수 있으며, 사용자가 최근 검색한 목록도 확인 가능합니다.

## 2. 상단 배너 영역

어드민에서 등록한 배너를 최대 10개까지 노출할 수 있습니다. 배너 상태가 노출 기간 내 ‘**사용**’으로 설정된 경우에만 표시됩니다.

> 📘 Tip
>
> 상단 배너의 설정은 [상단 배너 설정하기](https://docs.sauce.im/docs/%EC%83%81%EB%8B%A8-%EB%B0%B0%EB%84%88-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0-%EB%AA%A8%EC%95%84%EB%B3%B4%EA%B8%B0-%ED%8E%98%EC%9D%B4%EC%A7%80)를 참고하세요.

## 3. 최신 라이브 영역

진행 중이거나 종료된 라이브 콘텐츠를 노출합니다. 최근 라이브 10개까지 표시되며, **더보기** 버튼을 통해 추가 확인이 가능합니다.

### 타이틀 설정

최신 라이브 영역의 타이틀은 스크립트 삽입으로 변경이 가능합니다. 

> 📘 Tip
>
> 타이틀 설정은 [타이틀 설정 스크립트](https://docs.sauce.im/docs/%EB%AA%A8%EC%95%84%EB%B3%B4%EA%B8%B0-%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0#%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EB%8B%A4%EC%8B%9C%EB%B3%B4%EA%B8%B0-%EB%AA%A8%EB%93%88%ED%99%94) 에서 확인할 수 있습니다.

### 플레이어 노출 예시

![](https://files.readme.io/abb64e10caeda26cb7148cff54fb421b152e7ea8abd740fdb7d5133108add8e0-image.png)

① **재생 시간** : **LIVE** > **VOD** > **모아보기** 설정에서 **뱃지**를 미사용 설정 시 콘텐츠 재생 시간이 표시됩니다.

② **상품 가격 설정** : 모아보기 컨피그 설정에서 상품 가격을 미사용 설정하면 상품의 가격이 노출되지 않습니다.

③ **날짜** : **LIVE** > **VOD**에 콘텐츠가 등록된 날짜가 표시됩니다.

④ **뱃지** : **LIVE** >**VOD** > **모아보기** 설정에서 **뱃지**를 사용 설정 시 표시됩니다.

⑤ **버튼** : **LIVE** > **VOD** > **모아보기** 설정에서 **버튼**을 사용 설정 시 표시됩니다.

> 📘
>
> 뱃지와 버튼 설정은 [LIVE > VOD > 모아보기 공개 설정](https://docs.sauce.im/docs/vod-list#%EB%AA%A8%EC%95%84%EB%B3%B4%EA%B8%B0-%EA%B3%B5%EA%B0%9C-%EC%84%A4%EC%A0%95)을 참고해주세요.

> 📘 Tip. 버튼 설정 시 참고
>
> 파트너사 앱 내 모아보기 연동 또는 웹에서 iframe 연동을 사용하는 경우, 아래 문서를 참고하여 커스텀 버튼 클릭 시 브릿지 정보를 추가하세요. 
>
> * [Webview 연동방법](https://docs.sauce.im/docs/%EB%AA%A8%EC%95%84%EB%B3%B4%EA%B8%B0-%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0#%EC%97%B0%EB%8F%99%EB%B0%A9%EB%B2%95-webview)에서 '방송 커스텀 버튼 클릭시 호출 브릿지 정보 추가'
> * [웹 전용 브릿지 설정(기본형)](https://docs.sauce.im/docs/%EB%AA%A8%EC%95%84%EB%B3%B4%EA%B8%B0-%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0#%EC%9B%B9-%EC%A0%84%EC%9A%A9-%EB%B8%8C%EB%A6%BF%EC%A7%80-%EC%84%A4%EC%A0%95%EA%B8%B0%EB%B3%B8%ED%98%95) 에서 '방송 커스텀 버튼 클릭 시의 함수 주석 추가 부분'

### 모바일 레이아웃

모바일에서 최신 라이브는 **좌우 슬라이드형**(기본)과 **세로 2단형**(스크립트 적용) 중 선택할 수 있습니다.

> 📘 Tip
>
> 세로 2단 화면 설정은 [최신라이브 영역 모듈화](https://docs.sauce.im/docs/%EB%AA%A8%EC%95%84%EB%B3%B4%EA%B8%B0-%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0#%EC%B5%9C%EC%8B%A0-%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EC%98%81%EC%97%AD-%EB%AA%A8%EB%93%88%ED%99%94-%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EB%8B%A4%EC%8B%9C%EB%B3%B4%EA%B8%B0) 내 '`dispalyType`' 항목에서 확인할 수 있습니다.

![](https://files.readme.io/01fd566eacccc36734ff967469d0fe823492ef33eadeb51dbecb5a940357512c-image.png)

<br />

## 4. 라이브 캘린더

일자별로 진행 예정 또는 진행된 라이브를 노출합니다.

<Image align="center" src="https://files.readme.io/da7f84f-_.png" />

## 5. 라이브 미리보기

라이브 예정 일시가 가까운 편성표부터 차례대로 노출됩니다.

### 상세 설정

* 라이브 미리보기는 **이미지형, 피드형, 리스트형**의 세 가지 형태 중 선택할 수 있으며, 파트너사 환경에 맞게 스크립트 입력으로 직접 설정합니다.
  > 📘 Tip
  >
  > 라이브 미리보기는 [Schedule type 항목의 스크립트 추가](https://docs.sauce.im/docs/%EB%AA%A8%EC%95%84%EB%B3%B4%EA%B8%B0-%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0#%EA%B2%8C%EC%8A%A4%ED%8A%B8%EB%B9%84%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EC%82%AC%EC%9A%A9%EC%9E%90%EB%A1%9C-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)로 구현 가능합니다.
* **라이브 알림 기능** 을 사용하면, 라이브 예정 전알림 아이콘이 노출되어\
  시청자가 알림 신청을 할 수 있습니다.
  > 📘 Tip
  >
  > 라이브 알림 설정은 회원 연동 파트너사에 한해  [알림 설치 스크립트 추가](https://docs.sauce.im/docs/%EB%AA%A8%EC%95%84%EB%B3%B4%EA%B8%B0-%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0#%EC%97%B0%EB%8F%99%EB%B0%A9%EB%B2%95-webview) 설정으로 구현 가능합니다.

<Image align="center" src="https://files.readme.io/0f5eaa0-___.png" />

### 이미지형

편성표 대표 이미지만 표시됩니다.

<Image align="center" src="https://files.readme.io/6877d55-___.png" />

### 피드형

편성표 대표 이미지, 라이브 예정 시간, 라이브명, 상점이미지, 상점명이 표시됩니다.

<Image align="center" src="https://files.readme.io/20d2a6e-___.png" />

### 리스트형

편성표 대표 이미지, 라이브 예정 시간, 라이브명, 상점 이미지, 상점명이 목록 형태로 표시됩니다.

<Image align="center" src="https://files.readme.io/c3833cb-___.png" />

## 6. 큐레이션 카테고리

원하는 큐레이션 아이콘 클릭 시 해당 큐레이션 영역으로 이동합니다. 큐레이션 카테고리의 개수에는 제한이 없습니다.

## 7. 큐레이션

큐레이션에 설정된 라이브 또는 VOD 콘텐츠가 노출되며, 해당 영상은 자동으로 재생됩니다.

> 📘 Tip
>
> 큐레이션의 설정은 어드민에서 가능합니다. [큐레이션 설정하기](https://docs.sauce.im/docs/%ED%81%90%EB%A0%88%EC%9D%B4%EC%85%98-%EC%84%A4%EC%A0%95)