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
- BE는 수신한 모든 사용자용 `progress`의 `step`과 `message`를 변환하거나 모아서 보내지 않고 즉시 FE에 그대로 전달합니다. 연결 유지용 주석은 진행 이력에 포함하지 않습니다.
- AI의 `complete`는 코스를 담은 내부 결과입니다. BE가 코스를 검증하고 저장한 뒤 [여행 코스 생성](https://app.notion.com/p/3911d7341cda80c199b9d9d93a725929)(API-COURSE-1)의 `complete` 응답에서 `data`에는 `courseId`만 담습니다.
- BE는 AI의 `error`, `complete` 없이 끝난 스트림, 잘못된 결과 또는 저장 실패를 작업 실패로 처리합니다. FE 스트림이 열려 있으면 공개 `error`를 한 번 보낸 뒤 닫습니다. 실패 안내가 `progress`로만 온 뒤 스트림이 끝난 경우도 포함합니다.

## 장소 식별자와 코스 저장

- `course.itinerary.days[].stops[].place`는 문자열 `placeId`, `placeName`, `category`로 구성합니다. AI는 장소 검색으로 얻은 Google Place ID에서 `places/` 접두어를 제거해 `placeId`로 보냅니다. `googlePlaceId`라는 별도 필드는 사용하지 않습니다.
- BE는 `placeId`를 그대로 `courses.itinerary`에 저장하고 [여행 코스 조회](https://app.notion.com/p/3911d7341cda80758f86cfab0a09897c)(API-COURSE-2)에서도 같은 값을 반환합니다. 별도 장소 테이블이나 내부 장소 UUID를 만들지 않습니다. 장소명의 번역이나 표기 변경도 ID에 영향을 주지 않습니다.
- AI 응답에 위도·경도, `transportToNext`, `mapImageUrl`을 요구하지 않습니다. BE는 좌표 확인을 위한 Google API 호출 없이 저장합니다. 지도를 표시할 수 없어도 코스 생성을 완료합니다.
