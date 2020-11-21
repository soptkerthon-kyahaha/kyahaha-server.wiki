## [GET] 모든 포스트 조회 (김우영)

> 우영 - `Issue #2`

| 메소드 | 경로    | 짧은 설명               |
| ------ | ------- | ----------------------- |
| GET    | /posts/ | 모든 post를 조회합니다. |

## 요청 헤더

```http
Content-Type: application/json
```

## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "전체 게시글 조회 성공",
    "data": []
}
```

### 실패

- 서버 내부 에러

```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```

