# 反射
## FProperty
用来描述**变量的类型与元信息**的类
存储单个UPROPERTY的类型、偏移、数组维度、MetaData
作用：
1. 反射支持->支持运行时读取属性名字类型偏移

```
FProperty
|-FNumericProperty
|  |-FIntProperty
|  |-FFloatProperty
|  |-FInt32Property 
|  |-etc...
|-FStructProperty
|-FObjectProperty
|-etc...
```
1. 序列化->自动把属性读写到磁盘或网络
2. GC支持
3. 蓝图编辑器->可以展示变量，自动生成节点
4. 编辑器面板属性->确定了是否暴露给蓝图，蓝图是否可以修改

## 注册类
流程
大体可以分为两大部分
1. **编译期**
->UHT解析，生成generated.h/.cpp

1. **运行期**
->调用StaticClass()创建UClass对象，注册，后续直接调用静态变量指针的StaticClass
```mermaid
graph TD
A[UHT扫描代码<br/>UFUNCTION,UPROPERTY] --> B[UHT生成反射代码<br/>generated.h/.cpp]
B --> C[UObject反射系统初始化<br/>将所有类注册到GObjectArray]
C --> D[类的注册]
```

### GENERATE_BODY()
这里面主要是生成文件的信息，通过宏拼接字符串，然后生成generated.h/.cpp
* Q: 生成的唯一标识符和函数名在哪里用？
* A: 这些名字用于自动生成的generated.h/.cpp文件中

### 具体流程&代码
```mermaid
graph TD
A[加载各个模块<br/>调用ProcessNewlyLoadedUObjects函数] --> B[遍历全局注册链表中存储的各类的构造函数]

```

#### 编译和链接
**存储注册信息的关键数据结构FCompiledInDeferred**
```cpp
/* Projectile.generated.cpp */
/* 作用：在main函数之前初始化
*  触发FCompiledInDefer的构造函数
*  将类的注册信息添加到引擎内部的全局注册表中
*/
static FCompiledInDefer Z_CompiledInDefer_UClass_AProjectile(Z_Construct_UClass_AProjectile, &AProjectile::StaticClass, TEXT("/Script/Blaster"), TEXT("AProjectile"), false, nullptr, nullptr, nullptr);

/* UObjectBase.cpp */
struct FCompiledInDefer
{
    // 读一下参数名可以大概明白有哪些元信息
	FCompiledInDefer(class UClass *(*InRegister)(), class UClass *(*InStaticClass)(), const TCHAR* PackageName, const TCHAR* Name, bool bDynamic, const TCHAR* DynamicPackageName = nullptr, const TCHAR* DynamicPathName = nullptr, void (*InInitSearchableValues)(TMap<FName, FName>&) = nullptr)
	{
        // 判断是否为动态类
		if (bDynamic)
		{
			GetConvertedDynamicPackageNameToTypeName().Add(FName(DynamicPackageName), FName(Name));
		}
        /* 重要！！ 将元信息存入全局注册链表(会根据是否动态有所区别) */
		UObjectCompiledInDefer(InRegister, InStaticClass, Name, PackageName, bDynamic, DynamicPathName, InInitSearchableValues);
        // 先将信息存入，但尚未构造，因为地址不变所以no prob
	}
};

void UObjectCompiledInDefer(UClass *(*InRegister)(), UClass *(*InStaticClass)(), const TCHAR* Name, const TCHAR* PackageName, bool bDynamic, const TCHAR* DynamicPathName, void (*InInitSearchableValues)(TMap<FName, FName>&))
{
    // 静态类
	if (!bDynamic)
	{
#if WITH_HOT_RELOAD
		// Either add all classes if not hot-reloading, or those which have changed
		TMap<FName, FFieldCompiledInInfo*>& DeferMap = GetDeferRegisterClassMap();
		if (!GIsHotReload || DeferMap.FindChecked(Name)->bHasChanged)
#endif
		{
			FString NoPrefix(RemoveClassPrefix(Name));
            // 通知
			NotifyRegistrationEvent(PackageName, *NoPrefix, ENotifyRegistrationType::NRT_Class, ENotifyRegistrationPhase::NRP_Added, (UObject *(*)())(InRegister), false);
			NotifyRegistrationEvent(PackageName, *(FString(DEFAULT_OBJECT_PREFIX) + NoPrefix), ENotifyRegistrationType::NRT_ClassCDO, ENotifyRegistrationPhase::NRP_Added, (UObject *(*)())(InRegister), false);
            // 添加构造函数到全局注册链表中
			TArray<UClass *(*)()>& DeferredCompiledInRegistration = GetDeferredCompiledInRegistration();
			checkSlow(!DeferredCompiledInRegistration.Contains(InRegister));
			DeferredCompiledInRegistration.Add(InRegister);
		}
	}
    // 动态类
	else
	{
        // 类构造函数、StaticClass函数
		FDynamicClassStaticData ClassFunctions;
		ClassFunctions.ZConstructFn = InRegister;
		ClassFunctions.StaticClassFn = InStaticClass;
		if (InInitSearchableValues)
		{
			InInitSearchableValues(ClassFunctions.SelectedSearchableValues);
		}
        // 添加函数到动态全局注册链表
		GetDynamicClassMap().Add(FName(DynamicPathName), ClassFunctions);

		FString OriginalPackageName = DynamicPathName;
		check(OriginalPackageName.EndsWith(Name));
		OriginalPackageName.RemoveFromEnd(FString(Name));
		check(OriginalPackageName.EndsWith(TEXT(".")));
		OriginalPackageName.RemoveFromEnd(FString(TEXT(".")));

		NotifyRegistrationEvent(*OriginalPackageName, Name, ENotifyRegistrationType::NRT_Class, ENotifyRegistrationPhase::NRP_Added, (UObject *(*)())(InRegister), true);
		NotifyRegistrationEvent(*OriginalPackageName, *(FString(DEFAULT_OBJECT_PREFIX) + Name), ENotifyRegistrationType::NRT_ClassCDO, ENotifyRegistrationPhase::NRP_Added, (UObject *(*)())(InRegister), true);
	}
}
```


