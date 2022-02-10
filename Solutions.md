# 🔑 Why chose these?
## k8s
부하 분산을 위해 로드벨런서를 사용하고 그에 따른 서버 스케일 아웃을 및 오케스트레이션을 위한 kubernetes 사용
## Websocket
실시간 양방향 채팅을 위해 socket 통신을 구현한다. webRTC를 사용할 수 도 있지만 최소한의 개발을 위해 자료가 많고 client 개발에 대한 이해도가 낮기 때문에 socket으로 선택
## Redis
그룹 채팅을 귀현하기 위해서는 그룹에 있는 모든 사람들에게 메세지를 전달해야 한다. 따라서 pub/sub을 할수 있고 가장 간단하고 이해가 편한 redis를 사용한다. kafka, RabbitMQ 등 다양한 메세징 솔루션들이 있다. 정확한 차이는 추후 더 알아봐야 한다.

# ✔️ Vue3
## v-for v-if 동시 사용
v-for로 데이터를 조회하여 v-if조건 사용에 문제가 있었다.
user list에서 현재 접속한 user을 제외하여 랜더링 하고 싶었으나 email이 없다고 undefined 에러가 났다.
```html
<div
  class="col-2 card profile"
  v-for="user in state.users"
  v-if="user.email != state.currentUser.email"
  :key="user.id"
>
```
해결방법으로 여러가지가 있지만 제일 간단한 [computed를 사용](https://stackoverflow.com/a/48934453/12364975)하여 filter된 list를 사용하는 방법으로 해결했다.
```html
<div
  class="col-2 card profile"
  v-for="user in state.usersList"
  :key="user.id"
>

<script>
...
usersList: computed(() => state.users.filter(user => user.email != state.currentUser.email))
...
<script>
```

## Router:Navigation Guard
- 목표: 로그인 상태 일때만 /home에 갈 수 있게 하기
- 시도 1: onBeforeMount
  ```
      onBeforeMount(() => {
      if (!state.currentUser) {
        router.push("/login");
      } else {
        state.user.email = state.currentUser.email;
      }
  ```
- 시도 2: beforeEnter 에서 useStore 사용
- 문제
  - 시도 1: home 컴포넌트가 mount되기전에 채크해서 routing 시켜주기를 기대했지만 routing하기전에 마운팅도 되기 때문에 문제가 발생했다
  - 시도 2: useStore로 store을 사용했는데 undefined 에러가 발생하는데 정확한 이유는 모르겠지만 store를 불러오기전에 routing 이 되는 듯하다.
- 해결: store를 직접 import
  - `import store from '@/store/index';`



# ✔️ Go

## Integration Test:Redis
api 테스트 작성중 redis 연결을 mock해야 하는 문제 발생
- 해결
  - 함수를 overwrite를 할 수 없기 때문에 임시로 띄운 redis를 사용하는 방법으로 해결
  - [miniredis](https://github.com/alicebob/miniredis)사용하여 unit test용 redis 실행
- 개선
  - redis interface를 만들어서 유연하게 함수들이 유연하게 mock 될수 있도록 리팩토링

## Integration Test:SQL
api 테스트중 db에 접근을 mock해야 하는 문제 발생
- 해결
  - [go-sqlmock](https://github.com/DATA-DOG/go-sqlmock)를 사용하여 query를 mock하여 해결
  - [dockertest](https://github.com/ory/dockertest)를 사용하면 테스트 디비 실행
  - [textfixtures](https://github.com/go-testfixtures/testfixtures)를 사용하여 테스트 데이터 준비
    - [factory-go](https://github.com/bluele/factory-go)라는 라이브러리도 있다.


## zero value
updated_at이 nullable인데 User 모델에서 nullable하지 않은 type을 받고 있어 아래와 같은 에러가 발생했다.
`Scan error: unsupported Scan, storing driver.Value type <nil> into type time.Time`
sql.NullString 타입으로 바꿔줄 수 있지만 잘 사용되지 않는 필드고 편리한 방법으로 포인터를 사용하여 해결했다. 이 방법은 nil-safeness를 포기하는 방법이다.


# ✔️ Nginx
## WebSocket Proxy
reverse proxy를 사용한다면 socket 통신을 위해 설정을 해줘야 한다.
```
  proxy_http_version 1.1;
  proxy_set_header Upgrade $http_upgrade;
  proxy_set_header Connection "Upgrade";
```
- http1.1 명시
  - websocket으로 upgrade는 http1.1에서만 된다. 관련 이슈: [WebSocket over HTTP2](https://github.com/websockets/ws/issues/1458)
- upgrade 헤더를 명시해줘야 한다.
  - ws 요청은 Upgrade 헤더를 사용한다. Upgrade hop-by-hop 헤더로 end-to-end 헤더가 아니기때문에 중간에 케시나 프록시에의해 전달이 안되기도 한다.
- 연결을 닫지않고 연결 상태로 유지하도록 해야한다.
![websocket request](https://user-images.githubusercontent.com/38058085/149462229-eb6c95cf-8f10-41aa-87fd-9ad53aeea0e3.png)

# ✔️ Postgresql
## User table 생성 불가
user는 예약어기 때문에 user이름으로 table을 생성할 수 없다.
따라서 schema를 생성하여 [schema안에서 table을 생성](https://stackoverflow.com/a/61137257/12364975)해준다.
postgresql에서 schema는 namespace와 같다.

