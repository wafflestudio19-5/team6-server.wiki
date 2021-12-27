우선 본 문서에 User API 정리 후, 구현되면 swagger 등으로 API 문서 교체 예정

### User API 목록

| HTTP method | path | 명세 링크 | 구현여부 |
| --- | --- | --- | --- |
| POST | /api/v1/users/ | 회원가입 | 구현됨 |
| POST | /api/v1/users/signin/ | 로그인 | 구현됨 |
| GET | /api/v1/users/name/duplicate/ | 유저 이름 중복체크 |  |
| PATCH | /api/v1/users/me/ | 내 회원정보 수정 | 구현예정 |
| GET | /api/v1/users/me/ | 내 회원정보 조회 | 구현예정 |
| GET | /api/v1/users/ | 유저 전체 조회(어드민용) | 구현예정 |
| GET | /api/v1/users/me/purchaseRequests/ | 내 구매요청내역(리스트) | 구현예정 |
| GET | /api/v1/users/me/purchaseRequests/{purchaseRequestId}/ | 내 구매성공내역(개별) | 구현예정 |
| GET | /api/v1/users/me/products/ | 내 판매물품내역(리스트) | 구현예정 |
| GET | /api/v1/users/me/products/{productId}/ | 내 판매물품내역(개별) | 구현예정 |
| GET | /api/v1/users/me/likes/ | 내 관심물품 조회 | 구현예정 |

## 회원가입

### Path

`/api/v1/users/`

### RequestBody

```json
{
	"username": "", [unique] 
	"password": "",
	"nickname": "",
	"phone": "",
	"email": "",
	"location": String or ?? 미정
}
```

### Success Response

- HTTP status: 204 NO_CONTENT

### Error Response

- 중복
    - HTTP status: 409 CONFLICT

```json
{
    "error_code": 9100,
    "error_message": "USER_CONFLICT",
    "detail": ""
}
```

- request body 값이 없거나 잘못됨
    - HTTP status: 400 BAD_REQUEST

```json
NOT YET IMPLEMENTED :(
```

## 로그인

### Path

`/api/v1/login/`

### RequestBody

```json
{
	"name": "", 
	"password": "",
}
```

### Success Response

- HTTP status: 204 NO_CONTENT

### Error Response

- HTTP status: 401 UNAUTHORIZED

---

이하 구현중/구현예정

## 내 회원정보 수정

```json

```

## 내 회원정보 조회

```json

```

## 유저 전체 조회(어드민용)

## 내 구매성공내역(리스트)

## 내 구매성공내역(개별)