# Comment & Reply page

[목차]
* [comment](https://github.com/economicus/economicus-be/wiki/Comment-page) : 댓글 관련 API
* [reply](https://github.com/economicus/economicus-be/wiki/Reply-page) : 대댓글 관련 API
* [get quant's comments and replies](#get-quant's-comments-and-replies) : 퀀트모델 댓글과 대댓글 조회하기




---



## get quant's comments and replies
퀀트모델 댓글과 대댓글 조회하기
### 1. HTTP method
`
get
`<br>
### 2. Path <br>
`
{{path}}/v1/comments/replies?quant_id=2
` <br>
### 3. Request Header<br>
|info|content|
|---|---|
|Content-Type|application/json|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

### 4. Query Params
|info|content|
|---|---|
|quant_id|2|

### 5. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request GET '{{path}}/v1/comments/replies?quant_id=2' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {{access_token}}'
</pre>
[ Response ]
<pre>
[
    {
        "user_id": 1,
        "quant_id": 2,
        "content": "댓글 수정",
        "replies": [
            {
                "comment_id": 1,
                "user_id": 1,
                "content": "대댓글 수정 테스트"
            },
            {
                "comment_id": 1,
                "user_id": 2,
                "content": "대댓글 테스팅"
            },
            {
                "comment_id": 1,
                "user_id": 2,
                "content": "대댓글 테스팅"
            },
            {
                "comment_id": 1,
                "user_id": 3,
                "content": "대댓글 테스팅"
            },
            {
                "comment_id": 1,
                "user_id": 3,
                "content": "대댓글 테스팅"
            }
        ]
    },
    {
        "user_id": 1,
        "quant_id": 2,
        "content": "댓글 테스팅중",
        "replies": [
            {
                "comment_id": 3,
                "user_id": 3,
                "content": "대댓글 테스팅"
            },
            {
                "comment_id": 3,
                "user_id": 1,
                "content": "대댓글 테스팅"
            },
            {
                "comment_id": 3,
                "user_id": 6,
                "content": "대댓글 테스팅"
            },
            {
                "comment_id": 3,
                "user_id": 1,
                "content": "대댓글 테스팅"
            }
        ]
    }
]
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|693|
</details>
