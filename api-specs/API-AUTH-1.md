# [API-AUTH-1] Google OAuth 로그인

## 1. 기본 정보

- **Method**: `POST`
- **Endpoint**: `/api/auth/google`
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
  "code": "string",
  "redirectUri": "string"
}
```

## 3. Response 사양

### 성공 응답 (Status 200)
```json
{
  "status": 200,
  "message": "로그인 성공",
  "data": {
    "user": {
      "userId": "string(UUID)",
      "provider": "google",
      "email": "string|null",
      "displayName": "string|null",
      "profileImageUrl": "string|null",
      "status": "active",
      "lastLoginAt": "string(ISO-8601)"
    },
    "doOnboarding": "boolean",
    "recentCourseId": "string(UUID)|null",
    "accessToken": "string",
    "refreshToken": "string"
  }
}
```

### Error Codes
400: 유효하지 않은 Google OAuth 요청/인가 코드
401: Google OAuth 인증 실패
426: 지원하지 않는 앱 버전
500: 서버 오류

### 실패 응답
```json
{
  "status": 400,
  "message": "유효하지 않은 Google OAuth 인가 코드입니다.",
  "data": null
}
```

## 4. 상세 내용 및 예외 케이스

## 웹 연동

- 웹은 Google OAuth 인가 코드 흐름을 사용한다. Google에 BE가 현재 사용하는 OAuth 클라이언트의 웹 콜백 URL을 등록하고, 해당 클라이언트로 발급한 `code`를 전달한다.
- 리디렉션 방식에서는 Next.js 콜백 처리기가 Google의 GET 응답을 받고, 로그인 시작 요청에 저장한 `state`와 응답 값을 대조한다. 검증을 마친 뒤 BE의 `POST /api/auth/google`에 `code`와 `redirectUri`를 JSON으로 전달한다.
- `redirectUri`에는 인가 요청에 사용한 등록 URL을 그대로 넣는다. 별도의 Google OAuth 클라이언트를 웹에 사용하려면 BE에서 해당 클라이언트의 토큰 교환 설정을 선택할 수 있어야 한다.
- 성공 응답의 Yeolo 토큰으로 Next.js 웹 세션을 만들고, `doOnboarding`으로 코스 생성 전 취향 등록 필요 여부를 판단한다.
[Google 웹 인가 코드 흐름](https://developers.google.com/identity/oauth2/web/guides/use-code-model)
