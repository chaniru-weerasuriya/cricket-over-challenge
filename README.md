# Cricket Over Challenge

An individual academic Flutter application that simulates a single over of cricket batting. The project demonstrates interactive UI development, basic game logic, state management, asset integration, and introductory widget testing.

## Project Overview

The application, displayed as **Pitch Challenge**, lets the user play six deliveries and accumulate runs. Each tap of the **Bat** button generates a random score from 0, 1, 2, 3, 4, or 6 runs. The UI updates the total score and remaining deliveries immediately. After the sixth delivery, the button changes to **Restart**, allowing the user to begin a new over.

This project was developed independently as part of academic work to strengthen practical mobile application development skills.

## Features

- Six-ball batting challenge with randomized run generation
- Live total score and remaining-ball counters
- Automatic transition to restart mode after the final delivery
- Cricket-themed interface using Flutter Material Design 3
- Local cricket bat and ball image assets with an image-loading fallback
- Basic widget test covering the initial application interface

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Flutter | Application UI and widget framework |
| Dart | Application logic and state management |
| Material Design 3 | Interface components and styling |
| Dart Math | Random run generation |
| Flutter Test | Widget-level testing |

## Application Logic

1. The game begins with zero runs and six balls remaining.
2. The user taps **Bat** to play a delivery.
3. A random value is selected from the supported run values and added to the total.
4. The number of remaining balls decreases by one.
5. When no balls remain, the button changes to **Restart**.
6. Restarting resets the score and ball counter to their initial values.

The application uses a `StatefulWidget` and `setState()` to manage and refresh the interface as game state changes.

## Project Structure

```text
cricket-over-challenge/
├── assets/
│   ├── bat.jpeg
│   └── ball.jpeg
├── lib/
│   └── main.dart
├── test/
│   └── widget_test.dart
├── analysis_options.yaml
├── pubspec.yaml
├── pubspec.lock
└── README.md
```

Platform-specific directories are also included for Flutter build targets.

## Getting Started

### Prerequisites

- Flutter SDK with a compatible Dart SDK (>= 3.3.0 and < 4.0.0)
- Git
- A configured Flutter development target, such as an Android emulator, physical device, or Chrome browser

### Installation

Clone the repository:

```bash
git clone https://github.com/chaniru-weerasuriya/cricket-over-challenge.git
cd cricket-over-challenge
```

Install dependencies:

```bash
flutter pub get
```

Check the development environment and available devices:

```bash
flutter doctor
flutter devices
```

Run the application:

```bash
flutter run
```

For a web run with Chrome configured:

```bash
flutter run -d chrome
```

## Testing and Code Quality

Run the existing widget test:

```bash
flutter test
```

Check the application with static analysis:

```bash
flutter analyze
```

The included widget test checks that the initial screen displays the application title, Runs and Balls labels, Bat button, initial score of zero, and six remaining balls.

## Implementation Status

| Area | Status |
| --- | --- |
| Core batting and scoring logic | Implemented |
| Interactive interface and restart behavior | Implemented |
| Local image asset integration | Implemented |
| Application execution | Successfully run by the developer |
| Initial-screen widget test | Implemented; latest test result not recorded |
| Static analysis and individual platform builds | Not independently verified |

## Learning Outcomes

- Building interactive Flutter interfaces with Material widgets
- Managing application state using `StatefulWidget` and `setState()`
- Implementing randomized game logic and conditional UI updates
- Integrating local assets and handling image-loading errors
- Writing a basic Flutter widget test
- Organizing a Flutter project and managing dependencies

## Limitations and Future Improvements

The current implementation is intentionally small in scope. It does not include player accounts, score persistence, multiplayer functionality, or a full cricket match simulation.

Possible enhancements include:

- End-of-over score summary and scoring history
- Deterministic tests for scoring, final-delivery behavior, and restart logic
- Separation of game logic from presentation as the application grows
- Improved accessibility and responsive layout testing
- Automated Flutter analysis and test checks through GitHub Actions


*Individual academic project developed for practical learning in Flutter and Dart.*
