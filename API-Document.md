# 게시글 관련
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

