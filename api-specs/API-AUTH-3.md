# [API-AUTH-3] 토큰 재발급

## 1. 기본 정보

- **Method**: `POST`
- **Endpoint**: `/api/auth/refresh`
- **통신 방식**: REST
- **인증 필요**: N
- **Success Status**: `200`

## 2. Request 사양

### Header
{
  "Content-Type": "application/json",
  "Accept-Language": "ko",
  "X-App-Version": "{appVersion}"
}

### Request Body
```json
{
  "refreshToken": "string"
}
```

## 3. Response 사양

### 성공 응답 (Status 200)
```json
{
  "status": 200,
  "message": "토큰 재발급 성공",
  "data": {
    "accessToken": "string",
    "refreshToken": "string"
  }
}
```

### Error Codes
401: refresh token 만료/무효
426: 지원하지 않는 앱 버전
500: 서버 오류

### 실패 응답
```json
{
  "status": 401,
  "message": "Refresh Token이 유효하지 않거나 만료되었습니다.",
  "data": null
}
```

## 4. 상세 내용 및 예외 케이스

## 토큰 전달 및 갱신

- JSON 본문의 `refreshToken`을 우선한다. 본문에 값이 없으면 `Authorization: Bearer {refreshToken}` 헤더로 전달할 수 있다. 갱신 토큰이 없거나 유효하지 않으면 HTTP `401`을 반환한다.
- 성공 시 새 `accessToken`과 `refreshToken`을 함께 반환한다. 웹 세션은 두 토큰을 새 값으로 교체한다.
- 앱과 웹의 독립 세션을 지원할 경우, BE의 갱신 토큰 저장과 회전 범위를 세션 단위로 보완한다.
