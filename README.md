# -GoGoGo-Xposed

面向 Android 调试的定位、传感器与网络模拟工具，基于 Kotlin、Jetpack Compose 和 MVVM 架构构建。

## 功能模块

| 模块 | 功能 |
| --- | --- |
| 路线模拟 | 创建、编辑并回放调试路线 |
| 位置模拟 | 在授权环境中模拟设备坐标 |
| 导航模拟 | 模拟导航方向、路线和状态变化 |
| 步频模拟 | 生成调试用步频与传感器数据 |
| 虚拟定位 | 提供可控制的虚拟坐标 |
| NFC 模拟 | 在受控调试场景中模拟 NFC 数据 |

## 运行模式

```mermaid
flowchart LR
    A[Compose 主界面] --> B[MVVM ViewModel]
    B --> C{运行模式}
    C --> D[开发者模式]
    C --> E[Root 模式]
    C --> X[Xposed 模式]
    C --> S[沙盒模式]
    D --> F[位置与传感器模拟]
    E --> F
    X --> F
    S --> F
```

## 技术栈

- Kotlin
- Jetpack Compose
- MVVM
- AndroidX / Gradle KTS
- Xposed、Root 和沙盒调试接口

## 使用要求

- Android 设备或模拟器
- 与设备场景相匹配的调试权限
- Android Studio 与当前项目所需 SDK

本项目仅用于合法、授权和可控的开发、测试与调试场景。

## 构建

```bash
./gradlew :app:assembleDebug
```

调试 APK 位于：

```text
app/build/outputs/apk/debug/
```

## 文档

- [English README](README_EN.md)
- [开发者文档](docs/README.md)
- [项目技术文档](docs/项目技术文档.md)

## 许可证

本项目沿用 GNU 通用公共许可证 v3.0（GPL-3.0）。
