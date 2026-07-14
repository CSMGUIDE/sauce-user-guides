---
title: VOD 큐레이션
excerpt: 쇼룸에 노출할 VOD 큐레이션을 등록하고 콘텐츠를 추가·관리하는 방법을 안내합니다.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
> 📘 소스라이브 서비스를 이용하는 파트너사에게만 제공되는 메뉴입니다.

VOD 콘텐츠를 그룹화하여 쇼룸에서 큐레이션 형태로 구성하고 관리할 수 있습니다.

**쇼룸** > **VOD 큐레이션**에서 VOD 큐레이션을 등록한 뒤, 하위에 개별 VOD를 불러와 추가, 설정해 운영합니다.

<Image align="center" src="https://files.readme.io/eeb34734f483e9a2bd187539cb444c15ad124cf9b7e691d0e0399599b68e1560-vod__flow.png" />

<Callout icon="📘" theme="info">
  **API 연동**이나 **모듈**을 활용해 큐레이션과 콘텐츠를 관리하는 경우, **큐레이션 ID**를 기준으로 각 설정을 다르게 적용할 수 있습니다.

  **쇼룸 설정** >**테마 설정**을 통해 관리하는 경우, 큐레이션에 동일한 설정이 적용됩니다.
</Callout>

***

# VOD 큐레이션

VOD 큐레이션을 활용하면 여러 개의 VOD 콘텐츠를 묶어 시청자에게 보여줄 수 있습니다.

## 큐레이션 등록

**STEP 1.** **쇼룸** > **VOD 큐레이션**으로 이동합니다.

**STEP 2.** **VOD 큐레이션 등록** 버튼을 클릭합니다.

**STEP 3.**  **큐레이션명**, **큐레이션 소개**를 입력합니다.

**STEP 4.** **등록** 버튼을 클릭합니다.

* **VOD 큐레이션**은 최대 20개까지 추가 가능합니다.
* 생성된 **VOD 큐레이션**은 상세 페이지에서 개별 **VOD 콘텐츠** 추가와 노출 방식, 필터 설정 등 상세 설정이 가능합니다.

