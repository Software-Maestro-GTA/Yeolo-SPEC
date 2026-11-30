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
409: 같은 작업 키에 다른 작업 종류 또는 요청 본문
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
- SSE를 열기 전 오류는 HTTP 상태와 공통 오류 응답 형식으로 반환합니다.
- FE의 임의 단계 처리 지원을 먼저 배포한 후 AI 진행 이벤트 중계를 적용합니다.
AI 진행 이벤트 예시

```plain text
event: progress
data: {"step":"GENERATING_ROUTE","message":"장소와 이동 순서를 구성 중입니다."}
```


## 작업 시작 및 SSE 재연결

- 신규 FE는 최초 POST 전에 UUID를 만들고 앱 재실행 후에도 사용할 수 있도록 저장합니다. `Idempotency-Key` 헤더에 이 값을 보냅니다. 이 UUID가 [취향 분석·코스 생성 SSE 재연결](https://app.notion.com/p/4281d7341cda81039d1ac40b47b76b37)의 `jobId`입니다.
- BE는 인증과 요청 검증을 통과한 작업을 외부 API 호출 전에 등록합니다. 같은 사용자가 같은 키로 동일한 작업 종류와 요청 본문을 다시 보내면 기존 작업의 최신 진행 상태나 완료·실패 이벤트를 반환합니다.
- 키 형식이 잘못되면 HTTP 400, 같은 키에 작업 종류나 본문이 다르면 HTTP 409를 SSE 연결 전에 반환합니다. 헤더를 지원하지 않는 구버전의 요청은 기존 SSE 방식으로 처리합니다. 재연결과 중복 방지는 키를 전송한 요청에 적용합니다.
- FE 연결이 끊겨도 등록된 작업은 계속됩니다. 화면에 돌아오면 저장한 `jobId`로 [취향 분석·코스 생성 SSE 재연결](https://app.notion.com/p/4281d7341cda81039d1ac40b47b76b37)을 호출합니다.
