# Juice Your Cameras with Math

## Overview
* Camera Shake
* Smoothed Motion
* Framing(Thumbnail)
* Spilt-Screen

## Camera Shake
### How
* Maintain a "Trauma" level variable in [0,1]
* Damage, stress adds trauma(+=0.2,0.5,etc...)
* Trauma decreases (linearly) over time
* Camera Shake is **Trauma^2** or **Trauma^3**

### 2D & 3D
#### 2D
Translational + Rotational = Awesome
While generally **translational** movement is much better than rotational movement

**Implementation**
angle = maxAngle * shake * GetRandomFloatNegOneToOne();
offsetX = maxOffset * shake * GetRandomFloatNegOneToOne();
offsetY = maxOffset * shake * GetRandomFloatNegOneToOne();
---->every specific frame
ShakyCamera.Angle = camera.Angle + angle;
ShakyCamera.Center = camera.Center + Vec2(OffsetX,OffsetY);


#### 3D
Generally **rotational** movement is better
(translational movement can lead to collision betweenour camera and any walls near it)

#### Better Solution
**Use Perlin Noise instead!!**
* Coherent noise feel smooth and better
* Smoothed noise automatically works with the pause and slow-motion
* Smoothed noise has **adjustable** frequency
* Smoothed noise is more easily reproducible on replay
```cpp
yaw = maxYaw*shake*GetPerlinNoise(seed,time,...);
pitch = maxPitch*shake*GetPerlinNoise(seed+1,time,...);
roll = (...);
offsetX = maxOfs * shake * GetPerlinNoise(seed+4,time,...);
offsetY = (...); // seed+5
offsetZ = (...); // seed+6
```

## Smoothed Motion
our camera is just **lazily** following the player, **Asymptotic Smoothness**
(tips:if not doing so, whenever we climb up via stairways or rough slope our camera will be jerky, erratic and unnatural)
* BEST APPROACH: consider use of **cubic Hermite curves**
* or use a simple tool: **Asymptotic Averaging**
```cpp
// asymptotic averaging
x += (target - x) * 0.1f;
// or
x = (0.9f * x) + (0.1f * target);
```
prob: This doesn't pause or timescale well
-> **x+=(target - x) * 0.1f * timeScale;**
tips: hack around with the **timeScale** variable
0=paused , 0.1f=slowMotion etc.

## Framing
Q: what's the epicenter?
A: **the Player**, the player had better not ever leave the screen while we're controlling the player

Q: what's the focus point?
A: I. Player, II.Targeted enemy

Q: what's the point of the interest, or say items which would prefer to be in the view?
A: Enemy, Loot, Levers, Secret Doors, Traps or any other level designs
* Might shift to allow something just offscreen to be seen
* Might shift to draw your attention to something off-center

## Split-screen
用中位线分割屏幕，然后将两个镜头合成一个屏幕，然后每个玩家的镜头再重新以玩家为中心偏移

## 3D Camera Collision
* First, you should pay attention to the function **SweepSingleByChannel**, it means **SWEEP**, it moves the denoted shape back and forth between the START and END point param passed into the func.(**Sphere** is a good choice, using a capsule to sweep over sucks tho)
```cpp
void ATP_ThirdPersonCharacter::SmoothCameraCollision(float DeltaTime)
{
	FVector Start = GetActorLocation() + FVector(0.f,0.f,BaseEyeHeight);
	FVector End = Start - GetFollowCamera()->GetComponentRotation().Vector().GetSafeNormal() * GetCameraBoom()->TargetArmLength;
	FCollisionQueryParams Params;
	Params.AddIgnoredActor(this);
	GetWorld()->SweepSingleByChannel(
		CameraSweepHit,
		Start,
		End,
		FQuat::Identity,
		ECC_Visibility,
		FCollisionShape::MakeSphere(CapsuleRadius),
		Params
	);

	// camera collision movement interpolation part
	if (CameraSweepHit.bBlockingHit)
	{
		DrawDebugSphere(GetWorld(),CameraSweepHit.ImpactPoint,6.f,8,FColor::Red,false,0.1f);
        // FILTER: another interpolation helps it move around smoother, instead of being jery or erratic
		DesiredCameraLocation = FMath::VInterpTo(DesiredCameraLocation,CameraSweepHit.ImpactPoint - (End-Start).GetSafeNormal() * CapsuleRadius,DeltaTime,10.f);
	}
	else // no hit, get back to where it should be normally
	{
		DesiredCameraLocation = End;
	}

	FVector NewLocation = FMath::VInterpTo(GetFollowCamera()->GetComponentLocation(),DesiredCameraLocation,DeltaTime,6.f);
	GetFollowCamera()->SetWorldLocation(NewLocation);
}
```