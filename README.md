# Clean Architecture & MVVM Android App (`June22`)

[![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-blue.svg?logo=kotlin)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-brightgreen.svg?logo=android)](https://developer.android.com/jetpack/compose)
[![Dagger Hilt](https://img.shields.io/badge/Dependency%20Injection-Hilt-orange.svg)](https://dagger.dev/hilt/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A modern, production-grade Android application demonstrating industry-standard **Clean Architecture**, **MVVM (Model-View-ViewModel)** design pattern, and **Unidirectional Data Flow (UDF)** using **Jetpack Compose** and **Dagger Hilt**.

---

## 🏛️ Architecture & Design Principles

This project strictly follows **Clean Architecture** principles to ensure high testability, separation of concerns, and maintainability. The codebase is decoupled into three primary layers:

```
[ UI (Jetpack Compose) ] 
       │ 
       ▼ (Intents / StateFlow)
[ Presentation Layer (ViewModel) ]
       │
       ▼ (Invokes)
[ Domain Layer (UseCases & Domain Models) ]
       │
       ▼ (Implements Repository Interface)
[ Data Layer (Repositories & Retrofit API) ]
```

### Layer Breakdown:
1. **Presentation Layer (`presentationLayer`):** Contains ViewModels, UI States (`FeedUiState`), and User Intents (`FeedIntent`). Observes reactive data streams using lifecycle-aware StateFlows (`collectAsStateWithLifecycle`).
2. **Domain Layer (`domainLayer`):** Pure Kotlin module containing business logic (`FeedUseCase`), domain models (`FeedResponseModel`), and repository contracts (`FeedRepository`). Free from Android SDK dependencies.
3. **Data Layer (`dataLayer`):** Implements repository contracts (`FeedRepositoryImpl`), handles network data fetching via Retrofit (`ApiEndPoint`), and maps DTOs to domain models with robust exception handling (`IOException`, `HttpException`).
4. **Dependency Injection (`di`):** Configured with **Dagger Hilt** (`NetworkModule`, `DispatchersModule`, `DataModule`) providing singleton instances and scoped dependencies.

---

## 📂 Project Directory Structure

```text
com.api.june22/
│
├── dataLayer/                 # Data Sources & Repository Implementations
│   ├── FeedRepositoryImpl.kt  # Concrete implementation of FeedRepository
│   └── remote/
│       └── ApiEndPoint.kt     # Retrofit API Service Interface
│
├── domainLayer/               # Business Logic & Core Rules
│   ├── model/
│   │   └── FeedResponseModel.kt
│   ├── repository/
│   │   └── FeedRepository.kt  # Abstract repository contract
│   └── useCase/
│       └── FeedUseCase.kt     # Encapsulated business logic & data filtering
│
├── presentationLayer/         # UI State Management & ViewModels
│   ├── FeedIntent.kt          # User actions / intents
│   ├── FeedUiState.kt         # UI state data holder
│   └── FeedViewModel.kt       # ViewModel handling business actions & state emission
│
├── di/                        # Hilt Dependency Injection Modules
│   ├── DispatchersModule.kt   # Coroutine Dispatchers (IO, Main, Default)
│   ├── DataModule.kt          # Repository bindings
│   └── network/
│       ├── NetworkModule.kt   # Retrofit, OkHttpClient, Gson configuration
│   
├── ui/                        # Design System & Jetpack Compose Theme
│   └── theme/
│       ├── Color.kt
│       ├── Theme.kt           # Material 3 Theme setup
│       └── Type.kt            # Typography definitions
│
├── utils/                     # Shared Helpers & Result Wrapper
│   └── Results.kt             # Sealed class (Success, Loading, Error)
│
├── June22App.kt               # Application Class (@HiltAndroidApp)
└── MainActivity.kt            # Entry Point Activity (@AndroidEntryPoint)
```

---

## 🛠️ Tech Stack & Libraries

| Category | Library / Technology | Version |
|---|---|---|
| **Language** | Kotlin | `2.2.10` |
| **UI Framework** | Jetpack Compose (Material 3) | Compose BOM `2026.02.01` |
| **Dependency Injection** | Dagger Hilt | `2.59.2` |
| **Asynchronous & Concurrency** | Kotlin Coroutines & Flows | Core Kotlin Coroutines |
| **Networking** | Retrofit & OkHttp | Retrofit `3.0.0`, OkHttp `5.4.0` |
| **JSON Serialization** | Gson | `2.14.0` |
| **Image Loading** | Coil 3 (`coil-compose`) | `3.4.0` |
| **Lifecycle & Architecture** | Lifecycle Runtime KTX, ViewModel | `2.11.0` |

---

## 🚀 Key Features & Implementation Highlights

- **Unidirectional Data Flow (UDF):** View emits intents to the ViewModel (`FeedIntent`), which processes data via UseCases and emits immutable UI states (`FeedUiState`) observed reactively.
- **Robust Error Handling:** A generic sealed class wrapper (`Results<T>`) safely propagates `Success`, `Loading`, and `Error` states while capturing `IOException` and `HttpException`.
- **Modularized Dependency Injection:** Clean separation of network bindings, dispatcher providers, and repository bindings using Hilt modules.
- **Asynchronous Image Loading:** Seamless and efficient thumbnail rendering using Coil 3 (`AsyncImage`).

---

## 📋 Prerequisites & Setup

1. **Android Studio:** Hedgehog or newer (supporting AGP 9.x and Kotlin 2.x).
2. **JDK:** Java 11 or higher.
3. **Clone & Build:**
   ```bash
   git clone https://github.com/your-username/June22.git
   ```
4. Open the project in Android Studio, let Gradle sync complete, and run the app on an emulator or physical device.

---

## 📄 License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.
