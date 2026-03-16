# MULTIPLAYER GAMES
## How To Transfer Information?
### Peer-To-Peer
#### 原理
将移动等等的信息直接传输到别的PC上
#### 优点
无需向服务器申请动作操作，无需等待（no lag time）
#### 缺点
* 有大量的数据通过网络传输
* 只适合简单的二人游戏，三人以上数据量变大
* 没有权威版本(Authority Version)

### Client-Server Model
#### 实现方式
##### Listen-Server
**特点**
* Playing The Game 有一台玩家机器充当服务器，正在游玩游戏
* Rendering Graphics 需要渲染服务器版本游戏的画面
##### Dedicated-Server
**特点**
* Not Playing the Game 使用专用服务器
* Not Rendering Graphics

专用服务器允许服务器机器只处理权威版本的游戏并将数据复制到客户端的大型多人游戏中
但这样做**每个客户端**都需要向服务器发送申请并等待数据被复制回来

## What Unreal Engine Uses?
* Authoritative
* Cilent-Server
### 连接到服务器的办法
BP
>>Execute Console Command->Command"Open *(ServerIPAdress)"

C++
