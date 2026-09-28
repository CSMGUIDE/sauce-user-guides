---
title: 결제 데이터 제작 가이드(미사용)
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
# 1. 소스링크 결제 데이터 개요

## 결제 데이터 생성 기준 및 규칙

### 결제 데이터 생성 기준

<br />

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        구분
      </th>

      <th>
        세부 내용
      </th>

      <th>
        요약 설명
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        생성 데이터
      </td>

      <td>
        소스링크 코드 태그가 포함된 모든 결제 데이터
      </td>

      <td>
        소스링크 제휴 상품 커미션 정산 목적으로 수집  
        여러 상품을 일괄 결제 시 상품별로 결제 데이터 수집
      </td>
    </tr>

    <tr>
      <td>
        파일 생성 방법
      </td>

      <td>
        설정된 데이터 갱신 주기 해당 시각의 결제 데이터 전체를 생성
      </td>

      <td>
        시간대별 데이터 누적 (1시간 갱신 주기 예시)  
        01시 생성: 00시~~01시 주문 데이터 전체 생성  
        02시 갱신: 00시~~02시 주문 데이터 (누적)  
        03시 갱신: 00시~~03시 주문 데이터 (누적)  
        ...  
        24시 갱신: 00시~~24시 주문 데이터 (하루 전체)
      </td>
    </tr>
  </tbody>
</Table>

### 결제 데이터 생성 규칙

* 결제 데이터 수집 URL 준수
  * 생성된 결제 데이터는 반드시 모비두와 사전에 약속된 수집 전용 URL에 .txt 파일 형식으로 업로드해야 합니다.
  * 업로드된 파일은 **HTTP 프로토콜을 통해 외부에서 접근 가능**해야 합니다.
* 결제 데이터 생성 시각 준수
  * 각 결제 데이터는 반드시 수신 시각 이전에 생성이 완료되어야 합니다.
  * 만약 수신 시각 이후에 결제 데이터가 생성될 경우, 해당 타임의 결제 데이터는 BLANK 데이터 처리 등의 사유로 SKIP되며, 다음 수신 스케줄에 재수신·처리됩니다.
  * 단, 수신 시각이 익일로 넘어갈 경우 해당 데이터는 누락될 수 있으므로 반드시 유의해야 합니다.
