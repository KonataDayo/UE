# Data Structure in UnrealEngine

## UDataTable
* def:UDataTable是Unreal Engine中一个非常常用的类，专门用于存储和管理**结构化的数据**。它通常用于游戏开发中存储配置、属性、物品数据等。UDataTable本质上是一个表格，每一行存储的是某个**结构体（USTRUCT）的实例**。
### 与USTRUCT的交互
* struct要public继承自**FTableRowBase**,
```cpp
USTRUCT(BlueprintType)   //BlueprintType->可在蓝图中被调用
struct FItemData : public FTableRowBase
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    FString ItemName;

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    int32 ItemValue;

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    float ItemWeight;
};
```
### 常见函数
* FindRow(FName RowName, const FString& ContextString)：查找某一行并返回结构体**指针**
* GetTableData：获取表格中所有数据

## DataAsset
作用：充当**单一复杂类型/实体**的配置表

与DataTable的区别？
* **类型自由**：DA支持任何可以标识UPROPERTY()的变量，包括各种自定义类，指针etc
* DA本质是**独立UObject资源**，DT是**数据库表资源** aka.配置表（更像是只读的、用来**批量**初始化）（默认/配置值）
* 一个DA通常对应一个"逻辑对象"，而DT表示的是某一种数据的配置表（都共享同一个Struct类型）
* DA用来配置**复杂个体**的属性，比如说步枪，游戏里有10000把步枪，但如果都在类中写变量，内存开销很大，但是如果都指向DA引用，用DA配置，就很节省内存；相比之下，DT更适合存储结构较为**简单**的**大量结构相同的记录**

DataAsset和Component之间的关系
DA: **What it is**(本质属性)
Component: **What it does**（行为状态）（参考一下Game Engine Architecture里面对Component的讲解）

* 核心思想为**共享**
实例：武器，每个武器类中引用一个DA，这样就可以获取、读取数据，但是我并不希望这些数据被这些武器的实例修改，因此只读，而修改就应该直接在ContentBrowser的DA文件中进行修改（数据驱动的精髓），因此对于DA中的属性应该都是EditDefaultsOnly的

*补充：两种加载方式：同步&按需**异步**（常用）