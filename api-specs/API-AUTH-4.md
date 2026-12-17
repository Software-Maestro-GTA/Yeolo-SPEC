# [API-AUTH-4] 로그아웃

## 1. 기본 정보

- **Method**: `POST`
- **Endpoint**: `/api/auth/logout`
- **통신 방식**: REST
- **인증 필요**: Y
- **Success Status**: `200`

## 2. Request 사양

### Header
{
"Authorization": "Bearer {accessToken}",
"Content-Type": "application/json",
"Accept-Language": "ko",
"X-Client-Platform": "{platform}",
"X-App-Version": "{appVersion}"
}

### Request Body
```json
{}
```

## 3. Response 사양

### 성공 응답 (Status 200)
```json
{
  "status": 200,
  "message": "로그아웃 성공",
  "data": null
}
```

### Error Codes
401: 인증 필요, Access Token 만료·무효 또는 종료된 세션 (확장 시 data.code에 ACCESS_TOKEN_EXPIRED, SESSION_REVOKED, ACCOUNT_WITHDRAWN 중 하나를 반환)
426: 지원하지 않는 앱 버전
500: 서버 오류

### 실패 응답
```json
{
  "status": 401,
  "message": "인증이 필요합니다.",
  "data": null
}
```

## 4. 상세 내용 및 예외 케이스

## 현재 세션 로그아웃

- `Authorization: Bearer {accessToken}`으로 인증한다. BE는 검증된 Access Token의 `sub`와 `sid`로 종료할 세션을 결정한다. 요청 본문은 생략하거나 `{}`를 보낼 수 있다. 기존 앱이 본문에 `refreshToken`을 함께 보내도 종료 대상은 바뀌지 않는다.
- `X-Client-Platform`의 `{platform}`에는 요청 환경에 맞춰 `ios`, `android`, `web` 중 하나를 넣는다. `X-App-Version`은 앱에서만 보낸다. 같은 플랫폼에 여러 세션이 있어도 요청한 세션만 종료한다.
- BE는 세션 폐기를 커밋한 뒤 HTTP 200을 반환한다. **해당 세션에서 발급한 Access Token과 Refresh Token은 커밋 즉시 무효**다. 남은 유효기간과 관계없이 이후 보호 API 요청, SSE 재연결 및 [토큰 재발급](https://app.notion.com/p/9f9c5d76f41e4b8f873708cc73fe9738) 요청은 HTTP 401로 거절한다. 폐기된 토큰으로 로그아웃을 반복해도 401이다.
- 앱은 해당 로그인 정보를 지우고 Next.js는 해당 브라우저의 세션 쿠키를 삭제한다. 동일한 세션 쿠키를 공유하는 탭에는 로그아웃이 함께 적용된다. 이후 보호 요청에서 `401`과 `data.code`가 `SESSION_REVOKED`로 오면 토큰 재발급 없이 해당 세션만 정리한다. 코드가 없는 응답은 API-AUTH-3의 호환 규칙을 따른다.

## 다른 기기에 미치는 영향

- 예를 들어 같은 계정으로 휴대폰과 PC에 로그인한 뒤 PC에서 로그아웃하면 휴대폰에서는 기존 토큰으로 조회와 재발급을 계속할 수 있다.
- 현재 세션을 포함해 모든 기기에서 로그아웃하려면 [전체 기기 로그아웃](https://app.notion.com/p/4391d7341cda8160ad97ef3280fc0f75)(API-AUTH-5)을 호출한다.
