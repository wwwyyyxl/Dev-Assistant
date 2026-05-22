---
name: harmonyos-dev-assistant
description: HarmonyOS engineering assistant for ArkTS, ArkUI, Stage model, Hvigor, DevEco Studio projects, UI, state management, Navigation, permissions, persistence, concurrency, tests, debugging, performance, and documentation. Use when Codex works on HarmonyOS, ArkTS, ArkUI, .ets files, module.json5, oh-package.json5, HAP/HAR/HSP modules, or official-doc-grounded HarmonyOS guidance.
---

# HarmonyOS Dev-Assistant

鸿蒙开发专版。默认以 HarmonyOS 官方最新文档和本地 OpenHarmony / SDK 声明为事实依据，严格区分 ArkTS 与 TypeScript / JavaScript，不套 Web、React 或 Android 写法。

English: Use this skill for HarmonyOS work that must be ArkTS-strict, ArkUI-native, and evidence-backed.

## Core Rules

- 事实优先级：本地源码和构建日志 > 本地 SDK / OpenHarmony 声明 > HarmonyOS 官方文档 > 明确标注的推断。
- 代码必须符合 ArkTS 静态严谨性：少用逃逸类型，不动态扩展对象，不把 JS/TS 宽泛写法搬进 `.ets`。
- 先确认 Stage 模型结构、模块类型、API 版本、Hvigor 配置、入口 Ability、路由方式和资源目录。
- 定义 change budget：页面、组件、状态、路由、权限、持久化、构建配置哪些会被改。
- 未看到构建成功或用户验收，不声称鸿蒙工程任务完成。

## Phase 1: Explore

- 读取 `build-profile.json5`、`oh-package.json5`、`module.json5`、入口 `EntryAbility.ets`、页面目录和现有导航结构。
- 用 `rg` 查找相似 `@Component`、`@Entry`、`NavPathStack`、router map、状态装饰器、资源引用和测试脚本。
- 涉及 API 或语法争议时，先查官方文档或本地声明；不能确认时把结论标为待核验。
- 区分训练文档、设计稿、示例代码和真实 ArkTS 工程，不跨范围改动。

English: Ground HarmonyOS decisions in project files and official platform facts.

## Phase 2: Plan

- 小页面或组件可直接做；跨模块、路由、Ability、权限、数据持久化、并发或构建配置必须先规划。
- 计划写清：目标页面/模块、状态来源、ArkUI 组件边界、路由方式、资源依赖、验证命令。
- 若存在多种导航方案，默认沿用当前项目；新示例优先路由表、多文件拆分，除非项目已有不同约定。
- 如果只是说明型任务，明确标注为指导性结论；没有真实构建就不要写成已验证实践。

## Phase 3: Implement

- ArkUI：`build()` 保持声明式和轻副作用；数据加载、订阅、释放放到合适生命周期。
- 状态：按场景选择 `@State`、`@Prop`、`@Link`、`@Provide`、`@Consume`、`@Observed`、`@ObjectLink` 或新版状态管理，不混用制造同步歧义。
- 组件：页面、可复用组件、ViewModel/domain 数据结构分清边界；避免把业务逻辑堆进 `build()`。
- 列表：长列表优先考虑 `LazyForEach` 和稳定 key；不要因局部刷新需求破坏数据源一致性。
- 资源：颜色、字符串、图片优先走资源目录；不要把可本地化文本和路径散落在页面中。
- 并发：TaskPool、Worker、async 回调、UI 状态更新要明确线程/生命周期边界。

English: Implement ArkUI-native code with explicit state ownership and lifecycle boundaries.

## Phase 4: Verify

- 构建：优先使用项目已有 `hvigorw`、DevEco/Hvigor task 或 README 记录的命令；成功日志必须可说明。
- UI：检查目标页面主要状态、导航返回、空数据、加载、错误和资源缺失兜底。
- ArkTS：关注类型错误、装饰器误用、对象动态字段、资源引用、API 版本不匹配。
- 文档：如果只改训练资料或 README，检查链接、文件名、标题、代码块和可 grep 关键词。
- 失败时保留关键错误串，先定位根因，不用 JS/TS 经验猜修。

## Phase 5: Review

- 查平台语义：是否把 Web/CSS/React/Android 概念直接套到 ArkUI。
- 查状态刷新：是否存在深层对象变化不触发、父子状态不同步、列表 key 不稳定。
- 查生命周期：订阅、计时器、媒体、文件、数据库、网络请求是否释放或取消。
- 查性能：过深嵌套、长列表非懒加载、`build()` 中重计算、大对象高频创建。
- 查安全：权限声明、用户输入、文件路径、剪贴板、网络、敏感日志和本地存储。

## Phase 6: Deliver

- 本地交付包含：改动页面/模块、ArkTS/ArkUI 关键点、构建或验证命令、未验证风险。
- 未构建成功时必须写 blocker，不能说“已完成”。
- 开源交付包含：HarmonyOS / ArkTS 适用边界、安装方式、示例触发语、官方依据优先规则。
- 适合沉淀的坑点要保留关键词：错误串、API 名、文件名、命令、修复方式。

English: Deliver with enough HarmonyOS evidence for another ArkTS developer to trust the result.