* 일자별 파일 생성 규칙
  * 결제 데이터 파일은 매일 새로운 파일로 생성되어야 합니다.
  * 파일명에는 반드시 해당 일자의 날짜(yyyy-mm-dd, KST 기준)를 포함해야 합니다.
  * 예시:
    * 패턴: [http://example.com/orders/\{yyyy-mm-dd}.txt](http://example.com/orders/\{yyyy-mm-dd}.txt)
    * 2025년 08월 20일 데이터라면,  [http://example.com/orders/2025-08-20.txt](http://example.com/orders/2025-08-20.txt)
* 각 컬럼 구분 처리
  * 각 컬럼과 컬럼 사이는 반드시 **Tab 문자(\t)** 로 구분해야 합니다. (TSV 형식)
  * 데이터에 포함된 Tab 문자 수는 헤더의 Tab 문자 수와 동일해야 합니다.
  * Tab 문자 수가 일치하지 않을 경우 정상적인 파싱이 불가능하므로 무효 처리됩니다.
* 텍스트 인코딩 형식
  * UTF-8 형식을 권장합니다.
* 헤더(Header)
  * 첫 번째 행(row)에는 선언되어 있어야 합니다.
  * 두 번째 행부터 결제 데이터를 입력해야 하며, 헤더가 없을 경우 전체 파일이 무효 처리됩니다.
* 필수 컬럼
  * 필수 컬럼은 반드시 포함되어야 합니다.
  * 필수 컬럼 값이 공백(null)이거나 존재하지 않는 경우, 해당 라인은 에러 처리됩니다.
* 컬럼 별 type, size, 규칙 준수
  * 각 컬럼 별 type, size 및 규칙을 반드시 준수해야 합니다
    * 글자 수 기준인 경우 한글, 영문자, 공백, 특수 기호 모두 한 글자로 계산
  * 규칙을 준수하지 않을 경우, 해당 컬럼은 에러 처리됩니다.
  * 모든 컬럼 값에서 탭/엔터 문자, 제어 문자, 불필요한 공백 문자, 프로그래밍 언어 등이 포함되어서는 안됩니다.

***

# 2. 결제 데이터 양식

## 결제 데이터 컬럼

<Table align={["left","left","left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        seq.
      </th>

      <th>
        컬럼명
      </th>

      <th>
        필수 여부
      </th>

      <th>
        최대 길이
      </th>

      <th>
        설명
      </th>

      <th>
        예시
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        1
      </td>

      <td>
        event_date
      </td>

      <td>
        True
      </td>

      <td>
        * <br />
      </td>

      <td>
        결제/결제 취소 일시
      </td>

      <td>
        2024-12-01 14:30:25
      </td>
    </tr>

    <tr>
      <td>
        2
      </td>

      <td>
        product_order_id
      </td>

      <td>
        True
      </td>

      <td>
        100
      </td>

      <td>
        상품 결제 ID
      </td>

      <td>
        ORD_2024120100001
      </td>
    </tr>

    <tr>
      <td>
        3
      </td>

      <td>
        product_id
      </td>

      <td>
        True
      </td>

      <td>
        30
      </td>

      <td>
        상품 코드
      </td>

      <td>
        PROD_12345
      </td>
    </tr>

    <tr>
      <td>
        4
      </td>

      <td>
        product_order_status_code
      </td>

      <td>
        True
      </td>

      <td>
        10
      </td>

      <td>
        상품 결제 상태 코드
      </td>

      <td>
        PAYMENT : 결제  
        CANCEL : 결제 취소
      </td>
    </tr>

    <tr>
      <td>
        5
      </td>

      <td>
        product_order_amount
      </td>

      <td>
        True
      </td>

      <td>
        15
      </td>

      <td>
        상품 결제 금액
      </td>

      <td>
        25000
      </td>
    </tr>

    <tr>
      <td>
        6
      </td>

      <td>
        product_order_quantity
      </td>

      <td>
        True
      </td>

      <td>
        * <br />
      </td>

      <td>
        상품 결제 수량
      </td>

      <td>
        1
      </td>
    </tr>

    <tr>
      <td>
        7
      </td>

      <td>
        sauce_link_code
      </td>

      <td>
        True
      </td>

      <td>
        100
      </td>

      <td>
        소스링크 태그 코드
      </td>

      <td>
        SL20241201001
      </td>
    </tr>
  </tbody>
</Table>

***

# 3. 컬럼 별 상세 설명

### 결제 / 결제 취소 일시

결제 또는 결제 취소가 발생한 정확한 일시를 표기 합니다.

| 컬럼명        | 필수 여부 | data type | data size |
| :--------- | :---- | :-------- | :-------- |
| event_date | True  | datetime  | -         |

<Callout icon="❗️" theme="error">
  * UTC 기준 표기되어야 합니다.
  * 반드시 yyyy-MM-dd HH:mm:ss 포맷을 준수해야 합니다.
</Callout>

<br />

### 상품 결제 ID

결제 건을 구분하기 위한 고유 ID를 표기합니다.

| 컬럼명              | 필수 여부 | data type | data size |
| ---------------- | ----- | --------- | --------- |
| product_order_id | True  | string    | 100       |

<Callout icon="❗️" theme="error">
  * 제어 문자, 공백 문자 및 프로그래밍 언어 등은 사용할 수 없습니다.
  * 상품 결제 ID 값만 정확히 표기해야 합니다.
</Callout>

<br />

### 상품 코드

상품 식별 코드를 표기합니다.

| 컬럼명        | 필수 여부 | data type | data size |
| ---------- | ----- | --------- | --------- |
| product_id | True  | string    | 100       |

<Callout icon="❗️" theme="error">
  * 소스링크 제휴로 등록된 상품의 코드는 등록 당시 기입된 상품코드와 정확히 일치해야 추적이 가능합니다.
  * 제어 문자, 공백 문자 및 프로그래밍 언어 등은 사용할 수 없습니다.
  * 반드시 상품 코드 값만 표기해야 합니다.
</Callout>

<br />

### 상품 결제 상태 코드

상품 결제 상태 코드를 표기합니다.

| 컬럼명                       | 필수 여부 | data type | data size |
| ------------------------- | ----- | --------- | --------- |
| product_order_status_code | True  | string    | 10        |

<Callout icon="❗️" theme="error">
  * 결제 건은 PAYMENT, 결제 취소 건은 CANCEL로 정확히 일치해야 합니다.
  * 반드시 대문자로 표기해야 합니다.
</Callout>

<br />

### 상품 결제 금액

상품 결제 상태 코드를 표기합니다.

| 컬럼명                  | 필수 여부 | data type | data size |
| -------------------- | ----- | --------- | --------- |
| product_order_amount | True  | long      | 15        |

<Callout icon="❗️" theme="error">
  * 결제 건 전체 합산 금액이 아닌, 상품별 결제 금액으로 표기해야 합니다.
  * 금액에는 콤마(,) 및 소수점(.)을 사용할 수 없습니다.
</Callout>

<br />

### 상품 결제 수량

상품 결제 상태 코드를 표기합니다.

| 컬럼명                    | 필수 여부 | data type | data size |
| ---------------------- | ----- | --------- | --------- |
| product_order_quantity | True  | long      | -         |

<Callout icon="❗️" theme="error">
  결제 건 전체 합산 금액이 아닌, 상품별 결제 금액으로 표기해야 합니다.
</Callout>

<br />

### 소스링크 태그 코드

상품 결제 상태 코드를 표기합니다.

| 컬럼명             | 필수 여부 | data type | data size |
| --------------- | ----- | --------- | --------- |
| sauce_link_code | True  | string    | 100       |

<Callout icon="❗️" theme="error">
  쿼리 파라미터에 포함된 소스링크 태그 값과 정확히 일치해야 합니다.
</Callout>

<br />

***

# 4. 결제 데이터 샘플

## 결제 데이터 샘플

```
event_date	product_order_id	affiliate_product_id	product_order_status_code	product_order_amount	product_order_quantity	sauce_link_code
2025-08-15 09:15:23	ORD_2025011500001	A000000230208	PAYMENT	29600	1	915c0134c11c4b89b1b6e283338770c9
2025-08-15 10:30:45	ORD_2025011500002	A000000230208	PAYMENT	20000	1	eedd66b7259146b69aacebb02abb537b
2025-08-15 11:45:12	ORD_2025011500003	A000000230208	CANCEL	29600	2	86e3c92e67fe404e8455355e75927189
2025-08-15 13:20:33	ORD_2025011500004	A000000230208	PAYMENT	59200	2	e74b73f71fd147249f0dc53aca348204
2025-08-15 14:55:18	ORD_2025011500005	A000000230208	PAYMENT	20000	1	4569162e24e4493bafe9ffa813f14c74
2025-08-15 16:10:07	ORD_2025011500006	A000000230208	CANCEL	40000	2	7771ecefb0e143ab9fd728de123edbfa
2025-08-15 17:25:41	ORD_2025011500007	A000000230208	PAYMENT	29600	1	49c264f6eeff40d1b662b2e6179f35ed
2025-08-15 18:40:59	ORD_2025011500008	A000000230208	PAYMENT	89200	3	9fffca71a0ee4ebf941f6620af30388b
2025-08-15 19:55:24	ORD_2025011500009	A000000230208	PAYMENT	20000	1	0aa65951df0647eca872c635e88fd704
2025-08-15 21:08:46	ORD_2025011500010	A000000230208	CANCEL	29600	1	8c419257e7bf432b86f5d1f4822acab1
2025-08-15 17:25:41	ORD_2025011500011	A0000002302as	PAYMENT	29600	1	49c264f6eeff40d1b662b2e6179f35ed
2025-08-15 18:40:59	ORD_2025011500012	A0000002302as	PAYMENT	89200	3	9fffca71a0ee4ebf941f6620af30388b
2025-08-15 19:55:24	ORD_2025011500013	A0000002302as	PAYMENT	20000	1	0aa65951df0647eca872c635e88fd704
2025-08-15 21:08:46	ORD_2025011500014	A0000002302as	CANCEL	29600	1	8c419257e7bf432b86f5d1f4822acab1
```