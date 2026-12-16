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

## 4. 상세 내용 및 예외 케이스

## 일정과 장소 식별자

- `courseId`는 BE가 발급한 코스 UUID입니다. `itinerary.days[].stops[].place.placeId`는 AI가 반환한 Google Place ID 문자열입니다. BE는 이를 그대로 저장하고 조회 시 같은 값을 반환합니다.
- 각 `place`는 `placeId`, `placeName`, `category` 세 필드로 구성합니다. 장소에 별도 UUID를 발급하지 않습니다. FE는 `placeId`에 UUID 형식 검사를 적용하지 않으며 일차와 `sequence`로 방문 순서를 표시합니다.
- 위도·경도와 `transportToNext`는 응답에 포함하지 않습니다. 좌표나 지도가 없어도 해당 일자의 모든 방문 일정과 코스 상세를 정상적으로 반환합니다.

## 일차별 지도 표시

- **P0**에서는 `days[].mapImageUrl`을 응답에 포함하고, 지도를 제공할 수 없을 때는 `null`을 반환합니다. FE는 그날의 지도 영역만 생략합니다.
- **P1**에서는 상세 조회 시 BE가 일차별 `placeId`를 `sequence` 순으로 배치해 서명한 HTTPS 정적 지도 URL을 구성합니다. [Maps Static API](https://developers.google.com/maps/documentation/maps-static/start)의 `place_id:` 접두어는 마커 요청을 만들 때만 붙입니다. 좌표를 추가 조회하지 않으며 이미지와 URL을 코스에 저장하지 않습니다.
- BE는 지도 이미지를 미리 요청해 확인하지 않습니다. URL 구성에 실패하면 해당 일자만 `null`로 두고, 다음 조회에서 다시 구성합니다. FE에서 이미지 로드가 실패해도 일정은 유지하고, 다시 시도할 때 상세를 재조회합니다.
