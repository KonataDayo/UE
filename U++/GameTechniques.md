对于相对小的数字，应该将其设置为0，防止小误差累计造成影响
num<=KINDA_SMALL_NUMBER

---
## Shooting Games
### General Laws
#### Projectile Weapon
**Features**
* Spawn a **Projectile**
* Has a velocity(Not instant hit, it requires time to hit)
* May/may not have gravity
* Hit Event
* Trace particles
#### Hit-Scan Weapon
**Features**
* Perform a **Line Trace**
* Instant hit
* Beam particles
### FPS
1.手臂仅玩家可见
2.第三人称网格自己看不到
GetMesh()->SetOwnerNoSee(true);
3.手臂不需要阴影
FPSMesh->CastShadow=false;
FPSMesh->bCastDynamicShadow=false;

-----

### Event Construct
* UI中的构造事件
在组件实例化才会执行
但是通过**SetVisibility**修改并不会使其被重新触发
总的来说，EventConstruct和组件**生命周期**关联

---
# 通信模式
* 获取引用-调用函数
* 注册事件-回调函数
  
## Event Dispatcher
* **call**：发出信号
* **bind**：绑定事件（创造要实施的函数） 一般在监听对象用
注意BindEvent节点**本身不会阻塞流程**,它只是一个准备工作，等事件发生（接收到call）才会触发绑定的事件
* **unbind**：解绑事件（一般是触发完，无需二次触发）
* **event**：将其变成一个事件
* **assign**：call和bind二合一
**Q:为什么用EventDispatcher**
* 多听众（监听对象）时，更方便
* 更有逻辑，便于迭代（耦合性更低）

----

### Physic物理组件
* 通常设置在碰撞体中（UBoxComponent）