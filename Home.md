# 이코노미쿠스 API v1

## [ Preview ]
* [Authentication](https://github.com/economicus/economicus-be/wiki/Authentication-page) : 사용자 인증 관련 API
* [User](https://github.com/economicus/economicus-be/wiki/User-page) : 사용자 관련 API
* [Quant](https://github.com/economicus/economicus-be/wiki/Quant-page) : 퀀트 모델 관련 API
* [Comment & Reply](https://github.com/economicus/economicus-be/wiki/Comment-&-Reply-page) : 퀀트 모델의 댓글 및 대댓글 관련 API

## [ View Details ]
<details>
<summary>Authentication : 사용자 인증 관련 API</summary><br>

- [Authentication](https://github.com/economicus/economicus-be/wiki/Authentication-page) : 사용자 인증 관련 API
    - register : 회원가입
    - login : 사용자 로그인
    - logout : 사용자 로그아웃
    - refresh-token : 토큰 재발급

</details>


<details>
<summary>User : 사용자 관련 API</summary><br>

* [User](https://github.com/economicus/economicus-be/wiki/User-page)
    * [Follow](https://github.com/economicus/economicus-be/wiki/Follow-page) : 사용자간 팔로우 API
        * follow : 다른 사용자 팔로우
        * get follwings : 자신이 팔로우 하고 있는 사용자 조회
        * unfollow : 팔로우 하고 있는 사용자 언팔로우
        * get followers : 나를 팔로우 하는 사용자 조회
    * [favorite quant](https://github.com/economicus/economicus-be/wiki/Favorite-quant-page) : 퀀트 모델 좋아요 관련 API
        * like quant : 퀀트모델 좋아요 누르기
        * unlike quant : 퀀트모델 좋아요 취소
        * get favorite quants : 좋아요 누른 퀀트모델 조회
    * get user : 사용자의 상세 정보
    * get all users : 전체 사용자 조회
    * delete user : 사용자 삭제
    * edit user profile : 사용자 정보 변경
    * upload user profile image : 사용자 프로필 이미지 업로드
    * update password : 사용자 비밀번호 변경

</details>


<details>
<summary>Quant : 퀀트 모델 관련 API</summary><br>

* [Quant](https://github.com/economicus/economicus-be/wiki/Quant-page)
    * get all quants : 전체 퀀트모델 조회
    * get a quant detail : 퀀트모델 상세 정보
    * create quant : 퀀트모델 생성하기
    * delete quant : 퀀트모델 삭제하기
    * edit quant : 퀀트모델 수정하기
</details>


<details>
<summary>Comment & Reply : 퀀트 모델의 댓글 및 대댓글 관련 API</summary><br>

* [Comment & Reply](https://github.com/economicus/economicus-be/wiki/Comment-&-Reply-page)
    * [comment](https://github.com/economicus/economicus-be/wiki/Comment-page) : 댓글 관련 API
        * write comment : 퀀트모델에 댓글 달기
        * delete comment : 작성한 댓글 삭제
        * edit comment : 작성한 댓글 수정
    * [reply](https://github.com/economicus/economicus-be/wiki/Reply-page) : 대댓글 관련 API
        * write reply : 댓글에 대댓글 달기
        * delete reply : 작성한 대댓글 삭제
        * edit reply : 작성한 대댓글 수정
    * get quant's comments and replies : 퀀트모델 댓글과 대댓글 조회하기

</details>