---
title: 쿠폰
excerpt: 라이브콘솔에서 쿠폰을 추가·수정하고 운영하며, 플레이어에서의 쿠폰 노출과 실시간 통계를 확인하는 방법을 안내합니다.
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
      slug: 리워드-제공-이벤트
      title: 리워드 제공 이벤트
---
<Callout icon="📘" theme="info">
  [라이브 편성하기 > 쿠폰](https://docs.sauce.im/docs/live-scheduling-event#%EC%BF%A0%ED%8F%B0) 항목에서 라이브를 편성하며 쿠폰을 설정할 수 있습니다.
</Callout>

- 라이브 시작 전에는 라이브콘솔에서 쿠폰을 등록하거나 수정할 수 있습니다.
- 라이브 중에는  **노출 여부** 과 **발급 마감** 기능을 통해 실시간 운영이 가능합니다.
- 라이브 후에는 쿠폰을 추가하거나 수정할 수 없습니다.

<br />

# 쿠폰 목록

## 쿠폰 추가와 수정

**라이브콘솔** > **사이드바** > **쿠폰 아이콘**을 클릭하면, 쿠폰 모달이 노출됩니다.

라이브 시작 전에만 쿠폰의 추가와 수정이 가능합니다.


<Image src="https://files.readme.io/a2b421f8c90ec4cd00d41227f24e220cf6d383344a3f88869b5381533bc75500---crop.png" align="center" />


- **추가**를 클릭하면, 쿠폰 등록 모달이 노출됩니다. 입력 항목은 [라이브 편성 화면의 쿠폰](https://docs.sauce.im/docs/scheduling-operations#%EC%BF%A0%ED%8F%B0-%EC%84%A4%EC%A0%95)과 동일합니다.
- 수정은 기존 등록된 쿠폰을 클릭하면 등록된 정보가 표시되고, 내용 수정 후 **저장**을 클릭합니다.

<br />


<Image src="https://files.readme.io/627253d12ae3fa9a36e0b83d0e1d8ef2fe00530184f7e2f12d22848f5026b7a4-__.png" align="center" />


<br />

## 쿠폰 운영

라이브 진행 중 **라이브콘솔 > 사이드바 > 쿠폰**에서 쿠폰 상태를 관리와 운영을 할 수 있습니다.

- **노출 여부** : **ON** 설정 시, 플레이어에 쿠폰이 표시됩니다.
- **발급 마감** : 쿠폰 소진 등으로 더 이상 다운로드할 수 없도록 수동으로 설정합니다.


<Image src="https://files.readme.io/25bdbd3afa6485a8d525f549f5b2c108f485dbb934f42ceff37cce86a456e0d3-_.png" align="center" />



<Image src="https://files.readme.io/d0e2607c63a8351797c2b5c362a1dfb01bc76f9865eb9885a13f34d62cef7178-_2.png" align="center" />


<br />

<br />

# 플레이어에서 쿠폰 확인

어드민 또는 라이브콘솔에서 등록한 쿠폰은 플레이어에 다음과 같이 표시됩니다.

- **플레이어 우측 상단 노출 여부**를 노출로 선택한 경우, 우측 상단에 쿠폰 이미지가 노출됩니다.
  - 쿠폰이 여러 개인 경우, 쿠폰 전환 효과가 적용됩니다.

- 여러 개의 쿠폰인 경우, 쿠폰 아이콘에 숫자가 함께 표시됩니다.

- 쿠폰 이미지 또는 쿠폰 아이콘 클릭 시 쿠폰탭을 확인할 수 있습니다.

- 쿠폰 상태에 따라 아래와 같이 구분됩니다.

  | 쿠폰 상태   | 상세 설명                                    |
  | :------ | :--------------------------------------- |
  | 다운로드 가능 | 시청자가 쿠폰을 다운로드 받을 수 있는 상태                 |
  | 다운로드 완료 | 이미 시청자가 쿠폰을 다운로드 완료한 상태                  |
  | 마감      | 담당자가 수동으로 발급 마감을 선택해, 쿠폰을 다운로드 할 수 없는 상태 |



- 설정한 **클릭 이벤트**에 따라 새창 또는 기존창에서 URL로 이동하거나, 별도의 설정에 의한 동작을 실행합니다.


<Image src="https://files.readme.io/620912ba0835741e9254c0b820d2df3321c4956d925371adab2ae497201f1368-__.png" align="center" />


<br />

<br />

# 데이터 분석

## 실시간 통계

**사이드바** > **실시간 통계**를 클릭합니다.

**쿠폰 클릭수**를 확인할 수 있습니다.


<Image src="https://files.readme.io/0330d08c7183888e854f83778ef8883ed6fa3201008a6cc2f546dd7871d26dc2-___.png" align="center" />


<br />
