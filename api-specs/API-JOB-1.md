# [API-JOB-1] 취향 분석 SSE 재연결

## 1. 기본 정보

- **Method**: `GET`
- **Endpoint**: `/api/users/me/taste-profile/analysis/{jobId}/events`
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
```

### Error Codes
400: 잘못된 작업 ID 형식
401: 인증 필요/토큰 만료
403: 사진 분석 동의 없음
404: 작업 없음/다른 사용자 소유/작업 종류 불일치/보존 기간 만료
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

앱 재실행이나 네트워크 복구 후 기존 취향 분석 작업의 SSE를 다시 구독합니다.


## 재연결 동작

- BE는 현재 로그인한 사용자의 취향 분석 작업을 `jobId`로 조회합니다. 작업이 없거나, 다른 사용자의 소유이거나, 작업 종류가 다르거나, 조회 보존 기간이 지난 경우 HTTP `404`를 반환합니다. 본인 작업이어도 사진 분석 동의가 없으면 SSE 연결 전에 HTTP `403`을 반환합니다.
- 잘못된 UUID는 HTTP 400으로 거절합니다. 이 경로의 작업 종류는 `TASTE_ANALYSIS`입니다.
- `RUNNING`이면 최신 `progress` 한 건을 보낸 뒤 새 이벤트를 전달합니다. 아직 진행 이벤트가 없으면 첫 이벤트를 기다립니다.
- `COMPLETED` 또는 `FAILED`이면 저장된 `complete` 또는 `error`를 구독당 한 번만 보내고 닫습니다. 구독 등록과 상태 변경이 겹치거나 다른 BE 인스턴스에 연결되어도 최종 이벤트가 누락되거나 중복되지 않아야 합니다.
- FE 연결이 끊겨도 작업은 계속됩니다. GET은 기존 작업을 구독하며 사진 업로드·역지오코딩·AI 분석을 새로 시작하지 않습니다.
- 재연결은 최신 상태를 복구하므로 이벤트 커서가 필요하지 않습니다. HTTP `404`이면 FE는 복구할 수 없음을 표시하고 자동으로 새 작업을 시작하지 않습니다. 종료 시각부터 24시간 동안 재연결할 수 있습니다.

## 시작 API 연동

- FE는 [취향 분석](https://app.notion.com/p/3911d7341cda8028902ce908c0d10791)을 호출하기 전에 UUID를 만들어 앱 재실행 후에도 접근할 수 있도록 저장하고, 시작 POST의 `Idempotency-Key`에 보냅니다. 같은 값을 재연결 경로의 `jobId`로 사용합니다.
- 시작 POST에서 같은 사용자·키·작업 종류·`request_hash`를 확인하면 이 GET과 동일한 규칙으로 기존 작업을 구독합니다. 같은 키에 종류나 해시가 다르면 HTTP 409와 `data: null`을 반환하며 자동 재연결하지 않습니다.
- 다른 키로 같은 종류의 작업을 시작해 HTTP 409와 `data.code = JOB_ALREADY_RUNNING`을 받으면 FE는 응답의 `data.jobId`를 저장하고 이 경로로 연결합니다. 새로 만든 키로 조회하지 않습니다.
- `complete.data.tasteProfileId`는 저장이 끝난 결과의 UUID입니다. 완료 후 [취향 조회](https://app.notion.com/p/3911d7341cda80ae8c45d22b6d8483e8)로 사용자의 최신 취향 결과를 조회합니다.

## SSE 응답

- 연결이 성립하면 HTTP `200`과 `Content-Type: text/event-stream`으로 응답합니다.
- `progress` 본문은 `{ step: string, message: string }`입니다. BE 진행 상황과 AI의 사용자용 메시지를 즉시 보냅니다. 처음 보는 단계와 반복 단계도 그대로 전달합니다. 연결 유지용 주석은 `last_event`에 저장하지 않습니다.
- `complete` 본문은 `{ status: 200, message: string, data: { tasteProfileId: string(UUID) } }`입니다. 실패 시 `error` 본문에 `{ status: number, message: string, data: null }`을 담습니다. 이미 열린 SSE의 HTTP 상태는 200으로 유지합니다.
```plain text
event: error
data: {"status":500,"message":"작업 처리 중 오류가 발생했습니다.","data":null}
```


## 작업 저장과 만료 규칙

취향 분석과 코스 생성에 공통으로 적용합니다. PostgreSQL `jobs`에 작업마다 한 행을 저장합니다.

| 컬럼 | 타입 | 저장 값 |
| :--- | :--- | :--- |
| `user_id`, `job_id` | UUID | 인증된 사용자 ID와 FE가 보낸 `Idempotency-Key`입니다. 두 컬럼이 복합 기본 키입니다. |
| `job_type` | VARCHAR | `TASTE_ANALYSIS` 또는 `COURSE_GENERATION` |
| `status` | VARCHAR | `RUNNING`, `COMPLETED`, `FAILED` |
| `request_hash` | VARCHAR(64) | 검증한 요청 본문의 SHA-256 해시 |
| `last_event` | JSONB | 최신 공개 SSE의 `data` 객체 전체입니다. 이벤트 이름은 상태에 따라 `progress`, `complete`, `error`로 복원합니다. 첫 이벤트 전에는 이 컬럼만 `null`을 허용합니다. |
| `created_at`, `updated_at` | TIMESTAMP | UTC 등록 시각과 마지막 상태·이벤트 변경 시각입니다. 종료 후 `updated_at`을 고정합니다. |


### 동일 요청 판정

- 작업 종류와 `request_hash`를 각각 비교합니다. 검증한 요청 본문의 모든 필드를 사용하며, 사진은 대표 사진 선별 전 전체 `images`를 포함합니다. 헤더·토큰·서버 시각·서버에서 조회한 프로필은 제외합니다.
- 모든 JSON 객체의 키를 이름순으로 정렬하고 문자열 밖의 불필요한 공백을 제거합니다. 수치는 지수 표기와 소수부 끝의 불필요한 0을 제거합니다. 문자열 값과 배열 순서는 유지합니다. 정규화한 JSON을 UTF-8로 인코딩하고 SHA-256을 적용해 소문자 16진수 64자리로 저장합니다.
- 해시에 유일성 제약을 두지 않습니다. 요청 원문, 사진·위치 메타데이터, AI 결과 원문은 `jobs`에 저장하지 않습니다.

### 동시 실행과 종료

- `status = 'RUNNING'`인 행에만 `(user_id, job_type)` 유일 인덱스를 적용합니다. 사용자별로 취향 분석 1건과 코스 생성 1건을 동시에 실행할 수 있습니다. MBTI 기반과 취향 기반 코스는 같은 종류입니다.
- 등록이 경합하면 기존 키를 먼저 확인하고 같은 종류의 진행 작업을 다시 조회합니다. 등록을 커밋한 요청만 외부 처리를 시작합니다. 구독자 수가 늘어도 작업은 하나입니다.
- `RUNNING`일 때만 진행 상태를 갱신하거나 종료할 수 있습니다. 결과 저장, `COMPLETED` 전환, 공개 `complete` 기록을 한 트랜잭션에서 처리하고 커밋 후 전송합니다.
- 실패하면 `FAILED`와 공개 `error`를 함께 기록합니다. 결과 저장이 롤백되면 별도 트랜잭션으로 기록합니다. 서버 재시작 후 남은 작업도 `created_at`부터 종류별 최대 실행 시간을 넘기면 실패 처리합니다. 늦게 도착한 결과는 저장하지 않습니다.
- 종료 후 **24시간**이 지나면 정리 전에도 GET은 HTTP 404를 반환합니다. 조회나 재구독으로 기한을 연장하지 않습니다. 만료한 작업 행만 주기적으로 삭제하고 저장된 코스·취향 결과는 유지합니다. 만료된 키는 중복 방지를 보장하지 않으므로 새 작업에는 새 UUID를 사용합니다.
