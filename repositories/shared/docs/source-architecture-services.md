# TranslaCat 이전 대상 7개 서비스의 구조

[공통 의존 방향과 완료 조건](source-architecture.md)과 [주석·줄바꿈 기준](coding-standard.md)을 적용한다. 아래 파일명은 책임을 보여 주는 목표 예시다. 기존 경로가 같은 책임을 충족하면 유지하고, 변경 전 기준 소스에서 경로·스키마·실행 절차를 확인한다. 각 절의 테스트는 개편 작업의 검증 범위다.

## 문서 번역 · Spring Boot

Java 21·Spring Boot 3.5.7의 `domain/documenttranslation` 경계를 사용한다. HTTP·인증·JDBC·파일 작업을 이 기능 안에서 구분한다. 작업 수명 정책의 소유자는 작업 정책이다. 현재 `DocumentJobRepository`와 워커가 참조하는 `DocumentTranslationService.JOB_SECONDS`를 공유할 수 있는 정책 값으로 옮기고, 같은 시계·단위·경계값을 사용한다.

~~~text
src/main/java/jp/co/translacat/
  DocumentApplication.java
  domain/documenttranslation/
    api/DocumentTranslationController.java
    api/DocumentJobResponse.java
    application/SubmitDocumentJob.java
    application/ProcessDocumentJob.java
    application/DocumentJobs.java
    model/DocumentJobPolicy.java
    worker/DocumentJobWorker.java
    persistence/JdbcDocumentJobRepository.java
    format/DocumentExtractor.java
    translation/TranslationClient.java
    config/DocumentTranslationConfiguration.java
src/main/resources/db/migration/           # 기존 적용 경로 확인
src/test/java/.../documenttranslation/     # API·정책·JDBC·워커 테스트
src/test/resources/fixtures/documents/     # 지원 형식별 입력·출력
~~~

