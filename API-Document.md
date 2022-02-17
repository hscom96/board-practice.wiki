# 1) 게시글 관련
## [GET] 게시글 상세 조회 
  -  /article/{articleId}
  - response body
```java
{
  "message": "success",
  "code": 0,
  "value": {
    "article_id": "integer",
    "label": "String",
    "title": "String",
    "content": "String",
    "image": "String",
    "created_at": "timestamp",
    "created_by": "String",
    "modified_at": "timestamp",
    "modified_by": "String",
    "view_count": "integer",
    "like_cnt": "inetger",
    "sad_cnt": "inetger",
    "upset_cnt": "inetger",
    "comment_cnt": "integer"
  }
}
```

## [GET] 게시글 리스트 조회  
  -  /article?page={num}&size={num}
  - response body
```java
{
  "message": "success",
  "code": 0,
  "value": {
    "current_page": "integer",
    "total_page": "integer",
    "content": [
      {
        "article_id": "integer",
        "label": "String",
        "title": "String",
        "content": "String",
        "image": "String",
        "created_at": "timestamp",
        "created_by": "String",
        "modified_at": "timestamp",
        "modified_by": "String",
        "view_count": "integer",
        "like_cnt": "inetger",
        "sad_cnt": "inetger",
        "upset_cnt": "inetger",
        "comment_cnt": "integer"
      }
    ]
  }
}
```

## [POST] 게시글 등록 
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
- response body
```java
{
  "message": "success",
  "code": 0,
  "value": {
    "article_id": "integer",
    "label": "String",
    "title": "String",
    "content": "String",
    "image": "String",
    "created_at": "timestamp",
    "created_by": "String",
    "modified_at": "timestamp",
    "modified_by": "String",
    "view_count": "integer",
    "like_cnt": "inetger",
    "sad_cnt": "inetger",
    "upset_cnt": "inetger",
    "comment_cnt": "integer"
  }
}
```


## [PUT] 게시글 수정 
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
  - response body
```java
{
  "message": "success",
  "code": 0,
  "value": {
    "article_id": "integer",
    "label": "String",
    "title": "String",
    "content": "String",
    "image": "String",
    "created_at": "timestamp",
    "created_by": "String",
    "modified_at": "timestamp",
    "modified_by": "String",
    "view_count": "integer",
    "like_cnt": "inetger",
    "sad_cnt": "inetger",
    "upset_cnt": "inetger",
    "comment_cnt": "integer"
  }
}
```

## [DELETE] 게시글 삭제 
- /article/{articeId}
- header
   -  memberId


# 2) 댓글관련
## [GET] 댓글 리스트 조회 
- article/{articleId}/comment?page={num}&size={num}
## [POST] 댓글(+대댓글) 등록 
- article/{articleId}/comment?parentCommentId={parentCommentId}
- header
   -  memberId
- request body
```java
{
"content" : {String}
}
```
## [PUT] 댓글 수정 
- article/{articleId}/comment/{commentId}
- header
   -  memberId
- request body
```java
{
"content" : {String}
}
```
## [DELETE] 댓글 삭제 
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
