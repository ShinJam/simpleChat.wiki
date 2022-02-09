> 코드로 관리 되지 않고 secret등 임의로 설정해야 하는 작업

# Environments
- parameter store로 secret 값을 관리 하고 있다.
- 배포전 parameter store에 push 해줘야 한다. 
```bash
$ cd simpleChat
$ export stage=staging
$ make ecr-login
$ make fabric overwrite=1 
```

# Migrations
- 배포하기 전에 터널링을 통해 mitration 수행
```bash
$ cd backend
$ ssh -nNT -L 5432:{RDS ENDPOINT}:5432 kuve-bastion
$ make migrate.up
```

# Deploy k8s
- terraform apply 하면 cluster.yaml 파일이 생성 된다.
- `eksctl create cluster -f cluster.yaml` 하여 eks provisioning(cloudformation이 생성됨)
- yaml 파일 apply
    ```
    $ cd deployment
    $ kubectl apply -f k8s/backend-secret-v1.yaml
    $ kubectl apply -f k8s/backend-configmap-v1.yaml
    $ kubectl apply -f k8s/backend-deploy.yaml
    $ kubectl apply -f k8s/backend-service.yaml
    $ kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
    $ kubectl apply -f k8s/backend-hpa.yaml
    ```

# SSH
- pem 하나로 인증하고 있다.
## Hostname 설정
- local 컴퓨터에서 bastion 접속을 용이하게 하기 위함
```bash
$ cd ~/.ssh
$ vi config
 Host kuve-bastion
    Hostname {bastion ip}
    User ec2-user
    identityfile  ~/.ssh/kuve-ec2.pem
```
## copy pem to bastion
- bastion에서 다른 ec2(jenkins, api-server)에 접근하기 위해 키 복사
```bash
$ pbcopy < kuve-ec2.pem
$ ssh kuve-bastion
$ vi ~/.ssh/kuve-ec2.pem
$ chmod 400 ~/.ssh/kuve-ec2.pem
```

# Jenkins
## plugin 추가 설치
- SSH Agent Plugin
- Slack Notification Plugin
- Generic Webhook Trigger Plugin

## Jenkins API Token 생성
- webhook trigger에 사용
<img src="https://user-images.githubusercontent.com/38058085/152818554-b686b66e-452c-45c9-8977-b4ace46af4a7.png">

## Credntials 생성
- slack notification 을 위한 secret text
- pipline에서 사용할 SSH username and private key
<img src="https://user-images.githubusercontent.com/38058085/152819092-2d91852b-f6d2-42c7-ae4a-f68e1dcc5d50.png">

## pipline 생성
<img src="https://user-images.githubusercontent.com/38058085/152819978-59ba1baf-24bc-4346-bd2b-59890bc9f397.png">
<img src="https://user-images.githubusercontent.com/38058085/152820091-36256cd6-7a1a-4b8c-baf3-26bd3ed33a99.png">
<img src="https://user-images.githubusercontent.com/38058085/152820202-4ae9bcb1-bbcb-48d1-afad-dd235440ac5f.png">
<img src="https://user-images.githubusercontent.com/38058085/152820272-bf723b86-b057-4bc1-a588-22b2b241ed32.png">

# Terraform
- cloud로 build하게 하는 git action이 있지만 varaibles를 일일이 기입해야 하는 번거로움이 있다.
- remote가 아닌 local에서 apply
```
$ cd terraform
$ teeraform apply
```