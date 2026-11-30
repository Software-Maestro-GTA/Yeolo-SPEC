# [API-JOB-1] 취향 분석·코스 생성 SSE 재연결

## 1. 기본 정보

- **Method**: `GET`
- **Endpoint**: `/api/users/me/jobs/{jobId}/events`
- **통신 방식**: SSE
- **인증 필요**: Y
- **Success Status**: `200`

## 2. Request 사양

### Header
{
  "Authorization": "Bearer {accessToken}",
  "Accept": "text/event-stream",
  "Accept-Language": "ko",
  "X-App-Version": "{appVersion}"
}

### Path Params
{
"jobId": "string(UUID)"
}

### Query Params
{}

### Request Body
```json
{}
```

## 3. Response 사양

### 성공 응답 (Status 200)
```json
진행 중인 작업
event: progress
data: {"step": "string", "message": "string"}

완료된 취향 분석 작업
event: complete
data: {"status":200,"message":"행동 데이터 기반 취향 분석 생성 성공","data":{"tasteProfileId":"string(UUID)"}}

완료된 코스 생성 작업
event: complete
data: {"status":200,"message":"여행 코스 생성 성공","data":{"courseId":"string(UUID)"}}
```

### Error Codes
400: 잘못된 작업 ID 형식
401: 인증 필요/토큰 만료
403: 사진 분석 동의 없음(취향 분석 작업)
404: 작업 없음/다른 사용자 소유/보존 기간 만료
426: 지원하지 않는 앱 버전
500: 스트림 시작 전 서버 오류

### 실패 응답
```json
{
  "status": 404,
  "message": "재연결할 작업을 찾을 수 없습니다.",
  "data": null
}
```

## 4. 상세 내용 및 예외 케이스

앱 백그라운드 전환, 앱 재실행 또는 네트워크 복구 후 BE에서 처리 중이거나 종료된 작업의 SSE를 다시 구독하는 계약입니다.


## 재연결 동작

- BE는 현재 로그인한 사용자의 `jobId`를 조회합니다. 다른 사용자의 작업과 조회 보존 기간이 지난 작업은 HTTP 404로 처리합니다.
- 작업이 진행 중이면 최신 `progress`를 즉시 전송한 뒤 새 이벤트를 전달합니다. 결과 저장이 완료됐거나 작업이 실패한 상태라면 각각 `complete` 또는 `error`를 한 번 전송하고 연결을 종료합니다. 재구독 시작과 상태 전환이 겹쳐도 최종 이벤트를 전달해야 합니다.
- FE 연결이 끊겨도 작업은 계속됩니다. BE는 재접속을 위해 작업 소유자, 최신 단계, 최종 상태와 결과 식별자 또는 오류 정보를 보존합니다. GET은 사진을 다시 받거나 역지오코딩·AI를 다시 호출하지 않습니다.
- 최신 상태를 복구하므로 이벤트 커서가 필요하지 않습니다. 404이면 기존 작업을 복구할 수 없다는 상태를 표시하고 자동으로 새 작업을 시작하지 않습니다. 종료 작업의 조회 보존 기간은 구현 시 확정합니다.

## 시작 API 연동

| 시작 API | `complete.data` | 완료 후 결과 조회 |
| :--- | :--- | :--- |
| [Untitled](https://app.notion.com/p/3911d7341cda8028902ce908c0d10791) | `{ "tasteProfileId": "string(UUID)" }` | [Untitled](https://app.notion.com/p/3911d7341cda80ae8c45d22b6d8483e8) |
| [Untitled](https://app.notion.com/p/3911d7341cda80c199b9d9d93a725929) | `{ "courseId": "string(UUID)" }` | [Untitled](https://app.notion.com/p/3911d7341cda80758f86cfab0a09897c) |

- 신규 FE는 시작 POST 전에 UUID를 만들어 앱 재실행 후에도 접근할 수 있는 로컬 저장소에 보관하고, `Idempotency-Key` 헤더에 보냅니다. 이 UUID가 재연결 경로의 `jobId`이며 완료 결과의 ID는 별도로 반환됩니다.
- BE는 인증과 요청 검증을 통과한 작업을 외부 API 호출 전에 등록합니다. 같은 사용자가 동일한 작업 종류·요청 본문으로 같은 키를 재전송하면 기존 작업을 재사용합니다. 같은 키에 작업 종류나 본문이 다르면 시작 POST는 HTTP 409를 반환합니다. 두 시작 API 모두 키를 포함한 요청에서 재연결을 지원합니다.

## SSE 응답

- 최초 연결이 성립하면 HTTP 200과 `Content-Type: text/event-stream`으로 응답합니다.
- 각 시작 API와 같은 `progress`, `complete`, `error` 이벤트를 사용합니다. 진행 중인 작업의 최신 `progress`는 BE 자체 진행 상태 또는 AI에서 중계한 `{ step, message }`입니다. `step`은 열린 문자열이며, 연결 후 새 진행 이벤트도 같은 형식으로 전달합니다. 연결 후 작업 실패는 아래 SSE 이벤트로 전달합니다.
```plain text
event: error
data: {"status":500,"message":"작업 처리 중 오류가 발생했습니다.","data":null}
```