#### 运行时
##### XXX.generated.h/.cpp
```cpp
// StaticClass的典型实现
UClass* AMyActor::StaticClass() {
    static UClass* Class = Z_Construct_UClass_AMyActor();// 调用类构造函数
    // 留意到：在调用StaticClass的时候，都会调用当前UClass的构造函数
    return Class;
}

// 注册C++原生函数（写了UFUNCTION的）
void AProjectile::StaticRegisterNativesAProjectile()
{
    UClass* Class = AProjectile::StaticClass();
    // 注册到引擎系统的函数数组
    static const FNameNativePtrPair Funcs[] = {
        { "OnHit", &AProjectile::execOnHit },
        { "OnOverlap", &AProjectile::execOnOverlap },
    };
    // 注册原生函数 (细节：里面热重载->replace函数，非热重载->直接new一个)
    FNativeFunctionRegistrar::RegisterFunctions(Class, Funcs, UE_ARRAY_COUNT(Funcs));

    struct Z_Construct_UFunction_AProjectile_OnHit_Statics
	{
        // 包含函数的完整的元信息
        struct Projectile_eventOnHit_Parms
        {
            UPrimitiveComponent* HitComponent;
            AActor* OtherActor;
            UPrimitiveComponent* OtherComp;
            FVector NormalImpulse;
            FHitResult Hit;
        };
        // 下面省略的均为METADATA
    };
}

/* 函数的构造函数
真正的注册在UClass的构造中完成，因为UFunction对象的构造必须早于UClass*/
UFunction* Z_Construct_UFunction_AProjectile_OnOverlap()
{
    static UFunction* ReturnFunction = nullptr;
    if (!ReturnFunction)
    {
        UE4CodeGen_Private::ConstructUFunction(ReturnFunction, Z_Construct_UFunction_AProjectile_OnOverlap_Statics::FuncParams);
        // 实际创建UFunction对象，设置参数返回值etc.
    }
    return ReturnFunction;
    /* 到这里已经构造好函数，完成函数的注册了
    *  但此时尚未关联到所属的UClass
    */
}

// 类的元信息!!!!!
// 判断是否为抽象类
const FCppClassTypeInfoStatic Z_Construct_UClass_AProjectile_Statics::StaticCppClassTypeInfo = {
    TCppClassTypeTraits<AProjectile>::IsAbstract,
};
// 当前UClass的元信息
const UE4CodeGen_Private::FClassParams Z_Construct_UClass_AProjectile_Statics::ClassParams = {
    &AProjectile::StaticClass,								// 类的StaticClass函数指针
    "Engine",												// 所在板块名(Package)
    &StaticCppClassTypeInfo,								// C++类型信息
    DependentSingletons,									// 依赖的单例、接口etc. 
                        //->目的：依赖的接口、继承父类以及所属的Package必须在构造当前UClass前初始化完
    FuncInfo,												// 函数信息表(UFunction列表)
    Z_Construct_UClass_AProjectile_Statics::PropPointers,	// 属性指针表(FProperty列表)
    nullptr,												// 配置属性(ClassConfigName)
    UE_ARRAY_COUNT(DependentSingletons),
    UE_ARRAY_COUNT(FuncInfo),
    UE_ARRAY_COUNT(Z_Construct_UClass_AProjectile_Statics::PropPointers),
    0,
    0x009000A4u,
    METADATA_PARAMS(Z_Construct_UClass_AProjectile_Statics::Class_MetaDataParams, UE_ARRAY_COUNT(Z_Construct_UClass_AProjectile_Statics::Class_MetaDataParams))
    // 最后一行：元数据MetaData键值对
};

// 构建类的转发函数
UClass* Z_Construct_UClass_AProjectile_NoRegister()
{
    return AProjectile::StaticClass();
    // 通常用于其他类的构造需要引用该UClass但不需要触发注册的时候 例如TSubclassOf
}

// 真正的完整注册版 真正构造函数的入口
UClass* Z_Construct_UClass_AProjectile()
{
    static UClass* OuterClass = nullptr;
    if (!OuterClass)
    {
        // 实际执行类的构造和注册 
        UE4CodeGen_Private::ConstructUClass(OuterClass, Z_Construct_UClass_AProjectile_Statics::ClassParams);
        // 传入元信息 调用上面设置的元信息
    }
    return OuterClass;
}
```
##### 加载模块
刚开始的时候就是先要加载模块，然后最开始的注册工作就从加载模块开始，而且每次加载模块都会对新的类进行注册
注册调用流程
```mermaid
graph TD
A[ProcessNewlyLoadedUObjects] --> B[UClassRegisterAllCompiledInClasses和UObjectProcessRegistrants]
B --> C[遍历PendingRegistrants]
C --> D[UObjectForceRegistration]
D --> E[DeferredRegister 虚函数根据UClass或者Uobject来调用]
E --> F[AddObject]
```
```cpp
/* UObjectBase.cpp */
void ProcessNewlyLoadedUObjects(FName Package, bool bCanProcessNewlyLoadedObjects)
{
	SCOPED_BOOT_TIMING("ProcessNewlyLoadedUObjects");
#if USE_PER_MODULE_UOBJECT_BOOTSTRAP
	if (Package != NAME_None)
	{
		UObjectReleaseModuleRegistrants(Package);
	}
#endif
	if (!bCanProcessNewlyLoadedObjects)
	{
		return;
	}
	LLM_SCOPE(ELLMTag::UObject);
	DECLARE_SCOPE_CYCLE_COUNTER(TEXT("ProcessNewlyLoadedUObjects"), STAT_ProcessNewlyLoadedUObjects, STATGROUP_ObjectVerbose);
    // 注册所有类 #调用StaticClass()函数
    // 里面的一系列流程还会把类添加到Deferred延迟注册的链表中
    // 收集延迟注册类，并且触发时机注册流程，注册UClass元信息
    // 主要的延迟注册入口   主动注册
	UClassRegisterAllCompiledInClasses();
    // 获取延迟注册链表
	const TArray<UClass* (*)()>& DeferredCompiledInRegistration = GetDeferredCompiledInRegistration();
	const TArray<FPendingStructRegistrant>& DeferredCompiledInStructRegistration = GetDeferredCompiledInStructRegistration();
	const TArray<FPendingEnumRegistrant>& DeferredCompiledInEnumRegistration = GetDeferredCompiledInEnumRegistration();

	bool bNewUObjects = false;
    // 兜底流程 被动检查
    // 强调动态性和健壮性（防止有遗漏的）
	while (GFirstPendingRegistrant || DeferredCompiledInRegistration.Num() || DeferredCompiledInStructRegistration.Num() || DeferredCompiledInEnumRegistration.Num())
	{
        bNewUObjects = true;
        // 处理未被上述函数覆盖的注册项
		UObjectProcessRegistrants();
		UObjectLoadAllCompiledInStructs();
		UObjectLoadAllCompiledInDefaultProperties();
	}
#if WITH_HOT_RELOAD
	UClassReplaceHotReloadClasses();
#endif

	if (bNewUObjects && !GIsInitialLoad)
	{
		UClass::AssembleReferenceTokenStreams();
	}
}

static void UObjectProcessRegistrants()
{
	SCOPED_BOOT_TIMING("UObjectProcessRegistrants");

	check(UObjectInitialized());
	// Make list of all objects to be registered.
	TArray<FPendingRegistrant> PendingRegistrants;
	DequeuePendingAutoRegistrants(PendingRegistrants);
    // 遍历
	for(int32 RegistrantIndex = 0;RegistrantIndex < PendingRegistrants.Num();++RegistrantIndex)
	{
		const FPendingRegistrant& PendingRegistrant = PendingRegistrants[RegistrantIndex];
        // 继续构造
		UObjectForceRegistration(PendingRegistrant.Object, false);

		check(PendingRegistrant.Object->GetClass()); // should have been set by DeferredRegister

		// Register may have resulted in new pending registrants being enqueued, so dequeue those.
		DequeuePendingAutoRegistrants(PendingRegistrants);
	}
}

void UObjectForceRegistration(UObjectBase* Object, bool bCheckForModuleRelease)
{
	TMap<UObjectBase*, FPendingRegistrantInfo>& PendingRegistrants = FPendingRegistrantInfo::GetMap();

	FPendingRegistrantInfo* Info = PendingRegistrants.Find(Object);
	if (Info)
	{
		const TCHAR* PackageName = Info->PackageName;
#if USE_PER_MODULE_UOBJECT_BOOTSTRAP
		if (bCheckForModuleRelease)
		{
			UObjectReleaseModuleRegistrants(FName(PackageName));
		}
#endif
		const TCHAR* Name = Info->Name;
		PendingRegistrants.Remove(Object);  // delete this first so that it doesn't try to do it twice
        // 进入延迟注册，真正注册
		Object->DeferredRegister(UClass::StaticClass(),PackageName,Name);
	}
}
```


