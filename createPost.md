## [POST] 포스트 생성 (김우영)

> 우영 - `Issue #1`

| 메소드 | 경로    | 짧은 설명          |
| ------ | ------- | ------------------ |
| POST   | /posts/ | post를 생성합니다. |

## 요청 헤더

```http
Content-Type: application/json
```

## 요청 쿼리

| key      | 설명               | 타입   | 비고     |
| -------- | ------------------ | ------ | -------- |
| title    | 글의 제목          | String | Non-NULL |
| contents | 글의 내용          | String | Non-NULL |
| nickname | 사용자 랜덤 닉네임 | String | Non-NULL |

## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "게시글 생성 성공",
    "data": {
        "id": 2,
        "title": "amazing",
        "contents": "amazing contents",
        "updatedAt": "2020-11-21T16:01:13.915Z",
        "createdAt": "2020-11-21T16:01:13.915Z"
    }
}
```

### 실패

- 입력값에 NULL VALUE

```json
{
    "status": 400,
    "success": false,
    "message": "게시글 생성 실패"
}
```

- 서버 내부 에러

```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```

