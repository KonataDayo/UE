UE5中为Enhanced Input

```cpp
/* 处理的是Key与ActionName之间的映射 */
USTRUCT()
struct FInputSaveDate
{
	GENERATED_BODY()
    // 此处的Map只是数据建模，用来方便搭建
	UPROPERTY()
	TMap<FName, FKey> ActionToKey;
	FInputSaveDate() = default;
	FInputSaveDate(const TMap<FName,FKey>& map)
	{
		ActionToKey = map;
	}
};
UCLASS()
class TRAININGROOM_API UStructuralSaveGame : public USaveGame
{
	GENERATED_BODY()
private:
    // 类似于组件 可拓展性好 不用为了储存一个InputSet
	UPROPERTY(VisibleAnywhere, Category = "Input")
	FInputSaveDate InputData;
public:
	const FInputSaveDate& GetInputSaveDate() const;
	void AddInputBinding(FName ActionName, FKey Key);
	void SetInputSaveData(FInputSaveDate Data);
};

UCLASS()
class TRAININGROOM_API UInputMappingSubsystem : public UGameInstanceSubsystem
{
	GENERATED_BODY()
protected:
 	virtual void Initialize(FSubsystemCollectionBase& Collection) override;
public:
	void RegisterKeyMapping(UWorld* World, UStructuralSaveGame* SG);

	UStructuralSaveGame* LoadFromSaveGame(const FString& SlotName = TEXT("PlayerInputSG"), const int32 UserIndex = 0);

	bool AddBinding(UWorld* World, FName ActionName, FKey Key, const FString& SlotName = TEXT("PlayerInputSG"), const int32 UserIndex = 0);

	bool SaveInput(UStructuralSaveGame* SG, const FString& SlotName = TEXT("PlayerInputSG"), const int32 UserIndex = 0);
};
void UInputMappingSubsystem::Initialize(FSubsystemCollectionBase& Collection)
{
	Super::Initialize(Collection);
	UWorld* World = GetWorld();
	if (!World) return;
    // SaveGame中实际有初始化逻辑，游戏开始时先注册一次
	UStructuralSaveGame* SG = LoadFromSaveGame();
	RegisterKeyMapping(World,SG);
}

void UInputMappingSubsystem::RegisterKeyMapping(UWorld* World, UStructuralSaveGame* SG)
{
	UInputSettings* InputSettings = const_cast<UInputSettings*>(GetDefault<UInputSettings>());
	if (!InputSettings || !World || !SG) return;
    // 真正的重新设置Mapping
	for (const TPair<FName, FKey>& Pair : SG->GetInputSaveDate().ActionToKey)
	{
		const FName ActionName = Pair.Key;
		const FKey NewKey = Pair.Value;
		TArray<FInputActionKeyMapping> Current;
		InputSettings->GetActionMappingByName(ActionName,Current);
		for (const FInputActionKeyMapping& Mapping : Current)
		{
            // 清除原来的Mapping
			InputSettings->RemoveActionMapping(Mapping,false);
		}
        // 绑定新的Mapping
		FInputActionKeyMapping NewMapping(ActionName,NewKey);
		InputSettings->AddActionMapping(NewMapping,false);
	}
    // 重建响应设置
	InputSettings->ForceRebuildKeymaps();
    // 通知所有Controller进行更新Rebuild（虽然不一定这样 根据需求更新所需的Controller）
	for (FConstPlayerControllerIterator It = World->GetPlayerControllerIterator();It;++It)
	{
		if (APlayerController* PC = It->Get())
		{
			PC->PlayerInput->ForceRebuildingKeyMaps(true);
		}
	}
}

UStructuralSaveGame* UInputMappingSubsystem::LoadFromSaveGame(const FString& SlotName, const int32 UserIndex)
{
	if (UGameplayStatics::DoesSaveGameExist(SlotName,UserIndex))
	{
		UE_LOG(LogTemp, Error, TEXT("[MappingSub]SG Exists"));
		USaveGame* SG = UGameplayStatics::LoadGameFromSlot(SlotName,UserIndex);
		if (UStructuralSaveGame* ISG = Cast<UStructuralSaveGame>(SG))
		{
			return ISG;
		}
	}
	UStructuralSaveGame* NewSaveGame = Cast<UStructuralSaveGame>(UGameplayStatics::CreateSaveGameObject(UStructuralSaveGame::StaticClass()));
	auto GI = Cast<UInputGameInstance>(GetGameInstance());
	// Initialize when create a new SaveGame slot
	if (NewSaveGame && GI)
	{
		UE_LOG(LogTemp, Warning, TEXT("[MappingSub]New SG"));
		FInputSaveDate ISD(GI->GetInputDefault());
		NewSaveGame->SetInputSaveData(ISD);
	}
	return NewSaveGame;
}

bool UInputMappingSubsystem::AddBinding(UWorld* World, FName ActionName, FKey Key, const FString& SlotName,
	const int32 UserIndex)
{
	if (!World) return false;
	UStructuralSaveGame* SG = LoadFromSaveGame(SlotName,UserIndex);
	SG->AddInputBinding(ActionName,Key);
	bool bSaved = SaveInput(SG,SlotName,UserIndex);
	// apply
	RegisterKeyMapping(World,SG);
	return bSaved;
}

bool UInputMappingSubsystem::SaveInput(UStructuralSaveGame* SG, const FString& SlotName, const int32 UserIndex)
{
	if (!SG) return false;
	return UGameplayStatics::SaveGameToSlot(SG,SlotName,UserIndex);
}
```

