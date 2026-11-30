# [API-AI-1] 취향 분석

## 1. 기본 정보

- **Method**: `POST`
- **Endpoint**: `/internal/ai/taste-profile/analysis`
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
  "items": [
    {
      "sourceImageId": "string",
      "location": {
        "country": "string",
        "city": "string",
        "region": "string",
        "district": "string",
        "placeName": "string(촬영 좌표 역지오코딩 결과의 formatted_address)",
        "placeTypes": ["string(역지오코딩 결과의 주소 유형. 값이 없으면 빈 배열)"]
      },
      "timeContext": {
        "capturedAt": "string(ISO-8601)",
        "dayOfWeek": "mon | tue | wed | thu | fri | sat | sun",
        "isWeekend": "boolean",
        "timeBucket": "dawn | morning | afternoon | evening | night",
        "season": "spring | summer | autumn | winter"
      }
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
  "tasteProfile": {
    "travelPurpose": {
      "relaxation": "number(1-5)",
      "sightseeing": "number(1-5)",
      "culturalExperience": "number(1-5)",
      "gourmet": "number(1-5)",
      "natureExploration": "number(1-5)",
      "activity": "number(1-5)",
      "shopping": "number(1-5)",
      "festivalEvent": "number(1-5)",
      "wellness": "number(1-5)",
      "selfDevelopment": "number(1-5)"
    },
    "travelPaceDensity": "slow_stay | balanced | dense_schedule | spontaneous | long_stay",
    "preferredLocationType": {
      "bigCity": "number(1-5)",
      "smallTownAlley": "number(1-5)",
      "natureHinterland": "number(1-5)",
      "beachResort": "number(1-5)",
      "mountainPlateau": "number(1-5)",
      "historicalCity": "number(1-5)",
      "themeParkResort": "number(1-5)",
      "famousSpotPreferred": "number(1-5)",
      "hiddenSpotPreferred": "number(1-5)"
    },
    "activityPreference": {
      "viewing": "number(1-5)",
      "experience": "number(1-5)",
      "adventure": "number(1-5)",
      "photographyVideo": "number(1-5)",
      "gourmetExploration": "number(1-5)",
      "nightlife": "number(1-5)",
      "shopping": "number(1-5)",
      "relaxation": "number(1-5)",
      "localInteraction": "number(1-5)"
    },
    "spendingTendency": "cost_effective | moderate | luxury",
    "companionType": "solo | couple | friends | family | with_children | with_parents | group | with_pet | social",
    "foodPreference": {
      "localFoodActive": "number(1-5)",
      "famousRestaurantCentered": "number(1-5)",
      "streetFood": "number(1-5)",
      "cafeDessert": "number(1-5)",
      "fineDining": "number(1-5)",
      "familiarFoodPreferred": "number(1-5)",
      "dietaryRestriction": "number(1-5)",
      "sightseeingOverFood": "number(1-5)"
    },
    "seasonalEnvironmentPreference": [
      "warm_region | cold_region | summer_resort | winter_sports | spring_flower_autumn_foliage | dry_weather | off_season | peak_season"
    ]
  },
  "summary": {
    "intro": "string",
    "hashtags": [
      "string"
    ],
    "types": [
      {
        "typeCode": "string",
        "typeName": "string",
        "lowName": "string",
        "highName": "string",
        "score": "number"
      }
    ],
    "recommendCity": {
      "countryName": "string",
      "cityName": "string",
      "reason": "string"
    }
  }
}
```

### Error Codes
400: 전처리 메타데이터 부족/형식 오류
401: 내부 인증 실패
500: AI 서버 오류

### 실패 응답
```json
{
  "status": 400,
  "message": "분석 가능한 전처리 메타데이터가 부족합니다.",
  "data": null
}
```

## 4. 상세 내용 및 예외 케이스

## SSE 응답 사양

- AI는 사용자에게 보여줄 진행 상황을 `progress` 이벤트로 전송합니다. `data`는 문자열 `step`과 화면에 표시할 문자열 `message`를 포함합니다.
- `step`은 열린 문자열입니다. 분석 흐름에 따라 값과 개수, 순서가 달라질 수 있으며 같은 값이 반복될 수 있습니다. 성공 응답의 단계는 예시입니다.
- BE는 각 `progress`를 수신하는 즉시 FE에 중계합니다. AI의 `complete`는 분석 결과를 반환하는 내부 이벤트입니다. BE는 분석 결과를 저장한 뒤 FE에 `tasteProfileId`로 완료를 알립니다.
- AI 스트림 시작 이후 실패하면 `error`의 `data`에 `status`와 `message`를 담습니다. BE는 이를 공개 API의 오류 형식으로 변환합니다.
