# 공통 소스 작성 규칙

TranslaCat 웹·모바일·서버, Unity Mosslight, Unreal Fablewood에서 직접 관리하는 운영 코드, 테스트, 도구 스크립트의 작성·이관·수정과 기존 소스 검토에 적용한다. 사용자 지시와 해당 경로의 저장소 지침을 먼저 확인하고, 들여쓰기·인코딩·줄바꿈 등 기계적인 서식은 해당 파일에 적용되는 설정을 따른다.

기능과 파일을 배치하거나 기존 코드를 이동할 때는 [소스 구조와 파일 분리 규칙](source-architecture.md)을 따른다. [이전 대상 7개 서비스](source-architecture-services.md)와 [프레임워크·게임별 구조](source-architecture-frameworks.md)에 의존 방향, 파일 예시와 개편 검증 범위가 있다.

## 클래스·함수·변수 선언

- 클래스와 타입에는 맡은 책임을 드러내는 명사를 사용한다. 외부에서 접근해야 하는 API에 필요한 가시성만 열고, 상태는 소유하는 타입 안에 둔다. 공개 타입이나 생명주기·소유권이 중요한 타입에는 선언 바로 위에 문서 주석으로 역할을 남긴다.
- 메서드에는 효과와 결과를 드러내는 동사를 사용한다. 조회, 상태 변경, 외부 I/O가 섞이면 호출자가 순서와 실패 시 상태를 알 수 있게 한다. `Try` 또는 프로젝트의 결과 타입을 쓸 때는 각 반환값의 의미를 일관되게 유지한다.
- 지역 변수는 처음 쓰는 곳 가까이에 선언한다. 짧은 반복 인덱스를 제외하면 `nextHealth`, `retryDelayMs`처럼 역할과 필요한 단위가 읽히는 이름을 쓴다. 의미 있는 한도나 변하지 않는 정책값에는 이름을 붙인다. 재대입 여부와 소유권을 표현하는 `final`, `readonly`, `const` 등은 해당 언어에서 의도가 맞을 때 쓴다.
- 타입이나 해석이 모호한 값은 명시적으로 선언한다. 생성식이나 주변 문맥으로 타입이 분명하면 프로젝트 규칙에 따라 타입 추론을 사용한다. 저장 포맷, 공개 API 필드, 엔진 리플렉션 식별자에는 기존 계약을 적용한다.

## 함수 위 주석과 함수 내부 구역 주석

함수 선언 위의 주석은 호출 방법을 설명한다. 본문의 주석은 코드가 그 순서로 실행되는 이유와 각 단계가 보장하는 범위를 설명한다. 입력·인증·저장·외부 호출·캐시·직렬화·엔진 상태처럼 변경의 영향이 큰 함수에는 두 위치의 설명이 모두 필요하다.

### 선언에 호출 계약 쓰기

- 공개 함수·라우트·모듈과 복잡한 비공개 함수의 바로 위에 목표와 책임을 한 문장으로 적는다. 이어서 해당 함수에 실제로 있는 입력 범위·단위·기본값, 호출 조건과 권한, 정상 반환, 미조회·실패·예외, 저장이나 외부 호출의 영향 중 호출자가 알아야 할 내용을 적는다.
- `null`, 빈 컬렉션, `false`, 기본값과 실패 코드가 각각 무엇을 뜻하는지 구분한다. 네트워크·DB·엔진 호출이 있으면 취소나 실패 후 무엇이 완료됐는지, 언제 재시도할 수 있는지 현재 구현에서 확인한다. 단순 접근자·위임은 이름과 시그니처가 계약을 모두 드러내면 설명을 생략할 수 있다.
- 공개·보호 API에는 언어의 문서 주석을 사용한다. 비공개 함수는 일반 주석을 쓰고, 입력이나 실패 계약이 복잡하면 문장을 추가한다. 상속 계약은 언어의 참조 방식을 사용한다. Python docstring, 어노테이션, XML 문서 주석이 생성 API 문서에 쓰이는 위치는 외부 계약까지 확인한다.

### 본문에 처리 단락 만들기

