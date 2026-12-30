# Sarie3

Before implementing anything, read docs/designs/sarie3.md and docs/brd/sarie3_brd.md and follow them.

![Sarie3 logo](docs/assets/sarie3_logo.png)

## Coding Rules

These rules apply to all code in this project.

### Shared code (KMP)
- Put logic, data and ViewModels in commonMain.
- No Android or Java libraries in commonMain (e.g. Retrofit, Gson,
  Hilt, java.time).
- Every library in commonMain must support Android, iosArm64 and
  iosSimulatorArm64.
- Platform-specific code: first a ready library, then an interface
  with DI, then expect/actual only for small cases.
- Every expect must have an actual in androidMain and iosMain.

### Dependency Injection (required everywhere)
- Use Koin. If another KMP DI library already exists, keep it; never
  mix two DI libraries.
- Pass all dependencies through the constructor; depend on interfaces,
  not implementations.
- Never create a Repository, HttpClient or Database inside a ViewModel
  or a screen.
- No hand-written singleton objects for accessing dependencies.
- One Koin module per feature in commonMain, plus shared modules for
  network, database and Dispatchers.
- A platformModule for Android and for iOS with what differs between
  them (Context, database path, etc.).
- One shared initKoin function, called once from Application on
  Android and from the app entry point on iOS.
- Use single for network, database and stateful Repositories, factory
  for Use Cases, viewModel for ViewModels.
- Inject Dispatchers.
- Add a test that verifies all Koin modules are complete.

### Architecture
- Clean Architecture with data, domain and presentation layers inside
  each feature.
- domain must not depend on data or presentation.
- Code shared between features goes in core; no feature depends
  directly on another feature.
- Add a Use Case only when there is real logic or logic shared between
  screens.

### State management
- MVVM with Unidirectional Data Flow.
- One ViewModel per screen, with one state exposed as StateFlow that
  covers loading, success, empty and error.

### Libraries (for new code only; never replace existing ones without my approval)
- Ktor with the OkHttp engine on Android and Darwin on iOS.
- kotlinx.serialization for JSON, kotlinx-datetime for dates.
- Room or SQLDelight for local storage, depending on what exists.

### UI
- Shared UI uses Compose Multiplatform with Material 3; Theme lives in
  commonMain.
- If an iOS UI is written in SwiftUI, keep it; do not convert it
  without my approval.
- Always use MaterialTheme in Compose; no hard-coded colors or font
  sizes inside screens.
- Shared strings, images and fonts go in composeResources.
- Support light and dark mode, Arabic and English, and RTL.
- Respect safe area and swipe-back on iOS, and the back button on
  Android.
- When changing the design, do not change business logic.

### Testing
- Shared tests in commonTest for Use Cases, Repositories and
  ViewModels, using Fakes.
- Check that Android and iOS build after every phase. If iOS cannot be
  built on this machine (Windows), say so clearly and never assume it
  passed.
