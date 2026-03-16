# UE4 Multiplayer Network

## Server-Client
* 1 Server, multiple Clients
* 不能信任客户端(Client)，所有重要信息要**通过服务器(Server)验证**
  - 信息通过服务器交换，服务器为中心
* Listen Server & Dedicated Server
  - Listen: 一个玩家先创建房间等待; Dedicated: 所有用户都是客户端，没有玩家

Q: 我们是客户端时，是在操纵本地角色还是远程角色？(Replicate Movement)
A: 本地产生效果，比如开火效果，发射子弹的动画等，但是子弹真正的发射，和碰撞检测等逻辑，都是要由服务器来计算判断的

* Gamemode是存在于Server的，Client不存在Gamemode，都是复制的Server的
* GameState,Pawn(All players),PlayerState(all players)会进行复制,Client和Server上都存在且同步可互相获取
* PlayerController: Server上有所有Client的和Server自身的，而Client只有本地的PC

## Replication
服务端同步到客户端(单向)
The replication process only works **from Server to Client** and NOT the other wayround
* ps. Actor及其派生类才有Replication能力(Gameplay Framework)

### Actor Replication
1. 服务端生成，客户端也跟着生成(在服务端生成一个replicate对象)
2. 当前Actor的所有属性复制，组件复制，RPC的总开关

开启ActorReplication
```cpp
AMyActor::AMyActor()
{
  PrimaryActorTick.bCanEverTick = true;
  // 打开Actor Replication
  bReplicates = true;
}
```

### Property Replication
```cpp
// .h
#include "Net/UnrealNetwork.h"
UPROPERTY(Replicated, VisibleAnywhere)
float Health = 100.f;

virtual void GetLifetimeReplicatedProps(TArray<FLifetimeProps>& OutLifetimeProps) const override;

// .cpp
void AMyClass::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const override
{
  Super::GetLifetimeReplicatedProps(OutLifetimeProps);
  // Setting up, list all the variables we want to replicate
  DOREPLIFETIME(AMyClass, Health);
}
```
#### Conditional Replication
```cpp
DOREPLIFETIME_CONDITION(AMyClass, Health, COND_OwnerOnly);
```
![alt text](<../pics/Screenshot 2026-03-10 222617.png>)

### UObject Replication
they are replicated **via an AActor**, still requiring you to have some sort of AActor to handle the replication

#### 判断是否服务器
```cpp
HasAuthority()
// HasAuthority()->bool
```
要注意判断HasAuthority，因为如果不判断，拿SpawnActor来举例，会导致在Server上生成了一个(这个会Replicate到Client)，然后Client上又执行一遍代码再生成一个，这时候就生成了两个重复的

### RepNotify
**(Blueprint)** 设置为Rep_Notify的变量，在该变量发生复制的时候，服务端和收到该值的客户端都可以调用一个自定义的回调函数(Callback Function)
C++版本**只在客户端**调用函数
```cpp
// .h
// ReplicatedUsing = (funcName)
UPROPERTY(ReplicatedUsing = OnRep_Armor, VisibleAnywhere)
float Armor = 0.f;

UFUNCTION()
void OnRep_Armor();
```

### Component Replication

### Relevancy
Scenario: the map/level is big enough to make *Player B* miles away from *Player A*, meaning Player A might not need to update Player B's information.(might seem to be irrelevant to Player A at the moment)
Resolving the question of **"who can see who"**
**How?**
To determine the relevant set of Actors of a player.Tests can be implemented in the function of
```cpp
virtual bool IsNetRelevantFor(const AActor* RealViewer, const AActor* ViewTarget, const FVector& SrcLocation) const override;
```
1. (Ownership check) If the Actor is marked as **'bAlwaysRelevant'**, is owned by the Pawn or PlayerController, is the Pawn, or the Pawn is the Instigator of some action like noise or damage, it is **relevant**
- 自己控制/拥有的,属于自己的PlayerController的，或者是行为发动者(Instigator)，判断为相关Relevant
2. (Ownership-chain check) If the Actor is marked as **'bNetUseOwnerRelevancy'** and has an Owner, use the Owner's Relevancy
- 开启了bNetUseOwnerRelevancy那么该actor不自行判断，看他的Owner是否相关(e.g. 武器本身不判断相关性，但是拿着武器的人对你可见，武器就可见)
3. If the Actor is marked **'bOnlyRelevantToOwner'**, and does NOT pass the first check, return false and regard as irrelevant
4. (Physical Attachment check) If the Actor is attached to the Skeleton of another Actor, then its relevancy is determined by the relevancy of its base(parent)
5. If the Actor is hidden("bHidden == true") and the root component does not collide then the Actor is irrelevant
- Neither can it be seen, nor can it be collided with,so, IRRELEVANT!
- If there is no root component, 'AActor::IsNetRelevantFor()' will log a warning and ask if the Actor should be set to 'bAlwaysRelevant = true'
6. If 'AGameNetworkManager' is set to use distance-based relevancy, the Actor is relevant if it is closer than the net cull distance