업로드와 상태 조회만 옮길 때는 Controller, 기존 서비스와 JDBC 구현부터 분리한다. 워커가 별도로 취소·재시도하고 형식·번역 공급자를 TTS 등과 독립적으로 교체할 때 각 포트를 구체화한다. 작업 소유자, 파일 처리 한도, 만료 경계와 리스 갱신, 워커 회수, 결과 다운로드 응답 및 형식을 검증한다. [Spring Boot 3.5 구조](https://docs.spring.io/spring-boot/3.5/reference/using/structuring-your-code.html) · [Spring Petclinic](https://github.com/spring-projects/spring-petclinic)

## 가계부 · Spring Boot

Java 21·Spring Boot 3.5.7의 거래·카테고리 등 기능별 Controller→Service→Repository 구조를 유지한다. HTTP DTO, 계산/권한, JPA 저장을 책임 단위로 구분한다. 거래와 카테고리가 함께 갱신되는 경우 거래 유스케이스가 기존 원자성과 순서를 설명하고, 카테고리의 공개 조회 계약을 호출한다.

~~~text
src/main/java/.../
  AccountBookApplication.java
  transaction/
    TransactionController.java
    TransactionRequest.java
    TransactionService.java
    TransactionRepository.java
    SpendingPolicy.java
  category/CategoryService.java
  receipt/ReceiptStorage.java
  config/AccountBookConfiguration.java
src/main/resources/db/migration/           # 기존 스키마 히스토리
src/test/java/.../transaction/             # MVC·업무·JPA 검증
src/test/resources/fixtures/                # 금액·통화·월 경계 케이스
~~~

살아 있는 CRUD 기능에서 클래스 이동만으로 얻을 이점이 작으면 현재 위치를 문서화한다. 영수증·통계처럼 별도 외부 연동이나 정책이 커질 때 하위 기능으로 분리한다. 거래 금액과 반올림, 시간대·월 경계, 사용자·카테고리 격리, 삭제 시 참조 유지, DB 쓰기와 영수증 실패 상태를 비교한다. [Spring Boot 3.5 구조](https://docs.spring.io/spring-boot/3.5/reference/using/structuring-your-code.html) · [Spring Modulith 가시성/의존 검증](https://docs.spring.io/spring-modulith/reference/verification.html)

## 웹툰 · TypeScript/Fastify

Fastify 5.x의 플러그인 캡슐화를 잡·자산·계정 라우트에 사용한다. `app.ts`는 앱을 만들고 플러그인 등록과 에러 응답 매핑을 조립한다. `server.ts`가 설정과 리스닝을 다룬다. `jobs.ts`와 워커는 작업 저장 포트에 의존하고, MySQL 구현은 같은 포트에 맞춘다. 잡 보존 기간은 공유 정책의 소유다. 현행 `PageOcr`, `AssetStorage` 경계를 유지하고 어댑터의 실패를 HTTP 오류로 바꾸는 책임은 HTTP 어댑터가 맡는다.

~~~text
src/
  server.ts
  app.ts
  config.ts
  plugins/auth.ts
  jobs/routes.ts
  jobs/schema.ts
  jobs/submitJob.ts
  jobs/jobPolicy.ts
  jobs/jobStore.ts
  jobs/processJob.ts
  assets/routes.ts
  account/routes.ts
  adapters/mysql/mysqlJobStore.ts
  adapters/ocr/pageOcrClient.ts
  adapters/storage/assetStorage.ts
  worker/main.ts
test/jobs.routes.test.ts
test/jobs.worker.test.ts
test/fixtures/
migrations/                                  # 기존 스키마 적용 경로 확인
~~~

초기에는 기능별 route·schema를 두고 HTTP와 worker가 공용으로 읽는 상태·오류부터 분리한다. 동일 포워딩 메서드가 늘어나는 경우 기존 모듈 안에서 배치한다. 요청·응답 스키마는 신뢰된 코드로 등록하고 DB 조회가 필요한 인증·권한은 hook/유스케이스에서 수행한다. `app.inject()`와 격리 MySQL로 스키마, 인증, 자산 소유권, 워커 결과, 만료, 실패 응답을 비교한다. [캡슐화](https://fastify.dev/docs/v5.6.x/Reference/Encapsulation/) · [검증과 직렬화](https://fastify.dev/docs/v5.6.x/Reference/Validation-and-Serialization/) · [테스트](https://fastify.dev/docs/v5.6.x/Guides/Testing/)

## 소설 · Go/Gin

운영 Go 기준은 `cmd/novel`과 `internal`을 유지한다. 소설 카탈로그·원문, 번역, 낭독은 서로 다른 작업 상태와 외부 의존을 소유한다. `native_translation.go`의 다중 쓰기는 트랜잭션을 여는 기술과 원자적으로 반영할 업무를 구분한다. 커밋 시점과 실패 결과, 기존 잠금·격리 설정을 비교한다.

~~~text
cmd/novel/main.go
internal/httpapi/catalog_routes.go
internal/httpapi/narration_routes.go
internal/httpapi/response.go
internal/catalog/catalog.go
internal/translation/prepare.go
internal/translation/store.go
internal/narration/prepare.go
internal/adapters/mysql/translation_store.go
internal/adapters/core/catalog_client.go
internal/adapters/core/account_client.go
internal/adapters/tts/client.go
internal/config/config.go
internal/translation/prepare_test.go
internal/httpapi/routes_test.go
internal/httpapi/testdata/
migrations/                                  # 기존 스키마 적용 경로 확인
~~~

작은 패키지는 관련 파일만 둔다. 번역과 낭독에서 공급자·저장·재시도 경로가 갈라질 때만 패키지 경계를 추가한다. Core 원문·번역·계정 어댑터와 공용 TTS 계약, 일본어 등 원문 인코딩, 카탈로그·상세, 연속 낭독, 관리자 준비, 라우팅과 오류를 확인한다. 저장소의 Java 빌드가 현재 배포·호환 대상으로 남아 있는지는 배포 작업이 확인한 뒤 각 기준을 적용한다. [Go 모듈 구성](https://go.dev/doc/modules/layout) · [Gin 예제](https://github.com/gin-gonic/examples)

## 카메라·스크린샷 · Go/Gin

현재 같은 `package main`의 HTTP, jobs, upstream을 진입·업무·외부 공급자 경계로 옮긴다. 카메라와 스크린샷이 공유하는 작업 상태는 `jobs`가 소유하고 입력 형식이 다른 곳에서 HTTP 계약을 구분한다. 로그인 검증과 작업 소유권 확인 위치를 분명히 한다.

~~~text
cmd/capture/main.go
internal/httpapi/capture_routes.go
internal/httpapi/capture_dto.go
internal/jobs/service.go
internal/jobs/store.go
internal/jobs/policy.go
internal/adapters/upstream/ocr_client.go
internal/adapters/upstream/translation_client.go
internal/config/config.go
internal/httpapi/capture_routes_test.go
internal/jobs/service_test.go
internal/jobs/testdata/
~~~

단일 작업 흐름은 작은 jobs 패키지 안에서 관리한다. OCR·번역의 시간 제한·취소·fallback이 달라질 때 각 클라이언트의 생명주기를 분리한다. 실제 도쿄 OCR과 기존 번역 계약을 기준으로 형식·용량, 3개 언어, 위임, 소유권, 작업 상태, 타임아웃과 재시도를 확인한다. 저장 구조가 이미 있는 경우에만 기존 스키마 경로를 사용한다. [Go 모듈 구성](https://go.dev/doc/modules/layout) · [Gin 미들웨어](https://gin-gonic.com/en/docs/middleware/using-middleware/)

## 단어장 · Go/Gin

`wordbook.go`와 `store.go`의 HTTP·업무·MySQL 책임을 기준으로 나눈다. 단어장 유스케이스가 계정·언어쌍·정렬·다음 페이지 정책을 소유한다. 커서는 기존 형식, 서명과 검증 순서에 맞추고, SQL의 조건·안정 정렬 및 flush/commit 경계도 유지한다.

~~~text
cmd/wordbook/main.go
internal/httpapi/wordbook_routes.go
internal/httpapi/wordbook_dto.go
internal/wordbook/service.go
internal/wordbook/cursor.go
internal/wordbook/store.go
internal/adapters/mysql/wordbook_store.go
internal/config/config.go
internal/wordbook/cursor_test.go
internal/httpapi/wordbook_routes_test.go
internal/adapters/mysql/testdata/
migrations/                                  # 기존 스키마 적용 경로 확인
~~~

SQL 및 외부 신원 검증은 배치 단위로 분리한다. 관리·공유 기능이 실제 UI/API에 추가될 때 별도 유스케이스를 고려한다. 요청 취소가 I/O로 전달되는지, 기존 커서 포맷·안정 정렬, 언어쌍과 계정 격리, 만료 세션 응답, 검색 및 DB 정렬을 검증한다. [Go 데이터베이스 트랜잭션](https://go.dev/doc/database/execute-transactions) · [Gin 테스트](https://gin-gonic.com/en/docs/testing/)

## 공용 TTS · Python/FastAPI

공용 `Worker`, 공급자 `Protocol`, `JobStore`를 유지한다. 앱 생성, FastAPI 수명 및 HTTP, 독립 worker 진입, 모델·스토리지 연결과 설정 검증을 구분한다. 운영 Qwen 초기 로딩과 모델 캐시는 생명주기·호스트를 먼저 확인한 뒤 함께 옮긴다.

~~~text
tts/
  app.py
  config.py
  api/jobs.py
  api/schemas.py
  jobs/submit.py
  jobs/worker.py
  jobs/ports.py
  jobs/state.py
  adapters/qwen_provider.py
  adapters/mysql_job_store.py
  adapters/audio_storage.py
  entrypoints/worker.py
  entrypoints/runpod_handler.py              # Runpod 배포에만 사용
tests/test_api_jobs.py
tests/test_worker_retries.py
tests/fixtures/audio/
migrations/                                  # 기존 적용 경로 확인
~~~

초기에는 HTTP 앱·설정, 워커·공급자·저장의 실제 경계만 관리한다. 런타임별 기동과 재시도 정책이 다른 경우 HTTP와 Runpod entry를 분리하고 공용 작업 계약을 호출한다. OpenAPI와 기존 job payload, 모델 준비/오류, 취소·유실 lease, 음성 형식·저장, 공유 소설 낭독 요청과 정상 종료를 비교한다. 테스트에서 공급자 대역을 쓰고 실제 모델·장치·위임 경로는 별도 격리 검증한다. [FastAPI 라우터](https://fastapi.tiangolo.com/tutorial/bigger-applications/) · [FastAPI 수명](https://fastapi.tiangolo.com/advanced/events/) · [Runpod 워커 SDK](https://github.com/runpod/runpod-python/blob/main/docs/serverless/worker.md)
