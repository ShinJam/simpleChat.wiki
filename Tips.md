# ✔️ Vue
## alis 설정
reference by : [`Vue3 - Vite` project alias src to @ not working](https://stackoverflow.com/questions/66043612/vue3-vite-project-alias-src-to-not-working)
```
// vite.config.js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import path from 'path'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  }
})
```
### bootstrap
reference by: [BootstrapVue 3](https://cdmoro.github.io/bootstrap-vue-3/getting-started/#bundlers)
```
$ npm i bootstrap bootstrap-vue-3 --save
```

### Auth
reference by: [github.com/SinghDigamber/vue-login-signup-ui](https://github.com/SinghDigamber/vue-login-signup-ui)

### request with axios
```
// https://www.npmjs.com/package/vue-axios
$ npm install --save axios vue-axios
```

### vuex
reference by: [Vue.js JWT Authentication with Vuex and Vue Router](https://www.bezkoder.com/jwt-vue-vuex-authentication/)
```
$ npm install --save vuex@4.0.1
```

# ✔️ Vite
## env 설정
.env파일에 키 앞에 `VITE_`가 붙어야 한다. 
```
VITE_API_URL=...
```

# ✔️ Go
## build exclude directories
go가 build 할 때 directory 앞에 _가 붙어있거나 testdata [디렉토리는 제외](https://github.com/golang/go/issues/30058#issuecomment-459888562)한다.

# ✔️ Database
### database namaing convention
- table 이름
  - 소문자
  - 단수
## Postgresql
### psql
```
\l - 전체 데이터베이스 조회
\c - 데이터베이스 연결
\dn - 전체 schema 조회
\dt - public schema의 table 조회
\dt schema1.* - schema1의 table 조회
```

# ✔️ Git actions
## CI
- test code, vet, staticcheck, golint, commitlint action 구현
  - test와 와 vet이많이 느리다. #16
  - [action-staticcheck](https://github.com/reviewdog/action-staticcheck) action을 사용하여 review에 남겨질수 있도록 추가
  - [golangcli-lint-aciton](https://github.com/golangci/golangci-lint-action)를 사용하여 go lint 검사
- composite를 사용하여 중복되는 코드 제거
- `actions/cache@preview`를 사용하여 패키지다운로드 한것을 caching하여 속도 개선 3~5초 감소
- action 성공여부를 slack notification 전송
  <img width="487" alt="Screen Shot 2022-01-21 at 4 30 44 PM" src="https://user-images.githubusercontent.com/38058085/150485093-7d14b607-75c9-45a1-a513-758fa3c2377d.png">



# ✔️ EKS
## eksctl
### provisioning
```
$ eksctl delete cluster -f cluster.yaml
```
### delete cluster
```
$ eksctl delete cluster -f cluster.yaml
```
### create iam role
```
$  eksctl create iamidentitymapping --cluster  <clusterName> --region=<region> --arn arn:aws:iam::123456:role/testing --group system:masters --username admin
```


<details>
    <summary>Reference</summary>

- [Creating and managing clusters](https://eksctl.io/usage/creating-and-managing-clusters/#creating-and-managing-clusters)
- [Manage IAM users and roles](https://eksctl.io/usage/iam-identity-mappings/#manage-iam-users-and-roles)


</details>

# ✔️ Terraform
## AWS resource 전체 삭제
- install [cloud-nuke](https://github.com/gruntwork-io/cloud-nuke)
```shell
$ brew install clude-nuke
```
- Excuetion
```shell
$ cloud-nuke aws --region ap-northeast-2 --exclude-resource-type iam
```

## curl status code 확인

```shell
$ curl -w " - status code: %{http_code}" http://localhost:8080
```

<details>
    <summary>Reference</summary>

- [[Shell] curl로 호출하고 HTTP status code 확인하기](https://blog.leocat.kr/notes/2018/08/03/shell-fetch-http-status-code-from-curl-result)

</details>

## instance 초기화
인스턴스 생성후 패키지 설정등 초기화 방법에는 세가지 방법이 있다.
1. Ansible
2. run script
3. [cloud-init](https://cloudinit.readthedocs.io/en/latest/)

2번 방법을 사용하기위해 script를 만들고 [user_data](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance)에 넘겨줬다.

## ssh tunneling

```shell
$ ssh -nNT -L {LCOAL_PORT}:{RDS_ENDPOINT}:{REMOTE_PORT} {HOSTNAME}
```

## api 요청만 접근 가능하게 하는 SG
sg의 Source를 다른 sg를 갖는다면 그 sg을갖고 있는 요청만 받을 수 있다.

## Permission denied (publickey).
ssh 접근시 denied 됐을 때 여러가지 이유가 있을 수 있지만 authorized_keys가 삭제돼 문제 발생.
삭제된 이유로는 cloudinit 사용하면서 발생
- 해결 방법1: 임으로 authorized_keys 추가

# ✔️ Linux
## commands
- `getent group docker`: docker그룹의 user 확인
- `id`: 현재 유저 정보
- `chwon -R user:group dir`: dir를 recursive하게 user:group 변경
- `sudo usermod -aG docker $USER`: docker 그룹에 현재 유저 추가
- `gpasswd -d user2 sshgroup`: sshgroup에서 user2제거
- `su --shell /bin/bash ks1`: ks1 유저로 새로운 shell 실행
- `yum list installed jenkins`: jenkins 설치 확인