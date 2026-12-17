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
"X-Client-Platform": "{platform}",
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
401: Refresh Token 누락·만료·무효·재사용 또는 종료된 세션 (확장 시 data.code에 INVALID_REFRESH_TOKEN, SESSION_REVOKED, ACCOUNT_WITHDRAWN 중 하나를 반환)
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
- 재발급은 로그인한 세션 한 개에만 적용한다. 갱신 전후의 `sid`는 같으며 Refresh Token의 `jti`와 저장된 해시는 바뀐다. 앱과 웹은 성공 응답의 두 토큰을 함께 교체한다. 같은 사용자의 다른 세션은 유지된다.
- `X-Client-Platform`의 `{platform}`에는 요청 환경에 맞춰 `ios`, `android`, `web` 중 하나를 넣는다. `X-App-Version`은 앱에서만 보낸다. 세션은 검증한 Refresh Token의 `sub`와 `sid`로 찾는다.

## 세션과 토큰 유효기간

- Google·Apple 로그인에 성공할 때마다 BE가 새 세션 UUID를 발급한다. 같은 계정의 여러 기기와 브라우저가 동시에 로그인할 수 있다. 초기에는 동시 세션 수를 제한하지 않는다.
- Access Token과 Refresh Token은 공통으로 계정 ID `sub`, 세션 ID `sid`, 용도 `type`을 가진다. 각 Refresh Token에 고유한 `jti`를 부여한다. FE는 세션 ID를 별도로 생성하거나 보낼 필요가 없다.
- Access Token의 기본 수명은 발급 후 1시간, Refresh Token은 발급 후 14일이다. 갱신에 성공하면 새 Refresh Token의 만료 시각은 재발급 시각부터 14일로 연장된다.
- `refresh_tokens.id`를 세션 ID로 사용한다. 사용자별로 여러 행을 허용하고 `user_id`에 일반 인덱스를 둔다. 로그인 플랫폼, 토큰 해시, 만료 시각을 세션별로 관리한다. 토큰 원문은 저장하지 않는다. 만료된 세션은 즉시 인증에서 제외하고 하루 한 번 정리한다.

## 재발급 처리와 동시 요청

1. BE는 토큰의 서명, 용도, 만료 시각과 사용자 상태를 검증한다. 활성 세션의 소유자와 만료 시각을 확인하고, 전달된 Refresh Token의 해시를 저장된 값과 대조한다.
1. 동일 트랜잭션에서 해시를 검증하고 새 값으로 교체한다. 동일한 Refresh Token을 동시에 제출해도 한 요청만 성공한다. 이전 토큰 재사용, 잘못된 토큰, 만료 또는 폐기된 세션은 HTTP 401로 거절한다.
1. [로그아웃](https://app.notion.com/p/3296a32f4fc348f1bbd1429b299fbdc4), [전체 기기 로그아웃](https://app.notion.com/p/4391d7341cda8160ad97ef3280fc0f75), [회원탈퇴](https://app.notion.com/p/722e73f1778d4cb6950db02d5c36a973)와 재발급이 겹쳐도 종료된 세션을 다시 생성하지 않는다. FE는 같은 세션의 갱신 요청을 하나로 합친다. 갱신이 401로 끝나면 해당 세션의 인증 정보를 지우고 재로그인을 안내한다.

## 보호 API 공통 인증 기준

- 매 요청에서 Access Token의 서명·용도·만료와 `sub`·`sid`에 대응하는 활성 사용자 및 세션을 확인한다. 세션 폐기 커밋 이후에는 해당 세션에서 발급한 모든 Access Token을 거절한다. SSE 재연결에도 같은 기준을 적용한다.
- 독립 세션 전환 전에 발급한 `sid` 없는 토큰은 전환 시 만료 처리한다. 기존 사용자는 한 번 다시 로그인한다.

## 세션 검증 시점과 자동 로그아웃

- 앱은 저장된 세션을 복원할 때와 백그라운드에서 돌아올 때 검증한다. 웹은 최초 진입과 숨겨진 탭이 다시 보일 때 검증한다. 로그인 정보가 없는 기기에서는 검증용 보호 API를 호출하지 않는다.
- 복귀 시에는 기존 인증 필수 조회 요청으로 세션을 확인한다. 서버가 세션을 검증하며 웹은 쿠키의 존재만으로 유효성을 판단하지 않는다. 같은 세션에서 겹친 검증은 한 번만 진행한다.
- 로그아웃 감지를 위한 상시 SSE 연결이나 주기적 폴링은 사용하지 않는다. 다른 기기는 다음 검증 또는 보호 요청에서 종료를 감지한다. 기존 코스 생성·취향 분석 스트림은 유지한다.
- 세션 종료가 확인되면 해당 세션의 토큰 또는 웹 쿠키, 개인 캐시를 지우고 재로그인을 안내한다. 이전 요청의 늦은 응답으로 새 로그인을 해제하지 않는다. 네트워크 단절, 시간 초과, HTTP 426·429·5xx로는 로그아웃하지 않는다.

## HTTP 401 세부 사유와 클라이언트 처리

보호 API와 토큰 재발급에 공통으로 적용한다. 기존 응답의 `status`, `message`, `data` 구조를 유지하고, 사유를 구분할 수 있으면 `data.code`를 내려준다. 클라이언트는 메시지 문구로 분기하지 않는다.

- `ACCESS_TOKEN_EXPIRED` — Access Token의 기한이 경과했다. 동일 세션의 갱신은 한 번만 수행하고 성공하면 원래 요청을 한 번 재시도한다.
- `SESSION_REVOKED` — 로그아웃 등으로 검증된 토큰의 세션이 종료됐다. 재발급 없이 로컬 세션을 종료한다.
- `ACCOUNT_WITHDRAWN` — 검증된 토큰의 소유자가 탈퇴했다. 재발급 없이 로컬 세션을 종료한다.
- `INVALID_REFRESH_TOKEN` — 갱신 토큰이 누락·만료·무효·재사용됐다. 재발급을 반복하지 않고 로컬 세션을 종료한다.

### 응답 예시

```json
{
  "status": 401,
  "message": "로그인 세션이 종료되었습니다.",
  "data": { "code": "SESSION_REVOKED" }
}
```


### 호환성과 적용 범위

- 세부 코드는 서버 확장 사양이다. 토큰의 서명과 용도를 검증할 수 없으면 계정 상태를 노출하지 않는다. 탈퇴와 세션 폐기를 구분할 수 없을 때는 종료 사유를 추측하지 않는다.
- 기존 서버처럼 `data: null`이거나 알 수 없는 코드로 보호 요청이 401이면 갱신을 한 번 시도한다. 갱신 토큰이 없거나 재발급 또는 재시도 결과가 401이면 해당 세션을 종료한다. 로그인·공개 API의 401에는 이 규칙을 적용하지 않는다.
