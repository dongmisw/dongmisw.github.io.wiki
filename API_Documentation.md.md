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


## 주문 생성

`POST /api/orders`

{
  "productId": 12,
  "quantity": 2,
  "address": "서울특별시 강남구 ..."
}




---

## 💾 `Database-Schema.md`

```markdown
# 💾 데이터베이스 설계

## 주요 테이블

| 테이블 | 설명 |
|---------|------|
| `users` | 회원 정보 |
| `products` | 상품 정보 |
| `orders` | 주문 및 상태 |
| `payments` | 결제 내역 |
| `subscriptions` | 구독 관리 |
| `deliveries` | 배송 상태 |

---

## ERD (개략)
```mermaid
erDiagram
    USERS ||--o{ ORDERS : creates
    ORDERS ||--|{ ORDER_ITEMS : includes
    PRODUCTS ||--o{ ORDER_ITEMS : contains
    ORDERS ||--o| PAYMENTS : has
    ORDERS ||--o| DELIVERIES : tracks





---

## 🚀 `Deployment-Guide.md`

```markdown
# 🚀 배포 가이드

## CI/CD 파이프라인

- **GitHub Actions** → `build`, `test`, `deploy`
- **ECR + ECS** → Docker 이미지 자동 배포
- **Terraform** → AWS 인프라 코드 관리

---

## 배포 순서

```bash
git checkout main
git pull origin main
yarn build
docker build -t mealkit-api .
docker push <AWS_ECR_URL>
terraform apply
