# [API-USER-2] 회원탈퇴

## 1. 기본 정보

- **Method**: `DELETE`
- **Endpoint**: `/api/users/me`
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
{
  "reason": "string(optional)"
}
```

## 3. Response 사양

### 성공 응답 (Status 200)
```json
{
  "status": 200,
  "message": "회원탈퇴 성공",
  "data": null
}
```

### Error Codes
401: 인증 필요, Access Token 만료·무효 또는 종료된 세션 (확장 시 data.code에 ACCESS_TOKEN_EXPIRED, SESSION_REVOKED, ACCOUNT_WITHDRAWN 중 하나를 반환)
404: 사용자 없음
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

## 회원탈퇴와 세션 종료

- 활성 세션의 Access Token으로 본인 계정을 확인한다. `X-Client-Platform`의 `{platform}`에는 요청 환경에 맞춰 `ios`, `android`, `web` 중 하나를 넣는다. `X-App-Version`은 앱에서만 보낸다.
- BE는 회원탈퇴 처리와 모든 로그인 세션의 폐기를 같은 DB 트랜잭션에서 확정한다. 탈퇴 실패로 롤백되면 세션 폐기도 롤백한다.
- 탈퇴가 확정되면 모든 기기와 브라우저에서 발급된 Access Token과 Refresh Token은 즉시 무효가 된다. 이후 보호 API 요청, SSE 재연결과 [토큰 재발급](https://app.notion.com/p/9f9c5d76f41e4b8f873708cc73fe9738) 요청은 HTTP 401로 거절한다.
- 탈퇴를 요청한 앱은 저장된 인증 정보를 지우고, 웹은 세션 쿠키를 삭제한다. 다른 기기는 앱 실행·복귀, 웹 진입·탭 복귀 또는 다음 보호 요청에서 종료를 확인한다. `401`과 `data.code`가 `ACCOUNT_WITHDRAWN` 또는 `SESSION_REVOKED`로 오면 재발급 없이 인증 정보와 개인 캐시를 지우고 로그인을 안내한다. 코드가 없는 응답은 API-AUTH-3의 호환 규칙을 따른다.
- 계정과 데이터를 유지하면서 모든 로그인 세션만 종료하려면 [전체 기기 로그아웃](https://app.notion.com/p/4391d7341cda8160ad97ef3280fc0f75)(API-AUTH-5)을 사용한다.
