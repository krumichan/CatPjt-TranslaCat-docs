# 공통 소스 작성 규칙

TranslaCat 웹·모바일·서버, Unity Mosslight, Unreal Fablewood에서 직접 관리하는 운영 코드, 테스트, 도구 스크립트에 적용한다. 사용자 지시와 해당 경로의 저장소 지침을 먼저 확인하고, 들여쓰기·인코딩·줄바꿈 등 기계적인 서식은 해당 파일에 적용되는 설정을 따른다. 아래 기준은 새 코드와 실질적으로 수정하는 함수에 적용한다.

## 클래스·함수·변수 선언

- 클래스와 타입에는 맡은 책임을 드러내는 명사를 사용한다. 외부에서 접근해야 하는 API에 필요한 가시성만 열고, 상태는 소유하는 타입 안에 둔다. 공개 타입이나 생명주기·소유권이 중요한 타입에는 선언 바로 위에 문서 주석으로 역할을 남긴다.
- 메서드에는 효과와 결과를 드러내는 동사를 사용한다. 조회, 상태 변경, 외부 I/O가 섞이면 호출자가 순서와 실패 시 상태를 알 수 있게 한다. `Try` 또는 프로젝트의 결과 타입을 쓸 때는 각 반환값의 의미를 일관되게 유지한다.
- 지역 변수는 처음 쓰는 곳 가까이에 선언한다. 짧은 반복 인덱스를 제외하면 `nextHealth`, `retryDelayMs`처럼 역할과 필요한 단위가 읽히는 이름을 쓴다. 의미 있는 한도나 변하지 않는 정책값에는 이름을 붙인다. 재대입 여부와 소유권을 표현하는 `final`, `readonly`, `const` 등은 해당 언어에서 의도가 맞을 때 쓴다.
- 타입이나 해석이 모호한 값은 명시적으로 선언한다. 생성식이나 주변 문맥으로 타입이 분명하면 프로젝트 규칙에 따라 타입 추론을 사용한다. 저장 포맷, 공개 API 필드, 엔진 리플렉션 식별자에는 기존 계약을 적용한다.

## 함수 위 주석과 함수 내부 구역 주석

1. **선언 주석.** 작성하거나 실질적으로 수정하는 일반 함수는 선언 위에 목적을 한 문장으로 적는다. 호출자에게 필요한 입력 범위·단위, 반환값이나 실패 의미, 예외, 부작용을 실제 계약에 맞게 덧붙인다. 공개·보호 API와 인터페이스에는 언어의 문서 주석을 사용한다. 비공개 구현에는 짧은 일반 주석을 사용한다. 이름과 시그니처가 의미를 온전히 전달하는 단순 접근자·위임은 생략할 수 있고, 상속 계약은 언어가 지원하는 방식으로 재사용한다.
2. **함수 내부 주석.** 의미 있는 단계가 여럿이면 각 단계 위에 1~2줄로 담당하는 역할을 쓴다. 순서가 중요한 이유, 서버 권한, 트랜잭션 범위, 시간·거리 단위, 재시도 조건처럼 코드만으로 읽기 어려운 제약도 필요한 곳에 적는다.
3. **주석 위치.** 설명하는 코드 블록 바로 위에 두고 단계 사이에는 빈 줄 하나를 둔다. 같은 목적의 선언·검증·계산은 묶는다. 테스트는 실제 순서에 맞춰 준비·실행·검증 단락을 구분한다.
4. **문체.** 새 주석은 일본어를 기본으로 한다. 한국어 주석이 일관된 파일과 한국어를 정한 저장소에서는 한국어를 사용한다. 기존 주석은 의미 보강이 필요한 경우에 함께 다듬는다. 식별자와 프로토콜 이름은 원래 표기를 사용한다. 구역 번호, 장식용 구분선, 단순 대입을 되풀이하는 주석은 피한다.
5. **계약 일치.** 처리 방식이 바뀌면 선언과 내부 주석도 같은 변경에서 갱신한다. 멱등성, 권한 검증, 저장의 원자성, 스레드 안전성 등은 실제 코드가 제공하는 범위로 적는다.