EXAMPLE:
```cpp
bool ABaseCharacter::IsNetRelevantFor(const AActor* RealViewer, const AActor* ViewTarget, const FVector& SrcLocation) const
{
    // 1. 先走引擎默认逻辑（比如距离裁剪、bAlwaysRelevant等）
    bool bIsRelevant = Super::IsNetRelevantFor(RealViewer, ViewTarget, SrcLocation);

    if (bIsRelevant)
    {
        // 2. 只有默认逻辑认为“可能相关”时，再执行我们的逻辑过滤
        const AMyPlayerController* PC = Cast<AMyPlayerController>(RealViewer);
        if (PC)
        {
            // 如果是敌对阵营 且 没被我方侦测到
            if (this->TeamID != PC->TeamID && !this->IsSpottedByTeam(PC->TeamID))
            {
                return false; // 虽然距离够近，但由于视野没开，依然不发包给该客户端
            }
        }
    }
    return bIsRelevant;
}
```

### Prioritization
Actors have a float variable called "NetPriority"
* The higher the NetPriority is, the more bandwith received relative to others

Calculation is done by
```cpp
virtual float AActor::GetNetPriority(const FVector& ViewPos, const FVector& ViewDir, 
class AActor* Viewer, AActor* ViewTarget, 
UActorChannel* InChannel,
float Time, bool bLowBandwidth) override; 
```

## Ownership
* Actor Replication & connection relevancy
  - bOnlyRelevantToOwner 拥有这个Actor的connection才会接收这个actor的更新，通过Ownership来控制要复制的变量，可以让无关的变量只停留在本地，无需复制到其他无关的上面，可以避免作弊，减小开销
  - determines which connections get updates for each actor
* RPCs need to determine which client will execute a run-on-client RPC
* Actor property replication conditions when the owner is involved

```txt
Lastly, the owning connection is important for actors that are autonomous proxies (Role is ROLE_AutonomousProxy). 
For these actors, their role is downgraded to ROLE_SimulatedProxy while their properties are replicated to connections that don't own these actors.
```

ps. Owner更多是用于网络游戏的逻辑判断

Ownership-Related Functions
* GetWorld()->SpawnActor()
* SetOwner();
* Possess(OnPossess > PossessedBy > SetOwner), UnPossess
* GetOwner

docs:
Each 'Connection' has a PlayerController, created specifically for that Connection. A PlayerController, which is created for that reason is owned by that Connection.
```txt
To determine if an actor in general is owned by a connection, 
you query for the actors most outer owner, and if the owner is a PlayerController, 
then that actor is also owned by the same connection that owns the PlayerController.

Their owner will be the PlayerController that they are possessed by. During this time, 
  they are owned by the connection of the PlayerController. 
The Pawn is only owned by this connection during the time it is also owned/possessed by the PlayerController. 
So as soon as the PlayerController no longer possesses the Pawn,
  the Pawn is no longer owned by the connection.

// Components
Component
->Owning Actor of the very component
->Owning PlayerController of the very Actor
```
EXAMPLE: The Pawn/Character. They are possessed by the PlayerController and during that time, the PlayerController is the owner of the possessed Pawn. This means the Connection that owns this PlayerController also owns the Pawn.

## Actor Role
1. Authority
2. Simulated Proxy
3. Autonomous Proxy

![alt text](<../pics/Screenshot 2026-03-05 222222.png>)
ps. 最大的笑脸表示在该端的host
* Server中所有的角色都是Authority，因为Server内要负责计算/判断
* Autonomous: 有自主权，可以直接获取到玩家的输入操作(Controller)，但是所有移动操作都要通过服务器来判断
* Simulated: 对复制Replicate获取到的数据来**插值模拟**,插值方式可以写代码自主选择

### Role In Server-Client Model
can be concluded into 4 categories:
1. **Server Only**: **only** exist on the **server**
2. **Server & Clients**: exist on the **server and all clients**(meaning, the object is owned by server!)
3. **Server & Owning**: exist on the server and the owning client(literally, the owner is a client)
4. **Owning Client Only**: **only** exist on the **owning client**
* EXAMPLE: (ATTENTION! everything we are talking about is on the basis of a **listen server model**)
![alt text](image.png)

* EXAMPLE(DEDICATED SERVER)
![alt text](image-1.png)

