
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