对于ActionName与实际Delegate的函数的绑定我选择使用Composition Pattern作为一个组件让Controller拥有，因为负责实际行为调用的函数都是由Controller负责的
* ps. TMap(Map)都是用来做数据建模的，不是直接通过在Map中查找键值对来调用的，用Map来添加只是便于我们管理和在Register的时候能够更方便地遍历来添加Mapping，调用/Mapping工作是由引擎内部来完成的（比如按下按键后找到的是什么ActionName（FInputActionKeyMapping）,然后根据这个ActionName获得我映射的行为,即ActionMapping）
```cpp
DECLARE_MULTICAST_DELEGATE(FOnAction);
class UInputComponent;
// Identifiers to Delegates(actual game logic)
UCLASS( ClassGroup=(Custom), meta=(BlueprintSpawnableComponent) )
class TRAININGROOM_API UInputMappingComponent : public UActorComponent
{
	GENERATED_BODY()
	TMap<FName,FOnAction> ActionDelegates;
public:	
	UInputMappingComponent();
	FOnAction& GetOrCreateActionDelegate(FName ActionName);
	void RegisterBindings(UInputComponent* InputComponent, const EInputEvent& InputEvent, const TArray<FName>& ActionToBind);
	void UnregisterBindings(UInputComponent* InputComponent);
};
// .cpp
FOnAction& UInputMappingComponent::GetOrCreateActionDelegate(FName ActionName)
{
	return ActionDelegates.FindOrAdd(ActionName);
}

void UInputMappingComponent::RegisterBindings(UInputComponent* InputComponent, const EInputEvent& InputEvent, const TArray<FName>& ActionToBind)
{
	if (!InputComponent) return;
	for (FName ActionName : ActionToBind)
	{
		FInputActionBinding NewBinding(ActionName,InputEvent);
        // Mapping搭建，我们只需要广播这个FOnAction(实际上一个ActionName对应一个FOnAction时间)
        // 使用：在InputMappingComponent的Owner上获取这个FOnAction然后.AddUObject()绑定具体回调函数
		NewBinding.ActionDelegate.GetDelegateForManualSet().BindLambda([this,ActionName]()
		{
			if (FOnAction* Del = ActionDelegates.Find(ActionName))
			{
				Del->Broadcast();
			}
		}		
		);
        // 这步一定不能忘 引擎内部的注册 Mapping生效的真正位置
		InputComponent->AddActionBinding(NewBinding);
	}
}
// 还要记得取消订阅
void UInputMappingComponent::UnregisterBindings(UInputComponent* InputComponent)
{
	if (!InputComponent) return;
	for (TPair<FName,FOnAction>& Pair : ActionDelegates)
	{
		//Pair.Value.RemoveAll();
	}
}
```
