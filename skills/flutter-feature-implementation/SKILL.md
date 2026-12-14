---
name: flutter-feature-implementation
description: Implement or modify Flutter features in compi_mobile using the project's existing data, domain, Cubit, UI, dependency-injection, and testing conventions. Use for screens, backend endpoints, repositories, DTO/entity mapping, state handling, and routing. Do not use for infrastructure-only changes unrelated to Flutter feature code.
---

# Flutter Feature Implementation

Implement features by extending the closest existing project pattern. Use the catalog as the reference for feature layout, Cubit, and dependency injection.

## Core rules

- Inspect the existing project structure and analogous implementations before creating files.
- Reuse or extend existing API clients, DTOs, data sources, repositories, entities, use cases, Cubits, widgets, and routes when they already represent the required responsibility.
- Do not introduce a second architectural pattern for the same responsibility.
- Add only the layers and components required by the task.
- Keep unrelated refactoring out of the change.
- Write code comments only in exceptional cases, when a non-obvious constraint or workaround cannot be made clear through names and structure. Do not narrate the code, repeat its behavior, or add routine documentation comments.

## Project structure

The application uses three main layers:

```text
lib/data/<domain>/
lib/domain/<domain>/
lib/features/<feature>/
```

Typical data structure:

```text
lib/data/videos/
  api/videos_api_client.dart
  datasource/videos_data_source.dart
  datasource/videos_remote_data_source.dart
  dto/videos_dto.dart
  repository_impl/videos_repository_impl.dart
```

Typical domain structure:

```text
lib/domain/videos/
  entities/videos_entity.dart
  repository/videos_repository.dart
  use_cases/get_videos_use_case.dart
```

Use this feature structure:

```text
lib/features/
  <feature>/
    bloc/
      <feature>_cubit.dart
      <feature>_state.dart
    view/
      <feature>_view.dart
  <feature>.dart
```

Keep the public entry point at `lib/features/<feature>.dart`, beside the feature directory. Export the public view there and use that entry point from outside the feature. Keep additional screens and UI components in `view/`. The Cubit and its immutable state live in separate files under `bloc/`.

## Choosing a domain

Use both the business context and existing ownership in the codebase. An endpoint path is a useful signal, but it is not the only source of truth.

For example, `MyFeedApiClient` owns `/my_feed`, `/feed`, `/feed/pinned_posts`, and `/posts/{id}` because those operations currently belong to the same application data flow.

Before creating a domain or client:

1. Search for the endpoint, related DTOs, entities, and use cases.
2. Identify the existing client or repository that owns similar operations.
3. Extend it when the new operation has the same responsibility.
4. Create a new domain only when no existing domain is a reasonable owner.

Do not place code in `common` merely because it could be reused. Use `data/common` or `domain/common` when a model or operation is already shared by multiple domains or is intentionally cross-cutting. Be aware that some currently shared models still live under `my_feed`; follow the closest existing usage unless the task explicitly includes moving ownership.

# Data layer

The data layer owns transport models, serialization, remote or local access, and conversion to domain entities.

## API clients

- Use Retrofit for HTTP APIs.
- Keep clients under `lib/data/<domain>/api`.
- Add an endpoint to the existing domain client when it fits that client's responsibility.
- Follow neighboring endpoints for headers, authorization, query parameters, path parameters, request bodies, and response handling.
- Do not create a new API client only to isolate one endpoint.

Current client shape:

```dart
@RestApi(baseUrl: '')
abstract class VideosApiClient {
  factory VideosApiClient(Dio dio, {String? baseUrl}) = _VideosApiClient;

  @GET('/videos')
  Future<VideosResponseDto> getVideos(@Query('page') int page);
}
```

## DTOs

- Keep DTOs in `lib/data/<domain>/dto`.
- Use the `Dto` suffix for transport models.
- Name operation-specific requests after the operation, for example `GetVideosRequestDto`, `UpdateProfileRequestDto`, or `PostDetailsRequestDto`.
- Group closely related request, response, and nested DTOs in the same operation or domain file when that matches neighboring code.

Use `json_serializable` according to direction:

