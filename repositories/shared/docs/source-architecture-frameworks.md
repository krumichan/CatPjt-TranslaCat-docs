# TranslaCat·게임 프레임워크별 소스 구조

2026-12-07에 작업본의 manifest와 기동 경로를 확인했다. 아래 트리는 파일의 책임과 의존 방향을 보여 주는 개편 목표다. 실제 경로에서 역할이 이미 일치하는 경우 현재 이름을 유지한다. [공통 경계·완료 조건](source-architecture.md) · [7개 이전 서비스](source-architecture-services.md)

## Spring Boot · Core BE, 문서, 가계부

기준은 Java 21·Boot 3.5.7이다. Core는 웹·보안·JPA·WebFlux 클라이언트·WebSocket 등의 기존 진입점을 기능별로 둔다. 문서의 JDBC와 가계부의 JPA는 각 저장 경계에 둔다. 메인 클래스는 앱 패키지 최상단에 두어 기존 컴포넌트 스캔 범위를 지킨다.

~~~text
src/main/java/jp/co/translacat/
  TranslaCatApplication.java
  capture/api/CaptureJobController.java
  capture/api/CaptureJobResponse.java
  capture/application/RequestCaptureJob.java
  capture/application/CaptureJobs.java
  capture/model/CaptureJobPolicy.java
  capture/infrastructure/HttpCaptureJobClient.java
  security/SessionAuthenticationFilter.java
  config/CaptureClientConfiguration.java
src/main/resources/application.yml
src/main/resources/db/migration/
src/test/java/.../capture/RequestCaptureJobTest.java
src/test/java/.../capture/CaptureJobControllerTest.java
src/test/resources/fixtures/capture/
~~~

