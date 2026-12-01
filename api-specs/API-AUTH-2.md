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
400: 유효하지 않은 Apple OAuth 요청/인가 코드
401: Apple OAuth 인증 실패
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

## 웹 지원 조건

- 웹 Apple 로그인을 제공할 때는 웹용 Services ID를 기존 기본 App ID와 연결하고, 웹 도메인과 HTTPS 콜백 URL을 Apple에 등록한다.
- 리디렉션 방식의 Next.js 콜백은 Apple의 폼 POST를 받아 `state`를 검증한다. 인가 코드 교환 방식으로 BE를 호출할 때는 `POST /api/auth/apple`에 `code`와 등록된 `redirectUri`를 JSON으로 전달한다. 이 방식에서는 선택 필드 `idToken`을 생략한다.
- 현재 BE는 단일 `APPLE_CLIENT_ID`로 인가 코드를 교환하고 ID 토큰의 `aud`를 검증한다. 앱용 App ID와 웹용 Services ID를 함께 지원할 때는 서버에 등록한 각 설정을 요청의 로그인 경로에 맞춰 선택하고, 해당 클라이언트 ID로 코드 교환과 토큰 검증을 수행하도록 BE를 보완해야 한다.
[Apple 웹 설정](https://developer.apple.com/help/account/capabilities/configure-sign-in-with-apple-for-the-web) · [Apple 콜백 형식](https://developer.apple.com/documentation/signinwithapple/configuring-your-webpage-for-sign-in-with-apple)
