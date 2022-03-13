# favorite quant

[목차]
* [like quant](#like-quant) : 퀀트모델 좋아요 누르기
* [unlike quant](#unlike-quant) : 퀀트모델 좋아요 취소
* [get favorite quants](#get-favorite-quants) : 좋아요 누른 퀀트모델 조회



---



## like quant
퀀트모델 좋아요 누르기
### 1. HTTP method
`
post
`<br>
### 2. Path <br>
`
{{path}}/v1/users/favorite-quants
` <br>
### 3. Request Header<br>
|info|content|
|---|---|
|Content-Type|application/json|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

**[ body ]**<br>
<pre>
{
    "quant_id": 9
}
</pre>

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request POST '{{path}}/v1/users/favorite-quants' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "quant_id": 9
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





---



## unlike quant
퀀트모델 좋아요 취소
### 1. HTTP method
`
del
`<br>
### 2. Path <br>
`
{{path}}/v1/users/favorite-quants
` <br>
### 3. Request Header<br>
|info|content|
|---|---|
|Content-Type|application/json|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

**[ body ]**<br>
<pre>
{
    "quant_id": 3
}
</pre>

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request DELETE '{{path}}/v1/users/favorite-quants' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "quant_id": 3
}'
</pre>
[ Response ]
<pre>
No response body<p>
This request doesn't return any response body.
</pre>
</details>




---



## get favorite quants
좋아요 누른 퀀트모델 조회
### 1. HTTP method
`
get
`<br>
### 2. Path <br>
`
{{path}}/v1/users/favorite-quants
` <br>
### 3. Request Header<br>
|info|content|
|---|---|
|Content-Type|application/json|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

### 4. Query Params
|info|content|
|---|---|
|page|1<p>페이지 번호|
|per_page|10<p>페이지당 보여줄 퀀트모델 개수|
|order|profit_rate<p>정렬 기준|
|-fields|id<p>제외할 필드|

### 5. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request GET '{{path}}/v1/users/favorite-quants' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {{access_token}}'
</pre>
[ Response ]
<pre>
{
    "count": 4,
    "quants": [
        {
            "user_id": 1,
            "name": "ex1",
            "profit_rate": 0,
            "description": "ex1"
        },
        {
            "user_id": 1,
            "name": "ex3",
            "profit_rate": 0,
            "description": "ex3"
        },
        {
            "user_id": 3,
            "name": "ex6",
            "profit_rate": 0,
            "description": "ex6"
        },
        {
            "user_id": 7,
            "name": "ex9",
            "profit_rate": 0,
            "description": "ex9"
        }
    ]
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|274|
</details>
