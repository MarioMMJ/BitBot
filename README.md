# BitBot

BitBot is a native Android application designed to build, manage, and execute local automation bots through a no-code, node-based logic engine. It enables users to automate repetitive tasks and interact with other applications using pixel-color evaluation and screen gesture injection.

## Core Features

*   **No-Code Logic Engine:** Construct bot logic using a node-based architecture.
*   **Pixel-Condition Evaluation:** Read screen buffer states in real-time to execute conditional branching (`If Pixel(X,Y) == Color(HEX)`).
*   **Gesture Injection:** Emulate human-like touch events, including single taps, multi-taps, and swipe sequences.
*   **Fully Local Execution:** Zero server-side dependency. All logic, rendering, and state management run directly on the device hardware.

## Tech Stack

*   **Language:** Kotlin
*   **UI Framework:** Jetpack Compose (Material Design 3)
*   **Concurrency:** Kotlin Coroutines & StateFlow
*   **Local Storage:** Room Database, Kotlinx.serialization
*   **System APIs:**
    *   `AccessibilityService` (Gesture dispatching)
    *   `MediaProjection` & `ImageReader` (Screen buffer extraction)

## Architecture

The execution core implements the **Command Pattern**. Each user-defined action is instantiated as a `BotNode` containing its own `execute()` logic. The system utilizes a recursive or loop-based tree traversal mechanism to evaluate conditions and trigger system APIs.

### Main Modules

1.  **app:** Contains the UI layer (Compose screens) and ViewModels.
2.  **core-execution:** The logic engine, state machine, and node interfaces.
3.  **core-capture:** Abstractions for the `MediaProjection` pipeline and pixel extraction.
4.  **core-injection:** Handlers for `AccessibilityService` gesture dispatching.

## Prerequisites

*   Android Studio Ladybug (or newer)
*   Minimum SDK: 26 (Android 8.0 Oreo)
*   Target SDK: 34 (Android 14)

## Installation & Setup

1. Clone the repository:
   ```bash
   git clone [https://github.com/yourusername/MacroForge.git](https://github.com/yourusername/MacroForge.git)
