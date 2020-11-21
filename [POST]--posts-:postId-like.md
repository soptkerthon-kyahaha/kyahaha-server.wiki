## [POST] 좋아요 기능 (김우영)

> 우영 - `Issue #2`

| 메소드 | 경로                | 짧은 설명                 |
| ------ | ------------------- | ------------------------- |
| POST   | /posts/:postId/like | 좋아요를 추가/제거합니다. |

## 요청 헤더

```http
Content-Type: application/json
```

## 요청 파라미터

| key    | 설명          | 타입 | 비고     |
| ------ | ------------- | ---- | -------- |
| postId | 게시글 아이디 | INT  | Non-NULL |

## 요청 바디

| key    | 설명        | 타입 | 비고     |
| ------ | ----------- | ---- | -------- |
| UserId | 유저 아이디 | INT  | Non-NULL |

## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "게시글 좋아요 성공",
    "data": {
        "UserId": "1",
        "PostId": "2",
        "updatedAt": "2020-11-21T16:03:11.658Z",
        "createdAt": "2020-11-21T16:03:11.658Z"
    }
}
```

```json
{
    "status": 200,
    "success": true,
    "message": "게시글 좋아요 취소하기 성공",
    "data": {
        "UserId": "1",
        "PostId": "2",
        "updatedAt": "2020-11-21T16:03:11.658Z",
        "createdAt": "2020-11-21T16:03:11.658Z"
    }
}
```

### 실패

- 입력값에 NULL VALUE

```json
{
    "status": 400,
    "success": false,
    "message": "게시글 좋아요 실패"
}
```

```json
{
    "status": 400,
    "success": false,
    "message": "게시글 좋아요 취소하기 실패"
}
```



- 서버 내부 에러

```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```

