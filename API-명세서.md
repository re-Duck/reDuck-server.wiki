## 사용자

### 회원가입
```java
POST /user
```
- RequestBody { multipart/form-data }
```
signUpDto : {
    "userId":"abcd",
    "password":"qwe123as!",
    "name":"api docs",
    "email":"abcd@abcd.com",
    "company":"cnu",
    "developYear":{시작연도},
    "school":"cnu",
}
file: {이미지 파일}
```
- Response
```
Success : { status : 201 created }
```
```
Fail : 
{ 
    "code": "DataIntegrityViolationException",
    "message": "DataIntegrityViolationException(무결성제약조건 위반)"
    "status" : 400 Bad Request
}
{
    "code": "INTERNAL_SERVER_ERROR",
    "message": "Internal server error",
    "status" : 500 Internal Server Error  
}
```

### 아이디 중복 확인
```java
GET /user/duplicate/{userId}
```
- Response
```java
Success : { status : 200 ok }
- 아이디 중복 : { true }
- 아이디 중복 안됨 : { false }
```

### 회원탈퇴
```java
DELETE /user
```
- Header { type : Bearer Token }
```
{
"Authorization" : "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MyIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODA3MTQxNDEsImV4cCI6MTY4MDcxNDE3MX0.9vk4SHWp7Nfy2wIS59TuGH7qOCZeyt-wqNnTdQ3ZiGo"
}
```
- Response
```
Success : { status : 204 no content }
```

### 본인 정보 확인
```java
GET /user/me
```
- Header { type : Bearer Token }
```
{
"Authorization" : "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MyIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODA3MTQxNDEsImV4cCI6MTY4MDcxNDE3MX0.9vk4SHWp7Nfy2wIS59TuGH7qOCZeyt-wqNnTdQ3ZiGo"
}
```
- Response
```
Success : { status : 200 ok}
Response Body : {
    "userId": "test2",
    "name": "임동윤",
    "email": "zhfptm12@naver.com",
    "company": "NAVER",
    "companyEmail": "naver@naver.com",
    "companyEmailAuthentication": false,
    "school": "CNU",
    "schoolEmail": "cnu@cnu.ac.kr,
    "schoolEmailAuthentication": false,
    "developAnnual": "0",
    "userProfileImg": null,
    "posts": [
        {
            "postTitle": "the title",
            "postContentPath": null,
            "postOriginId": "post3",
            "postType": "qna",
            "postCreatedAt": "2023-04-25T22:23:43.57965",
            "postUpdatedAt": "2023-04-25T22:23:43.57965"
        },
        {
            "postTitle": "the title",
            "postContentPath": null,
            "postOriginId": "post11",
            "postType": "qna",
            "postCreatedAt": "2023-05-01T20:44:39.588915",
            "postUpdatedAt": "2023-05-01T20:44:39.588915"
        }
    ]
}
```
```
Fail : 
{ 
    "message": "ACCESS TOKEN 이 만료되었습니다.",
    "status" : 401 Unauthorizated
}
```

### 유저정보 확인
```java
GET /user/{userId}
```
- Header { type : Bearer Token }
```
{
"Authorization" : "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MyIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODA3MTQxNDEsImV4cCI6MTY4MDcxNDE3MX0.9vk4SHWp7Nfy2wIS59TuGH7qOCZeyt-wqNnTdQ3ZiGo"
}
```
- Response
```
Success : { status : 200 ok}
Response Body : {
    "userId": "test",
    "name": "김동훈",
    "email": "zhfptm12@naver.com",
    "company": "구글",
    "companyEmail": "zhfptm12@gmail.com",
    "companyEmailAuthentication": true,
    "school": "충남대학교",
    "schoolEmail": "zhfptm12@o.cnu.ac.kr",
    "schoolEmailAuthentication": false,
    "developAnnual": "4",
    "userProfileImg": {
        "uploadedFileName": "줌배경.png",
        "storagedFileName": "6345ad82-165a-4889-87ec-2855e21b75b9.png",
        "size": 3444434,
        "path": "C:\\reduckStorage\\6345ad82-165a-4889-87ec-2855e21b75b9.png"
    },
    "posts": [
        {
            "postTitle": "the title",
            "postContentPath": null,
            "postOriginId": "post1",
            "postType": null,
            "postCreatedAt": "2023-04-25T22:16:02.292868",
            "postUpdatedAt": "2023-04-25T22:16:02.292868"
        }
    ]
}
```
```
Fail : 
{ 
    "message": "ACCESS TOKEN 이 만료되었습니다.",
    "status" : 401 Unauthorizated
}
{
    "code": "USER_NOT_EXIST",
    "message": "User isn't exist",
    "status" : 400 Bad Request  
}
```

