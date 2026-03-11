
`Tick()` — это метод, который вызывается движком каждый кадр (Frame) для конкретного объекта, если у него включено "*тикание*". То есть он работает постоянно во время игры, пока объект существует и активен.

`Tick()` есть во многих классах Unreal Engine, но чаще всего ты переопределяешь его в:
- `AActor`
- `UActorComponent`
- `APawn`
- `ACharacter`


```cpp
void AMyActor::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
    
    // Действия, выполняемые каждый кадр
    Location.X += Speed * DeltaTime;
    SetActorLocation(Location);
}
```

Параметр `DeltaTime` — это **время (в секундах)**, прошедшее между текущим и предыдущим кадром. Это нужно:
- Чтобы логика не зависела от FPS.
- Например, если кадры идут быстрее — `DeltaTime` меньше, если медленнее — больше.

```cpp
// Двигаем объект вперед со скоростью 200 юнитов в секунду
SetActorLocation(GetActorLocation() + FVector(200.f * DeltaTime, 0.f, 0.f));
```

`Tick()` полезен, когда нужно:
- Реагировать **каждый кадр** (например, движение, поворот, таймер);
- Проверять **состояние** (например, дистанцию до игрока);
- Постоянно **обновлять UI или эффекты**.


`Tick`() — мощный, но **дорогой** по производительности инструмент.  
Если можно обойтись событиями (например, `OnOverlapBegin`, `OnTimer`, `OnInput`), лучше использовать их.

Можно **выключить Tick**, если он не нужен:

```cpp
PrimaryActorTick.bCanEverTick = false;
```

|Что|Описание|
|---|---|
|**Назначение**|Вызывается каждый кадр для обновления логики|
|**Где используется**|AActor, Pawn, Component и их наследники|
|**DeltaTime**|Время между кадрами, нужно для независимости от FPS|
|**Когда использовать**|Постоянное обновление логики, плавное движение|
|**Альтернатива**|Таймеры, события, делегаты|

---

## Пример: вращающийся актор

Заголовочный файл — `RotatingActor.h`

```cpp
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "RotatingActor.generated.h"

UCLASS()
class YOURPROJECT_API ARotatingActor : public AActor
{
    GENERATED_BODY()

public:
    ARotatingActor();

protected:
    virtual void BeginPlay() override;

public:
    virtual void Tick(float DeltaTime) override;

    // Скорость вращения (в градусах в секунду)
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Rotation")
    FRotator RotationSpeed;
};
```

Файл реализации — `RotatingActor.cpp`

```cpp
#include "RotatingActor.h"

ARotatingActor::ARotatingActor()
{
    PrimaryActorTick.bCanEverTick = true; // Разрешаем тик
    RotationSpeed = FRotator(0.f, 60.f, 0.f); // Поворот по Yaw на 60°/с
}

void ARotatingActor::BeginPlay()
{
    Super::BeginPlay();
}

void ARotatingActor::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    // Получаем текущий поворот
    FRotator CurrentRotation = GetActorRotation();

    // Добавляем вращение с учетом DeltaTime
    FRotator NewRotation = CurrentRotation + (RotationSpeed * DeltaTime);

    // Применяем поворот
    SetActorRotation(NewRotation);
}
```


1. `PrimaryActorTick.bCanEverTick = true;`  
    → Разрешаем этому актору обновляться каждый кадр.
2. В `Tick()` каждый кадр:
    - Берем текущий поворот (`GetActorRotation()`),
    - Прибавляем изменение, зависящее от времени (`RotationSpeed * DeltaTime`),
    - Применяем новый поворот (`SetActorRotation()`).

Таким образом, даже если FPS упадет, вращение останется **плавным и стабильным** — ведь оно зависит от времени, а не количества кадров.
