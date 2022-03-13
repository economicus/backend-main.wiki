# Authentication
사용자 인증 API

[목차]
* [register](#register) : 회원가입
* [login](#login) : 사용자 로그인
* [logout](#logout) : 사용자 로그아웃
* [refresh-token](#refresh-token) : 토큰 재발급

---

## register
### 1. HTTP method
`
post
`<br>
### 2. Path <br>
`
{{path}}/v1/register
` <br>
### 3. Request Header<br>
Content type : application/json <br>
**[ body ]**<br>
<pre>
{
  "email": "ex18@student.42seoul.kr",
  "password": "ex1234",
  "name": "이름7",
  "nickname": "ex18",
  "birth": "2000-08-10"
}
</pre>

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request POST '{{path}}/v1/register' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "jiheo@student.42seoul.kr",
    "password": "ex1234",
    "name": "jiheo",
    "nickname": "jiheo",
    "birth": "1997-11-10"
}'
</pre>
[ Response ]
<pre>
{
  "message": "user created successfully"
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|39|
</details>

<details>
<summary>Fail - email error</summary><br>
[ Request ]
<pre>
curl --location -g --request POST '{{path}}/v1/register' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "jiheo@student.42seoul.kr",
    "password": "ex1234",
    "name": "emailError",
    "nickname": "emailError",
    "birth": "1997-11-10"
}'
</pre>
[ Response ]
<pre>
{
  "message": "error while register user: Error 1062: Duplicate entry 'jiheo@student.42seoul.kr' for key 'users.email'"
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|117|
</details>

<details>
<summary>Fail - nickname error</summary><br>
[ Request ]
<pre>
curl --location -g --request POST '{{path}}/v1/register' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "nicknameError@student.42seoul.kr",
    "password": "ex1234",
    "name": "nicknameError",
    "nickname": "jiheo",
    "birth": "1997-11-10"
}'
</pre>
[ Response ]
<pre>
{
  "message": "error while register user: error: Duplicate entry 'jiheo' for key 'user_profiles.nickname'"
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|104|
</details>



---


## login
### 1. HTTP method
`
post
`<br>
### 2. Path <br>
`
{{path}}/v1/login
` <br>
### 3. Request Header<br>
Content type : application/json <br>
**[ body ]**<br>
<pre>
{
  "email": "jiheo@student.42seoul.kr",
  "password": "ex1234"
}
</pre>

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request POST '{{path}}/v1/login' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "jiheo@student.42seoul.kr",
    "password": "ex1234"
}'
</pre>
[ Response ]
<pre>
{
  "access_token": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE2NDM5NTUwNjUsInN1YiI6ImFjY2VzcyIsInVzZXJfaWQiOjN9.7N6wXhKwc9pYbmW_pJWkTVXUTCPwlozRGNJJq_jaiF5pw4HykCVZIGEP_Dp_4a4RbytIf4rt7VSRd-elzsSdXg",
  "refresh_token": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE2NDQ1NTYyNjUsInN1YiI6InJlZnJlc2giLCJ1c2VyX2lkIjozfQ.RxLgd-YzMoV9Ltc_Ww1O2gM1mORwmrdgD6Rw_o__YUwnXYQV9lRmHKq_AZVDsbT0HdPgP0Dkumu0iXGFHXnuQQ"
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|408|
</details>

<details>
<summary>Fail - no email error</summary><br>
[ Request ]
<pre>
curl --location -g --request POST '{{path}}/v1/login' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "noEmailError@student.42seoul.kr",
    "password": "ex1234"
}'
</pre>
[ Response ]
<pre>
{
  "message": "error while authenticating: record not found"
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|58|
</details>

<details>
<summary>Fail - incorrect password</summary><br>
[ Request ]
<pre>
curl --location -g --request POST '{{path}}/v1/login' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "jiheo@student.42seoul.kr",
    "password": "ex4567"
}'
</pre>
[ Response ]
<pre>
{
  "message": "error while authenticating: crypto/bcrypt: hashedPassword is not the hash of the given password"
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|109|
</details>


---



## logout
### 1. HTTP method
`
delete
`<br>
### 2. Path <br>
`
{{path}}/v1/logout
` <br>
### 3. Request Header<br>
Content type : application/json <br>
|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Authorization|Bearer {{access_token}} <p> Bearer {jwt access-token}|



---


## refresh-token
### 1. HTTP method
`
post
`<br>
### 2. Path <br>
`
{{path}}/v1/refresh-token
` <br>
### 3. Request Header<br>
Content type : application/json <br>
**[ body ]**<br>
<pre>
{
  "refresh_token": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE2NDQ3MTgwNTQsInN1YiI6InJlZnJlc2giLCJ1c2VyX2lkIjo1fQ.oJ5QwCDdsD2hGzwW4YStyS9vQmLBZO-ia-r_zYDOO_8Rohx8u95Bm9JspPjc6EPTRnvMPP1F9ryfWYmBF9Ruvw"
}
</pre>

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request POST '{{path}}/v1/refresh-token' \
--data-raw '{
    "refresh_token": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE2NDQ3MTgwNTQsInN1YiI6InJlZnJlc2giLCJ1c2VyX2lkIjo1fQ.oJ5QwCDdsD2hGzwW4YStyS9vQmLBZO-ia-r_zYDOO_8Rohx8u95Bm9JspPjc6EPTRnvMPP1F9ryfWYmBF9Ruvw"
}'
</pre>
[ Response ]
<pre>
{
  "access_token": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE2NDQxMjA4MTQsInN1YiI6ImFjY2VzcyIsInVzZXJfaWQiOjV9.8QQUUCtQ-xcEmChCkxzewWWuZo79LNz_yyeRBcx9fI3jX1NvKT82nVSB-PXhXYpNdMMnmKZU5GyMdfQC2pog2A"
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|203|
</details>