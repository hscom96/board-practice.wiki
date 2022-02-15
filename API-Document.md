# 1) 게시글 관련
## 게시글 상세 조회 (GET)
  -  /article/{articleId}

## 게시글 리스트 조회 (GET) 
  -  /article?page={num}&size={num}

## 게시글 등록 (POST)
  - /article
  - header
    -  memberId
  - request body
```java
{
"title" : {String},
"content" : {String}
}
```


## 게시글 수정 (PUT)
- /article/{articeId}
- header
   -  memberId
- request body
```java
{
"title" : {String},
"content" : {String}
}
```

## 게시글 삭제 (DELETE)
- /article/{articeId}
- header
   -  memberId

# 2) 댓글관련
## 댓글 리스트 조회 (GET)
- article/{articleId}/comment?page={num}&size={num}
## 댓글(+대댓글) 등록 (POST)
- article/{articleId}/comment?parentCommentId={parentCommentId}
- header
   -  memberId
- request body
```java
{
"content" : {String}
}
```
## 댓글 수정 (PUT)
- article/{articleId}/comment/{commentId}
- header
   -  memberId
- request body
```java
{
"content" : {String}
}
```
## 댓글 삭제 (DELETE)
- article/{articleId}/comment/{commentId}
- header
   -  memberId

# 3) 반응하기 기능
## 반응하기 추가 (좋아요, 화나요..)
- article/{articleId}/reaction?type={type}

# 4) 회원가입
- /register
- request body
```java
{
"name":{String},
"userId":{String},
"password":{String}
}
```
# 5) 로그인
- /login

# 6) 알림 기능 
