## GitHub OAuth 에 필요한 부분 3Part

---

```
Resource Server (GitHub) 
Authorization Server (인증 처리 서버)
```

```
Resource Owner (실제 사용자)
```

```
Client (APP Server)
```

## 등록

---

- GitHub Create App 에서 생성
- Client 가 `Resource Server` 에 먼저 등록
- `Client ID`, `Client Secret`, `Authorized redirect URIs` (Resource Server(GitHub)에게 이 URI 로 전달 요청)
- Secret 은 노출 되면 보안 위험

## 인증

---

간략한 인증 과정 

1. `Resource Server` 와 `Client` 는 Client id, Client Secret, Redirect URL 을 갖는다.
2. `Resource Owner` (유저) 가 브라우저 에서 GitHub Login 버튼을 누른다.
3. 브라우저 → `Client` 

    로그인 URL 요청

4. `Client` → 브라우저 

    로그인 URL Redirect 

5. `Resource Owner` (유저) 는 GitHub ID, Password 를 입력한다.
6. `Authorization Server` (GitHub 인증 서버) 에서 체크 한다.
7. 인증이 완료되면 `Authorization Server` → `Client`

     Authorization Code 를 보냄 

8. `Client` → `Resource Server`

    Client id, Client Secret, Authorization Code, Redirect URL(Optional) 보냄

9. `Resource Server` 에서 모두 일치하는지 확인하고 ***Access Token*** 발급
10. `Resource Server` → `Client`

     ***Access Token*** 전달

참고 자료:

[OAuth 인증](https://velog.io/@sonypark/OAuth2-%EC%9D%B8%EC%A6%9D)

## Access token

---

```
Access token : 인증 성공시 발급 받는 토큰
```

- `Resource Serve`의 `AccessToken` 발급 과정

`Resource Server`는 인증이 완료 되었기 때문에 `authorization code`를 삭제하고, (client 에서도 삭제)

`AccessToken` 을 발급함 → `Client` 에게 보내 `Client` 는 `AccessToken` 저장 (In Session)

- 용도

`Access Token` 을 GitHub API 에 요청하여 유저의 정보를 받을 수 있음

클라이언트와 서버에서 동시에 관리 (유효기간 있음)

 

## Refresh token

---

`Refresh token`은 `Access token`에 비해 수명이 길다

`Access token` 은 수명이 있음, 소멸된 토큰이라면 새롭게 `Access token` 을 발급하기 위해 사용

Session 이나 DB에 저장해서 관리 한다

## 적용해보기

---

- `client id` 와 `redirect_uri` 를 통해 `Github Login URL` 요청하기

```html
<body>

<a
href="https://github.com/login/oauth/authorize?client_id=<client_id>&redirect_uri=<redirect_uri>">
GitHub 아이디로 로그인
</a>

</body>
```

- 인증 과정

```jsx
const clientId = "?";
const clientSecret = "?";

app.get('/callback',(req, res) => {
  const AuthorizationCode = req.query.code 
	// Authorization Code 발급
  axios({
    method: 'post',
    url: `https://github.com/login/oauth/access_token?client_id=${clientId}&client_secret=${clientSecret}&code=${AuthorizationCode}`,
    headers: {
      accept: 'application/json',
    },
  }).then( async (response) => {
		// Access Token 발급
    const accessToken = response.data.access_token 
    const { data } = await axios.get('https://api.github.com/user', {
    headers: {
      Authorization: `token ${accessToken}`,
    },
    });
    console.log(data)
		// data 에는 유저의 GitHub info가 들어있음
    res.send("success");
  })
})
```

---
## Honey In Money 프로젝트에서 적용하기

- Naver & GitHub OAuth 2.0 적용

인증 로직 
```javascript 
1️⃣ [Front] : `Login` 버튼 클릭시 [Back] 으로 API 요청 (쿼리로 어떤 OAuth 로그인 요청인지 포함)

2️⃣ [Back] : 로그인 URI 에 clientID 와 redirectURI([Back]으로) 담아 [Front]를 Redirect

3️⃣ [Front] : 유저가 `ID`, `PASSWORD` 입력 -> Callback URL 로 `code` 전송됨

4️⃣ [Back] : `code`를 받으면 `Resource 서버`에 clientID, clientSecret, code를 전송

5️⃣ [Back] : `Resource 서버` 에서 Response 로 AccessToken 을 받고 헤더에 담아 User 데이터 요청

6️⃣ [Back] : User 데이터를 Response 받으면 데이터 정보로 JWT token 생성

7️⃣ [Back] : JWT 토큰 전송과함께 로그인 페이지로 [Front] 를 Redirect | (혹은 쿠키로 저장시키고 Redirect)

8️⃣ [Front] : 받은 JWT 토큰을 Localstorage 에 저장하여 사용 | (혹은 쿠키로 사용)

```