#### 深入理解StaticClass()
**重点**
通过StaticClass()来返回一个UClass*，而这里面包含了类的所有元信息(父类SuperClass，类名，ClassFlags,PackageName,ConfigName,ClassSize...)
**对于StaticClass()函数的理解**
* StaticClass()中调用GetPrivateStaticClass()，里面再调用UClass::DeferredRegister()
* 调用StaticClass()的时候就会**触发注册**，但通过（static关键字）静态变量缓存机制保证只在初次调用注册一次
典型注册调用栈
```
MyClass::StaticClass()
→ Z_Construct_UClass_XXX()   ？
    → GetPrivateStaticClass()       // ue4.24名字稍有不同GetPrivateStaticClassBody()
        → UClass::DeferredRegister() **实际注册发生在这里**
            → Z_Construct_UClass_MyClass()
                → AddFunctionToFunctionMap() // 将已经构造好的UFunction对象添加到UClass的函数映射表
                    → UFunction::Create()
```
调用Z_Construct构造函数是为了惰性加载，常用于蓝图类或者动态类（有时候也用来弥补疏忽的静态类的注册）
**下面是GetPrivateStaticClass的Impl**
```cpp
// UE4.24命名稍有不同
void GetPrivateStaticClassBody(
	const TCHAR* PackageName,
	const TCHAR* Name,
	UClass*& ReturnClass,
	void(*RegisterNativeFunc)(),
	uint32 InSize,
	uint32 InAlignment,
	EClassFlags InClassFlags,
	EClassCastFlags InClassCastFlags,
	const TCHAR* InConfigName,
	UClass::ClassConstructorType InClassConstructor,
	UClass::ClassVTableHelperCtorCallerType InClassVTableHelperCtorCaller,
	UClass::ClassAddReferencedObjectsType InClassAddReferencedObjects,
	UClass::StaticClassFunctionType InSuperClassFn,
	UClass::StaticClassFunctionType InWithinClassFn,
	bool bIsDynamic /*= false*/,
	UDynamicClass::DynamicClassInitializerType InDynamicClassInitializerFn /*= nullptr*/
	)
{
    // 热重载处理
#if WITH_HOT_RELOAD
	if (GIsHotReload)
	{
		check(!bIsDynamic);
        // 尝试寻找已经存在的类
		UPackage* Package = FindPackage(NULL, PackageName);
		if (Package)
		{
			ReturnClass = FindObject<UClass>((UObject *)Package, Name);
			if (ReturnClass)
			{
                // 如果找到了就更新类信息
				if (ReturnClass->HotReloadPrivateStaticClass(
					InSize,
					InClassFlags,
					InClassCastFlags,
					InConfigName,
					InClassConstructor,
					InClassVTableHelperCtorCaller,
					InClassAddReferencedObjects,
					InSuperClassFn(),
					InWithinClassFn()
					))
				{
					// Register the class's native functions.
					RegisterNativeFunc();
				}
				return;
			}
			else
			{
				UE_LOG(LogClass, Log, TEXT("Could not find existing class %s in package %s for HotReload, assuming new class"), Name, PackageName);
			}
		}
		else
		{
			UE_LOG(LogClass, Log, TEXT("Could not find existing package %s for HotReload of class %s, assuming a new package."), PackageName, Name);
		}
	}
#endif
// 常规类创建
    // 静态类创建 ->即游戏一开始就被创建注册
	if (!bIsDynamic)
	{
        // 分配内存
		ReturnClass = (UClass*)GUObjectAllocator.AllocateUObject(sizeof(UClass), alignof(UClass), true);
		// 创建新的UClass
        ReturnClass = ::new (ReturnClass)
			UClass
			(
			EC_StaticConstructor,
			Name,
			InSize,
			InAlignment,
			InClassFlags,
			InClassCastFlags,
			InConfigName,
			EObjectFlags(RF_Public | RF_Standalone | RF_Transient | RF_MarkAsNative | RF_MarkAsRootSet),
			InClassConstructor,
			InClassVTableHelperCtorCaller,
			InClassAddReferencedObjects
			);
		check(ReturnClass);
	}
    // 动态类创建 ->在构建类的时候才创建注册
	else
	{
		ReturnClass = (UClass*)GUObjectAllocator.AllocateUObject(sizeof(UDynamicClass), alignof(UDynamicClass), GIsInitialLoad);
		ReturnClass = ::new (ReturnClass)
			UDynamicClass
			(
			EC_StaticConstructor,
			Name,
			InSize,
			InAlignment,
			InClassFlags|CLASS_CompiledFromBlueprint,
			InClassCastFlags,
			InConfigName,
			EObjectFlags(RF_Public | RF_Standalone | RF_Transient | RF_Dynamic | (GIsInitialLoad ? RF_MarkAsRootSet : RF_NoFlags)),
			InClassConstructor,
			InClassVTableHelperCtorCaller,
			InClassAddReferencedObjects,
			InDynamicClassInitializerFn
			);
		check(ReturnClass);
	}
    // 设置父类Super和包信息
	InitializePrivateStaticClass(
		InSuperClassFn(),
		ReturnClass,
		InWithinClassFn(),
		PackageName,
		Name
		);

	// Register the class's native functions.
	RegisterNativeFunc();
}
```

