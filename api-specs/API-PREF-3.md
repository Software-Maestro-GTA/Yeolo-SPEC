# [API-PREF-3] 취향 분석

## 1. 기본 정보

- **Method**: `POST`
- **Endpoint**: `/api/users/me/taste-profile/analysis`
- **통신 방식**: SSE
- **인증 필요**: Y
- **Success Status**: `200`

## 2. Request 사양

### Header
{
  "Authorization": "Bearer {accessToken}",
  "Content-Type": "application/json",
  "Accept-Language": "ko",
  "X-App-Version": "{appVersion}",
  "Idempotency-Key": "{jobId}"
}

### Request Body
```json
{
  "images": [
    {
      "sourceImageId": "string",
      "capturedAt": "string(ISO-8601 UTC)",
      "latitude": "number",
      "longitude": "number"
    }
  ]
}
```

## 3. Response 사양

### 성공 응답 (Status 200)
```json
event: progress
data: {"step": "string", "message": "string"}

event: complete
data: {
  "status": 200,
  "message": "행동 데이터 기반 취향 분석 생성 성공",
  "data": {
    "tasteProfileId": "string(UUID)"
  }
}
```

### Error Codes
400: 이미지 메타데이터 형식 오류·유효 사진 부족/잘못된 작업 ID 형식
401: 인증 필요/토큰 만료
403: 개인정보 수집·활용 동의 없음
409: 같은 키의 작업 종류·요청 본문 불일치 또는 다른 키로 취향 분석 진행 중(JOB_ALREADY_RUNNING)
426: 지원하지 않는 앱 버전
500: 서버 또는 AI 분석 오류

### 실패 응답
```json
{
  "status": 400,
  "message": "분석 가능한 이미지 메타데이터가 부족합니다.",
  "data": null
}
```

## 4. 상세 내용 및 예외 케이스

## SSE 응답 사양

