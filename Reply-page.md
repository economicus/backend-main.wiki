# Reply page

[목차]
* [write reply](#write-reply) : 댓글에 대댓글 달기
* [delete reply](#delete-reply) : 작성한 대댓글 삭제
* [edit reply](#edit-reply) :  작성한 대댓글 수정




---



## write reply
댓글에 대댓글 달기
### 1. HTTP method
`
post
`<br>
### 2. Path <br>
`
{{path}}/v1/comments/replies
` <br>
### 3. Request Header<br>
{{path}}/v1/comments/replies

**[ body ]**<br>
<pre>
{
    "comment_id": 1,
    "content": "대댓글 테스팅"
}
</pre>

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request POST '{{path}}/v1/comments/replies' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "comment_id": 1,
    "content": "대댓글 테스팅"
}'
</pre>
[ Response ]
<pre>
null
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|4|
</details>

<details>
<summary>Failed - not exist comment</summary><br>
[ Request ]
<pre>
curl --location -g --request POST '{{path}}/v1/comments/replies' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "comment_id": 2,
    "content": "대댓글 테스팅"
}'
</pre>
[ Response ]
<pre>
{
    "message": "error while creating reply"
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|40|
</details>





---



## delete reply
작성한 대댓글 삭제
### 1. HTTP method
`
del
`<br>
### 2. Path <br>
`
{{path}}/v1/comments/replies
` <br>
### 3. Request Header<br>
|info|content|
|---|---|
|Content-Type|application/json|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

**[ body ]**<br>
<pre>
{
    "reply_id": 3
}
</pre>

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request DELETE '{{path}}/v1/comments/replies' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "reply_id": 1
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

<details>
<summary>Failed - no permission</summary><br>
[ Request ]
<pre>
curl --location -g --request DELETE '{{path}}/v1/comments/replies' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "reply_id": 3
}'
</pre>
[ Response ]
<pre>
{
    "message": "permission denied"
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|31|
</details>





---



## edit reply
작성한 대댓글 수정
### 1. HTTP method
`
patch
`<br>
### 2. Path <br>
`
{{path}}/v1/comments/replies
` <br>
### 3. Request Header<br>
|info|content|
|---|---|
|Content-Type|application/json|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

**[ body ]**<br>
<pre>
{
    "reply_id": 3,
    "content": "대댓글 수정 테스트"
}
</pre>

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request PATCH '{{path}}/v1/comments/replies' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "reply_id": 1,
    "content": "대댓글 수정 테스트"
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

<details>
<summary>Failed - no permission</summary><br>
[ Request ]
<pre>
curl --location -g --request PATCH '{{path}}/v1/comments/replies' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "reply_id": 3,
    "content": "대댓글 수정 테스트"
}'
</pre>
[ Response ]
<pre>
{
    "message": "permission denied"
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|31|
</details>