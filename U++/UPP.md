# C++与Blueprint通信
#### BlueprintNativeEvent
* 允许蓝图重写CPP逻辑，但仍然可以在CPP中提供默认实现
* **注意**
* 假设有函数CountdownHasFinished();
  留给蓝图实现的是原名，即**CountdownHasFinished()**
  而C++中实现的（默认的逻辑）是CountdownHasFinished **_Implementation** ();
  **只能写_Implementation**函数的实现，写原函数实现会编译错误

#### PostInitProperties()
* 作用：初始化UObject相关属性，但是适用于**构造后**的额外属性初始化
* 调用时机：构造函数之后，默认属性初始化完成后

#### EventDispatcher
  ##### 声明(header file)
  ```cpp
  DECLARE_DYNAMIC_MULTICAST_DELEGATE(FOnMyEvent);
  //有DYNAMIC的是可以与蓝图通信的，如果只在CPP中使用EventDispatcher则应该声明DECLARE_MULTICAST_DELEGATE,开销更低
  UCLASS()
  class Proj_API AMyActor : public AACtor
  {
      GENERATED_BODY()
  public:
      AMyActor();

      // 事件代理声明，其他类可以绑定它, 因此要声明为UPROPERTY
      UPROPERTY(BlueprintAssignable, Category = "Event")
      FOnMyEvent OnMyEvent;
      
      // 调用这个方法触发事件
      void TriggerEvent();
  }
  ```
  * 触发：cpp文件中,这行代码触发了事件，所有已绑定的监听者都会响应。
  ```cpp
  void AMyActor::TriggerEvent()
  {
      // 触发事件
      OnMyEvent.Broadcast();
  }
  ```
  ##### 订阅事件并处理
```cpp
// AnotherActor.h
UCLASS()
class MYPROJECT_API AAnotherActor : public AActor
{
    GENERATED_BODY()
public:
    AAnotherActor();
protected:
    virtual void BeginPlay() override;
    // 事件处理函数
    UFUNCTION()
    void OnEventTriggered();
};
// AnotherActor.cpp
void AAnotherActor::BeginPlay()
{
    Super::BeginPlay();
    // 假设 MyActor 是另一个包含事件的 Actor
    //注意一定要能获取到发出EventDispatcher的原类的实例，这样才能调用到该类实例中的局部变量OnMyEvent
    AMyActor* MyActor = Cast<AMyActor>(GetWorld()->GetFirstPlayerController()->GetPawn());
    if (MyActor)
    {
        // 订阅事件
        MyActor->OnMyEvent.AddDynamic(this, &AAnotherActor::OnEventTriggered);
        
        //写法二
        MyActor->OnMyEvent.AddUObject(this,&AAnotherActor::OnEventTriggered);
    }
}

```



# ACTOR相关
**生成角色**
**FActorSpawnParameters**为用来生成角色的参数结构体，可控制Actor所有者、生命周期管理、碰撞处理 etc.
通常要设置的有：
>>Owner
>>Instigator(设置施法者)->用来标记仇恨等（一般用于武器和子弹等）

生成方式：
GetWorld->SpawnActor\<AActor\>(ActorClass,Location,Rotation，*可选SpawnParams)；


**GetMesh()**
默认返回第三人称网格

----------
# 资源加载

**TSoftObjectPtr<Type>**  **软指针**
储存是**资源路径**，而不是直接存储对象指针
支持懒加载，只有在LoadSynchronous()或者RequestAsyncLoad()时才真正加载资源，即同步或异步加载
**更省内存**
适用于大量资源管理，如武器音效、道具音效等**动态资源**，可以根据需求加载/释放

