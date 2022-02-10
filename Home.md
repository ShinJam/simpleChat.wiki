# ⚡️ Practice 
- Developing from application to ci/cd and deployment with k8s
- Messaging Architecture 구축(i.e. Redis, Kafka, RabbitMQ)
- Go language

# 🍔 Skill Stack
<img src="https://user-images.githubusercontent.com/38058085/153376898-2ad2d477-f2ac-41d5-80c6-ae487e6a900c.jpg">

## ✔️ Frontend
- Vue3를 사용한 UI 구성
- vite로 build
- Vuex를 사용하여 상태관리
- bootstrap5를 사용한 style
- Websocket으로 socket 통신

## ✔️ Backend
- Go Fiber로 API 구현
- postgres로 유저, 채팅 정보 저장
- [golang-migrate/migrate](https://github.com/golang-migrate/migrate)로 migration 관리
- [sqlx](https://github.com/jmoiron/sqlx)를 사용하여 query 요청
- Redis로 pub/sub 구현

## ✔️ IaC
- terraform으로 provisioning
- terraform cloud로 state 관리

## ✔️ AWS
- EKS + ec2로 api 서버 구성
- ECR로 api image 관리
- s3에 front 배포
- Redis를 사용하기 위해 Elasticache 사용
- parameter store를 사용하여 environment 관리

## ✔️ CI/CD
- github action로 lint, test 실행
- jenkins로 frontend 및 backend 배포
  - front: npm build 후 s3와 sync
  - back: kubectl apply 실행