```mermaid
sequenceDiagram
    participant A as UFUNCTION宏
    participant B as UHT代码生成
    participant C as 运行时注册
    A->>B: 解析OnOverlap函数元信息
    B->>B: 生成Z_Construct_UFunction_AProjectile_OnOverlap()
    B->>B: 生成Z_Construct_UClass_AProjectile()
    Note right of B: 编译后...
    C->>C: 首次调用AProjectile::StaticClass()
    C->>C: 执行Z_Construct_UClass_AProjectile()
    C->>C: 调用Z_Construct_UFunction_OnOverlap()
    C->>C: ConstructUFunction()构造UFunction对象
    C->>C: AddFunctionToFunctionMap()关联到UClass
    C->>C: DeferredRegister()完成全局注册
```

#### UObjectBase::DeferredRegister() 延迟注册
对UObject的注册延迟到需要时才进行，在模板激活/反射使用的时候才去动态加载
* Q: 延迟加载的是什么?
* A: 类的MetaData和反射信息
（相当于拿到了类的描述，但并非创建对象实例）
```cpp
// 首先是UClass版本的，但主要功能还是在这里（这是它的Super::父类）
void UObjectBase::DeferredRegister(UClass *UClassStaticClass,const TCHAR* PackageName,const TCHAR* InName)
{
    // 确保全局UObject系统已经初始化
	check(UObjectInitialized());
	/* Set object properties.*/
    // 查找指定包，若找不到就创建
	UPackage* Package = CreatePackage(nullptr, PackageName);
	check(Package);
    // 标记为编译时生成
	Package->SetPackageFlags(PKG_CompiledIn);
    // 将外层设置为该包，建立归属关系
	OuterPrivate = Package;

    // 类信息处理
    //
	check(UClassStaticClass);
	check(!ClassPrivate);
    // 设置该对象的实际类
	ClassPrivate = UClassStaticClass;

	// Add to the global object table. 添加到全局对象数组（UE对象系统核心容器）
	AddObject(FName(InName), EInternalObjectFlags::None);

	// Make sure that objects disregarded for GC are part of root set.
	check(!GUObjectArray.IsDisregardForGC(this) || GUObjectArray.IndexToObject(InternalIndex)->IsRootSet());

	UE_LOG(LogUObjectBootstrap, Verbose, TEXT("UObjectBase::DeferredRegister %s %s"), PackageName, InName);
}
```

