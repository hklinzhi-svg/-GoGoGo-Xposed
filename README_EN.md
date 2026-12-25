# -GoGoGo-Xposed

An Android location, sensor, and network simulation toolkit built with Kotlin, Jetpack Compose, and MVVM.

## Modules

| Module | Capability |
| --- | --- |
| Route Simulation | Create, edit, and replay debugging routes |
| Location Simulation | Simulate device coordinates in authorized environments |
| Navigation Simulation | Emulate navigation direction, routes, and state changes |
| Cadence Simulation | Generate cadence and sensor data for debugging |
| Virtual Location | Provide controlled virtual coordinates |
| NFC Simulation | Simulate NFC data in controlled debugging scenarios |

## Run Modes

```mermaid
flowchart LR
    A[Compose UI] --> B[MVVM ViewModels]
    B --> C{Run Mode}
    C --> D[Developer]
    C --> E[Root]
    C --> X[Xposed]
    C --> S[Sandbox]
    D --> F[Location and Sensor Simulation]
    E --> F
    X --> F
    S --> F
```

## Technology

- Kotlin
- Jetpack Compose
- MVVM
- AndroidX / Gradle KTS
- Xposed, Root, and Sandbox interfaces

## Requirements

- Android device or emulator
- Permissions appropriate to the testing scenario
- Android Studio and the SDK required by the project

Use this project only in lawful, authorized, and controlled development, testing, and debugging environments.

## Build

```bash
./gradlew :app:assembleDebug
```

The debug APK is generated under:

```text
app/build/outputs/apk/debug/
```

## Documentation

- [Chinese README](README.md)
- [Developer Documentation](docs/README.md)
- [Technical Documentation](docs/项目技术文档.md)

## License

This project is licensed under the GNU General Public License v3.0 (GPL-3.0).