- 관련 선언·검증·조기 반환을 한 단락으로 둔다. 입력 검증에서 조회·호출로, 외부 응답에서 판정으로, 판정에서 상태 변경·알림으로 넘어가면 빈 줄을 하나 둔다. 같은 구역의 선언과 바로 이어지는 `if`, `if`와 `else`, `try`와 `catch`·`finally`는 붙여 읽히게 한다.
- 다단계 함수는 각 주요 단락에 무엇을 얻거나 확인하는 단계인지 적는다. 권한 판정, 서명이나 버전 검사, 트랜잭션, 늦은 결과 폐기, 재시도, 외부로 내보낼 데이터 선택처럼 판단이 있는 단계는 왜 그 위치에서 해야 하는지까지 적는다. 예를 들어 `// コミットが成功した後に通知する。ロールバックした更新は配信しない。`처럼 순서가 바뀌면 생기는 결과를 드러낸다.
- 주석은 해당 코드 바로 위에 둔다. `입력 검증`이라는 이름만 붙이는 대신 어떤 잘못된 입력을 일찍 거르고 다음 호출에서 어떤 가정을 해도 되는지 설명한다. 실제 처리 단계마다 같은 분량을 맞추지 않는다. 단순 대입·반환은 인접한 단락에 포함한다.
- 테스트도 준비·실행·검증을 단락으로 나눈다. 재시도와 동시성 테스트는 어떤 입력이나 시점이 비교되는지, 상태가 유지되어야 하는 이유가 무엇인지 적는다.
- 새 주석은 일본어를 기본으로 한다. 한국어가 일관된 파일이나 한국어를 정한 저장소에서는 한국어를 쓴다. 식별자와 프로토콜 이름은 원래 표기를 쓰고, 변경된 코드 주변의 오래되거나 모호한 설명도 현재 동작에 맞춘다.

## 여백과 줄바꿈

- 한 줄에 독립된 문장 또는 선언 하나를 둔다. 클래스·함수 선언 사이에 빈 줄 하나를 둔다. Python 등 언어의 선언 간격이 따로 정해져 있으면 그 규칙을 사용한다. 여는 괄호 바로 다음과 닫는 괄호 바로 앞의 장식용 빈 줄은 정리한다.
- 여러 인자나 긴 조건은 의미 단위로 줄을 나눈다. 저장소 설정에 별도 기준이 없다면 여러 줄 호출의 인자를 한 줄씩 두고, 이후 인자가 추가되어도 주변 줄의 들여쓰기가 같이 밀리지 않게 한다. 긴 조건의 연산자 위치와 체인 들여쓰기는 저장소 설정을 따른다.
- 길이 기준 안에 들어와도 오류 검사와 업무 판단이 섞인 조건, 여러 단계의 체인, 중첩 호출은 읽는 순서가 보이게 펼친다. 여러 줄일 때는 인자나 판정 항목이 줄 중간에 묻히지 않게 한다. Go의 복합 조건은 연산자를 줄 끝에 두고 `gofmt`를 적용한다.
- 포매터는 들여쓰기와 문법에 맞는 배치를 확인한다. 함수의 어느 지점에서 처리 목적이 바뀌는지, 그 위치에 빈 줄과 설명이 있는지는 코드 리뷰에서 확인한다.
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
| TypeScript · TranslaCat 웹툰 서버 | TypeScript 공통 명명 규칙 적용. 플러그인·핸들러 이름에 역할을 드러냄 | 해당 서버의 포매터·린터 설정 | 공개 플러그인·라우트 계약에 TSDoc/JSDoc, 내부 구역에 `//` |
| Go · TranslaCat 소설·카메라·단어장 서버 | 패키지명은 짧은 소문자, 선언은 `MixedCaps` 또는 `mixedCaps`. 패키지에서 내보내는 이름은 대문자로 시작 | `gofmt`의 탭과 중괄호 스타일. 긴 선언·호출은 의미 단위로 줄바꿈 | 패키지와 내보내는 선언 바로 위에 `//` 문서 주석, 내부 구역에 `//` |
| Python · TranslaCat AI 및 게임 도구 | 타입 `PascalCase`, 함수·변수 `snake_case`, 상수 `UPPER_SNAKE_CASE` | 공백 4칸. AI의 Ruff는 100자 기준 | 공개 계약에 docstring, 내부 구역에 `#`. 기존 docstring은 API 메타데이터로 취급 |
| PowerShell 및 셸 · 실행·검증 도구 | PowerShell 함수는 `Verb-Noun`, 나머지는 기존 도구의 명명 방식 사용 | 저장소 설정의 인코딩·개행 유지. 명령 인자, 따옴표, here-string, heredoc 경계 보존 | 공개 PowerShell 함수에는 comment-based help, 셸 및 내부 구역에는 `#` |
| 기타 직접 관리하는 언어·파일 | 해당 언어와 프레임워크의 관례 | 저장소의 포매터와 문법 준수 | 지원되는 주석 문법 사용. JSON처럼 주석이 없는 형식의 설명은 사용하는 코드나 문서에 적음 |