## 实现方式
### UField
def: Base class of reflection data objects.
用来描述其他对象"有什么字段、有什么名字、在哪个包/类下"等元信息
```text
UObject
 └─ UField            // ↓—— 反射系统里所有“字段”（Field）描述的根基
     ├─ UStruct      // 可以包含字段和函数的元类型
     │    ├─ UClass  // C++/Blueprint 类 的反射描述
     │    └─ UScriptStruct // C++/Blueprint struct 的反射描述
     ├─ UFunction    // 函数 的反射描述
     └─ UProperty    // （已废弃）属性 的早期 UObject 版描述
```
```cpp
UCLASS(Abstract)
class COREUOBJECT_API UField : public UObject
{
    GENERATED_BODY()
public:
    /** 下一个同级 Field 链表指针——用来把同一个包（UObject 包装的 .uasset/.umap）里的所有 UField 串成一条链 */
    UPROPERTY()
    UField* Next;
    /** 拥有者：告诉你这个 Field 是挂在哪个 UStruct（类/结构体）或者 UPackage 上的 */
    UPROPERTY()
    UStruct* Owner;
    // ------ 以下是 UObject 基类里就有的元信息，UField 继承而来 ------
    // FName GetFName()                   -> 返回这个 Field 的名字
    // GetOuter()                        -> 返回它所属的 Outer（可能是 UPackage、可能是 UClass）
    // GetPathName()                     -> 全路径名字：Package.ClassName.MemberName
    // HasAnyFlags(EObjectFlags Flags)   -> UObject 标记（如 RF_Public/RF_Transient 等）
};
```
两条pipeline
deferred-register 链表（静态构造时填）→ PostEngineInit 里批量调用 → ConstructUClass() → Link() → StaticLink()
NewObject/SpawnActor 或 LinkerLoad → AddObject → ProcessNewlyLoadedUObjects()
两条都是独立的，AddObject/NewObject和注册没有关系！！！
```mermaid
graph TD
A[OnPostEngineInit] --> B[RegisterAllCompiledInInfo]
B --> C[遍历ConstructUObject]
C --> D[调用Link激活字段]
```
```cpp
UClass* Z_Construct_UClass_AProjectile()
{
    static UClass* OuterClass = nullptr;
    if (!OuterClass)
    {
        UE4CodeGen_Private::ConstructUClass(OuterClass, Z_Construct_UClass_AProjectile_Statics::ClassParams);
    } // 调用 ConstructUClass()
    return OuterClass;
}
void ConstructUClass(UClass*& OutClass, const FClassParams& Params)
{
    if (OutClass && (OutClass->ClassFlags & CLASS_Constructed))
    {
        return;
    }

    for (UObject* (*const *SingletonFunc)() = Params.DependencySingletonFuncArray, *(*const *SingletonFuncEnd)() = SingletonFunc + Params.NumDependencySingletons; SingletonFunc != SingletonFuncEnd; ++SingletonFunc)
    {
        (*SingletonFunc)();
    }

    UClass* NewClass = Params.ClassNoRegisterFunc();
    OutClass = NewClass;

    if (NewClass->ClassFlags & CLASS_Constructed)
    {
        return;
    }

    UObjectForceRegistration(NewClass);

    UClass* SuperClass = NewClass->GetSuperClass();
    if (SuperClass)
    {
        NewClass->ClassFlags |= (SuperClass->ClassFlags & CLASS_Inherit);
    }

    NewClass->ClassFlags |= (EClassFlags)(Params.ClassFlags | CLASS_Constructed);
    // Make sure the reference token stream is empty since it will be reconstructed later on
    // This should not apply to intrinsic classes since they emit native references before AssembleReferenceTokenStream is called.
    if ((NewClass->ClassFlags & CLASS_Intrinsic) != CLASS_Intrinsic)
    {
        check((NewClass->ClassFlags & CLASS_TokenStreamAssembled) != CLASS_TokenStreamAssembled);
        NewClass->ReferenceTokenStream.Empty();
#if ENABLE_GC_OBJECT_CHECKS
        NewClass->DebugTokenMap.Empty();
#endif
    }
    NewClass->CreateLinkAndAddChildFunctionsToMap(Params.FunctionLinkArray, Params.NumFunctions);
    // ！！！！！！！！！！！！！！！！！！！！！！！！！！！！！
    // 构造properties
    ConstructUProperties(NewClass, Params.PropertyArray, Params.NumProperties);

    if (Params.ClassConfigNameUTF8)
    {
        NewClass->ClassConfigName = FName(UTF8_TO_TCHAR(Params.ClassConfigNameUTF8));
    }

    NewClass->SetCppTypeInfoStatic(Params.CppClassInfo);

    if (int32 NumImplementedInterfaces = Params.NumImplementedInterfaces)
    {
        NewClass->Interfaces.Reserve(NumImplementedInterfaces);
        for (const FImplementedInterfaceParams* ImplementedInterface = Params.ImplementedInterfaceArray, *ImplementedInterfaceEnd = ImplementedInterface + NumImplementedInterfaces; ImplementedInterface != ImplementedInterfaceEnd; ++ImplementedInterface)
        {
            UClass* (*ClassFunc)() = ImplementedInterface->ClassFunc;
            UClass* InterfaceClass = ClassFunc ? ClassFunc() : nullptr;

            NewClass->Interfaces.Emplace(InterfaceClass, ImplementedInterface->Offset, ImplementedInterface->bImplementedByK2);
        }
    }

#if WITH_METADATA
    AddMetaData(NewClass, Params.MetaDataArray, Params.NumMetaData);
#endif
    // 最后进行Link的调用！！
    // 要在Properties都被逐一创建好之后才能Link进行激活
    NewClass->StaticLink();

    NewClass->SetSparseClassDataStruct(NewClass->GetSparseClassDataArchetypeStruct());
}

// below 构造Properties流程
void ConstructUProperties(UObject* Outer, const FPropertyParamsBase* const* PropertyArray, int32 NumProperties)
{
    // 遍历
    while (NumProperties)
    {
        ConstructUProperty(Outer, PropertyArray, NumProperties);
    }
}

namespace UE4CodeGen_Private
{
	void ConstructUProperty(UObject* Outer, const FPropertyParamsBase* const*& PropertyArray, int32& NumProperties)
	{
        // 遍历 increment
		const FPropertyParamsBase* PropBase = *PropertyArray++;

		uint32 ReadMore = 0;

#if WITH_METADATA
		const FMetaDataPairParam* MetaDataArray = nullptr;
		int32                     NumMetaData   = 0;
#endif

		UProperty* NewProp = nullptr;
        // 利用Switch，对每种数据类型进行构造，省略了常见的float,int32,TArray,TMap,etc.
        switch (PropBase->Flags & PropertyTypeMask)
        {
            default:
            {
                // Unsupported property type
                check(false);
            }

            case EPropertyGenFlags::Byte:
            {
                const FBytePropertyParams* Prop = (const FBytePropertyParams*)PropBase;
                NewProp = new (EC_InternalUseOnlyConstructor, Outer, UTF8_TO_TCHAR(Prop->NameUTF8), Prop->ObjectFlags) UByteProperty(FObjectInitializer(), EC_CppProperty, Prop->Offset, Prop->PropertyFlags, Prop->EnumFunc ? Prop->EnumFunc() : nullptr);

#if WITH_METADATA
                MetaDataArray = Prop->MetaDataArray;
                NumMetaData   = Prop->NumMetaData;
#endif
            }
            break;

            case EPropertyGenFlags::Int8:
            {
                const FInt8PropertyParams* Prop = (const FInt8PropertyParams*)PropBase;
                NewProp = new (EC_InternalUseOnlyConstructor, Outer, UTF8_TO_TCHAR(Prop->NameUTF8), Prop->ObjectFlags) UInt8Property(FObjectInitializer(), EC_CppProperty, Prop->Offset, Prop->PropertyFlags);

#if WITH_METADATA
                MetaDataArray = Prop->MetaDataArray;
                NumMetaData   = Prop->NumMetaData;
#endif
            }
            break;
//---------------------------------------------------------------------------------------------------------------------------
// 对MetaData的处理
#if WITH_METADATA
            if (NumMetaData)
            {
                UMetaData* MetaData = NewProp->GetOutermost()->GetMetaData();
                for (const FMetaDataPairParam* MetaDataData = MetaDataArray, *MetaDataEnd = MetaDataData + NumMetaData; MetaDataData != MetaDataEnd; ++MetaDataData)
                {
                    MetaData->SetValue(NewProp, UTF8_TO_TCHAR(MetaDataData->NameUTF8), UTF8_TO_TCHAR(MetaDataData->ValueUTF8));
                }
            }
#endif
            NewProp->ArrayDim = PropBase->ArrayDim;
            if (PropBase->RepNotifyFuncUTF8)
            {
                NewProp->RepNotifyFunc = FName(UTF8_TO_TCHAR(PropBase->RepNotifyFuncUTF8));
            }
            --NumProperties;
            for (; ReadMore; --ReadMore)
            {
                ConstructUProperty(NewProp, PropertyArray, NumProperties);
            }

        }
    }
}
```

## 个人总结
注册的整个流程我的个人理解
UHT扫描文件中的标识符UPROPERTY,UFUNCTION,meta=()等等，利用GENERATE_BODY()中生成的标识符和函数名，然后用其创建generated.h/.cpp，里面最重要的就是UFunction,UClass的元信息（利用UField，每个变量一个Ufield对象），比如UFunction的参数，返回值，UClass的父类一系列数据，还有就是UFunction和UClass的构造函数，还有个很重要的静态对象FCompiledInDefer类型的，实质上是先将UCLASS的元信息，包括构造函数指针、staticclass函数指针等各种信息先放入全局注册表中，元信息的UField指针也被放入UStruct的Child链表中，注意此时类的构造函数都被放入DeferredRegister的链表中（用于后续遍历调用来构造），编译时候的前置步骤完成了，然后我们进入到运行时runtime，在加载模块后会调用OnPostEngineInit，获取延迟注册链表(RegisterAllCompiledInInfo())，并且遍历链表，逐一调用延迟注册对象的构造函数，调用CreateUObject()，此时调用Link()将UField的字段（元信息）注册到“属性字典”，让引擎能够看见这些字段从而调用，到这里一个静态类的注册就完成了。关于AddObject()等等函数是运行时的动态类生成，不是在PostEngineInit初始化过程中直接对类进行初始化来完成注册的，而是重新分配内存调用CreateUObject()来创建的，只不过Z_Construct_UClass_MyClass这些可能早就在注册的时候放入全局的注册表中了


# Garbage Collection(GC)
* UE中UObject是GC类型的基类
## 流程
1. Mark unreachable
2. Mark reachabel
3. Sweep
4. Shrink Hash Table
### Reachability Analysis
检查是否有对该UObject对象的引用，来判断是否会被GC回收

### Allocating UObjects
通过分配父对象从而来确定引用，如调用NewObject(ParentClass),CreateDefaultSubobject<>(默认父类为组件所属的Actor)

