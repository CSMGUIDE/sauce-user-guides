---
title: 소스라이브 모아보기 브릿지 가이드
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
소스라이브에서 제공하는 모아보기 라이브러리를 세팅시에 함수 정의를 통해 방송 카드 클릭 ,상품 클릭과 같이 미리 정해진 action에 대한 정의를 할 수 있고 고객사 별로 커스텀 액션을 정의할 수도 있습니다.

기본적인 세팅은 모아보기 라이브러리 세팅 이후에 아래와 같은 세팅방식으로  적용 가능합니다. 

```javascript
// ex) 기본 동작 모아보기에서 방송 클릭시 기본 설정된 방송 URL 로 이동 
 function flexCollectMoveBroadcast(params){
         console.log('flexCollectMoveBroadcast',params)
     }
// 선언이후 방송 클릭시 console.log 로 방송 데이터를 확인할수 있게되며 방송 URL 로 이동되는 동작은 취소됩니다.


```

소스라이브 모아보기에서 제공하는 함수에 대한 정의는 [payload 정의](https://docs.sauce.im/docs/saucelive-collect-library-payload) 를 참고해주세요.
