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
- BE는 수신한 모든 사용자용 `progress`의 `step`과 `message`를 변환하거나 모아서 보내지 않고 즉시 FE에 그대로 전달합니다. 연결 유지용 주석은 진행 이력에 포함하지 않습니다.
- AI의 `complete`는 내부 결과입니다. BE가 `tasteProfile`과 `summary`를 검증하고 저장한 뒤 [취향 분석](https://app.notion.com/p/3911d7341cda8028902ce908c0d10791)(API-PREF-3)의 `complete` 응답에서 `data`에는 `tasteProfileId`만 담습니다.
- AI는 스트림이 열린 뒤 실패하면 `error`의 본문에 `status`와 `message`를 담습니다. BE는 AI의 `error`, `complete` 없이 끝난 스트림, 잘못된 결과 또는 저장 실패를 작업 실패로 처리합니다. FE 스트림이 열려 있으면 공개 `error`를 한 번 보낸 뒤 닫습니다.

## 사진 전처리와 유효 건수

- BE는 동의 확인과 중복 작업 판정을 마친 뒤, 역지오코딩 전에 기간·촬영 위치를 고려해 대표 사진을 최대 20건 선별합니다. 원본 이미지와 위도·경도는 AI에 보내지 않습니다.
- BE는 Google Reverse Geocoding으로 `country`, `city`, `region`, `district`를 채웁니다. `placeName`은 `formatted_address`, `placeTypes`는 해당 주소의 `types`이며 유형이 없으면 `[]`입니다. Nearby Search와 Place Details는 호출하지 않습니다.
- 각 항목에 `sourceImageId`와 촬영 시각으로 계산한 `timeContext`를 포함합니다. BE는 위치를 확인할 수 없는 기록을 제외하고 유효한 사진 **5~20건**을 `items`로 보냅니다. 요청 예시는 배열 원소 하나를 나타냅니다.
- BE에서 유효한 사진이 5건 미만이면 AI를 호출하지 않습니다. AI도 중복 ID는 한 번만 세고 빈 ID, 잘못된 촬영 시각, 미상 주소를 제외한 뒤 5건 이상인지 확인합니다.

## 사진 부족 오류 변환

AI가 유효 건수 부족으로 HTTP 400 또는 SSE `error`의 `status: 400`을 반환하면 BE는 아래 공개 오류로 통일합니다. 다른 형식 오류와 구분합니다. FE 연결 전에는 HTTP 400으로 반환하고, 연결 후에는 SSE `error`의 본문으로 보냅니다.

```json
{"status":400,"message":"분석 가능한 이미지 메타데이터가 부족합니다.","data":null}
```