## RPC(Remote Procedure Calls)
* functions that are called locally, but executed remotely on another machine(seperate from the calling machine)
* Primary use: do unreliable gameplay events that are transient or cosmetic in nature, e.g. play sound, spawn particles
* RPC **can't** have a **return value**! But it surely can have parameters to be passed in

可以实现
1. 客户端调用，服务端执行
2. 服务端调用，客户端执行
* 不可以有返回值
* 默认是"Unreliable",重要的要设置为Reliable
>> TODO: Unreliable和Reliable指的是什么?


### 设置
#### Blueprint
**Add Custom Event**
CustomEvent的Replicates选项设置有三个:
* Run On Server
* Run On Owning Client
* Net MultiCast
#### CPP
要将一个函数声明为RPC，要:
* Server
* Client
* NetMulticast
* 关键字添加到UFUNCTION声明
```cpp
UFUNCTION( Client )
void ClientRPCFunction();

UFUNCTION( Server )
void ServerRPCFunction();

UFUNCTION( NetMulticast )
void MulticastRPCFunction();

UFUNCTION( Client, Reliable )
void ClientRPCFunction();
```
约定俗成是先写Client/Server/NetMulticast

### RPC调用
![alt text](<../pics/Screenshot 2026-03-05 230144.png>)

### 如何获取/设置Owner
通过获取ActorRole( 通过函数**GetLocalRole** )
>>注意IsLocallyControlled在BeginPlay阶段还没准备好 
1. Server
* Server的Owner就是**Self**
2. Client
* 先通过IsLocallyControlled筛选出本地的Client,在Client上调用生成角色的函数(RPC,只在Server上执行,Reliable)
* Attention! 因为RPC这里是在Server上执行，直接获取Self是Server而不是Client
* 一种比较清楚的方式是通过传入参数Owner,然后就可以在调用函数的时候传入Client的GetSelf了

#### OnPossess(APawn* InPawn)
关于这个函数只会在**Server**上执行
而Client上则一般是执行OnRep_Controller

#### Requirements & Caveats
1. They must be called from **Actors**
2. The Actor must be **replicated**
3. If the RPC is being called *from server to be executed on a client*, only the **client who actually owns that Actor will execute** the function.
>> Q: 为什么客户端要owns Actor?
>> A: 并非所有服务器上的Actor都会同步到每一个Client，而RPC想要正确执行就要求**Client必须在内存中存在这个Actor的实例**，这样Actor才是和该Client是Relevant的
>>> AActor::GetNetConnection()如果返回nullptr说明Server认为这个对象是"公共的"或者"环境的"，则无法处理特定玩家的Client RPC
>>> ps. Multicast RPC不需要Ownership，只要在Client上能看到Actor(处于Relevant范畴内即可)
4. If the RPC is being called from *client to be executed on the server*, **the client must own the Actor** that the RPC is being called on.
>> 底层逻辑: 你只能修改你自己的东西
>> 实际上是**权限隔离**，否则就会容易发生作弊的风险，比如你发一个RPC去修改一个和当前Client(或者说当前Connection)无关的Actor，相当于修改别人的数据，并不合理
5. Multicast RPCs are an exception:
* If they are called from the server, the server will execute them locally as well as execute them on all currently connected clients.
* If they are called from clients, they will only execute locally, and will not execute on the server.(也就是相当于一个普通的本地函数，只会在当前Client执行，其他的Client,Server都不会执行)

Q: 根据Caveat No.4可知，当我们(作为Client)想要打开一扇门，而这扇门是Server拥有的(涉及到游戏进度所以要让Server持有，防止作弊)，但是作为Client的我们并不能直接发送RPC到这个门让它去打开(执行请求)，RPC会没掉因为作为Client的我们并不拥有这扇门，那么应该如何处理？
A: introducing **Forwarding via Ownership Chain**，我们通过Client's PlayerController(因为PC's Owner是我们Client自身)发送RPC到Server，**请求Server**去帮我们处理逻辑，而Server是拥有这扇门的，可以进行处理。这样一来，RPC就可以被正确发送了

### Validation
```txt
// Official Docs from Epic
Recently, the ability to add validation functions to RPCs was added to serve as a choke point for detecting bad data/inputs.
The idea is if the validation function for an RPC detected that any of the parameters were bad,
it could notify the system to disconnect the client/server who initiated the RPC call.
```
```cpp
UFUNCTION( Server, WithValidation )
void SomeRPCFunction(int32 AddHealth);

bool SomeRPCFunction_Validate( int32 AddHealth )
{
  if ( AddHealth > MAX_ADD_HEALTH )
  {
    return false; // This will disconnect the caller
  }
  return true; // This will allow the RPC to be called
}

void SomeRPCFunction_Implementation( int32 AddHealth )
{
  Health += AddHealth;
}
```

