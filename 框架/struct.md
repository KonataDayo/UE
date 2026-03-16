# GameMode和GameState
## GameMode
* 存储位置：**只存在于服务器上**
* 作用：定义和实现规则
->如：出现的玩家数量和观众数量，玩家进入游戏的方式，游戏是否可暂停，关卡之间的过度（游戏是否动画开场）
* tips
>>给定时间内只能使用一个GameMode
>>每次关卡进行游戏实例化的时候，GameModeActor将通过UGameEngine::LoadMap()函数进行实例化

## GameMode
* 存储位置：存在于服务器上且会被赋值到所有**客户端**
* 特征：基于规则的事件在游戏中发生，需要进行追踪并和**所有**玩家共享
* GameState应该追踪**游戏进程中变化的属性**,这些属性**与所有人皆相关，且所有人可见**
>>**信息将通过GameState进行存储和同步**

常见信息：游戏已运行事件、每个个体玩家加入游戏的事件、当前GameMode的基类、游戏是否开始

-------

# PlayerController
* 1. 输入处理 eg. 输入模式切换，输入事件处理
* 2. 视角控制 eg. 镜头效果（震动、抖动、过渡动画）
* 3. 角色控制
* 4. 游戏逻辑交互 eg. UI交互（获取HUD）、事件触发
* 5. 网络同步

-------

# AI
## Behavior Tree
注意：Behavior Tree一定是以Task结尾
### 节点Composites
#### Selector
前序遍历 找到能执行的子树时Selector停留在该分支中，等待其执行结束后转到Seletor的父节点继续决策流
#### Sequence
从左到右 序列节点**会持续执行其子项**，直到遇到失败的节点
#### SimpleParallel
#### 修饰器
相当于BehaviorTree中的if-else语句

### 功能
* Run EQS query on a regular basis
间隔一定时间不断执行 用于**持续更新AI对环境的感知**

## EQS(Environment Query System)
tips:EQS离不开导航网格，使用EQS前记得设置导航网格

# ANIMATION
## MONTAGE
