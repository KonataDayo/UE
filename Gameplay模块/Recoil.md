# Recoil
对于实现后坐力的一个不错的方法
**弹簧阻尼模型**

```cpp
// Character.h
private:
	void UpdateRecoil(float DeltaTime);

	void ApplyRecoilToController();

	void ApplyRecoilImpluse(float PitchDeg, float YawDeg);

	UPROPERTY(EditAnywhere,Category="Recoil")
	float SpringK = 30.f; // 刚度系数

	UPROPERTY(EditAnywhere, Category = "Recoil")
	float DampingC = 8.0f; // 阻尼系数

	FVector2D LastAppliedRecoil;

	FVector2D RecoilVelocity;

	FVector2D RecoilAngle;

// Character.cpp

void ACamShakeCharacter::UpdateRecoil(float DeltaTime)
{
    // Integral
	FVector2D Acc; // 加速度
    // 默认m=1，分别求两个方向上的加速度，一个是屏幕纵向，一个是屏幕横向
	Acc.X = -SpringK * RecoilAngle.X - DampingC * RecoilVelocity.X;
	Acc.Y = -SpringK * RecoilAngle.Y - DampingC * RecoilVelocity.Y;
	RecoilVelocity += Acc * DeltaTime;
	RecoilAngle += DeltaTime * RecoilVelocity;
	/* THRESHOLD
    * 处理小数值阈值问题
    */
	const float EPS = 1e-4f;
	if (FMath::Abs(RecoilAngle.X) < EPS && FMath::Abs(RecoilVelocity.X) < EPS)
	{
		RecoilAngle.X = 0.f;
		RecoilVelocity.X = 0.f;
	}
	if (FMath::Abs(RecoilAngle.Y) < EPS && FMath::Abs(RecoilVelocity.Y) < EPS)
	{	
		RecoilAngle.Y = 0.f;
		RecoilVelocity.Y = 0.f;
	}
}

void ACamShakeCharacter::ApplyRecoilToController()
{
	APlayerController* PC = Cast<APlayerController>(GetController());
	if (!PC)
	{
		UE_LOG(LogTemp,Warning,TEXT("Cast to Player	Controller Failed"));
		return;
	}
    // 算插值一点点累加，有插值(Lerp)包含AddXXXInput这个Interface里面了，所以要用差值Delta，更平滑
	FVector2D Delta = RecoilAngle - LastAppliedRecoil;
	PC->AddPitchInput(Delta.X);
	PC->AddYawInput(Delta.Y);
	LastAppliedRecoil = RecoilAngle;
}

void ACamShakeCharacter::ApplyRecoilImpluse(float PitchDeg, float YawDeg)
{
    // 还可以在这里判断开镜缩放导致的不同Impluse
    // 添加瞬时速度
	RecoilVelocity.X += PitchDeg;
	RecoilVelocity.Y += YawDeg;
}
```
## 弹簧阻尼系统 
**F<sub>external</sub> = ma + cv + kx**
实际上是**ma = - kx - cv + F<sub>external</sub>（如果有的话）**
代码中默认m=1 而且没有外力（应该说只有开火一瞬间是有外力的，而在Tick中默认没有外力，因为只需要不停地计算更新）
ma为惯性力，a为加速度，物体要保持当前加速度，要考虑进去 **不会瞬移，慢慢运动**
cv为阻尼力（与速度成正比，但是方向相反），c为阻尼系数，v为速度，**有阻尼才会衰减**
kx胡克定律，弹簧阻力，**震荡来源**

**Q: 如何实现固定轨迹弹道？**
A: 根据**子弹序号**来确定预设的偏移量Offset来达到控制轨迹的目的