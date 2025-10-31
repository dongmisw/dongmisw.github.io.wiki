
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
erDiagram
    USERS ||--o{ ORDERS : creates
    ORDERS ||--|{ ORDER_ITEMS : includes
    PRODUCTS ||--o{ ORDER_ITEMS : contains
    ORDERS ||--o| PAYMENTS : has
    ORDERS ||--o| DELIVERIES : tracks