작은 기능은 feature 패키지의 Controller·Service·Repository/Client부터 시작한다. 업무가 상태·권한을 정하고 어댑터가 SQL/외부 호출을 맡는다. 복수 진입점·공급자·긴 상태 흐름이 생길 때 기능 내부를 나눈다. 기존 Bean 이름, 트랜잭션 프록시의 호출 방식, JPA 매핑, Flyway 순서, MVC·WebFlux 경계와 HTTP 필터 순서를 비교한다. Spring Modulith의 검증 기능과 ArchUnit은 반복 위반을 검사할 때 선택한다. [Spring Boot 3.5 구조](https://docs.spring.io/spring-boot/3.5/reference/using/structuring-your-code.html) · [Spring Petclinic](https://github.com/spring-projects/spring-petclinic) · [Spring Modulith 검증](https://docs.spring.io/spring-modulith/reference/verification.html)

## Kotlin/Ktor · LL

Kotlin 2.4.0·Ktor catalog 3.6.0·JVM 21을 확인했다. 학습·쓰기·설정 등 기능별 모듈을 우선한다. `Application`의 조립부가 content negotiation, auth, 오류 매핑과 라우트를 등록한다. 라우트가 `ApplicationCall`을 요청 DTO와 호출자 정보로 바꾸고, use case는 명시된 의존성과 호출 context로 실행한다.

~~~text
src/main/kotlin/.../
  Application.kt
  config/AppConfig.kt
  plugins/Authentication.kt
  plugins/StatusPages.kt
  features/writing/api/WritingRoutes.kt
  features/writing/api/WritingDto.kt
  features/writing/application/SubmitWritingAnswer.kt
  features/writing/model/WritingAttempt.kt
  features/writing/store/WritingAttemptStore.kt
  features/writing/store/JdbcWritingAttemptStore.kt
src/main/resources/db/migration/
src/test/kotlin/.../writing/WritingRoutesTest.kt
src/test/resources/fixtures/writing/
~~~

간단한 route와 서비스는 같은 기능 경계에서 유지한다. worker와 HTTP가 공통으로 쓰는 상태 전이, 장기 코루틴의 취소, DB 세션이 필요할 때 책임을 나눈다. 기존 Gradle·Flyway·인증 설정과 kotlinx.serialization 값, CancellationException 전파를 검증한다. 프레임워크 DI 플러그인은 기존 조립에서 실제 개선이 필요한 경우 고정 Ktor 버전에서 평가한다. [Ktor 애플리케이션 구조](https://ktor.io/docs/server-application-structure.html) · [Ktor 공식 샘플](https://github.com/ktorio/ktor-samples)

## Next.js·React·TypeScript · 웹 FE

Next 16.3.6·React 19.2.3·TS 5.9.3 선언을 확인했다. 기존 App Router의 `page`, `layout`, `loading`, `error`, `route`는 라우팅·페이지 조립·권한 경계로 둔다. 렌더링 위치와 캐시 정책을 파일에서 파악할 수 있게 서버 전용 코드와 브라우저 상호작용을 분리한다.

~~~text
src/
  app/[locale]/wordbook/page.tsx
  app/[locale]/wordbook/loading.tsx
  app/api/wordbook/route.ts
  features/wordbook/model/wordbook.ts
  features/wordbook/server/loadWordbook.ts
  features/wordbook/ui/WordbookView.tsx
  features/wordbook/ui/WordbookFilters.tsx
  integrations/translacat/wordbookClient.ts
  config/serverEnv.ts
tests/wordbook.filters.test.tsx
e2e/wordbook.spec.ts
e2e/fixtures/
~~~

한 화면에서만 쓰는 UI는 라우트에 가까이 두어도 된다. 재사용·상태·데이터 소유권이 분명해지면 feature로 옮긴다. App Router의 Server Component를 기본으로 하며 이벤트·브라우저 API·클라이언트 상태가 필요한 가장 가까운 경계에 `'use client'`를 둔다. 기존 API 세션·권한, server-only import, 개인정보 캐시 키, 로케일 경로, 접근성·수화/폼·네비게이션을 검증한다. Cache Components나 서버 액션의 새 기능은 고정 버전과 배포 설정, 기존 캐시·권한 계약을 함께 확인한다. [Next.js 프로젝트 구조](https://nextjs.org/docs/app/getting-started/project-structure) · [서버/클라이언트 컴포넌트](https://nextjs.org/docs/app/getting-started/server-and-client-components) · [Bulletproof React의 기능별 구성](https://github.com/alan2207/bulletproof-react)

## Expo Router·React Native · 모바일

Expo ~58.0.14·Expo Router ~58.0.23·React Native 0.88.0 선언을 확인했다. `src/app`은 화면 등록, 공통 레이아웃·탭, 진입 시 인증과 딥링크를 담당한다. 화면 내 업무 흐름과 오프라인 상태는 feature, Swift/Kotlin 등 로컬 모듈은 `modules/`, 네이티브 빌드 설정은 `app.config.ts`, `plugins/`, 실제 관리 경로로 둔다.

~~~text
src/app/(authenticated)/camera/index.tsx
src/app/(authenticated)/_layout.tsx
src/features/camera/ui/CameraScreen.tsx
src/features/camera/model/captureFlow.ts
src/features/camera/api/captureClient.ts
src/platform/media/cameraPermission.ts
modules/capture-bridge/
plugins/withCapturePermissions.ts
app.config.ts
tests/captureFlow.test.ts
tests/fixtures/
~~~

권한 단계와 순수 상태 전이는 hook·함수로 시작하고 OS별 구현이 갈릴 때 플랫폼 어댑터를 분리한다. 딥링크와 저장 키, Android·iOS 권한·입력 복원, 앱 재기동, 계약/API와 두 플랫폼의 실제 실행을 확인한다. Universal route·native 기능과 프레임워크의 실험 플래그는 고정 SDK 및 사용 플랫폼에서 지원 여부를 확인하고 적용한다. [Expo Router 파일 기반 라우팅](https://docs.expo.dev/router/basics/core-concepts/) · [Expo 공식 예제](https://github.com/expo/examples)

## Python/FastAPI · AI·TTS·Runpod 작업 실행

두 서버에 FastAPI 0.133.1·Pydantic 2.12.5·Uvicorn 0.41.0 선언이 있다. AI/번역의 HTTP, 모델·공급자, 멀티미디어와 job을 기능별로 유지한다. FastAPI 앱 수명에서 초기화와 정리를 맡고, HTTP 의존 또는 공급자 주입 위치를 명시한다. Runpod SDK가 실행하는 작업은 진입부에서 job payload를 변환해 같은 업무 흐름을 호출한다. [공용 TTS 세부 기준](source-architecture-services.md#공용-tts--pythonfastapi)

~~~text
app/main.py
app/config/settings.py
app/features/ocr/api/routes.py
app/features/ocr/api/schemas.py
app/features/ocr/application/recognize.py
app/features/ocr/model/result.py
app/features/ocr/ports.py
app/adapters/ocr/paddle_provider.py
app/adapters/storage/audio_storage.py
app/workers/runpod_handler.py
tests/ocr/test_routes.py
tests/ocr/test_provider_contract.py
tests/fixtures/ocr/
~~~

단순한 provider는 같은 기능의 모듈로 둔다. 모델 초기화·작업 실행·GPU/CPU 선택·저장/네트워크 I/O는 생명주기와 버전이 갈릴 때 분리한다. 이벤트 루프를 막는 모델 호출, 워커 concurrency, 큐 상태와 timeout의 소유자를 문서화한다. HTTP OpenAPI에서 docstring의 노출 효과, Pydantic alias와 결과 형식, Runpod job JSON, 시작·취소·실패를 확인한다. [FastAPI 라우터](https://fastapi.tiangolo.com/tutorial/bigger-applications/) · [FastAPI 유지보수 템플릿](https://github.com/fastapi/full-stack-fastapi-template) · [Runpod 공식 워커 SDK](https://github.com/runpod/runpod-python)

## ASP.NET Core·C# · CHAT와 Fablewood 백엔드

CHAT는 .NET 10의 Api·Application·Domain·Infrastructure 프로젝트, EF Core/MySQL·Redis, API·integration·unit 테스트를 갖는다. 프로젝트 참조를 유지하고 프로젝트 내부의 폴더를 대화·메시지·권한 기능으로 맞춘다. `Api` 구성 루트가 인프라 구현을 등록하고 일반 endpoint는 Application을 호출한다.

~~~text
TranslaCat.Chat.Api/Program.cs
TranslaCat.Chat.Api/Features/Messages/MessageEndpoints.cs
TranslaCat.Chat.Api/Features/Messages/MessageResponse.cs
TranslaCat.Chat.Application/Messages/SendMessage.cs
TranslaCat.Chat.Application/Messages/IMessageStore.cs
TranslaCat.Chat.Domain/Messages/Message.cs
TranslaCat.Chat.Infrastructure/Messages/EfMessageStore.cs
TranslaCat.Chat.Infrastructure/Messages/RedisRealtimePublisher.cs
TranslaCat.Chat.Infrastructure/Migrations/
TranslaCat.Chat.ApiTests/MessageEndpointTests.cs
TranslaCat.Chat.IntegrationTests/Messages/Fixtures/
~~~

Fablewood 백엔드는 `D:/GameProjects/CatPjt-Fablewood-Backend`의 .NET 10 ASP.NET Core Minimal API와 Npgsql/PostgreSQL, 내장 SQL migration을 기준으로 한다. 단일 프로젝트 안에서 계정·티켓·저장·인벤토리를 구분하고 기존 migration의 `EmbeddedResource` 이름과 적용 순서를 지킨다.

~~~text
Fablewood.Backend/Program.cs
Fablewood.Backend/BackendOptions.cs
Fablewood.Backend/Sessions/SessionEndpoints.cs
Fablewood.Backend/Sessions/SessionContracts.cs
Fablewood.Backend/Sessions/IssueJoinTicket.cs
Fablewood.Backend/Sessions/ITicketStore.cs
Fablewood.Backend/Persistence/NpgsqlTicketStore.cs
Fablewood.Backend/Inventory/CommitInventory.cs
Fablewood.Backend/Migrations/001_initial.sql
Fablewood.Backend.IntegrationTests/Fixtures/
~~~

세션·티켓·인벤토리의 인증, 트랜잭션, JSON 키·기본값, 속도 제한과 클라이언트/서버 소유권을 검증한다. Minimal API 그룹·필터나 CHAT의 기존 프레임워크를 사용할 때 DI scope, 미들웨어 순서, OpenAPI 메타데이터와 realtime 계약을 확인한다. 유지보수 사례의 새 인프라 패키지는 도입 효과가 있을 때 선택한다. [Microsoft 앱 구조 가이드](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures) · [ASP.NET Core 10 통합 테스트](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests?view=aspnetcore-10.0) · [.NET eShop](https://github.com/dotnet/eShop)

## Go·Gin · 소설, 단어장, 카메라와 스크린샷

세 서비스의 Go 1.25·Gin 1.12 선언을 확인했다. `cmd/<service>/main.go`는 설정과 앱의 시작·종료를 구성한다. `internal/httpapi`의 route group과 미들웨어가 입력과 권한을 해석하고, `internal/<feature>`가 상태·업무를 소유한다. 호출자는 `*gin.Context`를 넘기는 대신 필요한 값과 `context.Context`를 전달한다. HTTP와 수명이 다른 워커는 별도 작업 context를 사용해 취소·종료를 관리한다.

~~~text
cmd/service/main.go
internal/config/config.go
internal/httpapi/job_routes.go
internal/httpapi/job_dto.go
internal/jobs/job.go
internal/jobs/submit.go
internal/jobs/store.go
internal/adapters/mysql/job_store.go
internal/jobs/submit_test.go
internal/httpapi/job_routes_test.go
internal/httpapi/testdata/
~~~

적은 파일로 시작하고 둘째 실행 파일, 공급자 변경, 별도 상태 등 실제 이유가 있을 때 패키지를 추가한다. Go 패키지 밖에 공개할 이유가 없는 코드를 `internal`에 둔다. SQL·외부 HTTP 호출을 받은 context로 취소할 수 있게 하고, `httptest`와 공급자 대역 및 격리 DB로 비교한다. [Go 모듈 구조](https://go.dev/doc/modules/layout) · [Go SQL 트랜잭션](https://go.dev/doc/database/execute-transactions) · [Gin 공식 예제](https://github.com/gin-gonic/examples)

## TypeScript/Fastify · 웹툰

Fastify 5.6.2·mysql2 3.15.3·TS 5.9.3 선언을 확인했다. [웹툰 서비스 트리](source-architecture-services.md#웹툰--typescriptfastify)를 적용한다. 기능별 등록과 schema, 업스트림·저장소, 오류 직렬화 및 worker 진입을 구분한다. `app.ts`에서 인프라·라우트 플러그인 순서와 범위를 확인한다. Type Provider나 자동 로딩은 기존 타입·직렬화의 효과를 확인한 기능에 한해 고정 버전에서 평가한다. [Fastify 5.6 플러그인](https://fastify.dev/docs/v5.6.x/Reference/Plugins/) · [Fastify 유지보수 데모](https://github.com/fastify/demo)

## Unity Mosslight RPG · Unity 6.3/C#과 .NET 서버

실제 프로젝트는 `D:/프로젝트/GamePjt-BlockCoopRPG-Unity`다. Editor 6000.3.26f1·URP 17.3.0·Input System 1.20.0 및 UGUI를 확인했다. 로컬 `com.mosslight.shared`와 .NET 10의 GameServer, MySQL CharacterStore, SimulationChecks를 함께 적용한다.

~~~text
Client/Unity/Assets/Mosslight/
  Scripts/Bootstrap/GameBootstrap.cs
  Scripts/Inventory/InventoryView.cs
  Scripts/Inventory/InventoryPresenter.cs
  Scripts/Integration/NetworkInventoryClient.cs
  Editor/AssetReferenceAudit.cs
  Scenes/
  Resources/                                 # 로드 경로가 계약인 기존 자산
  Tests/EditMode/InventoryPresenterTests.cs
  Tests/PlayMode/InventoryReconnectTests.cs
Shared/com.mosslight.shared/Runtime/
  Inventory/InventoryItem.cs
  Protocol/InventorySnapshot.cs
Server/GameServer/
  Runtime/GameServerHost.cs
  Simulation/Inventory/ApplyEquipmentCommand.cs
  Data/CharacterStoreClient.cs
Server/CharacterStore/
  Program.cs
  Inventory/InventoryEndpoints.cs
  Persistence/MySqlInventoryStore.cs
  Migrations/
Server/SimulationChecks/
  InventorySimulationChecks.cs
~~~

- MonoBehaviour는 이벤트·Inspector 값·구독 해제·엔진 수명에 맞춰 업무를 호출한다. 아이템 규칙·장비 계산·상태 전이는 일반 C#의 소유로 두고 네트워크·저장 경계에서 매핑한다. ScriptableObject는 공유 저작 데이터의 선택지다. 플레이어의 세션·잔여 상태는 각각의 소유자가 보존한다.
- C# namespace와 asmdef 참조는 역할이 다르다. 작은 기능은 기존 어셈블리 안에서 나눈다. Runtime/Editor/Test 사이에서 참조를 실제 차단하거나 컴파일 범위를 줄일 때 asmdef를 추가한다. Shared에는 클라이언트·서버가 함께 검증하는 계약과 규칙을 둔다. Unity Editor 의존은 런타임, 서버나 공유 순수 코드로 전달하지 않는다.
- 씬·프리팹·에셋·스크립트를 이동할 때 기존 `.meta` GUID를 함께 보존한다. 에셋 경로를 참조하는 Resources·빌드 씬 목록·에셋 번들, Inspector 필드, `SerializeReference` 타입을 확인한다. 필드 이름 변경은 `FormerlySerializedAs` 적용 가능 여부와 왕복 로드를, 타입/어셈블리 이동은 `MovedFrom` 지원 범위와 실제 프리팹/씬을 확인한다. [Unity 6.3 에셋 참조와 GUID](https://docs.unity.com/en-us/engine/6000.3/manual/assets-and-media/assets-managing-runtime/assets-direct-reference)
- EditMode·PlayMode를 목적에 맞춰 실행하고, 고정 버전에서 패키징한 클라이언트와 격리 서버로 로그인·협동 입장·전투·장비 변경/저장·재접속을 실제 확인한다. 프리팹 overrides, Missing Script, 입력 바인딩·장면 전환, 패킷과 저장 형식을 비교한다. Netcode, Entities/DOTS, Addressables 같은 선택지는 기존 네트워크·에셋·측정 결과와 호환 범위를 검증한 기능에 적용한다. [Unity 6.3 어셈블리 정의](https://docs.unity.com/en-us/engine/6000.3/manual/programming-environment/script-compilation/assembly-definition-files/file-format) · [Unity 6.3 직렬화 규칙](https://docs.unity.com/en-us/engine/6000.3/manual/programming-environment/code-reload-serialization/script-serialization/rules) · [Unity 6.3 테스트 모드](https://docs.unity.com/en-us/engine/6000.3/manual/programming-environment/test-framework-introduction/getting-started/edit-mode-vs-play-mode-tests) · [Unity Boss Room](https://github.com/Unity-Technologies/com.unity.multiplayer.samples.coop)

## Unreal Fablewood RPG · Unreal 5.8/C++·Blueprint

실제 개발·실행 경로는 `D:/GameProjects/Fablewood`다. 한국어 경로의 프로젝트는 `CURRENT-PROJECT.txt`에서 이전 보존본으로 식별했다. 활성 `.uproject`는 UE 5.8과 Runtime `Fablewood` 모듈, Editor 전용 PythonScriptPlugin·EditorScriptingUtilities를 등록한다. `Build.cs`가 Engine·HTTP·JSON·Slate 등 실제 의존을 선언한다.

~~~text
Fablewood.uproject
Source/Fablewood/
  Fablewood.Build.cs
  Public/Inventory/InventoryTypes.h
  Public/Inventory/FablewoodInventoryComponent.h
  Private/Inventory/FablewoodInventoryComponent.cpp
  Private/Inventory/InventoryRules.cpp
  Private/Online/FablewoodBackendClient.cpp
  Private/Online/OnlineSessionSubsystem.cpp
  Private/Tests/FablewoodInventoryTests.cpp
Content/Fablewood/
  Inventory/Blueprints/
  Inventory/Data/
  UI/
  Maps/
Config/DefaultEngine.ini
Tools/Editor/validate_inventory_assets.py
~~~

- Actor/Component는 월드와 액터의 수명, 엔진 이벤트·네트워크 복제와 RPC를 맡는다. 월드/게임 인스턴스의 생명주기가 필요한 서비스는 적절한 Subsystem에 둔다. 순수 C++ 정책에서 계산하고 Blueprint·UMG/Slate는 기획 데이터, 표현 및 입력에 연결한다. 복제 책임과 서버 권한, Tick·비동기 callback의 스레드·수명을 주석으로 남긴다.
- 필요해질 때 기능별 디렉터리부터 늘린다. 엔진 컴파일 단위·공개 API·Editor/Runtime 격리가 요구될 때 UBT 모듈을 나눈다. 외부에서 필요한 헤더만 `Public`에 두고 나머지는 `Private`에 둔다. `Build.cs`의 공개 참조는 공개 헤더에 필요한 경우 사용한다. Game Features/GAS는 독립 로딩·능력과 복제를 관리해야 하는 실제 기능에서 현 엔진 버전에 맞춰 비교한다.
- `UCLASS`, `UPROPERTY`, `UFUNCTION`, RPC/replication, SaveGame 필드, Blueprint 핀과 클래스 경로를 계약으로 관리한다. 리플렉션 이름을 이동하면 Core Redirects 검토와 기존 Blueprint 재컴파일·열기, 저장 복구를 실행한다. `Content` 이동은 Editor에서 redirector를 확인하고 soft reference·맵·cook 결과까지 점검한다. 실제 Core Redirects의 지원은 5.8에서 대조한다. [Unreal 에셋 Redirectors](https://dev.epicgames.com/documentation/en-us/unreal-engine/asset-redirectors-in-unreal-engine)
- UBT 빌드와 필요 시 UHT/Editor Automation을 실행한 뒤, 패키징한 환경에서 서버와 두 클라이언트의 입장·이동·전투·전리품·저장·회복, 맵 전환과 기존 설정을 확인한다. 에셋 손실, Blueprint 해석, Cook, 권한, 백엔드와 오류가 플레이 중 드러나는지 확인한다. [Unreal 모듈](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-modules) · [Core Redirects](https://dev.epicgames.com/documentation/en-us/unreal-engine/core-redirects-in-unreal-engine) · [Lyra 샘플](https://dev.epicgames.com/documentation/en-us/unreal-engine/lyra-sample-game-in-unreal-engine)

## 운영·툴·독립 코드

Terraform OCI 템플릿은 provider·변수/출력·리소스 및 기존 state 소유 경로를 유지한다. IaC에서 실제 자원 주소를 옮기기 전에 기존 state와 계획을 비교한다. Docker/Compose, CI·PowerShell·Shell, Unity Editor 도구와 Unreal Editor Python은 대상 프로젝트의 빌드·운영/도구 경계를 따른다. 공개 명령의 입력·출력과 부작용·실패 시점, 운영과 테스트용 설정 차이를 코드에 설명한다. 생성된 스키마·Gradle/.NET 캐시·빌드 출력과 벤더 에셋은 승인된 원본에서 재생성·갱신한다. [Terraform 모듈 구조](https://developer.hashicorp.com/terraform/language/modules/develop/structure)

작업 루트의 `headacat`, `translacat-agent`는 별도 실행 진입점이 있는 보조 코드다. Headacat의 manifest는 React Native 0.76.3과 React Native Web, react-scripts 및 React Router를 사용한다. 이 앱에서는 실제 화면 라우터·플랫폼 진입점과 기능·데이터 경계를 적용한다. Python 에이전트는 Python 3.12 이상과 기존 `main.py`를 기준으로 실행 진입·모델·툴 호출·프롬프트·테스트 경계를 적용한다. 운영 서비스의 전체 개편 목록에는 배포 목록과 연결된 경우 포함한다.