## 여백과 줄바꿈

- 한 줄에 독립된 문장 또는 선언 하나를 둔다. 클래스·함수 선언 사이에 빈 줄 하나를 둔다. Python 등 언어의 선언 간격이 따로 정해져 있으면 그 규칙을 사용한다. 여는 괄호 바로 다음과 닫는 괄호 바로 앞의 장식용 빈 줄은 정리한다.
- 여러 인자나 긴 조건은 의미 단위로 줄을 나눈다. 저장소 설정에 별도 기준이 없다면 여러 줄 호출의 인자를 한 줄씩 두고, 이후 인자가 추가되어도 주변 줄의 들여쓰기가 같이 밀리지 않게 한다. 긴 조건의 연산자 위치와 체인 들여쓰기는 저장소 설정을 따른다.
- 줄 길이 설정이 없으면 120자를 가독성 검토 기준으로 삼는다. URL, import/include, 포맷이 중요한 문자열 등은 필요한 경우 원문을 유지한다. 여러 단락과 복잡한 중첩이 이어지면 함수 안에서 처리하던 책임을 먼저 살핀다.
- 예제의 중괄호는 언어별 스타일을 따른다. Java·C#·C++의 제어문에는 본문이 한 문장이어도 중괄호를 사용한다.

## 언어별 기준

| 적용 대상 | 선언·이름 | 기본 서식 | 함수 문서 주석 |
| --- | --- | --- | --- |
| Java · TranslaCat BE | 타입 `PascalCase`, 메서드·매개변수·필드 `camelCase`, 상수 `UPPER_SNAKE_CASE` | 공백 4칸, 같은 줄에서 중괄호 시작. BE는 연속 줄 8칸, 120자 기준 | `/** … */`, `@param`, `@return`, 계약에 포함된 예외는 `@throws` |
| C# · TranslaCat CHAT, Unity, Fablewood .NET | 타입·메서드·속성·상수 `PascalCase`, 매개변수·지역 변수 `camelCase`. 새 비공개 필드는 `_camelCase`를 기본으로 두고 일관된 기존 파일이나 직렬화 필드에서는 해당 관례 사용 | 공백 4칸과 Allman 중괄호. 이름 있는 함수는 블록 본문. Unity의 기존 로컬 규칙 적용 | `///`와 `<summary>`, 필요에 따라 `<param>`, `<returns>`, `<exception>`, `<inheritdoc/>` |
| Unreal C++ · Fablewood | 함수·지역·필드 `PascalCase`, 불리언 `b`, 타입 역할에 맞는 `A/U/F/E/I/T/S` 접두어 | Allman 중괄호. Fablewood 자체 소스는 공백 4칸. 별도 지침이 없는 새 Unreal 프로젝트는 Epic의 탭 들여쓰기와 표시 폭 4칸 | 공개 선언이 있는 헤더에 `/** … */` 한 번, 필요한 경우 `@param`과 `@return`. 구현의 단계는 `.cpp`에 `//` |
| Kotlin · TranslaCat LL 및 JVM 도구 | 타입 `PascalCase`, 함수·변수 `camelCase`, 불변은 `val` 우선 | LL의 Kotlin 공식 스타일 기반 설정, 공백 4칸과 120자 기준 | 공개 계약에 KDoc, 내부 구역에 `//` |
| TypeScript·JavaScript · TranslaCat FE·모바일 | React 컴포넌트·타입 `PascalCase`, 함수·지역 `camelCase`, 변경이 없으면 `const` | 저장소 규칙과 기존 설정. 모바일은 공백 2칸 | 공개 계약에 TSDoc/JSDoc, 내부 구역에 `//`, JSX 콘텐츠에는 JSX 주석 |
| Python · TranslaCat AI 및 게임 도구 | 타입 `PascalCase`, 함수·변수 `snake_case`, 상수 `UPPER_SNAKE_CASE` | 공백 4칸. AI의 Ruff는 100자 기준 | 공개 계약에 docstring, 내부 구역에 `#`. 기존 docstring은 API 메타데이터로 취급 |
| PowerShell 및 셸 · 실행·검증 도구 | PowerShell 함수는 `Verb-Noun`, 나머지는 기존 도구의 명명 방식 사용 | 저장소 설정의 인코딩·개행 유지. 명령 인자, 따옴표, here-string, heredoc 경계 보존 | 공개 PowerShell 함수에는 comment-based help, 셸 및 내부 구역에는 `#` |
| 기타 직접 관리하는 언어·파일 | 해당 언어와 프레임워크의 관례 | 저장소의 포매터와 문법 준수 | 지원되는 주석 문법 사용. JSON처럼 주석이 없는 형식의 설명은 사용하는 코드나 문서에 적음 |

