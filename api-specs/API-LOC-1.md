# [API-LOC-1] 국가 전체 목록 조회

## 1. 기본 정보

- **Method**: `GET`
- **Endpoint**: `/api/locations/countries`
- **통신 방식**: REST
- **인증 필요**: N
- **Success Status**: `200`

## 2. Request 사양

### Header
{
  "Accept-Language": "ko",
  "X-App-Version": "{appVersion}"
}

### Path Params
없음

### Query Params
없음

### Request Body
```json
없음
```

## 3. Response 사양

### 성공 응답 (Status 200)
```json
{
  "status": 200,
  "message": "국가 목록 조회 성공",
  "data": {
    "countries": [
      {
        "countryName": "string"
      }
    ]
  }
}
```

### Error Codes
426: 지원하지 않는 앱 버전
500: 국가 목록 조회 실패/서버 오류

### 실패 응답
```json
{
  "status": 500,
  "message": "내부 처리 오류가 발생했습니다.",
  "data": null
}
```

## 4. 상세 내용 및 예외 케이스

## 기능

입력창의 국가 탐색에 사용할 서비스가 지원하는 국가 전체 목록을 반환한다. 검색 API가 아니므로 `keyword`, `limit`, 페이지네이션을 사용하지 않는다.


## 응답 규칙

- `data.countries`는 서비스에 등록된 전체 국가 목록이다. 데이터가 없으면 HTTP `200`과 빈 배열을 반환한다.
- 각 항목의 `countryName`은 응답 언어에 맞는 국가 표시명이다.
- 응답 언어의 국가 표시명 기준으로 오름차순 정렬한다.

## 화면 연결

- 입력창을 열었을 때 국가 목록을 조회한다.
- 기본 ‘전체’ 화면의 추천 항목과 인기 도시는 클라이언트에서 미리 선정하여 표시한다. 이 API는 인기 도시 선정 기능을 제공하지 않는다.
- 국가를 선택하면 해당 `countryName`을 [국가별 도시 전체 목록 조회](https://app.notion.com/p/d229034f35314303a1edf8dcfd66551d)의 `countryName` 쿼리 파라미터로 전달한다.

## 언어 정책

국가·도시 표시명은 요청의 Bearer 토큰으로 확인한 사용자의 저장 언어, `Accept-Language`, 서비스 기본 언어 순으로 결정한다. 표시명은 `ko`와 `en`을 지원하며 기본 설정값은 `ko`다. 현재 공통 응답의 `message`는 한국어로 제공된다.
