# [API-COURSE-1] 여행 코스 생성

## 1. 기본 정보

- **Method**: `POST`
- **Endpoint**: `/api/courses`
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
  "destinationCountry": "string",
  "destinationCity": "string",
  "startDate": "string(YYYY-MM-DD)",
  "totalDays": "number",
  "budget": "number"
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
  "message": "여행 코스 생성 성공",
  "data": {
    "courseId": "string(UUID)"
  }
}
```

### Error Codes
400: 필수 여행 조건 누락/잘못된 국가·도시/잘못된 작업 ID 형식
401: 인증 실패
404: 성향 정보 없음
409: 같은 키의 작업 종류·요청 본문 불일치 또는 다른 키로 코스 생성 진행 중(JOB_ALREADY_RUNNING)
426: 지원하지 않는 앱 버전
500: 코스 생성 실패

### 실패 응답
```json
{
  "status": 400,
  "message": "국가, 도시, 일정, 예산 등 필수 여행 조건을 확인해주세요.",
  "data": null
}
```

## 4. 상세 내용 및 예외 케이스

## SSE 응답 사양

| 이벤트 | `data` 형식 | 반환 규칙 |
| :--- | :--- | :--- |
| `progress` | `{ step: string, message: string }` | BE의 사용자 정보 로딩 등 자체 진행 상태와 [Untitled](https://app.notion.com/p/9d81d7341cda830a92d981fb2cdc50f7)의 사용자용 진행 이벤트를 전달합니다. AI 진행 이벤트는 수신 즉시 `step`·`message`를 중계합니다. |
| `complete` | `{ status: 200, message: string, data: { courseId: string } }` | BE가 코스를 저장한 뒤 결과 UUID와 함께 전송하고 스트림을 종료합니다. |
| `error` | `{ status: number, message: string, data: null }` | 공개 스트림을 연 뒤 작업이 실패하면 BE가 전송하고 스트림을 종료합니다. AI 스트림이 `complete` 없이 끝나거나 결과 저장이 실패하는 경우도 포함합니다. |

- `step`은 열린 문자열입니다. 값·순서·개수는 성공 응답에 나온 예시와 다를 수 있습니다. FE는 처음 보는 `step`도 메시지를 표시하고, 같은 단계의 새 메시지도 반영합니다. 성공·실패 상태는 최종 이벤트로 판단합니다.
- FE는 메시지를 도착 순서대로 표시하고 이전 단계가 다시 와도 진행률을 되돌리지 않습니다. 연결 유지용 주석은 화면에 표시하지 않습니다.
- AI의 `complete` 원문은 내부에서만 사용합니다. BE가 결과 저장을 확정한 뒤 공개 `complete`의 `data`에는 `courseId`만 담습니다. AI 오류, 결과 검증 실패, 시간 초과도 공개 `error`로 종료합니다.
- SSE를 열기 전 오류는 HTTP 상태와 공통 오류 응답 형식으로 반환합니다.
- FE의 임의 단계 처리 지원을 먼저 배포한 후 AI 진행 이벤트 중계를 적용합니다.
AI 진행 이벤트 예시

```plain text
event: progress
data: {"step":"GENERATING_ROUTE","message":"장소와 이동 순서를 구성 중입니다."}
```


## 작업 시작 및 SSE 재연결

- FE는 최초 POST 전에 UUID를 생성해 계정과 작업 종류별로 기기에 저장합니다. 이 값을 `Idempotency-Key`로 보내면 BE는 그대로 `jobId`로 사용합니다. 취향 기반과 MBTI 기반 코스 생성은 모두 `COURSE_GENERATION`입니다.
- BE는 인증과 요청 형식을 확인합니다. 빈 키나 잘못된 UUID는 SSE 연결 전에 HTTP 400으로 거절합니다. 헤더를 생략한 구버전 앱은 기존 POST SSE만 지원하며, 키 기반 중복 방지와 재연결은 지원하지 않습니다.
- BE는 검증한 요청 본문 전체를 정규화해 `request_hash`를 계산하고 아래 순서로 판정합니다. 서버에서 읽은 취향이나 MBTI는 해시에 포함하지 않습니다.
| 동일 사용자의 요청 | 처리 |
| :--- | :--- |
| 같은 키, 작업 종류 또는 해시 불일치 | HTTP 409와 `data: null`을 반환합니다. |
| 같은 키, 같은 종류와 해시 | HTTP 200 SSE로 기존 작업을 구독합니다. 진행 중이면 최신 진행 상태와 후속 이벤트를, 종료 후 24시간이 지나기 전이면 저장된 최종 이벤트를 한 번 보냅니다. |
| 새 키, 같은 종류의 작업 진행 중 | 본문이 같아도 HTTP 409와 `JOB_ALREADY_RUNNING`을 반환합니다. 새 요청은 실행하지 않습니다. |
| 새 키, 같은 종류의 작업이 진행 중이지 않음 | 작업 등록을 확정한 뒤에만 외부 API를 호출합니다. 이전 작업이 끝나면 같은 조건도 새 키로 다시 실행할 수 있습니다. |

FE 연결이 끊겨도 작업은 계속됩니다. 앱 재실행이나 네트워크 복구 시 저장한 `jobId`로 [여행 코스 생성 SSE 재연결](https://app.notion.com/p/4301d7341cda813283def0c96c7f512b)(API-JOB-2)를 호출합니다.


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
  "message": "이미 여행 코스를 생성하고 있습니다.",
  "data": {
    "code": "JOB_ALREADY_RUNNING",
    "jobId": "2af7085a-2095-4ca0-8a4f-67c41c9a2b80",
    "jobType": "COURSE_GENERATION",
    "jobStatus": "RUNNING",
    "step": "GENERATING_ROUTE",
    "message": "장소와 이동 순서를 구성 중입니다."
  }
}
```


## 동일 요청 판정 예시

아래 JSON은 키를 정렬한 코스 생성 요청입니다. 마지막 개행 없이 UTF-8로 인코딩한 본문의 `request_hash`는 `a5e59750bebd6f59d751b94580778c4c040eed245c2513da4843a18fe8a78b86`입니다. 필드 순서가 바뀌거나 예산이 `1500000.00`으로 표현돼도 같은 값입니다. 여행 도시가 달라지면 해시도 달라지므로 같은 키로 요청할 때 HTTP 409를 반환합니다.

```json
{"budget":1500000,"destinationCity":"도쿄","destinationCountry":"일본","startDate":"2027-01-10","totalDays":3}
```


## 생성 결과 저장

- BE는 AI가 보낸 `itinerary.days[].stops[].place.placeId`에 Google Place ID를 그대로 보존합니다. 장소 UUID 발급이나 좌표 보완 조회를 하지 않습니다.
- 위도·경도 또는 정적 지도가 없어도 코스를 저장합니다. FE는 완료 후 `courseId`로 [여행 코스 조회](https://app.notion.com/p/3911d7341cda80758f86cfab0a09897c)(API-COURSE-2)를 호출합니다.
