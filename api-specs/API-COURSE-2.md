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
      "tags": ["string"],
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
                  "googlePlaceId": "string",
                  "placeName": "string",
                  "category": "string",
                  "latitude": "number",
                  "longitude": "number",
                },
                "transportToNext": {
                  "type": "walking | transit | driving | taxi | unknown | none",
                  "distance": "number|null",
                  "minutes": "number|null",
                  "cost": "number|null",
                  "memo": "string|null"
                }
              }
            ]
          }
        ]
      }
    }
  }
};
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

## 4. 상세 내용 및 예외 케이스

## 서버 경로 검증을 생략하는 코스 응답

- 날짜별 `sequence`, `place.googlePlaceId`, `place.latitude`, `place.longitude`로 방문 순서와 지도 위치를 전달합니다.
- 다음 장소가 있고 이동 경로를 확인하지 않은 구간은 `transportToNext.type`을 `unknown`으로 반환합니다. `distance`, `minutes`, `memo`, `cost`는 모두 `null`입니다.
- 날짜별 마지막 방문지는 `transportToNext.type`을 `none`으로 반환합니다. 기존에 저장된 코스의 이동 수단·거리·시간·교통비·안내를 조회할 때는 저장된 값을 사용합니다.

## 이전 응답 예시

```json
{
  "courseId": "string",
  "title": "string",
  "region": "string",
  "startday": "string(YYYY-MM-DD)",
  "duration": "string",
  "total_cost": "int",
  "days": [
    {
      "day": "int",
      "memo": "string",
      "stops": [
        {
          "sequence": "int",
          "placeName": "string",
          "category": "string",
          "arrival_time": "string(HH:MM)",
          "stay_minutes": "int",
          "memo": "string",
          "transport_to_next": "string",
          "cost": "int",
          "place_id": "string"
        }
      ]
    }
  ]
}
```