## 인증/인가

### 로그인
```java
POST /login
```
- RequestBody
```
{
    "userId" : "reduck",
    "password" : "abcd1234!"
}
```
- Response
```
Success : { status : 200 ok}
Response Body : 
{
    "userId": "test1",
    "name": "nugnod",
    "email": "1234@naver.com",
    "userProfileImg": {
        "uploadeFiledName": "증명사진.jpg",
        "storageFileName": "16a03947-b1d1-45a1-bcc2-225b0e113971.jpg",
        "size": 148272,
        "path": "C:\\reduckStorage\\16a03947-b1d1-45a1-bcc2-225b0e113971.jpg"
    },
    "accessToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MSIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODExMjczOTksImV4cCI6MTY4MTEyNzQ1OX0.2EIWvlmutyb_-XJr9AaNrAOnZGvxWLJ9kKCyfM2JzDs",
    "refreshToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MSIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODExMjczOTksImV4cCI6MTY4MjMzNjk5OX0.5Tml7XEsKrID_bDQSCb2GArTIIoD0e3wvYW4rCoEYZc"
}
```
```
Fail : 
{
    "code": "USER_NOT_EXIST",
    "message": "User isn't exist",
    "status" : 400 Bad Request  
}
{
    "code": "INVALID_PASSWORD",
    "message": "Invalid password",
    "status" : 400 Bad Request  
}
```

### Access 토큰 재발급
```java
GET /auth/token
```
- Header { type : Bearer Token } //refreshToken
```
{
"Authorization" : "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MyIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODA3MTQxNDEsImV4cCI6MTY4MDcxNDE3MX0.9vk4SHWp7Nfy2wIS59TuGH7qOCZeyt-wqNnTdQ3ZiGo"
}
```
- Response
```
Success : { status : 200 ok}
Response Body : 
accessToken : "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MSIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODExMjczOTksImV4cCI6MTY4MTEyNzQ1OX0.2EIWvlmutyb_-XJr9AaNrAOnZGvxWLJ9kKCyfM2JzDs"
```
```
Fail : 
{
    "code": "USER_NOT_EXIST",
    "message": "User isn't exist",
    "status" : 400 Bad Request  
}
```

### 회원가입 이메일 인증번호 요청
```java
POST /auth/email
```
- RequestBody
```
emailRequestDto: {
    "email" :"reduck@reduck.com"
}
```
- Response
```
Success : { status : 201 created}
```
```
Fail : 
{
    "status" 400 BAD REQUEST,
    "code": "INVALID_PARAMETER",
    "message": "Invalid Parameter Included",
    "errors": [
        {
            "field": "email",
            "message": "올바른 형식의 이메일 주소여야 합니다"
        }
    ]
}
```

### 회사, 학교 이메일 인증번호 요청
```java
POST /auth/email
```
- Header { type : Bearer Token }
```
{
"Authorization" : "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MyIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODA3MTQxNDEsImV4cCI6MTY4MDcxNDE3MX0.9vk4SHWp7Nfy2wIS59TuGH7qOCZeyt-wqNnTdQ3ZiGo"
}
```
- RequestBody
```
emailRequestDto: {
    "email" :"reduck@reduck.com"
}
```
- Response
```
Success : { status : 201 created}
```
```
Fail : 
{
    "status" 400 BAD REQUEST,
    "code": "INVALID_PARAMETER",
    "message": "Invalid Parameter Included",
    "errors": [
        {
            "field": "email",
            "message": "올바른 형식의 이메일 주소여야 합니다"
        }
    ]
}
```

### 회원가입 이메일 인증 요청
```java
POST /auth/email/user
```
- RequestBody
```
userEmailRequestDto: {
    "email" : "reduck@reduck.com",
    "number" : 123456
}
```
- Response
```
Success : { status : 200 ok}
```
```
Fail : 
{
    "status" 400 BAD REQUEST,
    "code": "AUTHENTICATON_NUMBER_NOT_MATCH",
    "message": "Email Authentication Number Is Not Match"
},
{
    "status" 400 BAD REQUEST,
    "code": "EXPIRED_AUTHENTICATION_NUMBER",
    "message": "Authentication Number Is Expired"
}
```

