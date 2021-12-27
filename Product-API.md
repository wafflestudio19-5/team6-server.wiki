swagger 적용완료 - swagger 참고해주세요

[](https://carrotserver.shop/swagger-ui/index.html)

### API - Product

| HTTP method | URI path | 비고 | 구현여부 |
| --- | --- | --- | --- |
| GET | /api/v1/products/?title=대충제목 | 물품조회 | 페이지네이션 미구현 |
| POST | /api/v1/products/ | 판매글 올리기 | 완료 |
| GET | /api/v1/products/{product_id}/ | 특정 판매글 조회 | 완료 |
| PUT | /api/v1/products/{product_id}/ | 판매글 전체 수정 | 완료 |
| DELETE | /api/v1/products/{product_id}/ | 판매글 삭제 | 완료 |
| PATCH | /api/v1/products/{product_id}/ | 판매글 부분 수정 | 완료 |
| POST | /api/v1/products/{product_id}/like/ | 판매글 관심 목록 설정 | 완료 |
| POST | /api/v1/products/{product_id}/like/cancel/ | 판매글 관심 목록 해제 | 완료 |
| POST | /api/v1/products/{product_id}/chat/ | 채팅(구매요청) 날리기 | 완료 |
| POST | /api/v1/products/{product_id}/reserve/ | 예약중 변경 | 완료 |
| POST | /api/v1/products/{product_id}/reserve/cancel/ | 예약중 취소 | 완료 |
| GET | /api/v1/products/{product_id}/purchases/ | 채팅(구매요청) 보기 | 페이지네이션 미구현 |
| GET | /api/v1/products/{product_id}/purchases/{purchase_request_id}/ | 특정 채팅(구매요청) 보기 | 완료 |
| POST | /api/v1/products/{product_id}/purchases/{purchase_request_id}/confirm/ | 구매확정 | 완료 |

## 물품조회

### Path

GET `/api/v1/products/`

### Request Parameter

- `title`(required false): parameter로 넘겨준 값을 제목에 포함하는 판매글들이 조회됩니다.
- `location`(required true): 미구현

### Success Response

- HTTP status: 200 OK

```json
{
	"count": results count
	"results": [
		{
			"id": product id
			"user": {
								//seller info
							}
			"image": image key
			"title": title
			"price": price
			"location": location
			"like": like
			"chat": chat
			"createdAt": created time
			"updatedAt": updated time
		},
		...
	]
}
```

### Error Response

특정 error response가 없습니다.

## 판매글 올리기

### Path

POST `/api/v1/products/`

### RequestBody

```json
{
	"images": List<Long>
	"title": String
	"content": String
	"price": Long
	"negotiable": Boolean
	"category": String
	"location": String
}
```

### Success Response

- HTTP status: 201 CREATED

```json
{
	"id": product id
	"user": {
						//seller info
					}
	"images": [image keys]
	"title": title
	"content": content
	"price": price
	"negotiable": negotiable
	"category": category
	"location": location
	"hit": hit
	"like": like
	"chat": chat
	"price_suggestion": # of price suggestions
	"createdAt": created time
	"updatedAt": updated time
}
```

### Error Response

400 BAD REQUEST

- `title`, `category`, `location`이 공백이거나 `null`일 경우
- `content`의 길이가 `300`을 초과하거나 `0`일 경우
- `price`의 값이 음수인 경우
- `negotiable`이 `true`나 `false`의 값을 가지지 않는 경우

## 특정 판매글 조회

조회마다 `hit`이 1씩 올라가게 됩니다.

### Path

GET `/api/v1/products/{product_id}/`

### Path Variable

- `product_id`: 해당 id를 가진 판매글이 조회됩니다.

### Success Response

- HTTP status: 200 OK

```json
{
	"id": product id
	"user": {
						//seller info
					}
	"images": [image keys]
	"title": title
	"content": content
	"price": price
	"negotiable": negotiable
	"category": category
	"location": location
	"hit": hit
	"like": like
	"chat": chat
	"price_suggestion": # of price suggestions
	"createdAt": created time
	"updatedAt": updated time
}
```

### Error Response

- 해당 `product_id`를 가진 판매글이 없는 경우 (HTTP status: 404 NOT FOUND)

```json
{
	"error_code": 4200,
	"error_message": "PRODUCT_NOT_FOUND",
	"detail": ""
}
```

## 판매글 전체 수정

지역정보는 수정할 수 없습니다.

### Path

PUT `/api/v1/products/{product_id}/`

### Path Variable

- `product_id`: 해당 id를 가진 판매글이 수정됩니다.

### RequestBody

```json
{
	"images": List<Long>
	"title": String
	"content": String
	"price": Long
	"negotiable": Boolean
	"category": String
}
```

### Success Response

- HTTP status: 200 OK

```json
{
	"id": product id
	"user": {
						//seller info
					}
	"images": [image keys]
	"title": title
	"content": content
	"price": price
	"negotiable": negotiable
	"category": category
	"location": location
	"hit": hit
	"like": like
	"chat": chat
	"price_suggestion": # of price suggestions
	"createdAt": created time
	"updatedAt": updated time
}
```

### Error Response

- 해당 `product_id`를 가진 판매글이 없는 경우 (HTTP status: 404 NOT FOUND)

```json
{
	"error_code": 4200,
	"error_message": "PRODUCT_NOT_FOUND",
	"detail": ""
}
```

- 판매자가 아닌 다른 사람이 수정하려고 시도하는 경우 (HTTP status: 403 FORBIDDEN)

```json
{
	"error_code": 3201,
	"error_message": "PRODUCT_MODIFY_NOT_ALLOWED",
	"detail": ""
}
```

400 BAD REQUEST

- `title`, `category`, `location`이 공백이거나 `null`일 경우
- `content`의 길이가 `300`을 초과하거나 `0`일 경우
- `price`의 값이 음수인 경우
- `negotiable`이 `true`나 `false`의 값을 가지지 않는 경우
- Request Body에 항목이 하나라도 빠지는 경우

## 판매글 삭제

### Path

DELETE`/api/v1/products/{product_id}/`

### Path Variable

- `product_id`: 해당 id를 가진 판매글이 삭제됩니다.

### Success Response

- HTTP status: 204 NO_CONTENT

### Error Response

- 해당 `product_id`를 가진 판매글이 없는 경우 (HTTP status: 404 NOT FOUND)

```json
{
	"error_code": 4200,
	"error_message": "PRODUCT_NOT_FOUND",
	"detail": ""
}
```

- 판매자가 아닌 다른 사람이 삭제하려고 시도하는 경우 (HTTP status: 403 FORBIDDEN)

```json
{
	"error_code": 3202,
	"error_message": "PRODUCT_DELETE_NOT_ALLOWED",
	"detail": ""
}
```

## 판매글 부분 수정

지역정보는 수정할 수 없습니다. `PUT /api/v1/products/{product_id}/`와 다르게 부분 수정이 가능합니다. Request Body에 없는 항목은 수정되지 않습니다.

### Path

PATCH `/api/v1/products/{product_id}/`

### Path Variable

- `product_id`: 해당 id를 가진 판매글이 수정됩니다.

### RequestBody

```json
{
	"images": List<Long>
	"title": String
	"content": String
	"price": Long
	"negotiable": Boolean
	"category": String
}
```

### Success Response

- HTTP status: 200 OK

```json
{
	"id": product id
	"user": {
						//seller info
					}
	"images": [image keys]
	"title": title
	"content": content
	"price": price
	"negotiable": negotiable
	"category": category
	"location": location
	"hit": hit
	"like": like
	"chat": chat
	"price_suggestion": # of price suggestions
	"createdAt": created time
	"updatedAt": updated time
}
```

### Error Response

- 해당 `product_id`를 가진 판매글이 없는 경우 (HTTP status: 404 NOT FOUND)

```json
{
	"error_code": 4200,
	"error_message": "PRODUCT_NOT_FOUND",
	"detail": ""
}
```

- 판매자가 아닌 다른 사람이 수정하려고 시도하는 경우 (HTTP status: 403 FORBIDDEN)

```json
{
	"error_code": 3201,
	"error_message": "PRODUCT_MODIFY_NOT_ALLOWED",
	"detail": ""
}
```

400 BAD REQUEST

- `title`, `category`, `location`이 공백이거나 `null`일 경우
- `content`의 길이가 `300`을 초과하거나 `0`일 경우
- `price`의 값이 음수인 경우
- `negotiable`이 `true`나 `false`의 값을 가지지 않는 경우

## 판매글 관심 목록 설정

아직 유저 모델에 관심 목록 field가 없어서 동작하지 않습니다. 

### Path

POST `/api/v1/products/{product_id}/like/`

### Path Variable

- `product_id`: 해당 id를 가진 판매글이 관심목록에 추가됩니다.

### Success Response

이미 관심 목록에 있는 경우에도 Success Response를 보내게 됩니다.

- HTTP status: 204 NO_CONTENT

### Error Response

- 해당 `product_id`를 가진 판매글이 없는 경우 (HTTP status: 404 NOT FOUND)

```json
{
	"error_code": 4200,
	"error_message": "PRODUCT_NOT_FOUND",
	"detail": ""
}
```

- 판매자가 시도하는 경우 (HTTP status: 403 FORBIDDEN)

```json
{
// 미구현
	"error_code": 
	"error_message": 
	"detail": ""
}
```

## 판매글 관심 목록 해제

아직 유저 모델에 관심 목록 field가 없어서 동작하지 않습니다. 

### Path

POST `/api/v1/products/{product_id}/like/cancel/`

### Path Variable

- `product_id`: 해당 id를 가진 판매글이 관심목록에서 제외됩니다.

### Success Response

관심 목록에 없는 경우에도 Success Response를 보내게 됩니다.

- HTTP status: 204 NO_CONTENT

### Error Response

- 해당 `product_id`를 가진 판매글이 없는 경우 (HTTP status: 404 NOT FOUND)

```json
{
	"error_code": 4200,
	"error_message": "PRODUCT_NOT_FOUND",
	"detail": ""
}
```

## 채팅(구매요청) 날리기

### Path

POST `/api/v1/products/{product_id}/chat/`

### Path Variable

- `product_id`: 해당 id를 가진 판매글에 대한 채팅(구매요청)을 날리게 됩니다.

### RequestBody

```json
{
	"suggested_price": price suggestion
}
```

### Success Response

- HTTP status: 200 OK

```json
{
	"id": pruchase request id
	"user": {
						// buyer info
					}
	"product": product id
	"suggested_price": prices suggestion
	"accepted": false
	"createdAt": created time
	"updatedAt": updated time
}
```

### Error Response

- 해당 `product_id`를 가진 판매글이 없는 경우 (HTTP status: 404 NOT FOUND)

```json
{
	"error_code": 4200,
	"error_message": "PRODUCT_NOT_FOUND",
	"detail": ""
}
```

- 이미 구매요청을 보낸 경우 (HTTP status: 400 BAD REQUEST)

```json
{
	"error_code": 201,
	"error_message": "PRODUCT_ALREADY_REQUESTED_FOR_PURCHASE",
	"detail": ""
}
```

- 해당 판매글이 이미 판매완료 경우 (HTTP status: 400 BAD REQUEST)

```json
{
	"error_code": 202,
	"error_message": "PRODUCT_ALREADY_SOLD_OUT",
	"detail": ""
}
```

- 판매자가 구매요청을 보낸 경우 (HTTP status: 403 FORBIDDEN)

```json
{
// 미구현
	"error_code": 
	"error_message": 
	"detail": ""
}
```

## 예약중 변경

### Path

POST `/api/v1/products/{product_id}/reserve/`

### Path Variable

- `product_id`: 해당 id를 가진 판매글의 상태가 예약중으로 됩니다.

### Success Response

이미 예약중인 경우에도 Success Response를 보내게 됩니다.

- HTTP status: 204 NO_CONTENT

### Error Response

- 해당 `product_id`를 가진 판매글이 없는 경우 (HTTP status: 404 NOT FOUND)

```json
{
	"error_code": 4200,
	"error_message": "PRODUCT_NOT_FOUND",
	"detail": ""
}
```

- 해당 판매글이 이미 판매완료 경우 (HTTP status: 400 BAD REQUEST)

```json
{
	"error_code": 202,
	"error_message": "PRODUCT_ALREADY_SOLD_OUT",
	"detail": ""
}
```

- 판매자가 아닌 다른 사람이 시도하는 경우 (HTTP status: 403 FORBIDDEN)

```json
{
	"error_code": 3203,
	"error_message": "PRODUCT_RESERVE_NOT_ALLOWED",
	"detail": ""
}
```

## 예약중 취소

### Path

POST `/api/v1/products/{product_id}/reserve/cancel/`

### Path Variable

- `product_id`: 해당 id를 가진 판매글의 예약중 상태가 판매중 상태로 바뀌게 됩니다.

### Success Response

 판매중 상태인 경우에도 Success Response를 보내게 됩니다.

- HTTP status: 204 NO_CONTENT

### Error Response

- 해당 `product_id`를 가진 판매글이 없는 경우 (HTTP status: 404 NOT FOUND)

```json
{
	"error_code": 4200,
	"error_message": "PRODUCT_NOT_FOUND",
	"detail": ""
}
```

- 해당 판매글이 이미 판매완료 경우 (HTTP status: 400 BAD REQUEST)

```json
{
	"error_code": 202,
	"error_message": "PRODUCT_ALREADY_SOLD_OUT",
	"detail": ""
}
```

- 판매자가 아닌 다른 사람이 시도하는 경우 (HTTP status: 403 FORBIDDEN)

```json
{
	"error_code": 3204,
	"error_message": "PRODUCT_RESERVE_CANCEL_NOT_ALLOWED",
	"detail": ""
}
```

## 채팅(구매요청) 보기

### Path

GET `/api/v1/products/{product_id}/purchases/`

### Path Variable

- `product_id`: 해당 id를 가진 판매글의 구매요청들이 조회됩니다.

### Success Response

- HTTP status: 200 OK

```json
{
	"count": results count
	"results": [
		{
			"id": pruchase request id
			"user": {
								// buyer info
							}
			"product": product id
			"suggested_price": prices suggestion
			"accepted": boolean
			"createdAt": created time
			"updatedAt": updated time
		},
		...
	]
}
```

### Error Response

- 해당 `product_id`를 가진 판매글이 없는 경우 (HTTP status: 404 NOT FOUND)

```json
{
	"error_code": 4200,
	"error_message": "PRODUCT_NOT_FOUND",
	"detail": ""
}
```

- 판매자가 아닌 다른 사람이 시도하는 경우 (HTTP status: 403 FORBIDDEN)

```json
{
	"error_code": 3205,
	"error_message": "PRODUCT_PURCHASE_REQUEST_LOOKUP_NOT_ALLOWED",
	"detail": ""
}
```

## 특정 채팅(구매요청) 보기

판매 물품이 삭제되어도 구매요청 조회가 가능합니다.

### Path

GET `/api/v1/products/{product_id}/purchases/{purchase_request_id}/`

### Path Variable

- `product_id`: 해당 id를 가진 판매글의 구매요청들에 대해서
- `purchase_request_id`: 해당 id를 가진 구매요청이 조회됩니다.

### Success Response

- HTTP status: 200 OK

```json
{
	"id": pruchase request id
	"user": {
						// buyer info
					}
	"product": product id
	"suggested_price": prices suggestion
	"accepted": boolean
	"createdAt": created time
	"updatedAt": updated time
}
```

### Error Response

- 구매요청의 물품 `id`와 `product_id`가 맞지 않는 경우 (HTTP status: 400 BAD REQUEST)

```json
{
	"error_code": 203,
	"error_message": "PRODUCT_PURCHASE_REQUEST_MISMATCH",
	"detail": ""
}
```

- 판매자가 아닌 다른 사람이 시도하는 경우 (HTTP status: 403 FORBIDDEN)

```json
{
	"error_code": 3205,
	"error_message": "PRODUCT_PURCHASE_REQUEST_LOOKUP_NOT_ALLOWED",
	"detail": ""
}
```

- 해당 `product_request_id`를 가진 판매요청이 없는 경우 (HTTP status: 404 NOT FOUND)

```json
{
	"error_code": 4201,
	"error_message": "PRODUCT_PURCHASE_REQUEST_NOT_FOUND",
	"detail": ""
}
```

## 구매확정

### Path

POST `/api/v1/products/{product_id}/purchases/{purchase_request_id}/confirm/`

### Path Variable

- `product_id`: 해당 id를 가진 판매글의 구매요청들에 대해서
- `purchase_request_id`: 해당 id를 가진 구매요청이 확정됩니다.

### Success Response

- HTTP status: 200 OK

```json
{
	"id": pruchase request id
	"user": {
						// buyer info
					}
	"product": product id
	"suggested_price": prices suggestion
	"accepted": true
	"createdAt": created time
	"updatedAt": updated time
}
```

### Error Response

- 해당 판매글이 이미 판매완료 경우 (HTTP status: 400 BAD REQUEST)

```json
{
	"error_code": 202,
	"error_message": "PRODUCT_ALREADY_SOLD_OUT",
	"detail": ""
}
```

- 구매요청의 물품 `id`와 `product_id`가 맞지 않는 경우 (HTTP status: 400 BAD REQUEST)

```json
{
	"error_code": 203,
	"error_message": "PRODUCT_PURCHASE_REQUEST_MISMATCH",
	"detail": ""
}
```

- 판매자가 아닌 다른 사람이 시도하는 경우 (HTTP status: 403 FORBIDDEN)

```json
{
	"error_code": 3205,
	"error_message": "PRODUCT_PURCHASE_REQUEST_CONFIRM_NOT_ALLOWED",
	"detail": ""
}
```

- 해당 `product_id`를 가진 판매글이 없는 경우 (HTTP status: 404 NOT FOUND)

```json
{
	"error_code": 4200,
	"error_message": "PRODUCT_NOT_FOUND",
	"detail": ""
}
```

- 해당 `product_request_id`를 가진 판매요청이 없는 경우 (HTTP status: 404 NOT FOUND)

```json
{
	"error_code": 4201,
	"error_message": "PRODUCT_PURCHASE_REQUEST_NOT_FOUND",
	"detail": ""
}
```