- **Java.** 새 비공개 필드의 가시성을 명시하고, 긴 체인과 조건은 BE의 `.editorconfig`를 따른다. DTO·JPA·Jackson에 노출되는 이름은 호환성 검토를 거친다. [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)
- **C#.** Unity Inspector의 직렬화 필드, 씬·프리팹·`.meta` 참조와 애니메이션 바인딩에 쓰이는 이름을 확인한다. 필드 이름을 기능상 바꿀 때는 필요에 따라 `FormerlySerializedAs`를 사용하고 기존 에셋에서 검증한다. Unreal의 `Build.cs`와 `Target.cs`는 Unreal 빌드 도구 파일로서 주변 스타일을 따른다. [Microsoft C# 코딩 규칙](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions) · [XML 문서 주석](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/xml-documentation) · [Unity FormerlySerializedAs](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Serialization.FormerlySerializedAsAttribute.html)
- **Unreal C++.** 공개 선언을 먼저 배치하고, 정의 파일에서는 짝이 되는 헤더를 먼저 include 한다. UHT를 사용하는 헤더의 `*.generated.h`는 마지막 include에 둔다. `UCLASS`, `UPROPERTY`, `UFUNCTION`, Blueprint·복제·SaveGame 이름과 수명 규칙을 확인한다. Fablewood의 현재 공백 들여쓰기를 유지하고 공통 주석 언어 규칙을 적용한다. [Epic C++ Coding Standard](https://dev.epicgames.com/documentation/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine)
- **보조 언어.** Kotlin과 Python의 파일 간격, TypeScript의 타입 좁히기, PowerShell의 도움말 위치는 언어 규칙을 따른다. [Kotlin 코딩 규칙](https://kotlinlang.org/docs/coding-conventions.html) · [PEP 8](https://peps.python.org/pep-0008/) · [TypeScript Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) · [PowerShell comment-based help](https://learn.microsoft.com/en-us/powershell/scripting/developer/help/placing-comment-based-help-in-scripts)

## Java·C#·Unreal C++ 예제

세 예제는 체력의 초기값을 100으로 두고 양수 피해량만 받는다. 체력이 실제로 바뀌면 `true`를 반환하고, 체력은 0에서 멈춘다.

### Java · HealthPool.java

```java
package example;

/** 最大体力から開始し、現在の体力を管理する。 */
public final class HealthPool {
    private static final int MAX_HEALTH = 100;

    private int currentHealth;

    /** 現在の体力を初期値に設定する。 */
    public HealthPool() {
        currentHealth = MAX_HEALTH;
    }

    /**
     * ダメージを適用し、体力が変化したかを返す。
     *
     * @param damage 適用するダメージ量。0 以下は無視する。
     * @return 体力が減った場合は true。
     */
    public boolean tryApplyDamage(int damage) {
        // ダメージによる処理なので、回復や変化のない入力は受け付けない。
        if (damage <= 0) {
            return false;
        }

        // 体力の下限を 0 とし、変化がある場合だけ更新する。
        int nextHealth = Math.max(0, currentHealth - damage);
        if (nextHealth == currentHealth) {
            return false;
        }

        currentHealth = nextHealth;
        return true;
    }
}
```

긴 Java 호출은 다음과 같이 인자 단위로 읽히게 한다.

```java
damageEvents.publish(
        playerId,
        previousHealth,
        nextHealth,
        DamageSource.ENVIRONMENT);
```

### C# · HealthPool.cs

```csharp
using System;

/// <summary>
/// 최대 체력으로 시작하여 현재 체력을 관리합니다.
/// </summary>
public sealed class HealthPool
{
    private const int MaxHealth = 100;

    private int _currentHealth = MaxHealth;

    /// <summary>
    /// 피해를 적용하고 체력이 바뀌었는지 반환합니다.
    /// </summary>
    /// <param name="damage">적용할 피해량. 0 이하이면 무시합니다.</param>
    /// <returns>체력이 감소하면 true, 그 외에는 false입니다.</returns>
    public bool TryApplyDamage(int damage)
    {
        // 양수 피해만 허용합니다.
        if (damage <= 0)
        {
            return false;
        }

        // 체력을 0으로 제한하고, 이미 0인 경우 상태 변경을 생략합니다.
        int nextHealth = Math.Max(0, _currentHealth - damage);
        if (nextHealth == _currentHealth)
        {
            return false;
        }

        // 계산이 끝난 체력을 반영하고 변경 여부를 반환합니다.
        _currentHealth = nextHealth;
        return true;
    }
}
```

### Unreal C++ · HealthPool.h

```cpp
#pragma once

#include "CoreTypes.h"

/** 最大体力から開始し、現在の体力を管理する。 */
class FHealthPool
{
public:
    /**
     * ダメージを適用し、体力が変化したかを返す。
     *
     * @param Damage 適用するダメージ量。0 以下は無視する。
     * @return 体力が減った場合は true。
     */
    bool TryApplyDamage(int32 Damage);

private:
    static constexpr int32 MaxHealth = 100;

    int32 CurrentHealth = MaxHealth;
};
```

### Unreal C++ · HealthPool.cpp

```cpp
#include "HealthPool.h"

#include "Math/UnrealMathUtility.h"

bool FHealthPool::TryApplyDamage(int32 Damage)
{
    // 正のダメージ量だけを受け付ける。
    if (Damage <= 0)
    {
        return false;
    }

    // 体力の下限を 0 とし、すでに 0 なら状態の更新を省く。
    const int32 NextHealth = FMath::Max(0, CurrentHealth - Damage);
    if (NextHealth == CurrentHealth)
    {
        return false;
    }

    // 計算した体力を反映し、変化があったことを返す。
    CurrentHealth = NextHealth;
    return true;
}
```

## 기존 소스 적용과 검토

1. 기능 작업에서는 변경한 함수 전체를 읽고 선언 주석, 처리 구역, 빈 줄, 서식을 확인한다. 기존 소스를 정리할 때는 저장소나 모듈별로 나누고 문서·주석·서식 변경과 동작 변경을 구분해 검토한다.
2. 포매터·린터는 해당 경로가 이미 사용하는 설정과 도구를 쓴다. 포매터가 확인하는 것은 공백, 정렬, 중괄호 등 기계적인 항목이다. 주석이 실제 계약을 설명하는지와 단계 구분이 자연스러운지는 코드 리뷰에서 본다.
3. 자동 정리 대상은 직접 관리하는 소스다. 엔진·패키지·벤더 코드, 생성·복구·빌드 사본, 이미 적용된 마이그레이션, golden fixture와 실행 문자열은 원래 바이트나 계약이 의미를 가지므로 해당 작업의 고유 절차를 따른다. 주석 안의 포매터 지시문, 컴파일 지시문, 소스 생성 지시문도 보존한다.
4. 정리 diff에서 문자열·포맷·외부 계약, 직렬화 이름, 실행 순서가 보존됐는지 살피고 변경 범위에 해당하는 저장소 검증을 실행한다. Unity·Unreal의 기존 엔진 빌드·테스트 절차를 따른다.
