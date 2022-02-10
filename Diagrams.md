# Flow Chart
## ✔️ UI Flow Chart
<img src="https://user-images.githubusercontent.com/38058085/149257784-bf663846-cade-4c85-8eb0-5e0946af7f8c.png">

## ✔️ Message Flow Chart
* Monolithic으로 구현 되었기 때문에 하나의 컨테이너안에 ws와 http 요청을 같이 받는다.
* User가 chat room에 입장하면 해당 room을 subscribe 하게 된다.
* 메세지를 보내면 redis에서 publish 하게 되면서 채팅방에 메세지가 보이게 된다.
<img src="https://user-images.githubusercontent.com/38058085/149257051-d4461d44-9010-4135-b935-8653c4336444.png" >

# ✔️ k8s
<img src="https://user-images.githubusercontent.com/38058085/153378635-5feb2e52-93e4-4404-9c95-c490fc03414f.png">


# System Design
## version 1
### AWS
<img src="https://user-images.githubusercontent.com/38058085/152791929-cdf2453b-f17e-42f5-b5bd-d4ab8e47d2bc.png">

### ✔️ CI/CD
<img src="https://user-images.githubusercontent.com/38058085/152792434-eecf9ff9-50e7-4a85-808b-97f7386d3c70.png" >

## version 2
### ✔️ AWS
<img src="https://user-images.githubusercontent.com/38058085/153347158-7b59a037-75b3-4043-a291-98d91596d950.png">