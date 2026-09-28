---
title: 라이브 URL 연동 방식
excerpt: 소스라이브 어드민에서 방송 생성시 확인가능한 링크를 그대로 사용하는 방식입니다.
deprecated: false
hidden: false
link:
  url: https://docs.sauce.im/docs/saucelive-player-web-url
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
## 라이브 링크 확인

<Image align="center" width="1000px" src="https://files.readme.io/f0154815ffca451baaae31f56f59618dbc21204a761f58be8033fa0e28fc4326-_2025-02-20__3.09.48.png" />

위의 라이브 URL 은 shortLink 이며 접속시 아래와 같이 변경됩니다.

```
https://player.sauceflex.com/broadcast/{라이브ID}
```

<br />

## 링크 사용 시 회원 연동 적용 방식

**STEP 1.** 라이브를 사전편성하여 로그인 링크 등에 대한 세팅을 적용해둡니다. (고객성공팀에 문의 [메일](mailto:csm@mobidoo.co.kr) 또는 [카카오 채널](https://pf.kakao.com/_CKxeSG)로 연락)

**STEP 2.** 라이브 편성이 완료되고 위의 송출 정보에 노출된 링크로 접속하여 방송이 송출 되는지 확인합니다.

<br />

<Image alt="송출 예시 이미지" align="center" src="https://files.readme.io/d6d83a8302a95b0214d515d291d06aeb5f742529d081fd4684a2139def5b6f7a-_2025-02-20__3.51.28.png">
  송출 예시 이미지
</Image>

<br />

**STEP 3.** 방송에서 채팅을 하기 위해서 고객은 아래의 버튼을 클릭합니다.

<br />

<Image alt="예시 이미지" align="center" src="https://files.readme.io/90a64ad1935c3d0a40b809978c7321aa87e6a71fffc9b5f98c1438c0c0d937f6-_2025-02-20__3.51.34.png">
  예시 이미지
</Image>

<br />

**STEP 4.** 이후 비회원일 경우에는 로그인 모달이 확인됩니다. 

<br />

<Image alt="예시 이미지" align="center" src="https://files.readme.io/abe9f8fdcc3a3550c11aab10cd8b849fb2d5f26781362b057cbbdac4522db758-_2025-02-11__4.01.17.png">
  예시 이미지
</Image>

**STEP 5.** 클릭한 이후에는 고객사 측에서 설정한 로그인 링크로 이동 되고 이후 로그인이 완료되었다면 로그인 데이터로 [token 을 생성](https://docs.sauce.im/reference/jwt-token-%EC%83%9D%EC%84%B1)하여 query param으로 추가해서 리다이렉트 시킵니다. 

**STEP 6.** 리다이렉트 이후 채팅이 되고 닉네임이 설정한 값으로 표시되면 연동 성공입니다.

```
https://player.sauceflex.com/broadcast/... => 로그인 링크 클릭
=> 지정된 로그인 링크로 이동 https://example.com/signup?returnUrl={https://player.sauceflex.com/broadcast} 
=> 이후 로그인이 완료되었다면 아래 링크에 accesToken 을 추가하여 리다이렉트를 해주세요.
https://player.sauceflex.com/broadcast/...?accessToken={JWT}
```