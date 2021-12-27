swagger 적용완료 - swagger 참고해주세요

[](https://carrotserver.shop/swagger-ui/index.html)

### API - Image

| HTTP method | URI path | 비고 |  |
| --- | --- | --- | --- |
| POST | /api/v1/images/ | 이미지 업로드 | 구현완료 |
| GET | /api/v1/images/{image_id}/ | 이미지 다운로드 | 구현완료 |
| PUT | /api/v1/images/{image_id}/ | 이미지 업데이트 | 구현완료 |
| DELETE | /api/v1/images/{image_id}/ | 이미지 삭제 | 구현완료 |

## 이미지 업로드

### Path

PUT `/api/v1/images/`

### Request Body

- `image`: form-data 형식

### Success Response

- HTTP status: 201 CREATED

```json
{
	"id": image id
	"updated_at": updated time
	"created_at": created time
}
```

### Error Response

- 서버에 이미지 저장 실패했을 때 (HTTP status: 500 INTERNAL SERVER ERROR)

```json
{
	"error_code": 10001,
	"error_message": "IMAGE_LOCAL_SAVE_FAIL",
	"detail": ""
}
```

## 이미지 다운로드

### Path

GET `/api/v1/images/{image_id}/`

### Path Variable

- `image_id`: 해당 id를 가진 이미지를 다운로드합니다.

### Success Response

- HTTP status: 200 OK: InputStream 형식

### Error Response

- 해당 `image_id`를 가진 이미지가 없을 때 (HTTP status: 404 NOT FOUND)

```json
{
	"error_code": 4300,
	"error_message": "IMAGE_NOT_FOUND",
	"detail": ""
}
```

## 이미지 업데이트

### Path

 PUT `/api/v1/images/{image_id}/`

### Path Variable

- `image_id`: 해당 id를 가진 이미지를 업데이트합니다.

### Success Response

- HTTP status: 200 OK

```json
{
	"id": image id
	"updated_at": updated time
	"created_at": created time
}
```

### Error Response

- 해당 `image_id`를 가진 이미지를 올리지 않은 유저가 시도할 때 (HTTP status: 403 FORBIDDEN)

```json
{
	"error_code": 3301,
	"error_message": "IMAGE_UPDATE_NOT_ALLOWED",
	"detail": ""
}
```

- 해당 `image_id`를 가진 이미지가 없을 때 (HTTP status: 404 NOT FOUND)

```json
{
	"error_code": 4300,
	"error_message": "IMAGE_NOT_FOUND",
	"detail": ""
}
```

## 이미지 삭제

### Path

 DELETE `/api/v1/images/{image_id}/`

### Path Variable

- `image_id`: 해당 id를 가진 이미지를 업데이트합니다.

### Success Response

- HTTP status: 204 NO CONTENT

### Error Response

- 해당 `image_id`를 가진 이미지를 올리지 않은 유저가 시도할 때 (HTTP status: 403 FORBIDDEN)

```json
{
	"error_code": 3302,
	"error_message": "IMAGE_DELETE_NOT_ALLOWED",
	"detail": ""
}
```

- 해당 `image_id`를 가진 이미지가 없을 때 (HTTP status: 404 NOT FOUND)

```json
{
	"error_code": 4300,
	"error_message": "IMAGE_NOT_FOUND",
	"detail": ""
}
```