### Pointers
1. UPROPERTY() TWeakObjectPtr
2. UPROPERTY() TSoftObjectPtr
实质：TWeakObjectPtr + 资产在磁盘上的路径
懒加载，不需要的asset就不加载到内存中，只加载当前需要的asset
3. TStrongObjectPtr(不需要写UPROPERTY)

### Destroying UObjects
程序员能做的只是清除引用



# UObject
```mermaid
graph TD
  UObject[**UObject**<br/>GC,Reflection<br/>MetaData,Editable<br/>Class Default Object aka.CDO ] --> AActor
  AActor --> APawn

  AActor[**AActor**<br/>Features:Tick,Replication,Spawn] -.-> NoteActor[**Component**]
  APawn -.-> NotePawn[Controllable by player]
```
## Actor
* 注意Actor是可以没有SceneComponent的
* A开头的前缀都是继承自Actor
### Actor与Component的关系
* TSet< UActorComponent >OwnedComponents保存现有的Component
-->注意到Component同样继承自UObject
* Component的分类
1. OwnedComponents(CDO)类内默认属性
2. InstanceComponents 属于某个实例的组件，运行时添加
3. ReplicatedComponents 网络同步组件，要手动添加
### Components

```mermaid
classDiagram
    class UActorComponent {
        +void ReceiveTick(float DeltaSeconds)
        -AActor* OwnerPrivate
        -UWorld* WorldPrivate
    }

    class USceneComponent {
        -最重要 默认的RootComponent
        -想要放入level中就要先初始化USceneComponent* RootComponent
        -USceneComponent* AttachParent
        -TArray<USceneComponent*> AttachChildren
        -->*提供了Transform!!!**
        -FTransform ComponentToWorld
        -FBoxSphereBounds Bounds
    }

    class UPrimitiveComponent {
        -FLightingChannels LightingChannels
        -FBodyInstance BodyInstance
    }

    class UChildActorComponent {
        -TSubclassOf<AActor> ChildActorClass
        -AActor* ChildActor
    }

    class UMeshComponent {
        -TArray<UMaterialInterface*> Materials
    }

    class UStaticMeshComponent {
        -UStaticMesh* StaticMesh
        -TArray<FStaticMeshComponentLODInfo> LOD Data
    }

    USceneComponent --|> UActorComponent
    UPrimitiveComponent --|> USceneComponent
    UChildActorComponent --|> USceneComponent
    UMeshComponent --|> UPrimitiveComponent
    UStaticMeshComponent --|> UMeshComponent
```

### Actor之间的父子关系
UE中实际通过Component来确定，将子Actor的RootComponent嵌套，绑定到父类Actor的RootComponent
这样看来Actor更像是个容器，负责提供逻辑性的功能

### **Pawn**
所谓的游戏业务逻辑，实际上编写的就是该如何对玩家的输入提供反馈
```mermaid
classDiagram
    class AActor{
        -UInputComponent* InputComponent;
    }
    class APawn{
        -TSubclassOf< AController >AIControllerClass;
        -uint32 bInputEnabled:1;
        -FVector ControllerInputVector;
        -APlayerState* PlayerState;
        -AController* Controller;
    }
    class ACharacter{
        -USkeletalMeshComponent* Mesh;
        -UCharacterMovementComponent* CharacterMovement;
        -UCapsuleComponent* CapsuleComponent;
    }
    class ADefaultPawn{
        -自带三件套
    }
    AActor --|> APawn
    APawn --|> ACharacter
    APawn --|> ADefaultPawn
    ADefaultPawn --|> ASpectatorPawn

```
定义了3块基本的模板方法接口：
1. 可被Controller控制(AI/Controller [玩家输入] )
2. PhysicsCollision表示 （Actor可以没有实体表示，即不在场景中显示）
3. **MovementInput的基本相应接口**
其关键点在于“**可被控制**”

* Tips:InputComponent和EnableInput接口是在Actor中的
区分“**输入相应**”和“**逻辑控制**”
Actor中有最基本的输入相应，可以相应WASD的按键事件，而相应按键事件后，对于移动的逻辑就交给Pawn的MovementInput来出来了（基于对Pawn的“可被控制”这一概念的考量）

#### **Character**
Character只不过是Pawn的加强特化版本
有尽量贴合CapsuleComponent的MovementComponent

### **Controller**
UE使用的设计模式是MVC(Model-View-Controller)
对Controller的一些期待和要求
1. 能够和Pawn对应起来
2. 有多个控制实例 e.g. RTS游戏中许多个独立的小兵，互不干扰地运行
3. 可挂载释放
4. 能脱离Pawn的存在 ->使得能够等待合适的Pawn的出现，延迟动态选择Pawn，而且复用性好
5. 操纵Pawn生死的能力 ->可以复活玩家、令玩家阵亡
6. 根据配置自动生成
7. 事件响应
8. 持续运行
9. 自身有状态 ->与Pawn状态相配合
10. 要有一定的拓展继承组合能力
11. 保存数据状态
12. 可在世界中移动 ->可以自由移动观察Pawn，也可以附身
13. 可探查世界的对象 ->知道当前世界有什么对象
14. 可同步 ->网络Replication

```mermaid
classDiagram
    class AController{
        -void Possess(APawn* InPawn); ->关联Pawn的能力
        -void UnPossess();
        -void ChangeState(FName NewState);
        -void InitPlayerState();
        -APlayerState* PlayerState;
        -uint32 bAttachToPawn:1;
        -FRotator ControlRotation;
        -FName StateName;
        -TWeakObjectPtr< class AActor >StartSpot;
        -APawn* Pawn;
        -ACharacter* Character;
        -USceneComponent* TransformComponent;
    }
    AActor --|> AController
```
**POV**: Controller中可以储存数据的优势：**职责分离**，
* Controller：负责决策、状态管理（e.g.得分、血量、任务）
* Pawn：负责表现（模型、碰撞、动画、移动）
* 此外：对于网络复制也是一个大问题

Q: Controller与Pawn必须1：1吗？
A：(UE Controller Document)
```
By default, there is a one-to-one relationship between Controllers and Pawns; 
meaning, each Controller controls only one Pawn at any given time. 
This is acceptable for most types of games, 
but may need to be adjusted as certain types of games
 - real-time strategy comes to mind - may require the ability to control multiple entities at once.
```

