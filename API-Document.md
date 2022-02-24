# 1) 게시글 관련
## [GET] 게시글 상세 조회 

### path
/article/{articleId}

### response body
```json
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
    "created_by_id": "Integer",
    "modified_at": "timestamp",
    "modified_by": "String",
    "modified_by_id": "Integer",
    "view_count": "integer",
    "like_cnt": "inetger",
    "sad_cnt": "inetger",
    "upset_cnt": "inetger",
    "comment_cnt": "integer",
    "is_like" : "boolean",
    "is_sad" : "boolean",
    "is_upset" : "boolean"
  }
}
```

## [GET] 게시글 리스트 조회  

### path
- /article?page={num}&size={num}

### response body
```json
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
        "created_by_id": "Integer",
        "modified_at": "timestamp",
        "modified_by": "String",
        "modified_by_id": "Integer",
        "view_count": "integer",
        "like_cnt": "inetger",
        "sad_cnt": "inetger",
        "upset_cnt": "inetger",
        "comment_cnt": "integer",
        "is_like" : "boolean",
        "is_sad" : "boolean",
        "is_upset" : "boolean"
      }
    ]
  }
}
```

## [POST] 게시글 등록 

### path
- /article 

### header
- userId

### request body
```json
{
"title" : "String",
"content" : "String"
}
```

### response body
```json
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
    "created_by_id": "Integer",
    "modified_at": "timestamp",
    "modified_by": "String",
    "modified_by_id": "Integer",
    "view_count": "integer",
    "like_cnt": "inetger",
    "sad_cnt": "inetger",
    "upset_cnt": "inetger",
    "comment_cnt": "integer"
  }
}
```


## [PUT] 게시글 수정 

### path
- /article/{articeId}

### header
-  userId
 
### request body
```json
{
"title" : "String",
"content" : "String"
}
```

### response body
```json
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
    "created_by_id": "Integer",
    "modified_at": "timestamp",
    "modified_by": "String",
    "modified_by_id": "Integer",
    "view_count": "integer",
    "like_cnt": "inetger",
    "sad_cnt": "inetger",
    "upset_cnt": "inetger",
    "comment_cnt": "integer"
  }
}
```

## [DELETE] 게시글 삭제 

### path
- /article/{articeId}

### header
 -  userId
   
### response body
```json
{
  "message": "success",
  "code": 0
}
```


# 2) 댓글관련
## [GET] 댓글 리스트 조회 

### path
- article/{articleId}/comment?page={num}&size={num}

### response body
```json
{
  "message": "success",
  "code": 0,
  "value": {
    "current_page": "integer",
    "total_page": "integer",
    "content": [
      {
        "comment_id" : "Integer",
        "parent_id" : "Integer",
        "article_id" : "Integer",
        "content" : "String",
        "created_at": "timestamp",
        "created_by": "String",
        "created_by_id": "Integer", 
        "modified_at": "timestamp",
        "modified_by": "String",
        "modified_by_id": "Integer",
      }
    ]
  }
}
```


## [POST] 댓글(+대댓글) 등록 
### path
- article/{articleId}/comment

### header
-  userId
   
 
### request body
```json
{
"content" : "String"
"parentId" : "Integer"
}
```

### response body
```json
{
  "message": "success",
  "code": 0,
  "value": {
    "comment_id": "Integer",
    "parent_id": "Integer",
    "article_id": "Integer",
    "content": "String",
    "created_at": "timestamp",
    "created_by": "String",
    "created_by_id": "Integer",
    "modified_at": "timestamp",
    "modified_by": "String",
    "modified_by_id": "Integer",
  }
}
```



## [PUT] 댓글 수정 
### path
- article/{articleId}/comment/{commentId}

### header
-  userId

### request body
```json
{
"content" : "String"
}
```

### response body
```json
{
  "message": "success",
  "code": 0,
  "value": {
    "comment_id": "Integer",
    "parent_id": "Integer",
    "article_id": "Integer",
    "content": "String",
    "created_at": "timestamp",
    "created_by": "String",
    "created_by_id": "Integer",
    "modified_at": "timestamp",
    "modified_by": "String",
    "modified_by_id": "Integer",
  }
}
```


## [DELETE] 댓글 삭제 
### path
- article/{articleId}/comment/{commentId}

### header
   -  userId

### response body
```json
{
  "message": "success",
  "code": 0
}
```
   

# 3) 반응하기 기능

## [POST] 반응하기 추가 (좋아요, 화나요..)

### path
- /reaction/article/{articleId}?type={type}

### header
   -  userId

### response body
```json
{
  "message": "success",
  "code": 0,
  "value": {
    "article_id": "integer",
    "type" : "integer",
    "created_at": "timestamp",
    "created_by": "String",
    "created_by_id": "Integer",
  }
}
```
### 기타
1) type 허용값
- upset : 화나요
- sad : 슬퍼요
- like : 좋아요

## [DELETE] 반응하기 취소(좋아요, 화나요..)

### path
- /reaction/article/{articleId}?type={type}

### header
   -  userId

### response body
```json
{
  "message": "success",
  "code": 0
}
```
### 기타
1) type 허용값
- upset : 화나요
- sad : 슬퍼요
- like : 좋아요

## [GET] 반응하기 여부 확인
### path
- /reaction/article/{articleId}/isReact

### header
   -  userId

### response body
```json
{
    "data": {
        "sad": "boolean",
        "liked": "boolean",
        "upset": "boolean"
    },
    "code": 200,
    "message": "success"
}
```


# 4) [POST] 회원가입

### path
- /member/register

### request body
```json
{
    "name":"String",
    "user_name":"String",
    "password":"String"
}
```
### response body
```json
{
    "message": "success",
    "code": 0,
    "value": {
        "user_id": "integer",
        "name" : "String",
        "user_name" : "String"
    }
}
```

# 5) [POST] 로그인
### path
- /member/login
### request body
```json
{
    "user_name":"String",
    "password":"String"
}
```
### response body
```json
{
    "message": "success",
    "code": 0,
    "value": {
        "user_id": "integer",
        "name" : "String",
        "user_name" : "String"
    }
}
```