### 회사 이메일 인증 요청
```java
POST /auth/email/company
```
- Header { type : Bearer Token }
```
{
"Authorization" : "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MyIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODA3MTQxNDEsImV4cCI6MTY4MDcxNDE3MX0.9vk4SHWp7Nfy2wIS59TuGH7qOCZeyt-wqNnTdQ3ZiGo"
}
```
- RequestBody
```
companyEmailRequestDto: {
    "email" : "reduck@reduck.com",
    "number" : 123456
}
```
- Response
```
Success : { status : 200 ok}
```
```
Fail : 
{
    "status" 400 BAD REQUEST,
    "code": "AUTHENTICATON_NUMBER_NOT_MATCH",
    "message": "Email Authentication Number Is Not Match"
},
{
    "status" 400 BAD REQUEST,
    "code": "EXPIRED_AUTHENTICATION_NUMBER",
    "message": "Authentication Number Is Expired"
}
```

### 학교 이메일 인증 요청
```java
POST /auth/email/school
```
- Header { type : Bearer Token }
```
{
"Authorization" : "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MyIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODA3MTQxNDEsImV4cCI6MTY4MDcxNDE3MX0.9vk4SHWp7Nfy2wIS59TuGH7qOCZeyt-wqNnTdQ3ZiGo"
}
```
- RequestBody
```
schoolEmailRequestDto: {
    "email" : "reduck@reduck.com",
    "number" : 123456
}
```
- Response
```
Success : { status : 200 ok}
```
```
Fail : 
{
    "status" 400 BAD REQUEST,
    "code": "AUTHENTICATON_NUMBER_NOT_MATCH",
    "message": "Email Authentication Number Is Not Match"
},
{
    "status" 400 BAD REQUEST,
    "code": "EXPIRED_AUTHENTICATION_NUMBER",
    "message": "Authentication Number Is Expired"
}
```

## 게시글

### 게시글 작성
```java
POST /post
```
- Header { type : Bearer Token }
```
{
"Authorization" : "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MyIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODA3MTQxNDEsImV4cCI6MTY4MDcxNDE3MX0.9vk4SHWp7Nfy2wIS59TuGH7qOCZeyt-wqNnTdQ3ZiGo"
}
```
- RequestBody { multipart/form-data }
```
postDto : {
    "title" : "Sample",
    "postOriginId" : "abcd-qewe-brdg-ojdd",
    "postType" : "qna"
}
file: { 게시글 파일 text/html }
```
- Response
```
Success : { status : 201 created}
```
```
Fail : 
{
    "code": "INTERNAL_SERVER_ERROR",
    "message": "Internal server error",
    "status" : 500 Internal Server Error  
}
```

### 게시글 삭제
```java
Delet /post/{postOriginId}
```
- Header { type : Bearer Token }
```
{
"Authorization" : "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MyIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODA3MTQxNDEsImV4cCI6MTY4MDcxNDE3MX0.9vk4SHWp7Nfy2wIS59TuGH7qOCZeyt-wqNnTdQ3ZiGo"
}
```
- Response
```
Success : { status : 204 no content}
```
```
Fail : 
{
    "code": "POST_NOT_EXIST",
    "message": "Post isn't exist"
}
{
    "code": "NOT_AUTHORIZED",
    "message": "You Are Not Authorized"
}
```

### 이미지 저장
```java
POST /post/image
```
- Header { type : Bearer Token }
```
{
"Authorization" : "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MyIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODA3MTQxNDEsImV4cCI6MTY4MDcxNDE3MX0.9vk4SHWp7Nfy2wIS59TuGH7qOCZeyt-wqNnTdQ3ZiGo"
}
```
- RequestBody { multipart/form-data }
```
file: { 이미지 파일 }
```
- Response
```
Success : { status : 201 created}
Response Body : 
{
    "Path where the image is stored"
}
```
```
Fail : 
{
    "code": "INTERNAL_SERVER_ERROR",
    "message": "Internal server error",
    "status" : 500 Internal Server Error  
}
```

