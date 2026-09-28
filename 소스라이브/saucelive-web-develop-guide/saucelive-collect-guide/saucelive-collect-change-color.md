---
title: 모아보기 색상 타입 변경 기능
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
> 📘 모아보기 색상 타입 변경 기능이 필요하다면 모비두 담당자에게 문의해주세요.
>
> 📨 [메일로 문의하기](mailto:csm@mobidoo.co.kr)
>
> 🔔 [카카오톡 채널로 문의하기](https://pf.kakao.com/_CKxeSG)

<br />

## 사용법

모아보기 모듈화 사용 시에 전체 모아보기 테마 색상을 변경할 수 있습니다. 모듈 선언 이후 아래의 이벤트를 실행해주세요. 모비두 담당자와 협의 된 테마 색상들로 변경됩니다.

```javascript
 dispatchEvent(window.flexCollectThemeTypB)
 /** 별도로 지정된 모아보기 세팅 색상 옵션을 지정해서 전체 UI의 색상을 변경시키는 이벤트 함수입니다. */

 dispatchEvent(window.flexCollectThemeTypeA)
 /** 초기 지정된 모아보기 색상으로 돌아가는 이벤트 함수입니다.  */
```

<br />

## 사용 예시

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <div id='sauce_collect'></div>
</body>
  <script type="text/javascript" src="https://collection.sauceflex.com/static/js/SauceWebLib.js"></script>
<script>
  
  window.addEventListener('DOMContentLoaded',()=>{   
     window.SauceWebLib.setInit({ partnerId:  'service1234' });
     window.SauceWebLib.setMemberToken(JWT:string)
     window.SauceWebLib.load() //default 'sauce_collect'
     dispatchEvent(window.flexCollectThemeTypB)
   })
</script>
</html>

```