| 이벤트 | `data` 형식 | 반환 규칙 |
| :--- | :--- | :--- |
| `progress` | `{ step: string, message: string }` | BE의 사진 위치 전처리 등 자체 진행 상태와 [Untitled](https://app.notion.com/p/3911d7341cda806b94eef019769865ae)의 사용자용 진행 이벤트를 전달합니다. AI 진행 이벤트는 수신 즉시 `step`·`message`를 중계합니다. |
| `complete` | `{ status: 200, message: string, data: { tasteProfileId: string } }` | BE가 취향 분석 결과를 저장한 뒤 결과 UUID와 함께 전송하고 스트림을 종료합니다. |
| `error` | `{ status: number, message: string, data: null }` | 공개 스트림을 연 뒤 작업이 실패하면 BE가 전송하고 스트림을 종료합니다. AI 스트림이 `complete` 없이 끝나거나 결과 저장이 실패하는 경우도 포함합니다. |

- `step`은 열린 문자열입니다. 값·순서·개수는 성공 응답에 나온 예시와 다를 수 있습니다. FE는 처음 보는 `step`도 메시지를 표시하고, 같은 단계의 새 메시지도 반영합니다. 성공·실패 상태는 최종 이벤트로 판단합니다.
- FE는 메시지를 도착 순서대로 표시하고 이전 단계가 다시 와도 진행률을 되돌리지 않습니다. 연결 유지용 주석은 화면에 표시하지 않습니다.
- AI의 `complete` 원문은 내부에서만 사용합니다. BE가 결과 저장을 확정한 뒤 공개 `complete`의 `data`에는 `tasteProfileId`만 담습니다. AI 오류, 결과 검증 실패, 시간 초과도 공개 `error`로 종료합니다.
- SSE를 열기 전 오류는 HTTP 상태와 공통 오류 응답 형식으로 반환합니다.
- FE의 임의 단계 처리 지원을 먼저 배포한 후 AI 진행 이벤트 중계를 적용합니다.
AI 진행 이벤트 예시

```plain text
event: progress
data: {"step":"GENERATING_SUMMARY","message":"사용자 취향 정보를 요약합니다."}
```


## 작업 시작 및 SSE 재연결

- FE는 최초 POST 전에 UUID를 생성해 계정과 작업 종류별로 기기에 저장합니다. 이 값을 `Idempotency-Key`로 보내면 BE는 그대로 `jobId`로 사용합니다. 이 API의 작업 종류는 `TASTE_ANALYSIS`입니다.
- BE는 인증·사진 분석 동의과 요청 형식을 확인합니다. 빈 키나 잘못된 UUID는 SSE 연결 전에 HTTP 400으로 거절합니다. 헤더를 생략한 구버전 앱은 기존 POST SSE만 지원하며, 키 기반 중복 방지와 재연결은 지원하지 않습니다.
- BE는 검증한 요청 본문 전체를 정규화해 `request_hash`를 계산하고 아래 순서로 판정합니다. 대표 사진을 선별하기 전의 전체 배열을 비교합니다. 선별에서 빠질 사진 한 건만 바뀌거나 배열 순서가 달라져도 같은 키를 쓰면 HTTP 409를 반환합니다.
| 동일 사용자의 요청 | 처리 |
| :--- | :--- |
| 같은 키, 작업 종류 또는 해시 불일치 | HTTP 409와 `data: null`을 반환합니다. |
| 같은 키, 같은 종류와 해시 | HTTP 200 SSE로 기존 작업을 구독합니다. 진행 중이면 최신 진행 상태와 후속 이벤트를, 종료 후 24시간이 지나기 전이면 저장된 최종 이벤트를 한 번 보냅니다. |
| 새 키, 같은 종류의 작업 진행 중 | 본문이 같아도 HTTP 409와 `JOB_ALREADY_RUNNING`을 반환합니다. 새 요청은 실행하지 않습니다. |
| 새 키, 같은 종류의 작업이 진행 중이지 않음 | 작업 등록을 확정한 뒤에만 외부 API를 호출합니다. 이전 작업이 끝나면 같은 조건도 새 키로 다시 실행할 수 있습니다. |

FE 연결이 끊겨도 작업은 계속됩니다. 앱 재실행이나 네트워크 복구 시 저장한 `jobId`로 [취향 분석 SSE 재연결](https://app.notion.com/p/4281d7341cda81039d1ac40b47b76b37)(API-JOB-1)를 호출합니다.


## HTTP 409 처리

두 경우 모두 SSE를 열기 전에 JSON으로 응답합니다. FE는 `data.code`로 복구 가능 여부를 판단합니다.


### 같은 키에 다른 요청

기존 작업은 변경하지 않습니다. FE는 자동으로 재연결하거나 새 POST를 보내지 않습니다.

```json
{
  "status": 409,
  "message": "같은 작업 ID에 다른 작업 종류 또는 요청 본문을 사용할 수 없습니다.",
  "data": null
}
```


### 다른 키로 같은 작업이 진행 중인 경우

FE는 진행 중인 작업이 있음을 알리고 저장한 ID를 응답의 `data.jobId`로 교체한 뒤 해당 작업의 GET을 구독합니다. 새로 제출한 조건은 적용되지 않습니다. 첫 진행 이벤트 전에는 `data.step`과 `data.message`가 모두 `null`입니다. 최상위 `message`는 항상 문자열입니다.

```json
{
  "status": 409,
  "message": "이미 취향을 분석하고 있습니다.",
  "data": {
    "code": "JOB_ALREADY_RUNNING",
    "jobId": "4d8ec9a6-1ecf-476b-a421-32f6caf6e89b",
    "jobType": "TASTE_ANALYSIS",
    "jobStatus": "RUNNING",
    "step": "GENERATING_SUMMARY",
    "message": "사용자 취향 정보를 요약합니다."
  }
}
```


## 사진 메타데이터 처리 한도

- FE는 기간과 촬영 위치를 고르게 반영해 `images`에 최대 20건을 보냅니다. 각 항목은 `sourceImageId`, UTC `capturedAt`, `latitude`, `longitude`를 포함합니다. 원본 사진은 업로드하지 않습니다.
- BE는 작업을 등록한 뒤 중복 사진 ID를 한 번만 세고, 구버전의 20건 초과 요청도 역지오코딩 전에 최대 20건으로 선별합니다.
- BE는 Reverse Geocoding만 사용해 행정구역·주소·주소 유형을 추출합니다. Nearby Search와 Place Details는 호출하지 않습니다. 위치를 확인할 수 없는 기록을 제외한 뒤 장소 정보와 촬영 시간 정보를 AI에 보냅니다.
- 유효한 사진이 5건 미만이면 AI를 호출하지 않습니다. AI가 중복·무효 기록을 제외한 뒤 사진 부족을 반환해도 같은 공개 오류를 사용합니다. SSE 연결 전이면 HTTP 400, 연결 후이면 아래 `error`를 보내고 종료합니다.
```plain text
event: error
data: {"status":400,"message":"분석 가능한 이미지 메타데이터가 부족합니다.","data":null}
```
