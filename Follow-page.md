# 사용자간 Follow

[목차]
* [follow](#follow) : 다른 사용자 팔로우
* [get follwings](#get-follwings) : 자신이 팔로우 하고 있는 사용자 조회
* [unfollow](#unfollow) : 팔로우 하고 있는 사용자 언팔로우
* [get followers](#get-followers) :  나를 팔로우 하는 사용자 조회
---



## follow
다른 사용자 팔로우
### 1. HTTP method
`
post
`<br>
### 2. Path <br>
`
{{path}}/v1/users/followings
` <br>
### 3. Request Header<br>
|info|content|
|---|---|
|Content-Type|application/json|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

Content type : application/json <br>
**[ body ]**<br>
<pre>
{
    "follower_id": "2"
}
</pre>

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request POST '{{path}}/v1/users/followings' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "follower_id": "2"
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



## get follwings
자신이 팔로우 하고 있는 사용자 조회
### 1. HTTP method
`
get
`<br>
### 2. Path <br>
`
{{path}}/v1/users/followings
` <br>
### 3. Request Header<br>
|info|content|
|---|---|
|Content-Type|application/json|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request GET '{{path}}/v1/users/followings' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {{access_token}}'
</pre>
[ Response ]
<pre>
{
    "count": 5,
    "followings": [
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
        },
        {
            "name": "ex02",
            "email": "ex02@student.42seoul.kr",
            "profile": {
                "user_id": 3,
                "nickname": "ex02",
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
        },
        {
            "name": "ex04",
            "email": "ex04@student.42seoul.kr",
            "profile": {
                "user_id": 5,
                "nickname": "ex04",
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
        },
        {
            "name": "ex06",
            "email": "ex06@student.42seoul.kr",
            "profile": {
                "user_id": 7,
                "nickname": "ex06",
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
        },
        {
            "name": "이름",
            "email": "ex10@student.42seoul.kr",
            "profile": {
                "user_id": 10,
                "nickname": "ex10",
                "profile_image": "photo/no_image.png",
                "birth": "2000-01-10T09:00:00+09:00",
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
    ]
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|1309|
</details>





---



## unfollow
팔로우 하고 있는 사용자 언팔로우
### 1. HTTP method
`
del
`<br>
### 2. Path <br>
`
{{path}}/v1/users/followings
` <br>
### 3. Request Header<br>
|info|content|
|---|---|
|Content-Type|application/json|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|


Content type : application/json <br>
**[ body ]**<br>
<pre>
{
    "user_id": 5
}
</pre>

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request DELETE '{{path}}/v1/users/followings' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "user_id": 5
}'
</pre>
[ Response ]
<pre>
No response body
This request doesn't return any response body.
</pre>

|info|content|
|---|---|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|0|
</details>




---



## get followers
나를 팔로우 하는 사용자 조회
### 1. HTTP method
`
get
`<br>
### 2. Path <br>
`
{{path}}/v1/users/followers
` <br>
### 3. Request Header<br>
|info|content|
|---|---|
|Content-Type|application/json|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request GET '{{path}}/v1/users/followers' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {{access_token}}'
</pre>
[ Response ]
<pre>
{
    "count": 3,
    "users": [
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
        },
        {
            "name": "ex03",
            "email": "ex03@student.42seoul.kr",
            "profile": {
                "user_id": 4,
                "nickname": "ex03",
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
        },
        {
            "name": "ex04",
            "email": "ex04@student.42seoul.kr",
            "profile": {
                "user_id": 5,
                "nickname": "ex04",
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
    ]
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|789|
</details>
