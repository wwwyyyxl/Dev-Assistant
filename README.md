# Dev-Assistant

Dev-Assistant is a small set of Codex skills for disciplined software work. It helps an AI coding agent explore first, plan only when needed, make scoped changes, verify the result, review risk, and deliver a useful handoff.

Dev-Assistant 是一组面向 AI 编程代理的工程纪律 Skill。它不追求长篇流程，而是让代理少猜测、少过度设计、改动可追溯、结果可验证。

## Skills

| Skill | Use it for | 中文定位 |
| --- | --- | --- |
| `dev-assistant` | General full-stack coding, review, refactoring, debugging, tests, docs, and delivery. | 通用全栈版，默认入口。 |
| `android-dev-assistant` | Android-native work with Kotlin, Jetpack Compose, Gradle, AndroidX, and legacy Java/XML projects. | Android 专版，现代优先，兼容遗留项目。 |
| `harmonyos-dev-assistant` | HarmonyOS work with ArkTS, ArkUI, Stage model, Hvigor, DevEco Studio projects, and official-doc-grounded guidance. | 鸿蒙专版，严格 ArkTS / ArkUI，不套 JS/TS/Web 写法。 |

## What Makes It Different

- Evidence labels: separate verified facts, inferences, and assumptions.
- Change budget: define what should change before touching code.
- Two-failure freeze: stop guessing after repeated failed fixes and return to root cause.
- Verification matrix: choose checks by artifact type, not by ritual.
- Open-source hygiene: keep skill packages lean and put public documentation in the repo README.

中文要点：

- 标证据等级：事实、推断、假设分开写。
- 变更预算：先定义影响面，再动代码。
- 两次失败冻结：重复失败后停止试错，回到根因。
- 按产物验证：Bug、UI、API、文档、构建用不同验证方式。
- 开源卫生：Skill 包保持精简，说明文档放仓库 README。

## Install

Copy the needed skill folders into your Codex skills directory:

```powershell
Copy-Item -Recurse .\skills\dev-assistant "$env:USERPROFILE\.codex\skills\dev-assistant"
Copy-Item -Recurse .\skills\android-dev-assistant "$env:USERPROFILE\.codex\skills\android-dev-assistant"
Copy-Item -Recurse .\skills\harmonyos-dev-assistant "$env:USERPROFILE\.codex\skills\harmonyos-dev-assistant"
```

If `CODEX_HOME` is set, copy them into `$CODEX_HOME\skills` instead.

## Example Prompts

```text
Use $dev-assistant to fix this failing test with the smallest safe change.
Use $android-dev-assistant to add this Compose screen and verify lifecycle behavior.
Use $harmonyos-dev-assistant to implement this ArkUI page using ArkTS strict rules.
```

## Repository Shape

```text
skills/
  dev-assistant/
    SKILL.md
    agents/openai.yaml
  android-dev-assistant/
    SKILL.md
    agents/openai.yaml
  harmonyos-dev-assistant/
    SKILL.md
    agents/openai.yaml
README.md
LICENSE
```

## Design Principle

Good agent instructions should reduce decisions at the point of implementation. These skills bias toward small, reversible changes with explicit evidence and verification.

好的 Agent 指令应该减少实现阶段的临场决策。这组三个 Skill 默认偏向小步、可回滚、有依据、有验证的工程交付。
