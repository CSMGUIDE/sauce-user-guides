---
title: 소스클립 브릿지 에러 메시지 payload
excerpt: ''
deprecated: false
hidden: true
link:
  url: https://docs.sauce.im/docs/sauceclip-player-web-advanced-errors
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
# 에러 처리 정보

## 1. API 에러

* **errorCode**: 상태 코드 (예: 404, 500 등)
* **errorDetails**: API 호출 실패의 상세 설명 (예: "서버 응답 없음")
* **errorType**: `"api"`

| field        | type   | description  |
| ------------ | :----- | ------------ |
| errorCode    | String | 상태 코드        |
| errorDetails | Object | API 실패 상세 설명 |
| errorType    | String | `"api"`      |

***

## 2. UI 에러

* **errorCode**: 에러 메시지 (예: "입력 값 오류", "UI 요소 로드 실패")
* **errorDetails**: UI 에러의 상세 설명 (예: "사용자가 입력한 데이터 오류")
* **errorType**: `"ui"`

| field        | type   | description  |
| ------------ | :----- | ------------ |
| errorCode    | String | 에러 메시지       |
| errorDetails | Object | UI 에러의 상세 설명 |
| errorType    | String | `"ui"`       |

***

## 3. 비디오 에러

* **errorCode**: 비디오 에러 코드 또는 HLS 에러 타입 (아래 타입 설명 참고)
* **errorDetails**: 비디오 관련 에러의 상세 설명 (예: "비디오 스트리밍 불가")
* **errorType**: `"video"`

| field        | type   | 설명               |
| ------------ | :----- | ---------------- |
| errorCode    | String | 비디오 에러 또는 HLS 에러 |
| errorDetails | Object | 비디오 에러의 상세 설명    |
| errorType    | String | `"video"`        |

### HLS 에러 코드 (ErrorTypes)

| 에러 코드          | 설명       |
| -------------- | -------- |
| networkError   | 네트워크 오류  |
| mediaError     | 미디어 오류   |
| keySystemError | 키 시스템 오류 |
| muxError       | 멀티플렉싱 오류 |
| otherError     | 기타 오류    |

### 비디오 미디어 에러 코드

| 에러 코드 | 설명                                                |
| ----- | ------------------------------------------------- |
| 1     | 미디어 파일 로딩이 중단되었습니다. MEDIA_ERR_ABORTED             |
| 2     | 네트워크 오류로 인해 미디어 로딩이 실패했습니다. MEDIA_ERR_NETWORK     |
| 3     | 미디어 파일 디코딩 실패. MEDIA_ERR_DECODE                   |
| 4     | 미디어 파일 형식이 지원되지 않습니다. MEDIA_ERR_SRC_NOT_SUPPORTED |
