# GAS
## Concepts
### Ability System Component(ASC)
本质是一个UActorComponent
用途：处理框架下交互逻辑，including: 技能使用，属性，效果,etc.
*ps. 要应用GAS的Actor都需要有组件(会释放技能，会被技能造成影响伤害的都算进去)

区分：
* 拥有ASC的Actor: **OwnerActor**
* ASC实际作用的Actor: **AvatarActor**

### Gameplay Tags
层级标签
替代原来的Bool或者Enum之类的，更高效标记对象行为状态 

### Gameplay Ability
标识一个actor可以做的**行为/技能**
e.g. 平a，吟唱技能，击飞倒地，使用道具，交互物件
可以动态添加，可以同时激活多个GameplayAbility(有点类似威能)

### Gameplay Effect
Gameplay Ability对自己/别人**产生影响的途径**
简单理解是buff，增益

### Attribute Set
负责定义和持有属性，并且管理属性的变化，包括网络同步
同样是在actor中被添加为**成员变量**，注册到ASC
可以在属性变化前/后(PreAttributeChange/PostGameplayEffectExecute)处理相关逻辑，通过委托

## 使用注意
### I. Introduce GAS(引入)
要在.Build.cs中添加"GameplayAbilities","GameplayTags","GameplayTasks"

### II. Interface Inheritence
用来识别是否有GAS组件
e.g.
```cpp
class AGASSampleCharacter : public ACharacter, 
    public IAbilitySystemInterface{(...)};
```

### III. 声明ASC
```cpp
UPROPERTY(VisibleAnywhere)
class UAbilitySystemComponent* AbilitySystem;
```

#### ps. Skill Storage
```cpp
TArray<TSubclassOf<UGameplayAbility>> MyAbilities;
```

#### ps. Give Abilities(Initialization)
```cpp
void AGASSampleCharacter::BeginPlay()
{
    Super::BeginPlay();
    if (HasAuthority() && MyAbilities.Num() > 0)
    {
        for(int32 i = 0; i < MyAbilities.Num(); i++)
        {
            if (!MyAbilities[i]) continue;
            AbilitySystem.GiveAbility(FGameplayAbilitySpec(MyAbilities[i].GetDefaultObject(),1,0));
        }
    }
    AbilitySystem.InitAbilityActorInfo(this,this);
}
```
只写ASC或者继承GA蓝图是没有技能的，必须要通过GiveAbility学习到技能

### 避免快速输入带来技能冲突
添加一个Tag: Ability.Positive(其他名字应该也可以，这里只是示例)
在GE的class default中Block Abilities with Tags:

### 受击
用一个GE_Hit来实现，这个是主动发出的，对其他角色造成效果的GE

- 受击生效逻辑
角色是被赋予一个**BeAttack**(被攻击)的Ability，
  - 之所以受击也是一个Ability是因为有的是不会受击(不会被别人的攻击打断自己的动画，即没有受击动画，只会受到伤害)，比如一些boss
  - 受击后播放蒙太奇
  - Trigger
    - 被添加Tag(比如此处为AbilityHit的Tag)

### 受伤/扣血
实际上Hit和Damage是两个不同的GE,先后生效

#### Duration Policy
* Instant(进来就处理/计算伤害)
* Infinite(常驻技能or被动/需要手动解除e.g.被冰冻了要狂按鼠标)
* Has Duration

### FGameplayAttributeData
```cpp
/** Place in an AttributeSet to create an attribute that can be accesed using FGameplayAttribute. It is strongly encouraged to use this instead of raw float attributes */
USTRUCT(BlueprintType)
struct GAMEPLAYABILITIES_API FGameplayAttributeData
{
	GENERATED_BODY()
	FGameplayAttributeData()
		: BaseValue(0.f)
		, CurrentValue(0.f)
	{}

	FGameplayAttributeData(float DefaultValue)
		: BaseValue(DefaultValue)
		, CurrentValue(DefaultValue)
	{}

	virtual ~FGameplayAttributeData()
	{}

	/** Returns the current value, which includes temporary buffs */
	float GetCurrentValue() const;

	/** Modifies current value, normally only called by ability system or during initialization */
	virtual void SetCurrentValue(float NewValue);

	/** Returns the base value which only includes permanent changes */
	float GetBaseValue() const;

	/** Modifies the permanent base value, normally only called by ability system or during initialization */
	virtual void SetBaseValue(float NewValue);

protected:
	UPROPERTY(BlueprintReadOnly, Category = "Attribute")
	float BaseValue;

	UPROPERTY(BlueprintReadOnly, Category = "Attribute")
	float CurrentValue;
};
```
ps. BaseValue, CurrentValue不等于最大值最小值之类的
* 举例
比如现在有一个FGameplayAttributeData CurrentHP;
BaseValue是固定值，也就是当前真实的HP，扣血也是对BaseValue进行扣
CurrentValue则是对于一些特殊的buff或者效果GE生效时，对**BaseValue进行修改后的数值**，比如小锤叠盾，DJ音障，原来的生命值没有变化，但是有新生成的护盾或者临时生命值

### 技能效果
Activation Owned Tags 在**激活GA时候新获得的Tag**,比方说格挡动作时候获得一个Ability.Block的Tag

### 打断技能施法效果
Cancel掉技能相关的Tags

### 技能取消机制
格斗游戏常见的，实际上也是通过Cancel原先技能的Tag来实现

### Damage Over Time持续伤害
Duration Policy, Modifier, Period