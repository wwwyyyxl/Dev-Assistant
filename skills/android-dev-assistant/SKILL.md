---
name: android-dev-assistant
description: Android-native engineering assistant for Kotlin, Jetpack Compose, Gradle, AndroidX, legacy Java/XML projects, tests, debugging, performance, security, and release preparation. Use when Codex works on Android apps, modules, build files, UI, lifecycle, permissions, storage, networking, Compose state, or migration tasks.
---

# Android Dev-Assistant

Android 原生开发专版。默认现代优先：Kotlin、Jetpack Compose、Gradle、AndroidX；遇到 Java/XML 老项目时，先跟随现有架构，不强行迁移。

English: Use this skill for Android work that must respect app lifecycle, state, build variants, permissions, and device behavior.

## Core Rules

- 先确认项目形态：Compose、View/XML、混合架构、单模块、多模块、KMP、是否已有 DI / navigation / database 方案。
- 优先沿用现有栈；不得为了新需求顺手引入 Compose、Hilt、Room、Retrofit、Coroutines 或架构层。
- 标证据等级：从源码、Gradle task、日志、Android docs 得到的是 `verified`；从模式推断的是 `inferred`。
- 定义 change budget：UI、domain、data、build、manifest、test 哪些层会被改；超出就重规划。
- 两次修复失败后停止试错，读取 Logcat、stack trace、Gradle output 或最小复现。

## Phase 1: Explore

- 读取 `settings.gradle*`、根 `build.gradle*`、模块 `build.gradle*`、`AndroidManifest.xml`、入口 Activity、navigation 和测试目录。
- 用现有脚本确认可运行命令：`test`、`connectedAndroidTest`、`lint`、`assembleDebug` 或项目自定义 task。
- 查找相似屏幕、ViewModel、Repository、UseCase、Composable、XML layout、adapter 和 permission flow。
- 如果涉及 crash，先读完整堆栈、线程、设备/API 版本、最近变更和复现路径。

English: Map the Android surface before changing code.

## Phase 2: Plan

- 小 UI 或文案改动可直接做；跨 Activity、navigation、data layer、build variants、权限或持久化时必须先规划。
- 计划写清：用户行为、状态来源、生命周期边界、错误路径、验证设备或测试命令。
- 如果有 Compose 与 XML 两条路，默认保持当前屏幕体系；迁移只能作为显式需求。
- 如果新增依赖，说明为什么标准库或现有依赖不够。

## Phase 3: Implement

- Compose：状态上提到稳定所有者；避免在 `@Composable` 中直接启动不受控副作用；使用 `remember`、`rememberSaveable`、`LaunchedEffect`、`DisposableEffect` 时写清 key 语义。
- ViewModel：不要持有 Activity/View 引用；协程使用合适 scope；UI state 使用不可变模型暴露。
- Lifecycle：注册监听、BroadcastReceiver、callback、sensor、location、media 资源后必须在对应生命周期释放。
- Navigation：参数类型明确；深链、返回栈和进程重建场景不能只靠内存临时变量。
- Permissions：运行时权限、拒绝、永久拒绝、降级体验要和当前 UX 一致。
- Storage / network：主线程不做阻塞 IO；外部输入和文件路径必须校验；错误信息不泄露 token、URL secret 或用户隐私。

English: Implement the smallest Android-native change that survives lifecycle and process boundaries.

## Phase 4: Verify

- 逻辑：运行相关 JVM test，例如项目已有 `testDebugUnitTest` 或模块 test task。
- UI：Compose 使用现有 UI test；无测试时至少启动目标屏幕，检查旋转、返回、重进页面和空/错/加载状态。
- 构建：涉及 Gradle、Manifest、资源或依赖时跑对应 `assemble` 或项目构建 task。
- 权限/设备能力：验证授权、拒绝、不可用设备或模拟器降级路径。
- Crash：用同一复现步骤确认堆栈消失，不只确认编译通过。

## Phase 5: Review

- 查 Compose 重组风险：不稳定参数、高频对象创建、无 key 列表、错误的 effect key。
- 查生命周期泄漏：未注销监听、协程未取消、Context 泄漏、Dialog/Toast/Activity 引用逃逸。
- 查资源和兼容：字符串硬编码、暗色模式、横竖屏、不同 API 版本、无障碍文本。
- 查安全：明文密钥、日志泄露、WebView 配置、导出组件、intent 注入、文件共享权限。

## Phase 6: Deliver

- 本地交付包含：改了哪些 Android 层、跑了哪些 Gradle/test/lint 命令、设备或模拟器验证情况。
- 若未跑真机或 UI 测试，明确写出未覆盖的设备行为。
- 开源交付包含：最低 Android/Gradle/JDK 假设、安装方式、示例任务、常见限制。

English: Deliver enough Android context for another developer to reproduce the result.
