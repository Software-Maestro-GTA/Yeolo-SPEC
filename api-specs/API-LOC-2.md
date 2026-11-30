# [API-LOC-2] 국가별 도시 전체 목록 조회

## 1. 기본 정보

- **Method**: `GET`
- **Endpoint**: `/api/locations/cities`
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
{
  "countryName": "string"
}

### Request Body
```json
없음
```

## 3. Response 사양

### 성공 응답 (Status 200)
```json
{
  "status": 200,
  "message": "도시 목록 조회 성공",
  "data": {
    "cities": [
      {
        "cityName": "string"
      }
    ]
  }
}
```

### Error Codes
400: countryName 누락, 빈 문자열 또는 잘못된 형식
404: 해당 국가 없음
426: 지원하지 않는 앱 버전
500: 도시 목록 조회 실패/서버 오류

### 실패 응답
```json
{
  "status": 400,
  "message": "국가명을 입력해주세요.",
  "data": null
}
```

## 4. 상세 내용 및 예외 케이스

## 기능

국가명으로 국가를 지정하면 해당 국가의 서비스 등록 도시 전체 목록을 반환한다. `keyword`, `limit`, 페이지네이션은 사용하지 않는다.


## 요청 규칙

- `countryName`은 필수 쿼리 문자열이다. [국가 전체 목록 조회](https://app.notion.com/p/9310f5fe723447c8a13d5700d1a60a6e) 또는 [국가·도시 키워드 검색](https://app.notion.com/p/3f71d7341cda80fea6f2d5e25c0a3b22)에서 받은 `countryName`을 사용한다.
- 정규화한 값으로 등록된 국가명이나 별칭의 완전 일치를 조회한다. 영문 대소문자와 공백·구분자·발음 부호 차이는 정규화한다. 접두어 검색은 [국가·도시 키워드 검색](https://app.notion.com/p/3f71d7341cda80fea6f2d5e25c0a3b22)을 사용한다.
- 값이 누락되거나 정규화한 값이 비어 있거나 100자를 넘으면 HTTP `400`을 반환한다. 국가를 찾지 못하면 HTTP `404`를 반환한다.

## 요청 예시

```javascript
GET /api/locations/cities?countryName=%EC%9D%BC%EB%B3%B8
Accept-Language: ko
```

쿼리 값은 URL 인코딩한다. 위 요청의 `countryName`은 `일본`이다.


## 응답 및 화면 연결

- `data.cities`는 선택한 국가의 등록 도시를 표시명 기준 오름차순으로 담는다. 각 항목의 `cityName`은 응답 언어에 맞는 도시 표시명이다.
- 국가가 존재하고 등록 도시가 없으면 HTTP `200`과 `data.cities` 빈 배열을 반환한다.
- 도시를 선택하면 조회에 사용한 국가명과 선택한 도시의 `cityName`으로 지역 선택을 완료한다.

## 언어 정책

국가·도시 표시명은 요청의 Bearer 토큰으로 확인한 사용자의 저장 언어, `Accept-Language`, 서비스 기본 언어 순으로 결정한다. 표시명은 `ko`와 `en`을 지원하며 기본 설정값은 `ko`다. 현재 공통 응답의 `message`는 한국어로 제공된다.
