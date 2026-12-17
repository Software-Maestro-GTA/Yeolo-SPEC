# [API-AUTH-2] Apple OAuth 로그인

## 1. 기본 정보

- **Method**: `POST`
- **Endpoint**: `/api/auth/apple`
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
  "redirectUri": "string",
  "idToken": "string|null"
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
      "provider": "apple",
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
400: 유효하지 않은 Apple OAuth 요청·인가 코드, 누락 또는 미지원 플랫폼, 허용되지 않은 redirectUri
401: Apple OAuth 인증 실패 또는 ID 토큰 검증 실패
426: 지원하지 않는 앱 버전
500: 서버 오류

### 실패 응답
```json
{
  "status": 400,
  "message": "유효하지 않은 Apple OAuth 인가 코드입니다.",
  "data": null
}
```

## 4. 상세 내용 및 예외 케이스

## 로그인과 세션 발급

- `X-Client-Platform`의 `{platform}`에는 요청 환경에 맞춰 `ios`, `android`, `web` 중 하나를 넣는다. 플랫폼이 누락되거나 지원하지 않는 값이면 HTTP 400을 반환한다. `X-App-Version`은 앱에서만 보낸다.
- 인증에 성공할 때마다 BE에서 독립된 로그인 세션을 생성한다. 같은 계정으로 여러 기기나 브라우저에 로그인해도 기존 세션은 유지한다. 로그인한 플랫폼은 세션에 기록한다.
- 응답의 `accessToken`과 `refreshToken`은 같은 세션 ID(`sid`)를 가진다. FE는 기존 응답 구조를 사용한다. 토큰 수명과 교체 규칙은 [토큰 재발급](https://app.notion.com/p/9f9c5d76f41e4b8f873708cc73fe9738)에 따른다.
- [로그아웃](https://app.notion.com/p/3296a32f4fc348f1bbd1429b299fbdc4)은 요청한 세션만 종료한다. [전체 기기 로그아웃](https://app.notion.com/p/4391d7341cda8160ad97ef3280fc0f75)은 호출한 세션을 포함해 해당 사용자의 모든 세션을 종료한다.

## Apple 앱·웹 연동

- 웹 Apple 로그인을 제공할 때는 웹용 Services ID를 기존 기본 App ID와 연결하고, 웹 도메인과 HTTPS 콜백 URL을 Apple에 등록한다.
- 리디렉션 방식의 Next.js 콜백은 Apple의 폼 POST를 받아 `state`를 검증한다. 인가 코드 교환 방식으로 BE를 호출할 때는 `POST /api/auth/apple`에 `code`와 등록된 `redirectUri`를 JSON으로 전달한다. 이 방식에서는 선택 필드 `idToken`을 생략한다.
- 앱은 기본 App ID, 웹은 연결된 Services ID를 사용한다. 웹 콜백은 `https://{웹 도메인}/api/session/apple/callback`이다. BE는 플랫폼과 사전 등록된 콜백 조합을 확인한다. 등록되지 않은 조합은 HTTP 400으로 거절한다.
- 네이티브 앱에서 `idToken`을 함께 전달하면 BE는 앱용 App ID를 기준으로 검증한다. 웹은 인가 코드 교환으로 ID 토큰을 얻는다. 웹에 전달된 임의의 `idToken`으로 코드 교환을 생략할 수 없다.
- BE가 선택한 클라이언트 ID를 코드 교환의 `client_id`, 클라이언트 시크릿의 `sub`, ID 토큰의 `aud` 검증에 일관되게 사용한다. ID 토큰의 서명·발급자·대상·만료 검증에 실패하면 HTTP 401을 반환하고 세션을 발급하지 않는다.
[Apple 웹 설정](https://developer.apple.com/help/account/capabilities/configure-sign-in-with-apple-for-the-web) · [Apple 콜백 형식](https://developer.apple.com/documentation/signinwithapple/configuring-your-webpage-for-sign-in-with-apple)
