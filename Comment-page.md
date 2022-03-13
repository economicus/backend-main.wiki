# Comment page

[목차]
* [write comment](#write-comment) : 퀀트모델에 댓글 달기
* [delete comment](#delete-comment) : 작성한 댓글 삭제
* [edit comment](#edit-comment) : 작성한 댓글 수정





---



## write comment
퀀트모델에 댓글달기
### 1. HTTP method
`
post
`<br>
### 2. Path <br>
`
{{path}}/v1/comments
` <br>
### 3. Request Header<br>
|info|content|
|---|---|
|Content-Type|application/json|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

**[ body ]**<br>
<pre>
{
    "quant_id": 5,
    "content": "댓글 테스팅중6"
}
</pre>

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request POST '{{path}}/v1/comments' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "quant_id": 2,
    "content": "댓글 테스팅중"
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
<summary>Failed - not exist quant</summary><br>
[ Request ]
<pre>
curl --location -g --request POST '{{path}}/v1/comments' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "quant_id": 3, // deleted
    "content": "댓글 테스팅중"
}'
</pre>
[ Response ]
<pre>
{
    "message": "error while creating comment"
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|42|
</details>





---



## delete comment
작성한 댓글 삭제
### 1. HTTP method
`
del
`<br>
### 2. Path <br>
`
{{path}}/v1/comments
` <br>
### 3. Request Header<br>
|info|content|
|---|---|
|Content-Type|application/json|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

**[ body ]**<br>
<pre>
{
    "comment_id": 1
}
</pre>

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request DELETE '{{path}}/v1/comments' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "comment_id": 1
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
curl --location -g --request DELETE '{{path}}/v1/comments' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "comment_id": 4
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



## edit comment
작성한 댓글 수정
### 1. HTTP method
`
patch
`<br>
### 2. Path <br>
`
{{path}}/v1/comments
` <br>
### 3. Request Header<br>
|info|content|
|---|---|
|Content-Type|application/json|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

**[ body ]**<br>
<pre>
{
    "comment_id": 1,
    "content": "댓글 수정"
}
</pre>

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request PATCH '{{path}}/v1/comments' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "comment_id": 1,
    "content": "댓글 수정"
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
<summary>Failed - no comment id</summary><br>
[ Request ]
<pre>
curl --location -g --request PATCH '{{path}}/v1/comments' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "content": "댓글 수정"
}'
</pre>
[ Response ]
<pre>
{
    "message": "error while getting object: empty object"
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|54|
</details>
