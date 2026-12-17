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
"X-Client-Platform": "{platform}",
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
400: 유효하지 않은 Google OAuth 요청·인가 코드, 누락 또는 미지원 플랫폼, 허용되지 않은 redirectUri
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

## 로그인과 세션 발급

- `X-Client-Platform`의 `{platform}`에는 요청 환경에 맞춰 `ios`, `android`, `web` 중 하나를 넣는다. 플랫폼이 누락되거나 지원하지 않는 값이면 HTTP 400을 반환한다. `X-App-Version`은 앱에서만 보낸다.
- 인증에 성공할 때마다 BE에서 독립된 로그인 세션을 생성한다. 같은 계정으로 여러 기기나 브라우저에 로그인해도 기존 세션은 유지한다. 로그인한 플랫폼은 세션에 기록한다.
- 응답의 `accessToken`과 `refreshToken`은 같은 세션 ID(`sid`)를 가진다. FE는 기존 응답 구조를 사용한다. 토큰 수명과 교체 규칙은 [토큰 재발급](https://app.notion.com/p/9f9c5d76f41e4b8f873708cc73fe9738)에 따른다.
- [로그아웃](https://app.notion.com/p/3296a32f4fc348f1bbd1429b299fbdc4)은 요청한 세션만 종료한다. [전체 기기 로그아웃](https://app.notion.com/p/4391d7341cda8160ad97ef3280fc0f75)은 호출한 세션을 포함해 해당 사용자의 모든 세션을 종료한다.

## Google 앱·웹 연동

- 앱의 Google SDK와 웹은 같은 서버용 Google OAuth 클라이언트를 사용한다. 앱은 네이티브 SDK가 발급한 `serverAuthCode`를 `code`로 전달한다. 웹은 Google에 등록한 웹 콜백으로 인가 코드를 받는다.
- 리디렉션 방식에서는 Next.js 콜백 처리기가 Google의 GET 응답을 받고, 로그인 시작 요청에 저장한 `state`와 응답 값을 대조한다. 검증을 마친 뒤 BE의 `POST /api/auth/google`에 `code`와 `redirectUri`를 JSON으로 전달한다.
- 웹 콜백은 `{웹 원본 주소}/api/session/google/callback`이다. 인가 요청과 코드 교환에 동일한 `redirectUri`를 사용한다. BE는 등록된 플랫폼별 허용 목록과 정확히 일치하는 URI만 사용한다. 미등록 또는 플랫폼과 일치하지 않는 URI는 코드 교환 전에 HTTP 400으로 거절한다.
- 성공 응답의 Yeolo 토큰으로 Next.js 웹 세션을 만들고, `doOnboarding`으로 코스 생성 전 취향 등록 필요 여부를 판단한다.
[Google 웹 인가 코드 흐름](https://developers.google.com/identity/oauth2/web/guides/use-code-model)
