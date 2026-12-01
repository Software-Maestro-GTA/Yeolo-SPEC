# [API-AI-2] 여행 코스 생성

## 1. 기본 정보

- **Method**: `POST`
- **Endpoint**: `/internal/ai/courses`
- **통신 방식**: SSE
- **인증 필요**: Y
- **Success Status**: `200`

## 2. Request 사양

### Header
{
  "X-Internal-Api-Key": "{internalApiKey}",
  "Content-Type": "application/json",
  "Accept-Language": "ko"
}

### Path Params
{}

### Query Params
{}

### Request Body
```json
{
  "userId": "string(UUID)",
  "language": "string",
  "mbti": "string|null",
  "tasteProfile": "object|null",
  "tripCondition": {
    "destinationCountry": "string",
    "destinationCity": "string",
    "startDate": "string(YYYY-MM-DD)",
    "totalDays": "number",
    "budget": "number"
  }
}
```

## 3. Response 사양

### 성공 응답 (Status 200)
```json
event: progress
data: {"step": "string", "message": "string"}

event: complete
data: {
  "course": {
    "title": "string",
    "destinationCountry": "string",
    "destinationCity": "string",
    "startDate": "string(YYYY-MM-DD)",
    "totalDays": "number",
    "totalCost": "number",
    "tags": [
      "string"
    ],
    "itinerary": {
      "days": [
        {
          "day": "number",
          "date": "string(YYYY-MM-DD)",
          "stops": [
            {
              "sequence": "number",
              "stayMinutes": "number",
              "memo": "string",
              "reason": "string",
              "cost": "number",
              "place": {
                "placeId": "string",
                "placeName": "string",
                "category": "string"
              }
            }
          ]
        }
      ]
    }
  }
}
```

### Error Codes
400: 성향 프로필/여행 조건 누락 또는 형식 오류
401: 내부 인증 실패
404: 조건에 맞는 장소 없음
500: AI 서버 오류

### 실패 응답
```json
{
  "status": 400,
  "message": "코스 생성 조건이 올바르지 않습니다.",
  "data": null
}
```

## 4. 상세 내용 및 예외 케이스

## SSE 응답 사양

- AI는 사용자에게 보여줄 진행 상황을 `progress` 이벤트로 전송합니다. `data`는 문자열 `step`과 화면에 표시할 문자열 `message`를 포함합니다.
- `step`은 열린 문자열입니다. 분석 흐름에 따라 값과 개수, 순서가 달라질 수 있으며 같은 값이 반복될 수 있습니다. 성공 응답의 단계는 예시입니다.
- BE는 각 `progress`를 수신하는 즉시 FE에 중계합니다. AI의 `complete`는 생성된 코스 데이터를 반환하는 내부 이벤트입니다. BE는 코스를 저장한 뒤 FE에 `courseId`로 완료를 알립니다.
- AI가 실패 안내를 `progress`로 보내고 종료하는 경우, BE는 `complete` 없이 끝난 스트림을 실패로 처리해 공개 `error`를 전송합니다.
