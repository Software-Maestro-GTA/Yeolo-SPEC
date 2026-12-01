# [API-AUTH-4] 로그아웃

## 1. 기본 정보

- **Method**: `POST`
- **Endpoint**: `/api/auth/logout`
- **통신 방식**: REST
- **인증 필요**: Y
- **Success Status**: `200`

## 2. Request 사양

### Header
{
  "Authorization": "Bearer {accessToken}",
  "Content-Type": "application/json",
  "Accept-Language": "ko",
  "X-App-Version": "{appVersion}"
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
  "message": "로그아웃 성공",
  "data": null
}
```

### Error Codes
401: 인증 필요/토큰 만료
426: 지원하지 않는 앱 버전
500: 서버 오류

### 실패 응답
```json
{
  "status": 401,
  "message": "인증이 필요합니다.",
  "data": null
}
```

## 4. 상세 내용 및 예외 케이스

## 로그아웃 범위

- `Authorization: Bearer {accessToken}`으로 사용자를 식별한다. 요청 본문은 생략하거나 빈 객체를 보낼 수 있다.
- 현재 BE는 식별한 사용자에게 저장된 리프레시 토큰을 삭제한다. 이미 발급된 액세스 토큰은 활성 계정에서 만료 시각까지 유효하다.
- Next.js는 웹 로그아웃 시 세션 쿠키를 삭제한다.
- 앱과 웹의 독립 세션을 지원할 경우, 현재 세션만 종료하는 로그아웃과 전체 세션 종료의 동작을 구분하여 명세한다.
