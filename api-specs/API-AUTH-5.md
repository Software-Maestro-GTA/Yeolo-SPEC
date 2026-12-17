# [API-AUTH-5] 전체 기기 로그아웃

## 1. 기본 정보

- **Method**: `POST`
- **Endpoint**: `/api/auth/logout-all`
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
"message": "전체 기기 로그아웃 성공",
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

## 종료 범위

- 유효한 Access Token의 `sub`로 계정을 식별한다. 요청 본문은 생략하거나 `{}`를 보낸다. 대상 사용자나 기기 목록을 입력받지 않는다.
- **요청을 보낸 세션을 포함해 해당 계정의 모든 여로 세션을 종료한다.** 같은 플랫폼에서 로그인한 여러 기기와 브라우저도 포함한다. 다른 계정, 저장된 코스와 취향 정보는 유지한다.
- 이 기기에서 사용 중인 세션만 종료하려면 [로그아웃](https://app.notion.com/p/3296a32f4fc348f1bbd1429b299fbdc4)(API-AUTH-4)을 호출한다. 계정을 삭제하려면 [회원탈퇴](https://app.notion.com/p/722e73f1778d4cb6950db02d5c36a973)(API-USER-2)를 사용한다.
- `X-Client-Platform`의 `{platform}`에는 요청 환경에 맞춰 `ios`, `android`, `web` 중 하나를 넣는다. `X-App-Version`은 앱에서만 보낸다. 플랫폼은 종료 범위를 제한하지 않는다.

## 처리 순서와 실패 응답

1. BE는 Access Token의 서명·종류·만료와 `sub`·`sid`에 해당하는 세션을 검증한다. 인증에 실패하면 HTTP 401을 반환하며 다른 세션에 영향을 주지 않는다.
1. 해당 사용자의 세션을 한 트랜잭션에서 모두 폐기한다. 동시에 진행되던 토큰 재발급으로 폐기된 세션이 복구되지 않도록 처리한다. 커밋에 실패하면 롤백하고 HTTP 500을 반환한다.
1. 커밋 후 HTTP 200을 반환한다. 종료된 모든 세션의 Access Token과 Refresh Token은 **커밋 즉시 무효**다. 남은 유효기간과 관계없이 이후 보호 API 요청, SSE 재연결, [토큰 재발급](https://app.notion.com/p/9f9c5d76f41e4b8f873708cc73fe9738) 요청에 HTTP 401을 반환한다. 동일 토큰으로 다시 호출해도 401이다.

## 클라이언트 동작

- 요청한 앱은 저장된 인증 정보를 지우고 웹은 세션 쿠키를 삭제한다. 다른 기기는 앱 실행·복귀, 웹 진입·탭 복귀 또는 다음 보호 요청에서 종료를 확인한다. `401`과 `data.code`가 `SESSION_REVOKED`로 오면 재발급 없이 인증 정보와 개인 캐시를 지우고 로그인을 안내한다. 코드가 없는 응답은 API-AUTH-3의 호환 규칙을 따른다.
- 성공 후에도 같은 계정으로 다시 로그인할 수 있다. 새로 발급된 세션은 정상적으로 사용할 수 있다.
