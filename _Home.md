# 🍱 MealKit Platform System

> 내부 개발자용 Wiki  
> 통합 밀키트 주문·배송 플랫폼의 구조, 설정, 운영 문서입니다.

---

## 📌 프로젝트 개요

MealKit Platform은 고객, 판매자, 물류 파트너를 연결하는 **End-to-End 밀키트 비즈니스 플랫폼**입니다.  
주문, 결제, 재고, 배송 과정을 자동화하여 **효율적인 운영과 고객 경험 향상**을 목표로 합니다.

---

## 🧩 주요 기능

- 🛒 주문 및 결제 시스템
- 📦 재고/상품 관리
- 🚚 배송 추적 및 상태 관리
- 👨‍🍳 셰프/판매자 전용 대시보드
- 🔐 JWT 기반 인증 및 권한 관리
- 📊 관리자용 통계 페이지

---

## ⚙️ 기술 스택

| 구분 | 기술 |
|------|------|
| Frontend | React / Next.js / TypeScript |
| Backend | Node.js (NestJS) |
| Database | PostgreSQL / Redis |
| Infra | AWS ECS, S3, CloudFront, RDS |
| CI/CD | GitHub Actions / Docker / Terraform |
| Auth | JWT / OAuth2 (Google, Kakao) |

---

## 📚 문서 목차

- [🏗 시스템 아키텍처](./System-Architecture)
- [⚙ 개발 환경 세팅](./Development-Setup)
- [🛒 주요 기능 설명](./Core-Features)
- [🧩 API 문서](./API-Documentation)
- [💾 DB 설계](./Database-Schema)
- [🚀 배포 가이드](./Deployment-Guide)
- [🔒 보안 및 인증](./Security-and-Auth)
- [👥 기여 가이드](./Contributing-Guide)

---

## 👥 팀

| 역할 | 이름 | 담당 |
|------|------|------|
| PM | 김민수 | 일정 관리, 기획 |
| Backend | 이지은 | API, 인증, 데이터베이스 |
| Frontend | 박지훈 | UI, UX, React 개발 |
| DevOps | 최유리 | 인프라, 배포 자동화 |
