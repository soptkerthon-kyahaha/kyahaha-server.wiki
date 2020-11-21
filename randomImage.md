## [GET] 랜덤 이미지 전달 (윤가영)

> 가영 `Issue #2`

| 메소드 | 경로      | 짧은 설명                                   |
| ------ | --------- | ------------------------------------------- |
| GET    | /healings | 랜덤으로 선택된 힐링 이미지url을 반환합니다 |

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
    "message": "Random image success",
    "data": "https://sopt-27-wooyeong.s3.ap-northeast-2.amazonaws.com/images/soptkerthon/healing/image002.jpg"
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