- **Java.** 새 비공개 필드의 가시성을 명시하고, 긴 체인과 조건은 BE의 `.editorconfig`를 따른다. DTO·JPA·Jackson에 노출되는 이름은 호환성 검토를 거친다. [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)
- **C#.** Unity Inspector의 직렬화 필드, 씬·프리팹·`.meta` 참조와 애니메이션 바인딩에 쓰이는 이름을 확인한다. 필드 이름을 기능상 바꿀 때는 필요에 따라 `FormerlySerializedAs`를 사용하고 기존 에셋에서 검증한다. Unreal의 `Build.cs`와 `Target.cs`는 Unreal 빌드 도구 파일로서 주변 스타일을 따른다. [Microsoft C# 코딩 규칙](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions) · [XML 문서 주석](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/xml-documentation) · [Unity FormerlySerializedAs](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Serialization.FormerlySerializedAsAttribute.html)
- **Unreal C++.** 공개 선언을 먼저 배치하고, 정의 파일에서는 짝이 되는 헤더를 먼저 include 한다. UHT를 사용하는 헤더의 `*.generated.h`는 마지막 include에 둔다. `UCLASS`, `UPROPERTY`, `UFUNCTION`, Blueprint·복제·SaveGame 이름과 수명 규칙을 확인한다. Fablewood의 현재 공백 들여쓰기를 유지하고 공통 주석 언어 규칙을 적용한다. [Epic C++ Coding Standard](https://dev.epicgames.com/documentation/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine)
- **Unreal 리플렉션 주석.** UHT는 리플렉션 매크로에 연결된 주석을 Editor의 툴팁으로 사용할 수 있다. 기존 툴팁과 메타데이터를 보존해야 하는 공개 함수의 추가 호출 계약은 대응하는 `.cpp` 함수 정의 바로 위에 적는다. 이미 지정한 툴팁과 연관 주석을 바꾸는 작업은 Blueprint와 Editor의 표시 결과까지 비교한다. [Epic 메타데이터 지정자](https://dev.epicgames.com/documentation/unreal-engine/metadata-specifiers-in-unreal-engine?lang=en-US)
- **보조 언어.** Kotlin과 Python의 파일 간격, TypeScript의 타입 좁히기, PowerShell의 도움말 위치는 언어 규칙을 따른다. [Kotlin 코딩 규칙](https://kotlinlang.org/docs/coding-conventions.html) · [PEP 8](https://peps.python.org/pep-0008/) · [TypeScript Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) · [PowerShell comment-based help](https://learn.microsoft.com/en-us/powershell/scripting/developer/help/placing-comment-based-help-in-scripts)

## TranslaCat 프레임워크별 주석 적용

언어별 기준을 함께 적용한다. 라우트 진입부에는 HTTP 입력·응답·인증 조건을, 서비스 함수에는 업무 규칙·상태 전이·실패 후 남는 상태를 적는다. 여러 파일에서 같은 계약이 필요하면 원본 계약을 참조한다.

| 프레임워크 | 서비스와 주석 위치 |
| --- | --- |
| Spring Boot | 문서·가계부·Core. Controller 메서드와 공개 서비스에는 Javadoc을 쓴다. 권한을 확인하는 위치와 트랜잭션 경계의 근거는 해당 메서드에 둔다. |
| FastAPI | 공용 TTS·AI. 라우터 함수와 공개 모듈에는 Python docstring을 쓴다. 라우트 docstring을 바꿀 때는 OpenAPI에 노출되는 설명인지 확인한다. 단락 주석에는 `#`을 쓴다. |
| Ktor | LL. 라우트 등록 함수와 공개 서비스에는 KDoc을 쓴다. 요청의 취소가 외부 호출로 전파되는 위치와 실패 응답은 실제 처리 순서에 맞춘다. |
| ASP.NET Core | CHAT. Controller 액션·공개 서비스에는 XML 문서 주석을 쓰고, Minimal API에서는 등록 함수 또는 이름 있는 핸들러에 둔다. XML 주석이 생성 문서에 반영되는 설정도 확인한다. |
| Next.js · React Native | FE·모바일. 공개 Route Handler, API 모듈, 컴포넌트·훅의 계약에는 TSDoc/JSDoc을 쓴다. 서버·클라이언트 경계, 캐시나 요청 취소, 로컬 저장 부작용은 해당 코드에 둔다. |
| Gin | 소설·카메라·단어장. 라우트 등록 함수와 공개 타입은 Go 문서 주석을 사용한다. 미들웨어·핸들러의 순서와 저장소에 전달하는 취소 계약은 아래 Go 예제를 따른다. |
| Fastify | 웹툰. 플러그인·라우트 계약에는 TSDoc/JSDoc을 사용하고 요청·응답의 기계 판독 계약은 스키마에 둔다. |

README 또는 API 진입부에 요청 흐름을 짧게 남기고, 분기와 실패 의미는 처리 코드 가까이에 둔다. 예를 들어 비공개 가계부 조회 흐름은 아래처럼 한 문단으로 읽히게 쓴다.

> 가계부 조회는 인증 필터를 거친 뒤 Controller에서 조회 조건을 읽는다. 서비스가 요청 계정의 가계부 접근 권한을 확인한 뒤 저장소에 조회를 요청한다. 응답 DTO에는 화면에서 사용하는 항목만 담는다. 인증·인가 실패 응답은 공통 예외 매핑에서 확인할 수 있다.

### Go · Gin 서버

- 패키지 문서 주석은 `Package <패키지명>`으로, 내보내는 타입·함수·값의 문서 주석은 선언 이름으로 시작한다. 서비스 경계를 넘는 취소 가능 함수의 첫 인자는 `ctx context.Context`로 둔다. 지역 초기화에는 타입이 분명할 때 `:=`를 쓰고, 긴 호출과 복합 리터럴은 항목 단위로 나눈 뒤 `gofmt`를 적용한다. [Effective Go](https://go.dev/doc/effective_go) · [Go Doc Comments](https://go.dev/doc/comment)
- 공통 접두어와 미들웨어는 라우트 그룹에서 등록한다. 보호 라우트의 인증·인가 순서를 등록부에서 읽을 수 있게 한다. 미들웨어에서 처리를 거부하면 `AbortWithStatusJSON` 같은 API로 후속 핸들러를 중단하고 즉시 반환한다. 핸들러에서 경로·쿼리·본문을 검증하고 업무 함수를 호출한 뒤, 서비스 오류를 합의된 HTTP 상태와 공개 오류 코드로 매핑한다. 응답을 직접 구성할 때는 `ShouldBind*` 계열로 바인딩 오류를 받아 일관되게 처리한다. [Gin 라우트 그룹](https://gin-gonic.com/en/docs/routing/grouping-routes/) · [Gin 미들웨어](https://gin-gonic.com/en/docs/middleware/using-middleware/)
- 업무·저장소 계층에는 `*gin.Context` 대신 `c.Request.Context()`에서 얻은 `context.Context`와 필요한 값만 전달한다. 파생 타임아웃을 만들면 `cancel`을 호출한다. 연결 종료와 타임아웃의 응답·로그 정책을 구분하고 DB 오류 원문과 비공개 필드는 응답에 포함하지 않는다. [Go의 DB 작업 취소](https://go.dev/doc/database/cancel-operations)
- `database/sql`에서는 앱 수명의 `*sql.DB`를 재사용하고 `QueryRowContext`, `QueryContext`, `ExecContext`에 컨텍스트와 SQL 인자를 따로 넘긴다. 단건 미조회는 `Scan`에서 `sql.ErrNoRows`를 확인한다. 여러 행은 `Close`와 반복 뒤 `Rows.Err`를 확인한다. 여러 변경이 하나의 계약이면 `BeginTx`의 `*sql.Tx`로 실행하고 오류 시 롤백하며 `Commit`의 결과를 호출자에게 전달한다. [Go의 데이터 조회](https://go.dev/doc/database/querying) · [Go의 트랜잭션](https://go.dev/doc/database/execute-transactions)
- `testing`과 `net/http/httptest`로 라우트에 요청을 넣고 상태·응답을 확인한다. 취소와 오류는 주입한 업무 함수에서 재현하고, 실제 드라이버가 필요한 SQL 동작은 저장소 통합 테스트에서 확인한다. [Gin 테스트](https://gin-gonic.com/en/docs/testing/)

### TypeScript · Fastify 서버

- TypeScript 공통 이름·줄바꿈·타입 규칙과 서버 저장소의 포매터를 적용한다. 기능별 플러그인을 `register`로 조합한다. 인증 훅·오류 핸들러·공유 의존성이 필요한 범위는 플러그인 스코프와 등록 순서로 드러낸다. 라우트는 HTTP 입출력 변환을 맡고 업무 함수와 저장소는 Fastify 객체에 의존하지 않게 한다. [Fastify 플러그인](https://fastify.dev/docs/latest/Reference/Plugins/) · [Fastify TypeScript](https://fastify.dev/docs/latest/Reference/TypeScript/)
- 사용하는 `params`·`querystring`·`body`와 상태별 JSON 응답의 스키마를 정의한다. 요청 검증용 스키마에는 형태·범위 제약을 두고, DB나 외부 I/O가 필요한 확인은 검증 이후의 `preHandler` 또는 업무 함수에서 수행한다. Type Provider나 기존 스키마 생성 도구를 쓰는 곳은 이를 재사용해 런타임 스키마와 TypeScript 타입의 불일치를 줄인다. [Fastify 검증·직렬화](https://fastify.dev/docs/latest/Reference/Validation-and-Serialization/)
- `async` 핸들러는 업무 호출을 `await`하고 응답 값 또는 `reply.code(...).send(...)`를 반환하여 한 번만 완료한다. 예상 가능한 업무 실패를 상태·공개 코드에 매핑하고, 예기치 않은 예외는 서비스의 오류 핸들러가 기록과 공개 응답을 담당하게 한다. 작업이 외부 연결 종료를 따라야 하면 취소를 지원하는 호출에 신호를 전달하고 어느 단계까지 취소할 수 있는지 계약에 적는다. [Fastify 오류 처리](https://fastify.dev/docs/latest/Reference/Errors/)
- 테스트에서는 포트를 열지 않고 `app.inject()`로 검증·핸들러·직렬화를 함께 확인한다. 업무 함수를 바꿔 성공, 입력 오류, 업무 실패, 공개 오류 본문을 검증하고 마지막에 `app.close()`를 호출한다. [Fastify 테스트](https://fastify.dev/docs/latest/Guides/Testing/)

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

## Go/Gin·TypeScript/Fastify 예제

두 예제는 공개 자료를 읽는 라우트다. 비공개 자료를 다루는 라우트는 먼저 요청 주체와 접근 권한을 확인하고, 저장소 조회 범위에 그 권한을 반영한다.

### Go · Gin과 database/sql

`words.go`에서 라우트는 조회 함수를 주입받는다. 서버 조립부에서 설정의 조회 제한 시간과 `sqlWordStore{db: db}.findPublishedWord`를 `RegisterWordRoutes`에 전달한다. SQL 예제는 PostgreSQL 자리표시자를 사용한다.

```go
// Package words は公開済み単語の取得ルートを提供する。
package words

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"net/http"
	"strconv"
	"time"

	"github.com/gin-gonic/gin"
)

// ErrWordNotFound は指定された公開済み単語が存在しないことを示す。
var ErrWordNotFound = errors.New("published word not found")

// LookupWordFunc は正の ID に対応する公開済み単語の表記を返す。
// 見つからない場合は ErrWordNotFound を返し、ctx のキャンセルに従う。
type LookupWordFunc func(ctx context.Context, wordID int64) (string, error)

type sqlWordStore struct {
	db *sql.DB
}

type wordResponse struct {
	Term string `json:"term"`
}

type errorResponse struct {
	Code string `json:"code"`
}

// RegisterWordRoutes は公開済み単語の読み取りルートを登録する。
// timeout は正の値とし、lookup がリクエストの期限を引き継ぐ。
func RegisterWordRoutes(router *gin.Engine, timeout time.Duration, lookup LookupWordFunc) {
	words := router.Group("/v1/words", withLookupTimeout(timeout))
	words.GET("/:id", func(c *gin.Context) {
		getWord(c, lookup)
	})
}

// withLookupTimeout は親リクエストのキャンセルを引き継ぎ、検索の期限を設ける。
func withLookupTimeout(timeout time.Duration) gin.HandlerFunc {
	return func(c *gin.Context) {
		ctx, cancel := context.WithTimeout(c.Request.Context(), timeout)
		defer cancel()

		c.Request = c.Request.WithContext(ctx)
		c.Next()
	}
}

// getWord は正の単語 ID を受け取り、公開済みの表記を JSON で返す。
// 入力不正、未公開・未登録、検索の期限切れ、その他の失敗は 400、404、504、500 とする。
// リクエストがキャンセルされていれば応答を書き込まない。
func getWord(c *gin.Context, lookup LookupWordFunc) {
	// 不正な入力を先に除外し、検索を実行する範囲を限定する。
	wordID, err := strconv.ParseInt(c.Param("id"), 10, 64)
	if err != nil || wordID <= 0 {
		c.JSON(http.StatusBadRequest, errorResponse{Code: "invalid_word_id"})
		return
	}

	// リクエストのキャンセルと期限を保存層まで渡す。
	ctx := c.Request.Context()
	term, err := lookup(ctx, wordID)
	if errors.Is(ctx.Err(), context.Canceled) {
		return
	}

	// 公開する応答を決め、保存層の詳細は外部に返さない。
	switch {
	case errors.Is(ctx.Err(), context.DeadlineExceeded),
		errors.Is(err, context.DeadlineExceeded):
		c.JSON(http.StatusGatewayTimeout, errorResponse{Code: "word_lookup_timeout"})
	case errors.Is(err, ErrWordNotFound):
		c.JSON(http.StatusNotFound, errorResponse{Code: "word_not_found"})
	case err != nil:
		c.JSON(http.StatusInternalServerError, errorResponse{Code: "internal_error"})
	default:
		c.JSON(http.StatusOK, wordResponse{Term: term})
	}
}

// findPublishedWord は公開済みの表記だけを取得し、行がなければ未検出を返す。
func (store sqlWordStore) findPublishedWord(ctx context.Context, wordID int64) (string, error) {
	const query = `SELECT term FROM words WHERE id = $1 AND published = TRUE`
	var term string

	err := store.db.QueryRowContext(ctx, query, wordID).Scan(&term)
	if errors.Is(err, sql.ErrNoRows) {
		return "", ErrWordNotFound
	}
	if err != nil {
		return "", fmt.Errorf("query published word: %w", err)
	}

	return term, nil
}
```

`words_test.go`에서는 DB 연결 없이 라우트 계약을 확인한다. 제한 시간은 테스트에 필요한 설정 예다.

```go
package words

import (
	"context"
	"net/http"
	"net/http/httptest"
	"testing"
	"time"

	"github.com/gin-gonic/gin"
)

// TestWordRoutes は検索結果と入力不正時の公開応答を確認する。
func TestWordRoutes(t *testing.T) {
	// 呼び出し回数を記録し、不正な入力が保存層へ届かないことも確認する。
	router := gin.New()
	lookupCalls := 0
	RegisterWordRoutes(router, 2*time.Second, func(_ context.Context, id int64) (string, error) {
		lookupCalls++
		if id == 1 {
			return "星", nil
		}
		return "", ErrWordNotFound
	})

	cases := []struct {
		path       string
		wantStatus int
		wantBody   string
	}{
		{path: "/v1/words/1", wantStatus: http.StatusOK, wantBody: `{"term":"星"}`},
		{path: "/v1/words/2", wantStatus: http.StatusNotFound, wantBody: `{"code":"word_not_found"}`},
		{path: "/v1/words/0", wantStatus: http.StatusBadRequest, wantBody: `{"code":"invalid_word_id"}`},
	}
	for _, tc := range cases {
		// 実際のルートを通し、HTTP 状態と公開 JSON を確認する。
		response := httptest.NewRecorder()
		request := httptest.NewRequest(http.MethodGet, tc.path, nil)
		router.ServeHTTP(response, request)

		if response.Code != tc.wantStatus || response.Body.String() != tc.wantBody {
			t.Errorf("%s: got %d %s, want %d %s",
				tc.path, response.Code, response.Body.String(), tc.wantStatus, tc.wantBody)
		}
	}

	if lookupCalls != 2 {
		t.Errorf("got %d lookup calls, want 2", lookupCalls)
	}
}
```

### TypeScript · Fastify 플러그인과 HTTP 테스트

`chapters.ts`에서 플러그인은 공개 회차 조회를 등록한다. 호출자는 `register`에 접두어와 조회 함수를 넘긴다. 검증 실패와 내부 오류를 매핑하는 코드는 플러그인 범위에 둔다.

```typescript
/**
 * 公開済みエピソードの読み取り API を登録するモジュール。
 * @packageDocumentation
 */
import type { FastifyPluginAsync } from 'fastify';

interface ChapterRoutesOptions {
  findPublishedChapter: (slug: string) => Promise<{ title: string } | null>;
}

const errorResponseSchema = {
  type: 'object',
  required: ['code'],
  properties: { code: { type: 'string' } },
};

/**
 * 公開済みエピソードの取得ルートを登録する。
 * 呼び出し側が検索関数を渡す。未公開または未登録の場合は検索関数が null を返す。
 */
export const chapterRoutes: FastifyPluginAsync<ChapterRoutesOptions> = async (
  app,
  { findPublishedChapter },
) => {
  // 検証エラーと内部エラーを公開コードへ変換し、エラーの詳細は返さない。
  app.setErrorHandler((error, request, reply) => {
    if (error instanceof Error && 'validation' in error) {
      return reply.code(400).send({ code: 'invalid_chapter_slug' });
    }

    request.log.error('Published chapter lookup failed');
    return reply.code(500).send({ code: 'internal_error' });
  });

  /**
   * パスの slug を受け取り、公開済みのタイトルだけを返す。
   * 入力不正は 400、未公開・未登録は 404、検索の失敗は 500 とする。
   */
  app.get<{ Params: { slug: string } }>(
    '/chapters/:slug',
    {
      schema: {
        params: {
          type: 'object',
          required: ['slug'],
          properties: { slug: { type: 'string', pattern: '^[a-z0-9-]+$' } },
        },
        response: {
          200: {
            type: 'object',
            required: ['title'],
            properties: { title: { type: 'string' } },
          },
          400: errorResponseSchema,
          404: errorResponseSchema,
          500: errorResponseSchema,
        },
      },
    },
    async (request, reply) => {
      // スキーマ検証の後に検索し、公開済みのデータがなければ 404 とする。
      const chapter = await findPublishedChapter(request.params.slug);
      if (chapter === null) {
        return reply.code(404).send({ code: 'chapter_not_found' });
      }

      // 検索結果から公開 API のフィールドだけを選ぶ。
      return { title: chapter.title };
    },
  );
};
```

`chapters.test.ts`에서는 플러그인을 등록하고 포트를 열지 않은 채 HTTP 요청을 검증한다. 예제의 모듈 경로는 컴파일한 JavaScript에서 해석되는 확장자를 사용한다.

```typescript
import assert from 'node:assert/strict';
import { test } from 'node:test';
import Fastify from 'fastify';

import { chapterRoutes } from './chapters.js';

/** 公開レスポンスと異常時のエラー契約を確認する。 */
test('returns only public chapter data and maps lookup errors', async (t) => {
  // HTTP ポートと実データを使わずに各経路を試せるよう検索を差し替える。
  const app = Fastify();
  t.after(() => app.close());
  let lookupCalls = 0;
  app.register(chapterRoutes, {
    prefix: '/v1',
    findPublishedChapter: async (slug: string) => {
      lookupCalls += 1;
      if (slug === 'unavailable') {
        throw new Error('private dependency detail');
      }

      return slug === 'first' ? { title: '第一話', internalId: 42 } : null;
    },
  });

  // 同じ HTTP 経路で検証、検索とエラー変換、レスポンスの形を確認する。
  const cases = [
    { slug: 'first', status: 200, body: { title: '第一話' } },
    { slug: 'First', status: 400, body: { code: 'invalid_chapter_slug' } },
    { slug: 'missing', status: 404, body: { code: 'chapter_not_found' } },
    { slug: 'unavailable', status: 500, body: { code: 'internal_error' } },
  ];
  for (const { slug, status, body } of cases) {
    const response = await app.inject({ method: 'GET', url: '/v1/chapters/' + slug });

    assert.equal(response.statusCode, status);
    assert.deepEqual(response.json(), body);
  }
  assert.equal(lookupCalls, 3);
});
```

## 기존 소스 적용과 검토

1. 직접 관리하는 기존 소스도 파일별로 읽고 선언 주석, 처리 단락, 빈 줄과 긴 논리식의 배치를 확인한다. 우선 라우트·공개 API, 인증과 권한, 저장과 외부 I/O, 엔진의 상태·동기화 코드를 본다. 다른 작업자가 고치는 부분은 작업 단위를 좁혀 기존 변경을 함께 보존한다.
2. 포매터·린터는 해당 경로가 이미 사용하는 설정과 도구를 쓴다. 포매터가 확인하는 것은 공백, 정렬, 중괄호 등 기계적인 항목이다. 주석이 실제 계약을 설명하는지와 단계 구분이 자연스러운지는 코드 리뷰에서 본다.
3. 자동 정리 대상은 직접 관리하는 소스다. 엔진·패키지·벤더 코드, 생성·복구·빌드 사본, 이미 적용된 마이그레이션, golden fixture와 실행 문자열은 원래 바이트나 계약이 의미를 가지므로 해당 작업의 고유 절차를 따른다. 주석 안의 포매터 지시문, 컴파일 지시문, 소스 생성 지시문도 보존한다.
4. 주석·서식 정리 diff에서 동작, 실행 순서, 문자열, 직렬화 이름이 보존됐는지 확인한다. 라우트 docstring, 문서 주석, 어노테이션·데코레이터·속성에서 생성되는 OpenAPI·스키마·메타데이터가 영향을 받는다면 생성 결과와 외부 계약도 비교한다. 변경 범위에 해당하는 저장소 검증을 실행하고 Unity·Unreal은 기존 엔진 빌드·테스트 절차를 따른다.
5. 검토 완료에는 함수별로 다음 세 가지가 있어야 한다. 호출자 관점의 입력·반환·실패 계약을 읽을 수 있다. 단계가 바뀌는 지점에 빈 줄이 있고 복잡한 판단의 의도가 설명돼 있다. 주석과 줄바꿈을 적용한 뒤에도 언어 구문과 실행 토큰, 도구 지시문, 외부 계약이 보존됐는지 확인했다.