**注意PlayerController和AIController都只存在于服务器上**
#### APlayerController
不同游戏情景下的Controller
1. 单机
2. 同一设备多人
3. 网游
```mermaid
classDiagram
    class APlayerController{
        -void SetPlayer(UPlayer* InPlayer)
        -UPlayer* Player;
        -AHUD* MyHUD;
        -APlayerCameraManager* PlayerCameraManager;
        -UPlayerInput* PlayerInput;
        -APawn* AcknowledgedPawn;
        -ASpectatorPawn* SpectatorPawn;
    }
```
在SetPlayer将UPlayer关联后才可以正常工作
UE对于PlayerController的思想：具象化一个“玩家实体”，并且把与玩家相关的操作、接口交给他完成
**什么逻辑应该放到PlayerController中？**
对玩家的操纵、正确地调用控制的接口（比如说调用PlayerState中添加金币的接口，这体现controller更好的实现控制）
* 在任一时刻，Player：PlayerController：PlayerState是1：1：1的关系，但可以对其进行切换

#### AAIController
```mermaid
classDiagram
    class AAIController{
        -UBrainComponent* BrainComponent;
        -UAIPerceptionComponent* PerceptionComponent;
        -UBlackBoardComponent* Blackboard;
    }
```
AI需要的组件
1. Navigation,用于只能导航寻路
2. AI组件，行为树、黑板，探索周围环境
3. Task系统

AIController中应该写什么逻辑
->由于AI一般存在时间较短，不需要跨关卡，关于AI的状态也可以放入AIController中
->逻辑应该专注于控制的这个Pawn