## 异步/同步加载资源
* 要通过UAssetManager提供的一个**全局静态管理器**，获取资源流管理器(Streamable Manager)用来加载资源
* 资源路径获取：注意类型是**FSoftObjectPath**
### 异步加载资源（相对不会卡顿）
* **预加载方式（beginplay中）**
通常都是一些较为常用的，比如子弹音效
>>头文件.h
```cpp
private:
    // 软引用的音效（可在蓝图中修改）
    UPROPERTY(EditAnywhere, Category = "Sound")
    TSoftObjectPtr<USoundBase> MissileSoundSoftPtr;

    // 存储实际的音效对象
    USoundBase* CachedMissileSound;

    // 异步加载完成回调
    void OnMissileSoundLoaded();
```
>>.cpp
```cpp
AMyCharacter::AMyCharacter()
{
    PrimaryActorTick.bCanEverTick = false;

    // 设置默认音效路径（可以在蓝图中修改）
    MissileSoundSoftPtr = TSoftObjectPtr<USoundBase>(FSoftObjectPath(TEXT("/Game/Sounds/MissileLaunchCue.MissileLaunchCue")));

    CachedMissileSound = nullptr;  // 初始化为空
} 
void AMyCharacter::BeginPlay()
{
    Super::BeginPlay();
    // 预加载音效，避免后续卡顿
    if (!MissileSoundSoftPtr.IsNull())
    {
        FSoftObjectPath SoundPath = MissileSoundSoftPtr.ToSoftObjectPath();
        UAssetManager::GetStreamableManager().RequestAsyncLoad(
            SoundPath,
            FStreamableDelegate::CreateUObject(this, &AMyCharacter::OnMissileSoundLoaded)
        );
    }
}
void AMyCharacter::OnMissileSoundLoaded()
{
    // 加载完成后缓存音效
    if (MissileSoundSoftPtr.IsValid())
    {
        CachedMissileSound = MissileSoundSoftPtr.Get();
    }
}
void AMyCharacter::FireMissile()
{
    if (CachedMissileSound)
    {
        // 直接播放缓存的音效
        UGameplayStatics::PlaySoundAtLocation(this, CachedMissileSound, GetActorLocation());
    }
    else if (MissileSoundSoftPtr.IsValid())
    {
        // 兜底方案，万一缓存失败，临时加载
        USoundBase* TempSound = MissileSoundSoftPtr.Get();
        if (TempSound)
        {   //然后在发射动作的函数中进行检查并播放（利用UGameplayStatics）
            UGameplayStatics::PlaySoundAtLocation(this, TempSound, GetActorLocation());
        }
    }
}
```
* **普通异步加载**
```cpp
// 声明软引用类型
TSoftObjectPtr<USoundBase> MissileSoundSoftPtr;  // 用于缓存导弹音效资源
FStreamableManager StreamableManager;  // 异步加载的管理器

// 在发射导弹时调用
void AMyCharacter::OnMissileFired()
{
    // 检查是否已经加载过导弹音效
    if (MissileSoundSoftPtr.IsValid())
    {
        // 获取并播放导弹音效
        USoundBase* MissileSound = MissileSoundSoftPtr.Get();
        UGameplayStatics::PlaySoundAtLocation(this, MissileSound, GetActorLocation());
    }
    else
    {
        // 如果音效尚未加载，异步加载音效
        LoadMissileSoundAsync();
    }

    // 发射导弹的其他逻辑
    FireMissile();
}

// 异步加载导弹音效
void AMyCharacter::LoadMissileSoundAsync()
{
    // 设置软引用路径
    MissileSoundSoftPtr = TSoftObjectPtr<USoundBase>(FSoftObjectPath(TEXT("SoundCue'/Game/Sounds/MissileSound.MissileSound'")));

    // 异步加载音效
    if (!MissileSoundSoftPtr.IsPending())
    {
        // 请求异步加载资源，并设置加载完成后的回调函数
        StreamableManager.RequestAsyncLoad(MissileSoundSoftPtr.ToSoftObjectPath(), FStreamableDelegate::CreateUObject(this, &AMyCharacter::OnMissileSoundLoaded));
    }
}

// 异步加载完成后的回调函数
void AMyCharacter::OnMissileSoundLoaded()
{
    // 加载完成后检查资源是否有效
    if (MissileSoundSoftPtr.IsValid())
    {
        // 获取加载完成的导弹音效并播放
        USoundBase* MissileSound = MissileSoundSoftPtr.Get();
        UGameplayStatics::PlaySoundAtLocation(this, MissileSound, GetActorLocation());
        UE_LOG(LogTemp, Warning, TEXT("导弹音效已加载并播放"));
    }
    else
    {
        // 如果加载失败
        UE_LOG(LogTemp, Error, TEXT("导弹音效加载失败"));
    }
}
```


### 同步加载资源（阻塞式加载，可能会卡顿）
UAssetManager::GetStreamableManager().LoadSynchoronous(FilePath);


**TSubClassOf**
Syntax:TSubClassOf< BaseClass >VarName;
or TSubClassOf< BaseClass >VarName = DeriveClass::StaticClass();
* ProjectileClass 存的是 BaseClass（或其子类）的类型，而不是具体的对象
* 作用：让不同实例存不同子类，并在运行时动态创建
  
-------
# TRANSFORM

**FTransform**
1.要获取某处位置，如插槽Socket
>>**Mesh->GetSocketTransform(TEXT("SocketName"),ERelativeTransformSpace::RTS_World)**
ERelativeTransformSpace是枚举类，获取世界全局变换或者相对变换

## Vector(Location)

**.TransfromVector()**
* 作用：将向量从**局部坐标系**转换到**世界（全局）坐标系**
* 括号中接收想要转换的向量
* 用法如FTransfrom(CameraRotation) **.** TransfromVector(MuzzleOffset);

## Rotation

**UKismetMathLibrary::FindLookAtRotation(FVector Start,FVector Target);**
* 返回值为**FRotator**
* 计算出来的FRotator表示当前物体从Start位置朝向Target方向所需要的旋转角度

**FKismetMathLibrary::RInterpTo(const FRotator& Current, const FRotator& Target, float DeltaTime, float InterpSpeed);**
* 对于FRotator类型的**插值**函数
* 常见使用场景：相机旋转平滑过渡，角色或物体朝向调整，动画过渡，etc...

--------

# MACROs宏
**WITH_EDITOR**
* 用法：#if WITH_EDITOR
* 这个代码**只会在编辑器模式下编译**，而最终发布的游戏版本不会被编译进可执行文件

**WITH_EDITORONLY_DATA**
* 只在编辑器模式下存在的数据

**FReferenceCollector**
* 手动添加对需要且不希望垃圾回收的UObject的硬引用。当该对象被删除且其析构函数运行时，该对象将自动清除其所添加的所有引用

**Cast**与**CastChecked**
* Cast:转换失败返回Nullptr
* CastChecked：转换失败抛出错误
**使用方式**
Cast< NewType >(Object);
CastChecked< NewType >(Object);
也可以写成CastChecked< NewType,OriginalTyppe >(Object);

**ensure**&**check**

| 宏 | 失败时候的行为 | 适用场景 |
|:----|:----------------|:-------------|
|ensure| 输出错误，**继续执行** | 可能会失败但不会导致严重崩溃，比如可选组件丢失 |
| check | 直接**崩溃** (assert) | 绝对不能失败的情况，比如**空指针解引用、数组越界**|


