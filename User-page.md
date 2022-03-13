# User
사용자 관련 API
<br>
<br>
[기능]
* Follow API
* 퀀트 좋아요 API
* 회원 탈퇴, 수정, 조회 API

[목차]
* [Follow](https://github.com/economicus/economicus-be/wiki/Follow-page) : 사용자간 팔로우 API
* [favorite quant](https://github.com/economicus/economicus-be/wiki/Favorite-quant-page) : 퀀트 모델 좋아요 관련 API
* [get user](#get-user) : 사용자의 상세 정보
* [get all users](#get-all-users) : 전체 사용자 조회
* [delete user](#delete-user) : 사용자 삭제
* [edit user profile](#edit-user-profile) : 사용자 정보 변경
* [upload user profile image](#upload-user-profile-image) : 사용자 프로필 이미지 업로드
* [update password](#update-password) : 사용자 비밀번호 변경


---


## get user
사용자의 상세 정보
### 1. HTTP method
`
get
`<br>
### 2. Path <br>
`
{{path}}/v1/users/user?user_id=2&fields=name,email,profile
` <br>
### 3. Request Header<br>
|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

### 4. Query Params
|info|content|
|---|---|
|user_id|2<p>조회하려고 하는 사용자의 id<p>default는 자기 자신의 id|
|fields|name,email,profile<p>포함되는 필드 이름<p>제외 필드는 -fields|

### 5. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request GET '{{path}}/v1/users/user?user_id=2' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {{access_token}}'
</pre>
[ Response ]
<pre>
{
  "name": "ex01",
  "email": "ex01@student.42seoul.kr",
  "profile": {
    "user_id": 2,
    "nickname": "ex01",
    "profile_image": "photo/no_image.png",
    "birth": "1997-11-10T09:00:00+09:00",
    "email": "",
    "phone": "",
    "user_url": "",
    "intro_message": "",
    "location": {
      "country": "",
      "city": ""
    }
  }
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|255|
</details>

<details>
<summary>Success - no user_id</summary><br>
[ Request ]
<pre>
curl --location -g --request GET '{{path}}/v1/users/user' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {{access_token}}'
</pre>
[ Response ]
<pre>
{
    "name": "jiheo",
    "email": "jiheo@student.42seoul.kr",
    "profile": {
        "user_id": 1,
        "nickname": "jiheo",
        "profile_image": "photo/no_image.png",
        "birth": "1997-11-10T09:00:00+09:00",
        "email": "",
        "phone": "",
        "user_url": "",
        "intro_message": "",
        "location": {
            "country": "",
            "city": ""
        }
    }
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|258|
</details>

<details>
<summary>Success - field select</summary><br>
[ Request ]
<pre>
curl --location -g --request GET '{{path}}/v1/users/user?user_id=2&fields=name,email,profile' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {{access_token}}'
</pre>
[ Response ]
<pre>
{
    "email": "ex01@student.42seoul.kr",
    "name": "ex01",
    "profile": {
        "birth": "1997-11-10T09:00:00+09:00",
        "email": "",
        "intro_message": "",
        "location": {
            "city": "",
            "country": ""
        },
        "nickname": "ex01",
        "phone": "",
        "profile_image": "photo/no_image.png",
        "user_id": 2,
        "user_url": ""
    }
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|255|
</details>



---


## get all users
전체 사용자 조회
### 1. HTTP method
`
get
`<br>
### 2. Path <br>
`
{{path}}/v1/users?page=3&per_page=10&order=name&query=jiheo
` <br>
### 3. Request Header<br>
Content type : application/json <br>
|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

### 4. Query Params
|info|content|
|---|---|
|page|3<p>페이지 번호|
|per_page|10<p>페이지당 사용자 수|
|order|name<p>정렬 기준|
|query|jiheo<p>검색어|



---


## delete user
### 1. HTTP method
`
del
`<br>
### 2. Path <br>
`
{{path}}/v1/users/user
` <br>
### 3. Request Header<br>
Content type : application/json <br>
|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|



---


## edit user profile
### 1. HTTP method
`
patch
`<br>
### 2. Path <br>
`
{{path}}/v1/users/profile
` <br>
### 3. Request Header<br>
Content type : application/json <br>
|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

**[ body ]**<br>
<pre>
{
    "intro_message": "Intro has been changed. Hello world!",
    "email": "js.heo7747@gmail.com",
    "phone": "010-0101-0101",
    "user_url": "https://github.com/Jinseok-Heo",
    "location_country": "Korea",
    "location_city": "Seoul"
}
</pre>

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request PATCH '{{path}}/v1/users/profile' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "intro_message": "Intro has been changed. Hello world!",
    "email": "js.heo7747@gmail.com",
    "phone": "010-0101-0101",
    "user_url": "https://github.com/Jinseok-Heo",
    "location_country": "Korea",
    "location_city": "Seoul"
}'
</pre>
[ Response ]
<pre>
No response body<p>
This request doesn't return any response body.
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
</details>


---


## upload user profile image
### 1. HTTP method
`
put
`<br>
### 2. Path <br>
`
{{path}}/v1/users/profile-image
` <br>
### 3. Request Header<br>
Content type : application/json <br>
|info|content|
|---|---|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

**[ body ]**<br>
|info|content|
|---|---|
|profile_image|/Users/jiheo/Pictures/Photos Library.photoslibrary/resources/derivatives/5/5BBB91A6-6996-4A48-9F3E-18EC1D14D6A6_1_102_o.jpeg<p>프로필 이미지|

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request PUT '{{path}}/v1/users/profile-image' \
--header 'Authorization: Bearer {{access_token}}' \
--form 'profile_image=@"/Users/jiheo/Pictures/Photos Library.photoslibrary/resources/derivatives/5/5BBB91A6-6996-4A48-9F3E-18EC1D14D6A6_1_102_o.jpeg"'
</pre>
[ Response ]
<pre>
No response body<p>
This request doesn't return any response body.
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
</details>



---



## update password
사용자 비밀번호 변경
### 1. HTTP method
`
patch
`<br>
### 2. Path <br>
`
{{path}}/v1/users/password
` <br>
### 3. Request Header<br>
Content type : application/json <br>
|info|content|
|---|---|
|Content-Type|application/json|
|Authorization|Bearer {{access_token}}|

**[ body ]**<br>
<pre>
{
    "password": "new1234"
}
</pre>
