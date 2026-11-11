---
title: 사용량 조회
excerpt: 계약된 서비스별 사용량을 소스라이브, 소스클립 항목으로 나누어 조회하는 방법을 안내합니다.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
**사용량** 메뉴에서 파트너사는 이용 중인 서비스의 사용량을 직접 확인하고 분석할 수 있습니다.

![](https://files.readme.io/db6a4c02ffbffc3ac34eac7fbcccdbf5045a061d0f2527bd86f932daac9b2987-image.png)

- 이용 중인 서비스에 따라 표시되는 항목과 메뉴는 다를 수 있습니다.
- **사용량** 메뉴는 **마스터 관리자**와 **관리자**만 이용할 수 있습니다.
- 테스트 방송은 사용량 데이터에서 제외됩니다.

<Callout icon="❗" theme="error">
  라이브 및 VOD의 사용량(VH)은 계약 기준에 따라 시청 세션별로 30초 단위로 집계됩니다. 따라서 실제 시청 시간과 차이가 있을 수 있습니다. 자세한 기준은 [사용량(VH) 산정 기준](#사용량vh-산정-기준)에서 확인할 수 있습니다.
</Callout>

# 사용량 조회 방법

![](https://files.readme.io/57c66bc8b58cc63a468c3787f2d6bcde1c6d2ca2d82db02debbe8916c9212dd1-image.png)

**STEP 1.** 조회 기간을  설정합니다.

**STEP 2.** 이용 중인 서비스에 따라 **소스라이브** 또는 **소스클립** 탭에서 사용량을 확인합니다. 

## 소스라이브

소스라이브의 사용량을 조회하는 탭입니다. 전체, 라이브, VOD 탭에서 원하는 형태의 사용량을 확인할 수 있으며, 설정한 기간의 월별과 일별 지표를 제공합니다.

![](https://files.readme.io/0076c29dce915b6d0800ce0de8dbfbcb474283b61f04a9cbc3b6511a55042994-image.png)

- 막대 그래프에 마우스를 올리면 항목별 사용량을 확인할 수 있습니다.

- **다운로드** 버튼을 클릭해 엑셀 파일로 내려받을 수 있습니다.

### 탭별 제공 항목

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th style={{ width: "27.5%" }}>
        탭
      </th>

      <th style={{ width: "72.4%" }}>
        제공 항목
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        전체
      </td>

      <td>
        전체 영상 수, 시청 시간(VH), UV(순 시청자), PV(조회)
      </td>
    </tr>

    <tr>
      <td>
        라이브
      </td>

      <td>
        방송 수, 시청 시간(VH), UV(순 시청자), PV(조회)
      </td>
    </tr>

    <tr>
      <td>
        VOD
      </td>

      <td>
        조회 영상 수, 시청 시간(VH), UV(순 시청자), PV(조회)
      </td>
    </tr>
  </tbody>
</Table>

### 항목별 집계 방식

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th style={{ width: "28.2%" }}>
        항목
      </th>

      <th style={{ width: "71.7%" }}>
        집계 방식
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        전체 영상 수
      </td>

      <td>
        라이브 방송 수 + VOD 조회 영상 수
      </td>
    </tr>

    <tr>
      <td>
        시청 시간(VH)
      </td>

      <td>
        라이브 방송 시청 시간 + VOD  조회 영상 시청 시간
      </td>
    </tr>

    <tr>
      <td>
        UV(순 시청자)
      </td>

      <td>
        라이브 방송 UV + VOD  조회 영상 UV
      </td>
    </tr>

    <tr>
      <td>
        PV(조회)
      </td>

      <td>
        라이브 방송 PV + VOD 조회 영상 PV
      </td>
    </tr>
  </tbody>
</Table>

### 사용량(VH) 산정 기준

**사용량(VH)**&#xC740; 스트리밍 서비스의 시청 세션과 인프라 운영 리소스를 고려한 계약 기준 지표입니다. 시청 세션별 산정 기준은 아래와 같습니다.

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th style={{ width: "28.3%" }}>
        세션별 시청 시간
      </th>

      <th style={{ width: "71.6%" }}>
        산정 사용량
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        60초 미만
      </td>

      <td>
        30초
      </td>
    </tr>

    <tr>
      <td>
        60초 이상 \~ 90초 미만
      </td>

      <td>
        60초
      </td>
    </tr>

    <tr>
      <td>
        90초 이상
      </td>

      <td>
        90초부터 30초마다 30초씩 추가
      </td>
    </tr>
  </tbody>
</Table>

* 예를 들어 45초 시청 시 30초, 75초 시청 시 60초로 산정합니다.
* 누적 사용량 3,600초를 1VH로 환산하며, 시청 화질과 관계없이 동일한 기준을 적용합니다.

<Callout icon="❗" theme="error">
  라이브 및 VOD의 사용량(VH)은 시청 세션을 기준으로 30초 단위의 집계 정책이 적용되는 계약상 사용량으로, 실제 시청 시간과 차이가 발생할 수 있습니다.
</Callout>

## 소스클립

소스클립의 사용량을 조회하는 탭입니다. 설정한 기간의 월별과 일별 지표를 제공합니다.

![](https://files.readme.io/46436d0cc9e1ba7cbb860826a1f9b60284289525f48acb3953e526a1b9099fd7-image.png)

* **조회 영상 수**와 **PV(조회)** 정보를 확인할 수 있습니다.

### 항목별 집계 방식

| 항목     | 집계 방식              |
| :----- | :----------------- |
| 영상 수   | 조회 기간 내 일반 클립 영상 수 |
| PV(조회) | 클립 영상의 전체 조회 수     |

* **다운로드** 버튼을 클릭해 엑셀 파일로 내려받을 수 있습니다.