```dart
@JsonSerializable(createToJson: false)
class VideosResponseDto {
  const VideosResponseDto({required this.blocks});

  final List<UiBlockDto> blocks;

  factory VideosResponseDto.fromJson(Map<String, dynamic> json) =>
      _$VideosResponseDtoFromJson(json);

  VideosResponseEntity toEntity() => VideosResponseEntity(
        blocks: blocks.map((block) => block.toEntity()).toList(),
      );
}
```

Use `createFactory: false` for request DTOs that only need `toJson()`. A request used only to carry query or path values may be a plain Dart class without generated serialization.

Response DTOs normally expose `toEntity()`. A response wrapper may omit it when the repository intentionally unwraps a collection and maps each nested DTO with its own `toEntity()`.

Do not expose DTOs, raw API responses, Retrofit types, or data sources to the feature layer.

## Request mapping

The current project convention is:

```text
RequestEntity -> RequestEntity.toDto() -> RequestDto
```

Define `toDto()` directly on the request entity. Do not introduce an extension, mapper class, or mapper file for the same conversion unless the surrounding domain already uses a different established approach.

Name every method parameter whose type ends in `RequestDto` or `RequestEntity` `body`. Apply this consistently in abstractions, implementations, use cases, overrides, and test fakes. Do not name such parameters `request`, even when their values are ultimately sent as query or path parameters.

This convention means request entities import their data-layer DTOs. It is an accepted project-specific trade-off, even though it creates a `domain -> data` dependency and is not strict dependency-rule Clean Architecture. Do not "fix" this boundary as part of an unrelated feature.

## Data sources

Use the project's exact `DataSource` spelling and file naming:

```text
<domain>_data_source.dart
<domain>_remote_data_source.dart
```

The base abstraction contains data-layer types. The remote implementation has the source in its name and does not use an `Impl` suffix:

```dart
abstract class VideosDataSource {
  Future<VideosResponseDto> getVideos(GetVideosRequestDto body);
}

@injectable
class VideosRemoteDataSource implements VideosDataSource {
  VideosRemoteDataSource(Dio dio) : _apiClient = VideosApiClient(dio);

  final VideosApiClient _apiClient;

  @override
  Future<VideosResponseDto> getVideos(GetVideosRequestDto body) async {
    return await _apiClient.getVideos(body.page);
  }
}
```

Inject the shared `Dio` via the constructor. The class that performs the remote requests constructs its Retrofit client from this instance.

The project does not currently establish a local-data-source convention. If a feature needs local storage, inspect the relevant storage services first and introduce the smallest structure consistent with the remote naming style. Do not create speculative local abstractions.

## Repository implementations

- Keep implementations in `lib/data/<domain>/repository_impl`.
- Implement the repository abstraction declared in `domain`.
- Inject the concrete remote data source, following neighboring repositories.
- Convert request entities with `toDto()`.
- Convert response DTOs to domain entities.
- Choose between data sources when more than one source exists.
- Return domain types only.

Current registration and implementation shape:

```dart
@Injectable(as: VideosRepository)
class VideosRepositoryImpl implements VideosRepository {
  VideosRepositoryImpl(this._remoteDataSource);

  final VideosRemoteDataSource _remoteDataSource;

  @override
  Future<VideosResponseEntity> getVideos(GetVideosRequestEntity body) async {
    final response = await _remoteDataSource.getVideos(body.toDto());
    return response.toEntity();
  }
}
```

# Domain layer

The domain layer defines entities, repository contracts, and use cases consumed by features.

## Entities

- Put entities in `lib/domain/<domain>/entities`.
- Every entity class uses the `Entity` suffix, including request and response entities.
- Do not annotate entity classes with `@JsonSerializable`.
- Keep HTTP clients, raw responses, and DTO fields out of response entities.
- Domain enums may use `@JsonEnum` or `@JsonValue` when the closest existing domain already shares the enum with serialization. Do not add serialization annotations to an entity class.

## Repository abstractions

- Put abstractions in `lib/domain/<domain>/repository`.
- Use the existing `abstract class <Domain>Repository` style.
- Signatures accept and return domain entities or domain types only.
- Never expose DTOs from repository contracts.

