---
title: 계정 이해하기
excerpt: 소스 서비스의 계층형 계정 구조(마스터 관리자/관리자/매니저/운영자)와 각 권한별 관리·콘텐츠 권한을 설명합니다.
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
      slug: 계정-발급과로그인
      title: 계정 발급과 로그인
---
소스 서비스는 계층형 구조의 계정을 발급하고 사용합니다.

# 계정의 종류

어드민 내 계정은 **(마스터) 관리자**, **매니저**, **운영자**가 있습니다.


<Image src="https://files.readme.io/416535f-_.png" align="center" width="600px" />


## 마스터 관리자

파트너사 내 가장 상위 계정으로, 모든 계정과 콘텐츠를 관리할 수 있습니다. 단, 이용 서비스 설정은 모비두 담당자만 가능합니다.

## 관리자

마스터 관리자로부터 부여받은 서비스에 대한 이용 및 관리 권한을 가지며, 매니저 및 운영자 계정을 생성하고 관리할 수 있습니다.

## 매니저

상위 계정으로부터 부여받은 서비스에 대한 이용 및 관리 권한을 가지며, 운영자 계정을 생성하고 관리할 수 있습니다.

## 운영자

상위 계정으로부터 부여받은 서비스에 대한 이용 권한을 가집니다. 계정을 생성할 수 없으며, 본인이 생성한 콘텐츠만 수정·조회할 수 있습니다.

<br />

# 계정 권한 별 관리 권한

계정 권한에 따라 서비스 이용 범위와 하위 계정 관리 권한이 다릅니다.
자세한 내용은 아래 표를 참고하세요.

<Table align={["left","left","left","left","left",null]}>
  <thead>
    <tr>
      <th style={{ width: "11.8%" }}>
        항목
      </th>

      <th style={{ width: "26.5%" }}>
        본인 계정에 서비스 선택 (ex. 라이브, 클립)
      </th>

      <th style={{ width: "20.3%" }}>
        하위 계정에 서비스 권한 부여
      </th>

      <th style={{ width: "13.2%" }}>
        계정 관리 범위
      </th>

      <th style={{ width: "13.3%" }}>
        계정 생성 권한
      </th>

      <th style={{ width: "14.9%" }}>
        콘텐츠 관리 대상
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        마스터 관리자
      </td>

      <td>
        X (계약한 서비스, 수정은 모비두 담당자가 가능)
      </td>

      <td>
        O (관리자, 매니저, 운영자)
      </td>

      <td>
        모든 계정
      </td>

      <td>
        O<br />모든 계정 생성
      </td>

      <td>
        모든 콘텐츠
      </td>
    </tr>

    <tr>
      <td>
        관리자
      </td>

      <td>
        X (상위 계정에 의해 가능)
      </td>

      <td>
        O (매니저, 운영자)
      </td>

      <td>
        하위 계정
      </td>

      <td>
        O<br />매니저, 운영자
      </td>

      <td>
        본인 및 하위 계정 콘텐츠
      </td>
    </tr>

    <tr>
      <td>
        매니저
      </td>

      <td>
        X (상위 계정에 의해 가능)
      </td>

      <td>
        O (운영자)
      </td>

      <td>
        하위 계정
      </td>

      <td>
        O<br />운영자
      </td>

      <td>
        본인 및 하위 계정 콘텐츠
      </td>
    </tr>

    <tr>
      <td>
        운영자
      </td>

      <td>
        X (상위 계정에 의해 가능)
      </td>

      <td>
        X
      </td>

      <td>
        본인 계정
      </td>

      <td>
        X
      </td>

      <td>
        본인 콘텐츠
      </td>
    </tr>
  </tbody>
</Table>

# 계정 권한 별 콘텐츠 관리 권한

모든 계정은 라이브를 편성하거나 VOD를 업로드할 수 있습니다.

단, 매니저와 운영자가 생성한 라이브 및 VOD는 상위 계정의 승인이 필요하므로 승인 대기가 기본값으로 설정됩니다.

자세한 권한은 아래 표를 참고하세요.

<Table align={["left","left","left","left","left",null]}>
  <thead>
    <tr>
      <th>

      </th>

      <th style={{ width: "18.2%" }}>
        라이브 편성/업로드 VOD
      </th>

      <th style={{ width: "15.2%" }}>
        승인 대기
      </th>

      <th style={{ width: "18.8%" }}>
        승인
      </th>

      <th style={{ width: "19.3%" }}>
        반려
      </th>

      <th style={{ width: "13.3%" }}>
        삭제
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        **마스터 관리자**
      </td>

      <td>
        O
      </td>

      <td>
        O
      </td>

      <td>
        O
      </td>

      <td>
        O
      </td>

      <td>
        승인 전
      </td>
    </tr>

    <tr>
      <td>
        **관리자**
      </td>

      <td>
        O
      </td>

      <td>
        O
      </td>

      <td>
        O
      </td>

      <td>
        O
      </td>

      <td>
        승인 전&#x20;
      </td>
    </tr>

    <tr>
      <td>
        **매니저**
      </td>

      <td>
        O
      </td>

      <td>
        O (기본)
      </td>

      <td>
        O (운영자만 가능)
      </td>

      <td>
        O (운영자만 가능)
      </td>

      <td>
        승인 전&#x20;
      </td>
    </tr>

    <tr>
      <td>
        **운영자**
      </td>

      <td>
        O
      </td>

      <td>
        O (기본)
      </td>

      <td>
        X
      </td>

      <td>
        X
      </td>

      <td>
        승인 전&#x20;
      </td>
    </tr>
  </tbody>
</Table>
