# [API-COURSE-2] 여행 코스 조회

## 1. 기본 정보

- **Method**: `GET`
- **Endpoint**: `/api/courses/{courseId}`
- **통신 방식**: REST
- **인증 필요**: Y
- **Success Status**: `200`

## 2. Request 사양

### Header
{
  "Authorization": "Bearer {accessToken}",
  "Accept-Language": "ko",
  "X-App-Version": "{appVersion}"
}

### Path Params
{
  "courseId": "string(UUID)"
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
  "message": "여행 코스 조회 성공",
  "data": {
    "course": {
      "courseId": "string(UUID)",
      "userId": "string(UUID)",
      "title": "string",
      "destinationCountry": "string",
      "destinationCity": "string",
      "startDate": "string(YYYY-MM-DD)",
      "totalDays": "number",
      "totalCost": "number",
      "totalCostExRate": "number",
      "exRateIcon": "string",
      "tags": [
        "string"
      ],
      "itinerary": {
        "days": [
          {
            "day": "number",
            "date": "string(YYYY-MM-DD)",
            "mapImageUrl": "string|null",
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
}
```

### Error Codes
401: 인증 필요/토큰 만료
403: 접근 권한 없음
404: 코스 없음
426: 지원하지 않는 앱 버전
500: 서버 오류

### 실패 응답
```json
{
  "status": 404,
  "message": "여행 코스를 찾을 수 없습니다.",
  "data": null
}
```

