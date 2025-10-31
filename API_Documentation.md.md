# 🧩 API 문서

인증
`POST /api/auth/login`
```json
{
  "email": "user@example.com",
  "password": "password123"
}


{
  "accessToken": "JWT_TOKEN",
  "refreshToken": "REFRESH_TOKEN"
}
```


주문 생성

`POST /api/orders`
```json
{
  "productId": 12,
  "quantity": 2,
  "address": "서울특별시 강남구 ..."
}

```


---