### 게시글 1개 조회
```java
GET /post/detail/{postOriginId}
```
- Header { type : Bearer Token }
```
{
"Authorization" : "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MyIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODA3MTQxNDEsImV4cCI6MTY4MDcxNDE3MX0.9vk4SHWp7Nfy2wIS59TuGH7qOCZeyt-wqNnTdQ3ZiGo"
}
```
- Response
```
Success : { status : 200 ok}
Response Body : 
{
    "postAuthorId": "test1",
    "postAuthorProfileimg": {
        "uploadeFiledName": "sign.png",
        "storageFileName": "4451894a-3f80-47f9-b05f-ebd9e470ac74.png",
        "size": 6631,
        "path": "C:\\reduckStorage\\4451894a-3f80-47f9-b05f-ebd9e470ac74.png"
    },
    "postAuthorName": "test2",
    "postTitle": "the title",
    "postContent": "hi",
    "postOriginId": "post1",
    "postType": "qna",
    "postCreatedAt": "2023-04-16T22:51:13.578428",
    "postUpdatedAt": "2023-04-16T22:51:13.578428",
    "comments": [
        {
            "commentAuthorId": "test1",
            "commentAuthorName": "test2",
            "commentAuthorProfileImg": {
                "uploadeFiledName": "sign.png",
                "storageFileName": "4451894a-3f80-47f9-b05f-ebd9e470ac74.png",
                "size": 6631,
                "path": "C:\\reduckStorage\\4451894a-3f80-47f9-b05f-ebd9e470ac74.png"
            },
            "commentContent": "this is comment",
            "commentOriginId": "comment1",
            "commentUpdatedAt": "2023-04-16T22:54:59.673308",
            "commentCreatedAt": "2023-04-16T22:54:59.673308"
        },
        {
            "commentAuthorId": "test1",
            "commentAuthorName": "test2",
            "commentAuthorProfileImg": {
                "uploadeFiledName": "sign.png",
                "storageFileName": "4451894a-3f80-47f9-b05f-ebd9e470ac74.png",
                "size": 6631,
                "path": "C:\\reduckStorage\\4451894a-3f80-47f9-b05f-ebd9e470ac74.png"
            },
            "commentContent": "this is comment@@@@@@",
            "commentOriginId": "comment2",
            "commentUpdatedAt": "2023-04-16T22:55:37.134786",
            "commentCreatedAt": "2023-04-16T22:55:37.134786"
        }
    ]
}
```
```
Fail : 
{
    "code": "INTERNAL_SERVER_ERROR",
    "message": "Internal server error",
    "status" : 500 Internal Server Error  
}
```

### 게시글 최신순으로 n개 조회 => 첫 메인에 보여질 최신 n개의 피드
```java
GET /post?postType={type}&page=1
```
- Header { type : Bearer Token }
```
{
"Authorization" : "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MyIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODA3MTQxNDEsImV4cCI6MTY4MDcxNDE3MX0.9vk4SHWp7Nfy2wIS59TuGH7qOCZeyt-wqNnTdQ3ZiGo"
}
```
- Response
```
Success : { status : 200 ok}
Response Body : 
[
    {
        "postAuthorId": "test1",
        "postAuthorProfileImg": {
            "uploadeFiledName": "증명사진.jpg",
            "storageFileName": "16a03947-b1d1-45a1-bcc2-225b0e113971.jpg",
            "size": 148272,
            "path": "C:\\reduckStorage\\16a03947-b1d1-45a1-bcc2-225b0e113971.jpg"
        },
        "postAuthorName": "nugnod",
        "postTitle": "testtesttesttse",
        "postContent": "123w@dasgfsf4",
        "postOriginId": "post7",
        "postType": "qna",
        "postCreatedAt": "2023-04-22T16:23:21.251824",
        "postUpdatedAt": "2023-04-22T16:23:21.251824",
        "comments": null
    },
    { ''' }, { ''' }
]

```
```
Fail : 
{
    "code": "INTERNAL_SERVER_ERROR",
    "message": "Internal server error",
    "status" : 500 Internal Server Error  
}
```

