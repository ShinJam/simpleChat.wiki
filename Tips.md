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

# ✔️ vite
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