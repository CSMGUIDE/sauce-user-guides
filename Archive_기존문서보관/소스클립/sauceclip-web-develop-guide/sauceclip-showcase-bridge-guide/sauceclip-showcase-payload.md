---
title: payload 정의
excerpt: 현재 소스클립 전시에서 사용중인 브릿지에 대한 정의입니다.
deprecated: false
hidden: true
link:
  url: https://docs.sauce.im/docs/showroom-web-bridge-payload
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
# sauceclipMoveBroadcast

클립 클릭 시 호출됩니다.

| payload    | type    | description               |
| ---------- | ------- | ------------------------- |
| clipId     | Integer | 클릭된 클립의 ID                |
| curationId | Integer | 클릭된 클립의 큐레이션 ID           |
| partnerId  | String  | 파트너 ID                    |
| shortUrl   | String  | 클릭된 클립으로 이동 가능한 리다이렉션 URL |

***

# sauceclipCollectionError

에러 발생 시 호출됩니다

<Table>
  <thead>
    <tr>
      <th>
        payload
      </th>

      <th>
        type
      </th>

      <th>
        description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        errorCode
      </td>

      <td>
        String
      </td>

      <td>
        * API 에러: 상태 코드 UI 에러: 에러 메시지 비디오 에러: 에러 코드나 HLS 에러 타입
      </td>
    </tr>

    <tr>
      <td>
        errorDetails
      </td>

      <td>
        String
      </td>

      <td>
        에러 상세 내용
      </td>
    </tr>

    <tr>
      <td>
        errorType
      </td>

      <td>
        String
      </td>

      <td>
        * 'api': API 관련 에러<br />- 'ui': UI 관련 에러<br />- 'video': 비디오 관련 에러
      </td>
    </tr>
  </tbody>
</Table>

자세한 사항은 [에러 가이드](https://docs.sauce.im/docs/sauceclip-error-guide)를 참고해주세요
