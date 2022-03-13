# Quant

[목차]
* [get all quants](#get-all-quants) : 전체 퀀트모델 조회
* [get a quant detail](#get-a-quant-detail) : 퀀트모델 상세 정보
* [create quant](#create-quant) : 퀀트모델 생성하기
* [delete quant](#delete-quant) : 퀀트모델 삭제하기
* [edit quant](#edit-quant) : 퀀트모델 수정하기




---



## get all quants
전체 퀀트모델 조회
### 1. HTTP method
`
post
`<br>
### 2. Path <br>
`
{{path}}/v1/quants?page=3&per_page=10&order=profit_rate
` <br>
### 3. Request Header<br>
|info|content|
|---|---|
|Content-Type|application/json|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

### 4. Query Params
|info|content|
|---|---|
|page|3<p>페이지 번호|
|per_page|10<p>페이지당 퀀트모델 개수|
|order|profit_rate<p>정렬 기준|

### 5. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request GET '{{path}}/v1/quants' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {{access_token}}'
</pre>
[ Response ]
<pre>
{
    "count": 6,
    "quants": [
        {
            "user_id": 2,
            "name": "ex4",
            "profit_rate": 0,
            "description": "ex4"
        },
        {
            "user_id": 3,
            "name": "ex5",
            "profit_rate": 0,
            "description": "ex5"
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
        },
        {
            "user_id": 7,
            "name": "ex10",
            "profit_rate": 0,
            "description": "ex10"
        },
        {
            "user_id": 7,
            "name": "ex11",
            "profit_rate": 0,
            "description": "ex11"
        }
    ]
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|404|
</details>




---



## get a quant detail
퀀트모델 상세 정보
### 1. HTTP method
`
get
`<br>
### 2. Path <br>
`
{{path}}/v1/quants/quant?quant_id=5&fields=name,profit_rate,etc
` <br>
### 3. Request Header<br>
|info|content|
|---|---|
|Content-Type|application/json|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

### 4. Query Params
|info|content|
|---|---|
|quant_id|5<p>퀀트모델의 id|
|fields|name,profit_rate,etc|

### 5. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request GET '{{path}}/v1/quants/quant?quant_id=5' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {{access_token}}'
</pre>
[ Response ]
<pre>
{
    "user_id": 1,
    "name": "ex1",
    "profit_rate": 0,
    "description": "ex1"
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|62|
</details>




---



## create quant
퀀트모델 생성하기
### 1. HTTP method
`
post
`<br>
### 2. Path <br>
`
{{path}}/v1/quants/quant
` <br>
### 3. Request Header<br>
|info|content|
|---|---|
|Content-Type|application/json|
|Authorization|Bearer {{access_token}}<p>Bearer {jwt access-token}|

**[ body ]**<br>
<pre>
{
    "name": "ex16",
    "description": "ex16 description"
}
</pre>

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request POST '{{path}}/v1/quants/quant' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "name": "ex16",
    "description": "ex16 description"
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
|Content-Length|34|
</details>

<details>
<summary>Success - no description</summary><br>
[ Request ]
<pre>
curl --location -g --request POST '{{path}}/v1/quants/quant' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "name": "ex17"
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
<summary>Failed - duplicated name</summary><br>
[ Request ]
<pre>
curl --location -g --request POST '{{path}}/v1/quants/quant' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "name": "ex16",
    "description": "ex16 description"
}'
</pre>
[ Response ]
<pre>
{
    "message": "error while creating quant: Error 1062: Duplicate entry 'ex16' for key 'quants.name'"
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|98|
</details>

<details>
<summary>Failed - no name</summary><br>
[ Request ]
<pre>
curl --location -g --request POST '{{path}}/v1/quants/quant' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "description": "ex16 description"
}'
</pre>
[ Response ]
<pre>
{
    "message": "error while creating quant: Error 1364: Field 'name' doesn't have a default value"
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|95|
</details>




---



## delete quant
퀀트모델 삭제하기
### 1. HTTP method
`
del
`<br>
### 2. Path <br>
`
{{path}}/v1/quants/quant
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
    "quant_id": 5
}
</pre>

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request DELETE '{{path}}/v1/quants/quant' \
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

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
</details>

<details>
<summary>Failed - no permission</summary><br>
[ Request ]
<pre>
curl --location -g --request DELETE '{{path}}/v1/quants/quant' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "quant_id": 5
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



## edit quant
퀀트모델 수정하기
### 1. HTTP method
`
patch
`<br>
### 2. Path <br>
`
{{path}}/v1/quants/quant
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
    "name": "이름123",
    "description": "전략 설명 테스팅"
}
</pre>

### 4. Example
<details>
<summary>Request Success</summary><br>
[ Request ]
<pre>
curl --location -g --request PATCH '{{path}}/v1/quants/quant' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "quant_id": 2,
    "name": "이름13",
    "description": "전략 설명 테스팅"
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
<summary>Fail - no exist quant</summary><br>
[ Request ]
<pre>
curl --location -g --request PATCH '{{path}}/v1/quants/quant' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "quant_id": 3, // deleted
    "name": "이름123",
    "description": "전략 설명 테스팅"
}'
</pre>
[ Response ]
{
    "message": "error while getting object: record not found"
}
</pre>

|info|content|
|---|---|
|Content-Type|application/json; charset=utf-8|
|Date|Fri, 04 Feb 2022 05:06:10 GMT|
|Content-Length|58|
</details>

<details>
<summary>Failed - no permission</summary><br>
[ Request ]
<pre>
curl --location -g --request PATCH '{{path}}/v1/quants/quant' \
--header 'Authorization: Bearer {{access_token}}' \
--data-raw '{
    "quant_id": 5,
    "name": "이름123",
    "description": "전략 설명 테스팅"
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