## Use cases

- Put use cases in `lib/domain/<domain>/use_cases`.
- Annotate them with `@injectable`.
- Inject the repository abstraction.
- Expose the operation through `call()`.
- Keep HTTP, Retrofit, DTO, serialization, and data-source logic out of use cases.
- Add domain or business decisions here when they do not belong to a single screen's presentation behavior.

# Feature layer

Features consume domain entities and use cases. They must not import `lib/data`.

## Cubit and state

- Use `Cubit` from `flutter_bloc` for feature state management. Create screen-scoped Cubits with `BlocProvider` and render their state with `BlocBuilder`.
- Pass domain operations into the Cubit. A screen can supply runtime arguments or a callback when it creates the Cubit.
- Use one immutable state class representing the complete screen state.
- Represent loading, error, empty, pagination, and completion states with explicit fields.
- Update state through `copyWith()`.
- Preserve already loaded data during refresh, pagination, and recoverable errors unless the product behavior requires clearing it.
- Create new collection instances instead of mutating state collections.
- Use a sentinel in `copyWith()` only when a nullable field must distinguish "not supplied" from "explicitly cleared".
- Keep Cubit methods action-oriented and readable; avoid extracting trivial one-use helpers.

## UI

- Keep widgets focused on rendering and user interaction.
- Keep network access and DTO mapping out of widgets.
- Keep side effects out of `build()`; use lifecycle methods, listeners, or callbacks.
- Support relevant loading, error, empty, refresh, and pagination states.
- Reuse the existing theme, design-system widgets, spacing, and navigation approach.
- Consider long content, keyboard overlap, scrolling, and small screens.
- Put meaningful reusable or independently readable widgets in their own snake_case files. Do not extract trivial layout fragments merely to reduce file length.
- Widget-returning helper methods such as `_build`, `_buildHeader`, `buildWidget`, or `buildAdaptiveLayout` are a prohibited UI anti-pattern. Keep layout inline in `build()` or the framework's builder callbacks. When extraction is justified, create a separate `StatelessWidget` or `StatefulWidget` with its own `build()` override; do not extract layout into a method or function.
- Follow the existing navigation setup and preserve back navigation and arguments.

# Dependency injection and generated code

Use Injectable with GetIt for application dependencies. The composition root calls `configureDependencies()` from `lib/di/di.dart` and passes resolved dependencies into the app by constructor.

- Register the shared `Dio` as a lazy singleton in the Injectable module in `lib/di/network_module.dart`. Configure its base URL, timeouts, and shared interceptors there. Keep `main.dart` focused on configuring the container and starting the app.
- Use constructor injection for repositories and data sources. Register repository implementations against their domain interfaces with `@Injectable(as: SomeRepository)` or `@LazySingleton(as: SomeRepository)` according to their lifetime.
- Register use cases with `@injectable`. Register a Cubit as a factory when Injectable can supply its dependencies. Keep callback-based Cubits scoped to the screen that supplies the callback.
- In widget tests that exercise the real wiring, pass an isolated `GetIt.asNewInstance()` to `configureDependencies()` and reset it after the test.

After changing Retrofit declarations, `json_serializable` models, or Injectable registrations, regenerate code:

```bash
dart run build_runner build
```

Do not edit generated `.g.dart` or `di.config.dart` files manually.

# Completion checks

Before finishing:

1. Format changed Dart files with `dart format`.
2. Run code generation when required.
3. Run `flutter analyze`.
4. Add or update tests for changed behavior.
5. Run the relevant focused tests, then the broader suite when proportionate to the change.
6. Confirm that `features` do not import DTOs or data sources and repository contracts do not expose DTOs.
7. Review the diff for unrelated refactoring or generated-file noise.

Typical flow:

```text
Feature UI -> Cubit -> UseCase -> Repository abstraction
                                -> RepositoryImpl
                                -> DataSource
                                -> Retrofit ApiClient

Backend JSON -> ResponseDto -> toEntity() -> Domain Entity -> Feature
Feature -> RequestEntity -> toDto() -> RequestDto -> DataSource -> ApiClient
```
