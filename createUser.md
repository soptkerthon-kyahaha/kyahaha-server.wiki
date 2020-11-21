## [POST] 유저 생성 (윤가영)

> 가영 - `Issue #1`

| 메소드 | 경로    | 짧은 설명          |
| ------ | ------- | ------------------ |
| POST   | /users/ | 유저를 생성합니다. |

## 요청 헤더

```http
Content-Type: application/json
```

## 요청 쿼리

| key      | 설명               | 타입   | 비고     |
| -------- | ------------------ | ------ | -------- |
| nickname | 사용자 랜덤 닉네임 | String | Non-NULL |
| part     | 사용자가 속한 파트 | String | Non-NULL |

## 응답 바디

없음..

### 성공

```json
{
    "status":200,
    "success": true,
    "message":"회원 가입 성공"
}
```

### 실패

- 입력값에 NULL VALUE

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
```

- 서버 내부 에러

```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```