![](https://files.readme.io/24e9ecd2b6088cc0e2f9d3bc77181c7da076c7cc0a84452fef7d21d59e203ff9-image.png)

<br />

<Callout icon="📘" theme="info">
  등록된 큐레이션을 쇼룸에 노출하려면 [쇼룸 설정 > 콘텐츠 불러오기](https://docs.sauce.im/docs/showroom-management#%EC%BD%98%ED%85%90%EC%B8%A0-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0)에서 **추가** 및 [공개 설정](https://docs.sauce.im/docs/showroom-vod?isFramePreview=true#%ED%81%90%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B3%B5%EA%B0%9C-%EC%84%A4%EC%A0%95)을 완료해야 노출됩니다.
</Callout>

<br />

## VOD 콘텐츠 추가

**STEP 1.** **쇼룸** > **VOD 큐레이션** > **큐레이션명**을 클릭해 상세 페이지로 이동합니다.

**STEP 2.** **VOD 불러오기** 버튼을 클릭합니다.

<Callout icon="📘" theme="info">
  공개 VOD이며, 승인 완료인 VOD 콘텐츠만 불러옵니다. [VOD 상세 정보](https://docs.sauce.im/docs/vod-%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95#%EC%87%BC%EB%A3%B8-%EA%B3%B5%EA%B0%9C-%EC%83%81%ED%83%9C)
</Callout>

**STEP 3.** 추가할 **VOD 콘텐츠**를 선택(✔️)한 후 **등록**을 클릭합니다. 선택한 콘텐츠는 VOD 큐레이션 목록에 추가됩니다.

<br />

![](https://files.readme.io/6c94d9d7b1cead2cc49901cb0270bddf34be45ef2192b9760b7c70c304728176-image.png)

## 큐레이션 설정

VOD 큐레이션 상세 페이지는 **기본 정보**, **큐레이션 설정**, **VOD 썸네일 설정** 영역과 VOD 콘텐츠 목록으로 구성됩니다.

<Image align="center" src="https://files.readme.io/144091a3a9ee6959589d0e889ac3273fb5db72c18288e257d16e2e09c21fb365-vod_4.png" />

### 기본 정보

**기본 정보** 영역에서는 **등록자**, **등록일시**, **쇼룸 공개 상태**를 확인할 수 있습니다.

<Image align="center" src="https://files.readme.io/454ec30fe1812582b11a0ec851fddfe88fca20669c4a376d0712acc06e12946f-VOD___2.png" />

### 큐레이션 설정

**큐레이션 설정** 영역은 콘텐츠를 보여주는 방식을 설정합니다.

<Image align="center" caption="쇼룸 내 VOD 큐레이션 영역 예시" src="https://files.readme.io/caab1d8502613f38df70ba382b7cd6b40e96c9d82946b8b3bd6f0345eefcf0e1-__11.png" />

1. **큐레이션명**
2. **큐레이션 소개** : 해당 큐레이션을 간단히 소개하는 문구입니다. (비공개로 설정 가능)
3. **모두보기** : 전체 콘텐츠를 확인할 수 있는 **모두 보기**버튼의 노출 여부를 설정합니다.

<Callout icon="📘" theme="info">
  모두보기 명칭은 **쇼룸** > **쇼룸 설정** > **테마 설정** > **기본테마** > **모두보기 명칭 및 색상**에서 변경할 수 있습니다.
</Callout>

4. **큐레이션 필터** : 필터값 입력을 통해 큐레이션 내에서 조건에 맞는 콘텐츠만 선별해 노출할 수 있습니다. 예를 들어, "인기", "신상품"처럼 특정 조건으로 그룹화할 때 사용합니다.
   * VOD 콘텐츠 목록에서 **필터 포함** 항목을 **포함**으로 설정한 VOD 콘텐츠 상단에 필터 뱃지가 노출됩니다.
   * 시청자는 쇼룸에서 VOD 큐레이션에 설정된 필터를 선택해 해당하는 콘텐츠만 확인할 수 있습니다.

     <Image align="center" src="https://files.readme.io/6ee1b04c67cf71306addf072030f355da704d9ce671d82830e239c8eb2b3e241-____2.png" />

<Callout icon="📘" theme="info">
  큐레이션 필터 색상 및 뱃지 색상은 **쇼룸** > **쇼룸 설정** > **테마 설정** > **큐레이션 공통** > **큐레이션 소개글· 필터 색상** 설정과 동일하게 반영됩니다.
</Callout>

5. **리스트 유형** : 콘텐츠가 노출되는 형태를 선택합니다.

* **가로형** : **4단**, **6단**으로 구성할 수 있으며, 콘텐츠를 좌우로 스크롤로 확인합니다.
* **세로형** : 콘텐츠를 위아래로 스크롤로 확인합니다.

<Image align="center" caption="쇼룸 적용 예시" src="https://files.readme.io/0f799f7b492fcbbed1870072f391001eb4aa8cbee3f2bf98b91d7e52f4897f99-VOD__.png" />

6. **콘텐츠 정렬 기능** : 콘텐츠를 정렬하는 방법을 사용자가 **기본 정렬**, **최신순**, **좋아요 순** 중 직접 선택할 수 있도록 정렬 필터를 노출 합니다.

### VOD 썸네일 설정 (선택 항목 - API 활용 또는 모듈화 사용 시 설정)

**VOD 썸네일 설정**은 API 연동 또는 모듈화를 통해 VOD 큐레이션을 전시할 때 사용하는 세부 설정 영역입니다.

<Image align="center" src="https://files.readme.io/a3900ddcb3f9a14ee06500e6a362ca85c32fd48ac063af9e5a8d31312e540100-VOD___1.png" />

> ❗️ **VOD 썸네일 설정**은 API 활용이나 모듈화를 통해 독립적으로 VOD 큐레이션을 구성하는 경우에 사용하는 설정 영역입니다.
>
> 즉, **쇼룸 설정**을 사용하는 경우에는 [쇼룸 설정 > 테마 설정 > 큐레이션](https://docs.sauce.im/docs/showroom-management#%ED%81%90%EB%A0%88%EC%9D%B4%EC%85%98)에서 설정한 **VOD 큐레이션** 정보가 쇼룸 페이지에 적용됩니다.

* **오토 플레이 설정** : 큐레이션에 속한 VOD를 재생하는 방식을 선택합니다. **커서 감지 재생**,**자동 재생**,**재생 안함** 중 선택합니다.
* **상품 정보** : 썸네일 하단에 연결된 상품의 표시 여부를 선택합니다. **노출**, **비노출** 중 선택합니다.
* **상품 브랜드명** : 연결된 상품의 브랜드 표시 여부를 선택합니다. **노출**, **비노출** 중 선택합니다.
* **조회수** : 썸네일에 해당 콘텐츠의 조회수(PV) 표시 여부를 선택합니다. **노출**, **비노출** 중 선택합니다.
* **재생 버튼** : 썸네일 중앙에 재생 버튼 UI의 표시 여부를 선택합니다. **노출**, **비노출** 중 선택합니다.

<br />

<br />

# VOD 큐레이션 관리

## 큐레이션 공개 설정

**VOD 큐레이션**을 쇼룸에 노출하려면, **쇼룸 설정**의 **콘텐츠 목록**에서 [공개 상태와 노출 기간을 설정](https://docs.sauce.im/docs/showroom-management#%EC%87%BC%EB%A3%B8-%EA%B3%B5%EA%B0%9C-%EC%83%81%ED%83%9C-%EC%84%A4%EC%A0%95)해야 합니다.

**STEP 1.** **쇼룸** > **쇼룸 설정** > **콘텐츠 목록**으로 이동합니다.

**STEP 2.** 콘텐츠 유형에서 **VOD 큐레이션**의 **쇼룸 공개 상태**를 **공개**로 선택합니다.

**STEP 3.** **공개 기간 설정** 모달이 노출됩니다.

**STEP 4.** 원하는 날짜를 설정 후 **확인**을 클릭합니다.

* 설정한 기간이 되면, VOD 큐레이션이 쇼룸에 노출됩니다.

<Callout icon="📘" theme="info">
  VOD 콘텐츠마다 공개 기간을 다르게 설정하려면, [VOD 큐레이션 상세 페이지](https://docs.sauce.im/v2.0_260415release/docs/getting-started?isFramePreview=true#vod-%ED%81%90%EB%A0%88%EC%9D%B4%EC%85%98-%EB%AA%A9%EB%A1%9D%EA%B3%BC-%EC%83%81%EC%84%B8)에서 하위 개별 콘텐츠의 공개 기간을 지정합니다.
</Callout>

<Image align="center" src="https://files.readme.io/850b038874b3d85d89ceb2261bd71af238dd9a2988adddea66dd538b18b0125c-VOD__.png" />

<br />

#### 쇼룸 내 VOD 큐레이션과 콘텐츠의 노출 구조

VOD 큐레이션이 공개일 때, 하위의 VOD 콘텐츠도 설정한 공개 상태 또는 기간에 따라 노출됩니다.

| VOD 큐레이션 | VOD 콘텐츠 | 쇼룸 내 VOD 큐레이션/ 콘텐츠 노출 여부       |
| :------- | :------ | :----------------------------- |
| 공개       | 공개      | 노출                             |
| 공개       | 일부 비공개  | (공개 기간 일치 시) 공개 상태 VOD 콘텐츠만 노출 |
| 비공개      | 비공개     | 미노출                            |
| 비공개      | 공개      | 미노출                            |

<br />

<br />

## 큐레이션 삭제

**STEP 1.** **쇼룸** > **VOD 큐레이션**으로 이동합니다.

**STEP 2.** 목록에서 삭제할 **VOD 큐레이션**을 선택(✔️)합니다.

**STEP 3.** **선택 삭제** 버튼을 클릭합니다.

> 📘 VOD 큐레이션의 [쇼룸 공개 상태](https://docs.sauce.im/docs/showroom-management#%EC%BD%98%ED%85%90%EC%B8%A0-%EA%B3%B5%EA%B0%9C-%EC%83%81%ED%83%9C-%EC%84%A4%EC%A0%95) 가 **대기** 또는 **비공개**일 경우에만 삭제할 수 있습니다.

<Image align="center" src="https://files.readme.io/d250ecfc2121d8cfaee69ecd7b5062b008fdb089a0d1fa2c1218cf86c50c6ae3-VOD__.png" />

<br />

# VOD 콘텐츠 관리

## 콘텐츠 목록

* 콘텐츠 목록에서는 **방송 유형**, **썸네일**, **상품 수**, **방송 생성 일시**를 확인할 수 있습니다. 또한  **방송 공개 상태**와 **노출 기간**을 설정할 수 있습니다.
* VOD 콘텐츠 제목을 클릭하면 상세 화면으로 이동해 정보를 수정할 수 있습니다.

<br />

## 콘텐츠 공개 설정

개별 VOD 콘텐츠의 공개 여부와 노출 기간을 설정할 수 있습니다.

**STEP 1.** **쇼룸** > **VOD 큐레이션** > 목록에서 VOD 큐레이션명을 클릭합니다.

**STEP 2.** VOD 큐레이션 상세 화면에서 VOD 콘텐츠의 **방송 공개 상태**를 **공개**로 설정합니다.

**STEP 3.** 기간 설정 모달이 노출됩니다.

**STEP 4.** 원하는 노출 기간을 설정 후 **확인**을 클릭합니다.

설정한 기간이 되면, 해당 콘텐츠가 노출됩니다.

<Callout icon="📘" theme="info">
  **쇼룸 설정** > **콘텐츠 목록**에서 상위 VOD 큐레이션이 공개 상태일 때, 하위 VOD 콘텐츠도 설정한 기간 동안 함께 노출됩니다.
</Callout>

<Image align="center" src="https://files.readme.io/d0c1180efaf2070639876823a3da983f4c3bce9765c1c843d7ec4dcb2884b685-VOD___4.png" />

## 콘텐츠 순서 변경

**STEP 1.** 콘텐츠 순서 변경 아이콘(☷) 드래그 앤 드롭으로 원하는 순서로 변경합니다.

**STEP 2.** **순서 저장**을 클릭합니다.

<Callout icon="📘" theme="info">
  VOD 콘텐츠의 **방송 공개 상태**가 **공개**인 경우에만 순서 변경이 가능합니다.
</Callout>

<Image align="center" src="https://files.readme.io/e54514d17ef2ef0e2bb8039d0c31106d48ac17de5c589c01fd8cb363dd3a373a-VOD___1.png" />

<br />

## 콘텐츠 삭제

**STEP 1.** 목록에서 삭제할 **VOD 콘텐츠**를 선택(✔️)합니다.

**STEP 2.** **연결 해제** 버튼을 클릭합니다.

<Image align="center" src="https://files.readme.io/3c5046fb6e56d3b6b5f494bee5167159f3e4e77980fde0bbe31dba4320add650-_.png" />

<br />