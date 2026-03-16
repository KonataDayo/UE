# UNREAL AI SYSTEM
## Components
* Navigation Mesh
* Behavior Tree
* Blackboard(AI Data)
* Environment Query System
* PawnSensing & AIPerception

## Module Preparations
**要手动添加AI组件**
* 在ProjName.Build.cs文件中
>>PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "HeadMountedDisplay", **"GameplayTasks"**(可选) , **"AIModule"**    });


------
## Behavior Tree
C++与UE中BehaviorTree蓝图的交互方式：BlackboardKeySelector
通过KeySelector来给BT提供条件判断变量
```cpp
// header file(.h)
UPROPERTY(EditAnywhere,Category="AI")
FBlackboardKeySelector AttackRangeKey;

// .cpp
BlackboardComp->SetValueAsObject("ExactKeyName",nullptr);
// key name case sensitive!!!
```

### BTService
```cpp
void USBTService_MyService::TickNode(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory, float DeltaSeconds)
{
    // logic...
    /*
    *OwnerComp->行为树组件引用，可获取bt实例 GetBlackboardComponent之类的
    *基本逻辑为：游戏逻辑 -> 变量发生更新 -> BBComp(SetValueAsXXX)
    *从而实现交互
    */
}
```
### BTTask
```cpp
EBTNodeResult::Type USBTTask_RangedAttack::ExecuteTask(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory)
{
    //EBTNodeResult::Type为ENUM
    if(XXX)
    {
        return EBTNodeResult::Failed;
    }
    if(XXXX)
    {
        return EBTNodeResult::Succeeded;
    }
}
```

### Reminders
* Spawn的角色的BeginPlay与OnPossess时机
一般Spawn更可能是在BeginPlay中或之后进行的，那实际上在OnPossess中去初始化/进行一些处理是更为合适的
* AIController创建Blackboard的时机？
  - 这个问题是什么意思？->如果我们在AIController还没创建BlackboardComponent的时候就去GetBlackboardComponent的话就会获取到空指针（在我上一个Spawn的情况就遇到过）
  - AIController**不会**在**自动**构造的时候就创建并初始化BlackboardComp
  - 关键函数:**UseBlackboard(UBlackboardData* Asset, UBlackboardComponent*& OutComp)**,可以指定Asset，然后让OutComp使用这个Asset，称为一个能够正确运行的BlackboardComp
  - RunBehaviorTree(MyBT)用于**启动行为树**，内部会调用UseBlackboard,这就是问题的来源:$我希望先填入部分Blackboard Key，然后再RunBehaviorTree$，此时我们要提前UseBlackboard!!
  - How?一般在**OnPossess()**中先调用UseBlackboard,再进行逻辑处理
  - 当然你也可以先进行防御性编程，先检查，没有再调用
* 希望一直运行的BTTask
要记得改为InProgress,也可以在里面写逻辑判断
```cpp
EBTNodeResult::Type UBTT_AddSteeringForce::ExecuteTask(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory)
{
	return EBTNodeResult::InProgress;
}
```


-------

## PawnSensing & AI Perception
声明
```cpp
//AIPawn.h
UPROPERTY(VisibleAnywhere,Category="AI")
UPawnSensingComponent* PawnSensingComp;

UPROPERTY(VisibleAnywhere,Category="AI")
UAIPerceptionComponent* AIPerceptionComp;
```
具体虚函数可到定义查看
### 使用PawnSensingComponent的一个例子
```cpp
//AIPawn.h
void OnPawnSeeImpl();
virtual void PostInitializeComponents() override;

//AIPawn.h
void AAIPawn::PostInitializeComponents()
{
    Super::PostInitializeComponents();
    // Bind Event to OnSeePawn(自带的事件)
    // when spotted Pawn(can be selected) call function "OnPawnSeeImpl"
    PawnSensingComp->OnSeePawn.AddDynamic(this,&AAIPawn::OnPawnSeeImpl);
}

void OnPawnSeeImpl()
{
    // Game Logic...
}

```

------

## Environment Query System
作用：用于检测某点/某些对象的周围情况，包括与Object之间的距离，LineTrace(Visibility)，Pathfinding等等
### How to run EQS in C++
#### UEnvQueryInstanceBlueprintWrapper
UEnvQueryInstanceBlueprintWrapper 是一个 用于封装环境查询实例的类，它允许 蓝图 和 C++ 代码 异步 执行 EQS 查询 并获取查询结果。

#### Code
``` cpp
#include "EnvironmentQuery/EnvQueryInstanceBlueprintWrapper.h"
UEnvQueryInstanceBlueprintWrapper* QueryInstance = UEnvQueryManager::RunEQSQuery(GetWorld(),MyEQS,
                                                    Querier,EEnvQueryRunMode::RandomBest5Pct,nullptr);
// Querier is usually "this"
// GetWorld() can be replaced with "this" in some of the basic objects

// bind event to EQS (??)
if(ensure(QueryInstance))
{
    QueryInstance->GetOnQueryFinishedEvent().AddDynamic(this,FunctionToCall);
}
```

### TestingPawn
### EnvQueryContext
用于获取某些需要的数据
* 例如：我需要获取所有角色的引用，那么可以在EnvQueryContext中完成(BP)