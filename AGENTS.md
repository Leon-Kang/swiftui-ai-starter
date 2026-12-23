# iOS SwiftUI AI-First Project Rules

新项目的开发规范，AI 和开发者共用。目标是一个可复用、可扩展、能由 AI 持续维护的 SwiftUI 工程。细则在 `docs/`，动到对应部分时再读。

## 目录职责

在 starter 仓库里，这些目录位于 `templates/` 下。

- `App/`: App 入口、依赖注入、路由、环境装配
- `Features/`: 按业务能力拆分的模块
- `Shared/DesignSystem/`: 通用 UI、样式 token、modifier、交互反馈（`docs/design-system-rules.md`）
- `Shared/Core/`: 模型、错误、服务、持久化、日志
- `Shared/AI/`: AI provider 抽象、prompt、schema、cache、fallback（`docs/ai-first-rules.md`）
- `Shared/Platform/`: 权限、相机、分享、剪贴板、平台桥接
- `Localization/`: 文案与本地化出口
- `Tests/`: 单测、集成测试、AI 测试

依赖方向是 `App -> Features / Shared`、`Features -> Shared`。Feature 之间不直接引用彼此的实现，`Shared/` 不依赖具体 Feature 类型。详见 `docs/project-architecture.md`。

## 操作安全

- 现有未提交改动属于用户，不修改无关文件。
- 未经明确授权，不 commit、push、merge、发布、部署或修改生产基础设施。
- 数据库、持久化数据和不可逆迁移，先准备备份、回滚方案和迁移测试。
- 不为了通过检查而关闭测试、lint、分支保护或安全规则。
- secret 不得进入 prompt、日志、fixture、截图、telemetry 或版本库。

## 单文件单主类型

- 每个 Swift 文件只放一个主类型（`class`、`struct`、`enum`、`actor`、`protocol` 之一），可以附带它的 `extension` 和 `#if DEBUG` 预览。
- 页面过大时拆成多个文件，每个文件仍只放一个主类型。

## 复用优先

新增 UI 或功能前，先查下面的共享组件登记区和 `docs/component-registry.md`。已有能力能覆盖大部分需求时，扩展它；职责边界明显不同时，才新建共享组件。只属于某个页面的私有逻辑留在该 Feature 内。

以下内容只在共享层实现一次：

- 通用按钮、卡片、输入框、空状态、列表项、sheet 容器、筛选器
- 权限流程、导出流程、缓存逻辑、格式化逻辑、AI 请求封装
- loading、error、empty、success 等状态展示

新建共享组件时，同时完成：

1. 在 `Shared/DesignSystem/Components/` 或对应共享层落文件，明确输入、输出和使用边界
2. 补 Preview 或示例代码
3. 补至少一条测试或快照策略说明
4. 更新本文件的共享组件登记区和 `docs/component-registry.md`

## AI 调用

- 所有 AI 调用都经过 `Shared/AI/` 的 capability 层。页面和 ViewModel 不拼接 prompt，也不直接访问 provider SDK。
- 结构化输出必须定义 schema、decoder 和 fallback。
- 每次调用都要声明 timeout、retry、cancellation、telemetry、cache policy、调用来源和 user-safe metadata。
- prompt、schema、fixture 要可测试、可审计。敏感信息默认不进入 prompt。
- 能在本地完成的任务优先本地完成。

## SwiftUI 与并发

- 驱动 UI 的 ViewModel 默认标注 `@MainActor`，除非有明确理由放到后台 actor。
- 跨并发边界传递的共享模型、AI 上下文和值类型优先实现 `Sendable`。
- 页面里的异步任务必须可取消。
- 不在 `body` 中创建重量对象、发起网络请求或执行副作用。
- Feature 的状态通过明确的方法入口更新，不在多个 View 中直接改共享状态。
- 使用 Observation 时，谁创建谁持有，谁注入谁声明，不混用隐式全局状态。

## 本地化

- 用户可见文案统一从 `Localization/` 或 `Localizable.xcstrings` 获取，不在页面或共享组件里硬编码。调试日志、测试断言和注释不算用户可见文案。
- 共享组件接受语义化的文案输入，不内嵌业务文案。

## 文件命名

- View: `FeatureNameView.swift`
- ViewModel: `FeatureNameViewModel.swift`
- Service: `FeatureNameService.swift`
- Reusable Component: `DSComponentName.swift` 或项目前缀组件名
- AI capability: `TaskNameCapability.swift`
- Prompt builder: `TaskNamePromptBuilder.swift`
- Schema: `TaskNameSchema.swift`

## 检查与 CI

```bash
bash scripts/check-project-conventions.sh .
bash scripts/check-component-registry.sh .
swift test
swift test --package-path Examples/StarterExample
swiftlint lint --strict
```

- 改完后运行以上检查；CI 也会运行它们，失败就要修复。没有执行的项要明确说明。
- 修改 public starter API 时，同步更新并测试 `Examples/StarterExample`。
- 示例测试按目录名识别依赖，仓库目录必须叫 `swiftui-ai-starter`，否则会报 `unknown package`。
- 新增规则时同步补脚本或 CI，不只写文档。
- 并发级别、最低 iOS 版本、Swift 版本、Debug/Release 差异要在工程配置或文档中可见（`docs/engineering-baseline.md`）。

## 共享组件登记区

新增共享组件后按此格式登记，检查脚本会核对：

| Name | Type | Layer | Purpose | Inputs | Outputs | Used By | Extend Instead Of Rebuild | Last Updated |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DSPrimaryButton | View | Shared/DesignSystem | 主操作按钮，统一 loading、disabled、icon、size | `title`, `icon`, `isLoading`, `isEnabled`, `size` | `action` | Login, Onboarding, Settings | 需要主按钮时先扩展它，不要新建第二套 Primary Button | 2026-03-27 |
| DSEmptyStateView | View | Shared/DesignSystem | 统一空状态展示 | `icon`, `title`, `message`, `actionTitle` | `action` | Favorites, Search, Projects | 页面空状态先扩展它 | 2026-03-27 |
| AICapability | AI Protocol | Shared/AI | 统一 AI 任务能力接口，要求所有具体能力走相同抽象 | `Input`, `AIRequestContext` | `Output` | Shared AI Layer | 定义新 AI 任务时优先实现它，不要跳过 capability 层 | 2026-03-27 |
| AISummarizationCapability | AI Capability | Shared/AI | 统一摘要型 AI 任务入口 | `AIRequestContext`, `PromptInput` | `StructuredSummary` | Search, Notes, Insights | 有摘要诉求先扩展能力，不要绕过 AI 层 | 2026-03-27 |

## Skills

初始化项目时运行一次 `scripts/init-project-skills.sh`。它默认只检查推荐的 Codex skills，加 `--install` 才安装缺失的 required curated skills。清单见 `docs/recommended-skills.md`。