### postOriginId기준으로 최신의 n개의 게시글 조회 => 스크롤시 데이터 조회
```java
GET /post/{postOriginId}?postType={type}&page=1
```
- Header { type : Bearer Token }
```
{
"Authorization" : "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MyIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODA3MTQxNDEsImV4cCI6MTY4MDcxNDE3MX0.9vk4SHWp7Nfy2wIS59TuGH7qOCZeyt-wqNnTdQ3ZiGo"
}
```
- Response

```
Success : { status : 200 ok}
Response Body : 
[
    {
        "postAuthorId": "test1",
        "postAuthorProfileImg": {
            "uploadeFiledName": "증명사진.jpg",
            "storageFileName": "16a03947-b1d1-45a1-bcc2-225b0e113971.jpg",
            "size": 148272,
            "path": "C:\\reduckStorage\\16a03947-b1d1-45a1-bcc2-225b0e113971.jpg"
        },
        "postAuthorName": "nugnod",
        "postTitle": "testtesttesttse",
        "postContent": "123w@dasgfsf4",
        "postOriginId": "post5",
        "postType": "qna",
        "postCreatedAt": "2023-04-22T16:23:05.768284",
        "postUpdatedAt": "2023-04-22T16:23:05.768284",
        "comments": null
    },
    {
        "postAuthorId": "test1",
        "postAuthorProfileImg": {
            "uploadeFiledName": "증명사진.jpg",
            "storageFileName": "16a03947-b1d1-45a1-bcc2-225b0e113971.jpg",
            "size": 148272,
            "path": "C:\\reduckStorage\\16a03947-b1d1-45a1-bcc2-225b0e113971.jpg"
        },
        "postAuthorName": "nugnod",
        "postTitle": "testtesttesttse",
        "postContent": "123w@dasgfsf4",
        "postOriginId": "post4",
        "postType": "qna",
        "postCreatedAt": "2023-04-22T16:22:59.85114",
        "postUpdatedAt": "2023-04-22T16:22:59.85114",
        "comments": null
    },
    {
        "postAuthorId": "test1",
        "postAuthorProfileImg": {
            "uploadeFiledName": "증명사진.jpg",
            "storageFileName": "16a03947-b1d1-45a1-bcc2-225b0e113971.jpg",
            "size": 148272,
            "path": "C:\\reduckStorage\\16a03947-b1d1-45a1-bcc2-225b0e113971.jpg"
        },
        "postAuthorName": "nugnod",
        "postTitle": "testtesttesttse",
        "postContent": "123w@dasgfsf4",
        "postOriginId": "post3",
        "postType": "qna",
        "postCreatedAt": "2023-04-22T16:20:31.142379",
        "postUpdatedAt": "2023-04-22T16:20:31.142379",
        "comments": null
    }, { ''' }, { ''' }
]
```
```
Fail : 
{
    "code": "INTERNAL_SERVER_ERROR",
    "message": "Internal server error",
    "status" : 500 Internal Server Error  
}
```

## 댓글

### 댓글 작성
```java
POST /post/comment
```
- Header { type : Bearer Token }
```
{
"Authorization" : "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MyIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODA3MTQxNDEsImV4cCI6MTY4MDcxNDE3MX0.9vk4SHWp7Nfy2wIS59TuGH7qOCZeyt-wqNnTdQ3ZiGo"
}
```
- RequestBody
```
commentDto : {
    "content":"this is comment",
    "postOriginId":"post1",
    "commentOriginId":"comment1"
}
```
- Response
```
Success : { status : 201 created}
```
```
Fail : 
{
    "code": "INTERNAL_SERVER_ERROR",
    "message": "Internal server error",
    "status" : 500 Internal Server Error  
}
```

### 댓글 삭제
```java
Delet /post/comment/{commentOriginId}
```
- Header { type : Bearer Token }
```
{
"Authorization" : "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MyIsInJvbGVzIjpbeyJuYW1lIjoiUk9MRV9VU0VSIn1dLCJpYXQiOjE2ODA3MTQxNDEsImV4cCI6MTY4MDcxNDE3MX0.9vk4SHWp7Nfy2wIS59TuGH7qOCZeyt-wqNnTdQ3ZiGo"
}
```
- Response
```
Success : { status : 204 no content}
```
```
Fail : 
{
    "code": "COMMENT_NOT_EXIST",
    "message": "Comment isn't exist"
}
{
    "code": "NOT_AUTHORIZED",
    "message": "You Are Not Authorized"
}
```