### APlayerState
Tips: 只会为真正的玩家而创建
在Controller中有对PlayerState的指针引用
```cpp
/** PlayerState containing replicated information about the player using this controller (only exists for players, not NPCs). */
    UPROPERTY(replicatedUsing=OnRep_PlayerState, BlueprintReadOnly, Category="Controller")
    class APlayerState* PlayerState;
```
![PlayerState](https://pic3.zhimg.com/v2-ba203b15c1e9356d5aa7fe6bf2fd556c_1440w.jpg)
派生自UObject在Replication上也有便利
* Q: PlayerState应该存储哪些数据？
* A: 玩家的**游玩数据**，比如等级、金币、得分、状态etc.
* PlayerState的生命周期和玩家绑定（玩家会话期间）
* 与关卡内其他无关的不要放（用GameState合适），
* 如果没有启用SeamlessTrvael,玩家在切换关卡的时候APlayerState会被释放（由于切换关卡时PlayerConttroller会被重建），所以跨关卡数据也不合适，跨关卡的数据可能贯穿整个游戏流程，应该放到GameInstance中，然后用SaveGame保存起来


## Level & World
关系：World又一个或多个Level组成
* 从ULevel和UWorld可看出都是间接继承自UObject
->这允许我们在关卡中编写脚本
```mermaid
classDiagram
    class UWorld{
        -TArray< ULevel* >Levels
        -AGameMode* AuthorityGameMode
        -AGameState* GameState
        -UWorldComposition* WorldComposition
        -FPhysScene* PhysicsScene
        +ULevel* PersistentLevel
        +ULevel* CurrentLevel
        +TArray< ULevelStreaming* >StreamingLevels
        +UGameInstance* OwningGameInstance
        +TArray< TAutoWeakObjectPtr< AController >>ControllerList
        +TArray< TAutoWeakObjectPtr< APlayerController >>PlayerControllerList
        +TArray< TAutoWeakObjectPtr< APawn>>PawnList
    }

    class ULevel {
        -TArray< AActor* >Actors
        -ALevelScriptActor* LevelActor 关卡蓝图的来源
        -TArray< UModelComponent* >ModelComponents
        -AWorldSettings* WorldSetting (Actors[0])
    }

    UWorld --|> ULevel
```

### Level
“表示”与“逻辑”
结构框架
*对于WorldSetting是Actors[0]的思考：
->UE会对Actors进行排序分类，加快查找的速度，例如需要网络复制的(Replication)就放到数组后面，而WorldSetting是世界静态的，放到最前面也便于其他角色分类以及相关功能的使用
#### AInfo
负责存放当前level的各种规则和属性，如GameState和PlayerState....
##### AWorldSetting
就是更改物理，光照等那个面板
* 名字虽然是"World"，但实际只负责管理当前"Level"的数据
##### ALevelScriptActor
关卡蓝图来源
关卡蓝图中无组件，也不建议写太多逻辑，其实某种程度使得Level更像是一个**容器**

#### Player
注意：Player必须存在于world中（world相当于一个舞台，负责生成的也是world，GetWorld()->SpawnActor()）
##### UPlayer
与APawn的区别：UPlayer没有实体，而且是直接继承自UObject
职责：
* 管理一个玩家的会话，网络连接
###### ULocalPlayer
结构
```mermaid
classDiagram
    class UPlayer{
        -void SwitchController(APlayerController* PC)
        -APlayercontroller* PlayerController;
        -int32 CurrentNetSpeed;
    }
    class APlayerController{
        由UPlayer持有、管理
        控制逻辑
        持有APawn世界中的可操纵实体
    }
    UPlayer --|> APlayerController
    APlayerController --|> APawn
```
而UPlayer由UGameInstance来存储管理，其中有一个TArray< ULocalPlayer* >LocalPlayers的数组，存放每个本地玩家的实例


### World
#### 对于Level的储存

##### 类型Types
* Persistent 一开始就加载进World
* Streaming 正如其名后续动态加载
##### 对于Levels组成拼接一个World
* 多个Levels共享一个World的PhysicsScene
->为了防止冲突，而且在以World为单位来模拟物理性能较优，防止进入不同Sub-Level导致卡顿，抖动etc.
* Q：多个level应该用哪个WorldSetting?
  A: 用persistent level的
>>**SumUp:Level作为Actor的容器，同时也划分了World**

#### FWorldContext
一个游戏中有多个World，而且World也有多种类型
* WorldContext正是用于管理和追踪这些World的工具
* 同时负责动态加载/卸载地图组块Levels,Worlds

编辑器world用于修改预览，游戏世界world用于实际运行
保证修改预览独立运行，数据不会相互污染
```mermaid
classDiagram
    class FWorldContext{
        -UGameInstance* OwningGameInstance
        -UWorld* ThisCurrentWorld
        -UGameViewportCilent* GameViewport
    }
    class UGameInstance{
        -FWorldContext* WorldContext
        -TArray< ULocalPlayer* >LocalPlayers
        -UOnlineSessions* OnlineSession
    }

    FWorldContext --|> UGameInstance
```
##### GameInstance
GameInstance虽然放在这，但是GameInstance实际上是比World更高的存在，所以独立于level的逻辑或者数据都存在GameInstance中
* SimplyPut: GameInstance就是不管你Level怎么切换都**一直存在的对象**
真正的存储位置在Standalone Game中，其他，比如UGameEngine只是间接存储

```mermaid
classDiagram
    class UGameInstance{
        -ULocalPlayer* CreateLocalPlayer(int32 ControllerId,FString& OutError,bool bSpawnActor)
        -AGameModeBase* CreateGameModeForURL(FURL InURL)
        -FWorldContext* WorldContext;
        TArray< ULocalPlayer* >LocalPlayers;
        UOnlineSession* OnlineSession;
    }
```
四类主要接口
1. **引擎初始化加载**
UGameEngine::Init()中从配置取出GameInstanceClass然后动态创建
2. **UPlayer的创建**
创建LocalPlayer，让Player接入世界
3. GameMode的重载修改
4. OnlineSession的管理 

Q：什么逻辑写在GameInstance中？
1. 管理**World和Level的切换**
（实际发生在GEngine，但通过GameInstance调用）
->GameInstance的生命周期:整个游戏运行期间一直活着
```text
引擎启动
│
├── 1. 创建 GameEngine（即 GEngine）
│     └── 调用 Init()
│           └── GameEngine::Init()
│                 └── 调用 InitGameInstance()
│                       └── 创建并 Init() GameInstance
│
├── 2. GameInstance::Init() 开始执行
│     └── 注册子系统、启动网络、加载配置
│
├── 3. 加载第一个地图（OpenLevel）
│     └── 绑定 GameMode、创建 UWorld 等
│
├── 4. 游戏运行中
│     └── GameInstance 一直存在（即使切地图也不会销毁）
│
└── 5. 游戏退出
      └── GameEngine::Shutdown()
            └── GameInstance->Shutdown()
                  └── 释放资源，退出网络
```
2. 动态添加生成、删除Player
3. **UI**
为什么要把UI写在GameInstance?
->UI是全局前端逻辑，需要跨地图、统一管理（与GameInstance的生命周期以及作用契合），UI不会随着地图切换而销毁或者重构
->UI管理本质是全局的状态机，GameInstance用来统一调度，同时避免重复加载UI相关的Widget
->GameInstance对PlayerController可见，适合用来控制让Player显示哪个UI
4. 全局命令
Execute一些ConsoleCommand

#### SaveGame
玩家存档，GameInstance只能在游戏运行时存储，SaveGame能让数据存储，序列化，重新读取

#### Engine
Derived Class
* UGameEngine 实例化后用一个全局的**GEngine**变量保存
* UEditorEngine
-->存储了UWorld* PlayWorld和EditorWorld

这让我们得以在C++中访问World和Level
```mermaid
classDiagram
    class GEngine{
        Instance of UEngine
    }

    class UEngine{
    TIndirectArray< FWorldContext >WorldList
    }

    class UEditorWorld{
        -UWorld* PlayWorld
        -UWorld* EditorWorld
        -TArray< FEditorViewportCilent* >AIViewportCilents
    }

    class UGameEngine{
        -UGameInstance* OwningGameInstance
    }

    GEngine --|> UEngine
    UEditorWorld --|> UEngine
    UGameEngine --|> UEngine
```

UEngine中存储的多个WorldContext（每个World对应一个）来管理

#### GameplayStatics
```cpp
class UGameplayStatics : public UBlueprintFunctionLibrary
```
静态类 --> 提供常见功能接口

#### GameMode
GameMode实际上是整个游戏世界的模式玩法（World的业务逻辑）
相当于World层级的Controller
因为level是组成World的成分，所以GameMode放在了World板块下
```mermaid
classDiagram
    class AInfo{
    }
    class AGameMode{
    
    }
    AInfo --|> AGameMode
```
##### 功能接口
1. Class登记
->登记了游戏中基本需要的类型信息，在需要时通过UClass的反射自动生成(Spawn)出对应对象添加到关卡中
2. 游戏内实体的Spawn
3. 游戏进度
4. Level的切换
->决定是否播放过场CG，决定下个关卡是否bUseSeamlessTravel，决定那些Actors不被释放直接进入下一个Leveletc.
5. 多人游戏的步调同步
->MatchState

Q：哪些逻辑在GameMode哪些在LevelBP
A：(1)一个World有多个Level，所以LevelBP中只应该关注当前关卡的逻辑，而整个World中通用的玩法则应该放在GameMode中,专注于玩法，比如胜利条件，怪物刷新
(2)GameMode只存在于Server上，所以不要写于Client相关的逻辑

##### GameState
保存当前游戏的数据

## 总结
### Actors架构
![Actor](https://pica.zhimg.com/v2-14a202ba552576c2505073cb1543eeae_1440w.png)

### UWorld和ULevel
World允许多个Level静态地通过位置摆放在游戏世界中，也允许运行时动态加载
注意：Persistent Level是world的根level（world生命周期的绑定者），切换了persistent level就相当于切换了world
* 玩家接入世界流程
>>GameInstance->GameMode(SpawnActor)->PlayerController->Pawn/Character

### 数据与逻辑
UE采用的是MVC思想（Model-View-Controller）
![DataNLogic](https://pic1.zhimg.com/v2-b4e0dd15956ccb819fca93e73d1b8ed2_1440w.jpg)

### 整体类图
![Overall](https://pic1.zhimg.com/v2-c0cd2e5121f63c37615f78476e2a425c_1440w.jpg)

# 引擎总体流程

1. **引擎层启动**
2. **GameInstance创建 & 初始化**
执行UGameInstance::Init() 随后开始加载关卡
当GameInstance就绪的时候才调用OnStart()
3. **加载关卡(UWorld生成&初始化)**
思考：GameMode包含在World中的原因？
因为World作为一个更大的容易，让GameMode得以明确具体是在哪个World中适用
4. **GameMode根据配置生成GameState,PlayerController,etc.**
Q: What is _StartPlay()_
A: 在StartPlay()中会调用GameMode中含有的成员的BeginPlay()函数（如PlayerController,GameState,etc.）
Distinguish：InitGame() & BeginPlay()
->InitGame()是关卡还没开始的时候的准备工作（与游戏模式相关的一切），而BeginPlay()是“**关卡中所有东西都就位了**”才开始跑的逻辑
5. **Actor实例化 & 组件Component初始化**
大有文章！
```text
顺序如下
1. 构造函数Constructor
2. PostInitProperties()
3. OnConstruct(const FTransform& Transform)
->在Level（PIE）中放置或者Level加载的时候触发，允许调整Component状态
4. PreInitializeComponents()
->在所有Component注册到Actor，并且创建完毕Component实例后马上调用
-->在Components真正运行之前做准备（e.g.缓存指针，绑定代理）
--->*这就例如之前CombatComponent的例子，构造函数中创建失败，那么我就在PreInitializeComponents中检查并且强行创建并且注册(NewObject,RegisterComponent)
5. InitializeComponents()
->自动遍历Actor下的UActorComponent/UPrimitiveComponent并调用InitializeComponents()
6. PostInitializeComponents()
->Components全部都初始化完成后
-->写Components准备就绪了，可以使用了时候的准备工作
7. BeginPlay()
```
6. **BeginPlay逻辑开始执行**