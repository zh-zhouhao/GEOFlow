# GEOFlow AI 模型、工具、工作流与 RAG 代码梳理

> 本文按当前分支 `v3.1.0_zh` 的实际代码整理，路径均相对于仓库根目录。内容用于定位已经存在的实现、调用链、测试证据和当前边界。

## 1.1 模块功能总表

下表先按模块说明功能，再在后文展开调用链和实现细节。

| 模块 | 模块功能 | 主要代码位置 | 状态 |
|---|---|---|---|
| Laravel AI Agent | 封装后台问答、意图识别、任务创建、计划生成、正文生成、标题生成、质量审查和知识事实生成 | `app/Ai/Agents/` | 已实现 |
| 模型 API 运行时 | 选择模型和 Provider，执行普通、结构化和流式调用，记录用量，处理超时和 Provider 失败 | `app/Services/AiWorkspace/AiWorkspaceModelRuntime.php` | 已实现 |
| 模型与 Provider 管理 | 管理模型、Provider、API URL、模型类型、访问范围、切换优先级和加密 API Key | `app/Models/AiModel.php`、`app/Models/AiSourceProvider.php`、`app/Http/Controllers/Admin/AiModelController.php` | 已实现 |
| 内容生成 | 生成文章正文，支持流式输出、延迟流式会话、Token 限制和用量预留 | `app/Services/GeoFlow/ArticleContentGenerationService.php`、`app/Ai/Agents/MarkdownContentWriterAgent.php` | 已实现 |
| 质量审查与优化 | 审查文章质量，生成优化候选，执行验证、应用、回滚、取消和质量门禁 | `app/Services/GeoFlow/ArticleAiQualityInspectionService.php`、`app/Services/GeoFlow/ArticleAiOptimizationCoordinator.php` | 已实现 |
| 标题与知识事实 | 批量生成标题，或从知识证据生成结构化事实候选 | `app/Services/GeoFlow/TitleAiGenerationService.php`、`app/Services/GeoFlow/KnowledgeFacts/KnowledgeFactAiGenerator.php` | 已实现 |
| Agent 工具调用 | 让 Agent 接收 Laravel AI Tool 集合并在生成过程中使用 | `app/Ai/Agents/MarkdownContentWriterAgent.php` | 有入口，未发现具体 Tool 类 |
| AI Workspace 能力目录 | 定义可执行能力、版本、风险级别、审批策略、执行范围和结果契约 | `app/Ai/Workspace/AiCapabilityDefinition.php`、`AiCapabilityRegistry.php`、`CapabilityPackages/` | 已实现 |
| 工作流编排 | 把用户意图编译为计划，处理审批、依赖、输入绑定、步骤执行和外部操作 | `app/Ai/Workspace/AiPlanCompiler.php`、`app/Services/AiWorkspace/AiWorkflowEngine.php` | 已实现 |
| 状态与审计 | 保存运行、步骤、审批、Trace、产物、外部操作和租约，限制状态转移 | `app/Models/AiWorkspaceRun.php`、`app/Models/AiWorkspaceStep.php`、`app/Services/AiWorkspace/AiWorkspaceStateMachine.php` | 已实现 |
| 传统任务队列 | 管理 Task、TaskRun、启动、停止、入队和内容生成 Job | `app/Models/Task.php`、`app/Models/TaskRun.php`、`app/Services/GeoFlow/TaskLifecycleService.php`、`app/Jobs/ProcessGeoFlowTaskJob.php` | 已实现 |
| 超时与取消 | 控制模型、Job、Worker 和队列超时链，支持运行取消和部分结果收口 | `config/ai-workspace.php`、`app/Services/AiWorkspace/AiWorkspaceModelRuntime.php`、`AiWorkflowEngine.php` | 已实现 |
| 重试与异常恢复 | 处理模型切换、断路器、步骤重试、租约恢复、未知结果和定时 reconcile | `app/Support/GeoFlow/AiModelFailoverDecider.php`、`ArticleAiQualityProviderCircuitBreaker.php`、`Recover*.php` | 已实现 |
| 知识库索引与 Embedding | 对知识内容切片、生成向量、维护模型指纹、写入 pgvector 和切换 staging 版本 | `app/Services/GeoFlow/KnowledgeChunkSyncService.php`、知识库同步 Job、Embedding migration | 已实现 |
| RAG 检索与证据治理 | 混合检索关键词、标题、元数据和向量，构建证据上下文并治理版本冲突 | `app/Services/GeoFlow/KnowledgeRetrievalService.php`、质量检索策略、`AdminHelpKnowledgeRetriever.php` | 已实现 |
| Agent 评测 | 读取 golden dataset，执行离线或在线评测，计算质量、延迟、Token 和稳定性指标 | `app/Console/Commands/EvaluateArticleAiQualityCommand.php`、`app/Services/GeoFlow/AiQualityEvaluationDataset.php` | 已实现 |
| MCP Server / Client | 向外部 Agent 提供 MCP 业务能力，或连接外部 MCP 服务 | `.mcp.json`、`composer.lock` | 产品级集成未落地 |

## 1. 能力结论

| 能力 | 当前状态 | 主要入口 |
|---|---|---|
| 模型 API 接入 | 已实现 | `app/Ai/Agents`、`app/Services/AiWorkspace/AiWorkspaceModelRuntime.php`、`app/Services/GeoFlow` |
| Laravel AI Agent | 已实现 | `app/Ai/Agents` |
| 模型结构化输出 | 已实现 | `HasStructuredOutput` Agent 与对应 JSON Schema |
| 工具调用 | 有入口和受控业务能力执行器 | `MarkdownContentWriterAgent`、`AiCapabilityExecutor` |
| MCP Server / Client | 产品集成未落地 | `composer.lock`、`.mcp.json` 只有依赖或开发工具配置 |
| 工作流编排 | 已实现 | `AiPlanCompiler`、`AiWorkflowEngine`、`AiWorkspaceCoordinator` |
| 任务状态管理 | 已实现 | `AiWorkspaceRun`、`AiWorkspaceStep`、`AiWorkspaceStateMachine`、传统 `Task` / `TaskRun` |
| 超时与取消 | 已实现 | `AiWorkspaceModelRuntime`、`AiWorkflowEngine`、质量检查与优化工作流 |
| 重试与异常恢复 | 已实现 | failover、断路器、租约、reconcile/recovery 命令与 Job |
| RAG 应用 | 已实现 | `KnowledgeChunkSyncService`、`KnowledgeRetrievalService`、质量检索协调器 |
| Agent 评测 | 已实现 | `geoflow:evaluate-ai-quality`、golden dataset、质量指标与测试 |

## 2. 模型 API 接入

### 2.1 Laravel AI Agent 集合

统一 Agent 入口在 `app/Ai/Agents`。这些类使用 `Laravel\\Ai\\Contracts\\Agent` 与 `Promptable`，部分类实现 `Conversational`、`HasProviderOptions` 或 `HasStructuredOutput`。

- `AdminHelpAssistant.php` 负责后台帮助问答，支持对话上下文、Provider 选项和超时属性。
- `GeoHubAgent.php` 负责 GEOHub 对话。
- `IntentResolverAgent.php` 负责把用户输入解析成结构化意图。
- `GeoHubPlanDrafterAgent.php` 根据能力目录生成结构化工作流计划。
- `TaskCreationAssistant.php` 负责通过结构化输出收集和确认任务参数。
- `MarkdownContentWriterAgent.php` 负责文章正文、竞品和内容分析等文本生成，并实现流式输出和 `HasTools`。
- `TitleGeneratorAgent.php` 负责标题生成。
- `KnowledgeFactGeneratorAgent.php` 负责从知识证据生成结构化事实候选。
- `ArticleQualityReviewerAgent.php` 与 `ArticleQualityJsonReviewerAgent.php` 负责文章 AI 质量审查。
- `ArticleOptimizationRefinerAgent.php` 与 `ArticleOptimizationJsonRefinerAgent.php` 负责文章优化候选生成。
- `LegacyArticleQualityReviewerAgent.php` 保留旧质量审查协议。

模型 API 的依赖版本在 `composer.json` 的 `laravel/ai` `^0.10.3`。模型、Provider、API URL、API Key 和模型类型由 `app/Models/AiModel.php`、`app/Models/AiSourceProvider.php`、`app/Http/Controllers/Admin/AiModelController.php`、`app/Http/Controllers/Admin/AiSourceProviderController.php` 及对应 Form Request 管理。API Key 的加密和解密位于 `app/Support/GeoFlow/ApiKeyCrypto.php`。

### 2.2 AI Workspace 模型运行时

`app/Services/AiWorkspace/AiWorkspaceModelRuntime.php` 是后台 AI 工作台的统一模型运行时，负责模型候选选择、普通文本调用、结构化意图和计划调用、流式调用、并发槽位、使用量记录、Provider 成功率和失败状态。

主要方法包括 `answer`、`stream`、`draftTask`、`resolveIntent`、`draftPlan`、`streamAnswer`、`probePlainText` 和 `probeStreaming`。实际调用通过 Agent 的 `prompt` 或 `stream` 完成，并把 Provider、模型 ID 和剩余请求时间传入调用层。

超时和重试配置在 `config/ai-workspace.php`。当前有总超时 `model_total_timeout_seconds`、单次尝试超时 `model_attempt_timeout_seconds`，运行时通过 `remainingAttemptTimeout` 和 `boundedBackoff` 控制调用预算。可恢复的 Provider 异常会进入候选模型切换和断路器记录。

### 2.3 内容生成、质量审查和事实生成

- `app/Services/GeoFlow/ArticleContentGenerationService.php` 调用 `MarkdownContentWriterAgent`，同时提供普通生成、流式生成、延迟流式会话、Token 限制和每日用量预留。
- `app/Services/GeoFlow/LaravelArticleAiQualityReviewer.php` 调用质量审查 Agent，支持 JSON 解析、Provider 选项、请求截止时间、Provider attempt 记录和异常分类。
- `app/Services/GeoFlow/KnowledgeFacts/KnowledgeFactAiGenerator.php` 调用 `KnowledgeFactGeneratorAgent`，在生成前后校验模型配置和执行身份。
- `app/Services/GeoFlow/TitleAiGenerationService.php` 调用 `TitleGeneratorAgent`，支持模型选择、超时、用量预留、失败分类和可切换 Provider。
- `app/Services/GeoFlow/WorkerExecutionService.php` 为传统内容任务解析知识上下文，选择模型并执行正文生成。
- `app/Services/GeoFlow/WorkerAiModelInvocationGateway.php` 为队列 Worker 封装模型调用、执行凭证和配置摘要校验。
- `app/Services/GeoFlow/DirectAdminAiModelInvocation.php` 负责后台直接调用的使用量 attempt 记录和终态收口。

## 3. 工具调用与业务能力执行

### 3.1 Laravel AI 的工具入口

`app/Ai/Agents/MarkdownContentWriterAgent.php` 是当前唯一显式实现 `Laravel\\Ai\\Contracts\\HasTools` 的 Agent。它通过构造函数接收 `iterable $tools`，`tools()` 原样返回注入工具集合。

仓库内没有发现 `app/Ai/Tools`、`app/Tools` 或实现 Laravel AI Tool 接口的具体工具类。当前代码证明了 Agent 工具协议的接入点，具体工具实例由调用方注入，工具集合本身没有在本仓库中形成独立实现目录。

### 3.2 AI Workspace 的受控能力执行器

AI Workspace 的业务动作采用能力注册和执行器模式。它与模型原生 Tool Calling 的入口不同，重点是把模型生成的计划约束到已注册能力和审批规则中。

- `app/Ai/Workspace/AiCapabilityDefinition.php` 定义能力元数据、风险等级、审批策略、执行范围和结果契约。
- `app/Ai/Workspace/AiCapabilityRegistry.php` 注册能力并提供版本摘要。
- `app/Ai/Workspace/CapabilityPackages/` 按领域提供内容、任务、知识、分发、系统、分析、可见性和 AI 能力包。
- `app/Ai/Workspace/AiPlanCompiler.php` 把意图和参数编译成带依赖、输入绑定、目标摘要、幂等键和审批要求的计划。
- `app/Services/AiWorkspace/AiCapabilityExecutor.php` 执行注册能力，处理内部动作、URL 导入预览、任务状态、分发预览、托管站点预检和外部操作记录。
- `app/Services/AiWorkspace/AiWorkspaceDispatchGuard.php` 负责外部派发授权边界。

当前需要特别注意 `AiWorkspaceDispatchGuard::capabilityAllows` 仍然直接返回 `false`。因此 `distribution.publish` 的 AI Workspace 外部派发路径当前会被拒绝，不能把它描述为已经打通的模型工具发布链路。

## 4. MCP Server / Client 现状

当前仓库没有产品级 MCP Server 或 MCP Client 业务实现。

- `composer.lock` 中存在 `laravel/mcp` `v0.7.0`，它是 Laravel AI 生态依赖链的一部分。`composer.json` 没有直接声明业务侧 MCP 包。
- `.mcp.json` 只配置了 `laravel-boost`，命令是 `php artisan boost:mcp`。这是开发辅助工具的 MCP Server 配置，不是 GEOFlow 对外的业务 MCP Server。
- `app`、`config`、`routes` 和 `tests` 中未发现 `Laravel\\Mcp`、MCP Server、MCP Client、Transport、Tool Server 注册或 MCP 路由实现。
- `docs/superpowers/plans/2026-08-22-geoflow-ai-workspace-agent-runtime-plan.md` 提到 MCP Server 是规划项，不能作为已完成代码证据。

因此，当前可以确认的是 MCP 依赖已随 Laravel AI 生态安装，开发工具 MCP 已配置，GEOFlow 的产品级 MCP Server / Client 集成尚未落地。

## 5. 工作流编排

### 5.1 AI Workspace 主链路

```text
AiWorkspaceController / AiWorkspaceApiController
        -> AiWorkspaceCoordinator
        -> IntentResolverAgent / GeoHubPlanDrafterAgent
        -> AiPlanCompiler
        -> AiWorkflowEngine::prepare
        -> approval / queue
        -> ProcessAiWorkspaceRunJob
        -> AiWorkflowEngine::process
        -> AiCapabilityExecutor
        -> AiWorkspaceStateMachine + TraceRecorder + Realtime
```

核心文件如下。

- `app/Services/AiWorkspace/AiWorkspaceCoordinator.php` 负责创建运行记录、意图解析、普通问答、计划解析、回答流、租约续期和解析恢复。
- `app/Services/AiWorkspace/AiWorkflowEngine.php` 负责计划写入、审批、计划编辑、取消、步骤重试、步骤领取、输入绑定、能力执行、外部操作协调、终态收口和执行租约恢复。
- `app/Services/AiWorkspace/AiWorkspaceStateMachine.php` 集中定义状态转移，防止运行状态被任意修改。
- `app/Services/AiWorkspace/AiWorkspaceTraceRecorder.php` 记录步骤和运行事件。
- `app/Services/AiWorkspace/AiWorkspaceRealtimeService.php` 负责运行状态和回答片段的实时广播。
- `app/Services/AiWorkspace/AiWorkspaceTurnCoordinator.php`、`AiWorkspaceReadOnlyAgentCoordinator.php` 和 `AiWorkspaceAnswerPresenter.php` 负责轮次、只读 Agent 协作和回答呈现。

### 5.2 路由与异步入口

- `routes/web.php` 的 `admin/ai-workspace` 路由提供会话、消息、归档、改名和知识媒体读取。
- `app/Http/Controllers/Admin/AiWorkspaceApiController.php` 负责工作台会话和消息请求。
- `app/Jobs/ResolveAiWorkspaceRunJob.php` 处理意图解析和计划生成。
- `app/Jobs/ProcessAiWorkspaceRunJob.php` 处理计划步骤执行。
- `app/Console/Commands/RecoverAiWorkspaceRunsCommand.php` 调用 Coordinator 和 Engine 恢复过期解析及执行租约。
- `config/horizon.php` 为默认、知识、AI 质量和 AI 内容优化队列提供 Supervisor 配置。

## 6. 任务状态、超时和取消

### 6.1 AI Workspace 状态

`app/Models/AiWorkspaceRun.php` 持久化运行状态、计划版本、风险等级、失败信息、解析租约、执行租约、部分回答和取消时间。终态包括 `completed`、`partially_completed`、`failed`、`cancelled`、`outcome_unknown` 和 `rejected`。

`app/Models/AiWorkspaceStep.php` 持久化步骤状态、依赖、幂等键、尝试次数、最大尝试次数、领取租约、错误信息和时间戳。`AiWorkspaceTraceEvent`、`AiWorkspaceArtifact`、`AiWorkspaceApproval` 和 `AiWorkspaceExternalOperation` 分别承载事件、产物、审批和外部操作结果。

`AiWorkspaceStateMachine` 的状态链覆盖 `received`、`clarifying`、`planning`、`validating_plan`、`awaiting_approval`、`queued`、`running`、`cancel_requested`、`outcome_unknown` 与终态。`AiWorkflowEngine::cancel` 会区分尚未开始的立即取消和运行中的取消请求，已完成步骤可以收口为 `partially_completed`。

### 6.2 传统内容任务状态

传统任务链使用 `app/Models/Task.php`、`app/Models/TaskRun.php`、`app/Services/GeoFlow/TaskLifecycleService.php`、`app/Services/GeoFlow/JobQueueService.php` 和 `app/Jobs/ProcessGeoFlowTaskJob.php`。`routes/api.php` 提供任务创建、启动、停止、入队和子 Job 查询。

文章 AI 质量和优化各自有独立状态模型。

- `ArticleAiQualityCheck` 记录排队、运行、完成、失败、过期、取消、重试和检索来源快照。
- `ArticleAiOptimizationRun` 记录规划、重写、验证、评估、候选就绪、应用、回滚、失败、过期和取消。
- `UrlImportJob` 记录 URL 导入的执行租约、尝试次数、失败码和是否可重试。

### 6.3 超时链和取消入口

- AI Workspace 模型调用由 `AiWorkspaceModelRuntime` 以总截止时间和单次尝试时间控制。
- `ProcessAiWorkspaceRunJob` 的 Job 超时为 900 秒，`ResolveAiWorkspaceRunJob` 的 Job 超时为 120 秒。
- `ProcessArticleAiQualityJob`、`ProcessArticleAiOptimizationJob`、`ProcessGeoFlowTaskJob`、知识库同步 Job 和 URL 导入 Job 都声明了各自的 Job 超时。
- `WorkArticleAiQualityQueueCommand` 与 `WorkArticleAiOptimizationQueueCommand` 校验业务超时、Job 超时、Worker 超时和 `retry_after` 的顺序。
- `routes/web.php` 和 `routes/api.php` 提供文章质量重检、优化取消、回滚和工作流重试入口。
- `routes/web.php` 的知识库事实生成路由提供运行详情、取消和 resolve。

## 7. 重试、异常分类和恢复

### 7.1 Provider 失败与模型切换

- `app/Support/GeoFlow/AiModelFailoverDecider.php` 根据 `FailoverableException`、连接异常、认证错误和永久失败类型决定是否切换候选模型。
- `app/Services/GeoFlow/WorkerExecutionService.php` 支持固定模型和按 `failover_priority` 排序的智能切换模式，并保存每次模型尝试。
- `app/Services/GeoFlow/TitleAiGenerationService.php` 和 `ArticleAiQualityInspectionService.php` 使用同一类失败分类和可重试判断。
- `app/Services/GeoFlow/ArticleAiQualityProviderCircuitBreaker.php` 通过缓存锁、连续失败数、采样失败率和开放时间保护质量审查 Provider。
- `app/Services/Outbound` 的异常类、`ArticleAiQualityRuntimeException` 和 `AiWorkspaceErrorSanitizer` 负责安全错误码和敏感信息清理。

### 7.2 工作流和队列恢复

- `AiWorkflowEngine::retryStep` 只允许可重试失败的步骤重新入队。
- `AiWorkflowEngine::recoverExpiredExecutions` 处理过期执行租约、外部操作和未知结果。
- `AiWorkflowEngine::markJobFailure` 把 Worker 异常收口为失败、取消或 `outcome_unknown`，同时记录未完成步骤。
- `AiWorkspaceCoordinator::recoverExpiredResolutions` 恢复解析租约过期的运行。
- `geoflow:recover-ai-workspace`、`geoflow:reconcile-ai-quality`、`geoflow:reconcile-ai-optimization`、`geoflow:recover-knowledge-fact-generations`、`geoflow:recover-title-generations` 和 `geoflow:recover-url-imports` 提供运维恢复入口。
- `ReconcileAiModelUsageAttemptsCommand` 收口没有终态的 Provider 使用记录。
- `ArticleAiQualityInspectionService` 提供 `markFailed`、`markRetryPending`、`recoverStuckCheck`、超时采样 fallback 和完成工作流恢复。

## 8. RAG 应用

### 8.1 知识库索引与 Embedding

`app/Services/GeoFlow/KnowledgeChunkSyncService.php` 是知识库索引主服务，负责内容切片、结构化或语义切片、staging 同步、批量 embedding、Embedding profile 指纹、结果校验、pgvector 写入和旧版本回退。

Embedding 调用有两条实际路径。

- Gemini 等 Laravel AI Provider 通过 `Embeddings::for(...)->timeout(45)->generate(...)`。
- OpenAI 兼容服务商通过带 `connectTimeout` 和 `timeout` 的 `/embeddings` HTTP 请求。

相关配套代码如下。

- `app/Services/GeoFlow/KnowledgeChunkSyncCoordinator.php` 管理同步令牌、Embedding 模型快照和批次调度。
- `app/Services/GeoFlow/KnowledgeEmbeddingModelFingerprint.php` 生成模型、Provider、维度、配置版本和 profile digest。
- `app/Jobs/PrepareKnowledgeChunkSyncJob.php`、`EmbedKnowledgeChunkBatchJob.php`、`FinalizeKnowledgeChunkSyncJob.php` 组成异步同步链。
- `app/Models/KnowledgeBase.php`、`KnowledgeChunk.php` 保存知识库、切片、同步状态和服务中的来源哈希。
- `database/migrations/2026_04_18_120001_geoflow_knowledge_chunks_embedding_vector.php` 和相关知识库迁移建立 Embedding 与 pgvector 字段。

### 8.2 检索、混合打分和证据治理

`app/Services/GeoFlow/KnowledgeRetrievalService.php` 提供单知识库和多知识库检索。它会组合关键词、标题、元数据、本地向量和 PostgreSQL pgvector 分数，做候选截断、版本冲突治理、来源排序和证据上下文构建。PostgreSQL + pgvector 不可用时会使用本地向量和词法匹配路径。

AI 质量检索链位于 `app/Services/GeoFlow/ArticleAiQualityRetrievalCoordinator.php`、`app/Services/GeoFlow/ArticleAiQualityEvidenceBuilder.php`、`app/Services/GeoFlow/KnowledgeBroadEvidenceStrategy.php` 和 `app/Services/GeoFlow/AtomicFirstEvidenceStrategy.php`。文章质量检查会冻结检索来源、记录 evidence ledger，并在来源变更时把检查标记为 stale。

后台帮助 RAG 位于 `app/Services/AiWorkspace/AdminHelpKnowledgeRetriever.php`。它支持已就绪索引、local index、Markdown fallback、缓存、权限范围、证据上限、相关后台路由和检索模式回传。

## 9. Agent 评测开发

### 9.1 离线和在线评测入口

`app/Console/Commands/EvaluateArticleAiQualityCommand.php` 提供命令 `geoflow:evaluate-ai-quality`，支持数据集路径、实时模型调用、管理员、指定模型、文章范围、知识库范围、对比运行和重复运行。

`app/Services/GeoFlow/AiQualityEvaluationDataset.php` 读取并校验 golden JSON，要求案例属于 `calibration`、`regression` 或 `blind` 分集，并校验 atomic fact 评测字段。

评测输出同时包含 JSON 和 Markdown。指标包括安全内容误阻率、重大风险召回率、问题宏 F1、Cohen's kappa、延迟和 Token p95、相对 baseline 的 Token 比率、重复决策稳定性、数据集规模和质量门禁。

### 9.2 数据集和测试证据

- `tests/Fixtures/ai-quality/golden-v1.json` 是当前 golden dataset。
- `tests/Fixtures/ai-quality/generate_atomic_benchmarks.php` 生成 atomic fact 基准案例。
- `tests/Feature/EvaluateArticleAiQualityCommandTest.php` 覆盖离线、实时、模型隔离、配额、断路器、访问撤销和结果发布保护。
- `tests/Feature/ArticleAiQualityInspectionServiceTest.php` 覆盖质量检查执行、异常、超时和恢复。
- `tests/Unit/ArticleQualityReviewerAgentTest.php` 覆盖质量审查 Agent 的结构化输出。
- `tests/Unit/AiWorkspace/AdminHelpEvaluationDatasetTest.php` 覆盖后台帮助评测数据集。
- `tests/Feature/AiWorkspaceRuntimeProtocolV2Test.php`、`AiWorkspaceWorkflowTest.php` 和 `AiWorkspaceTaskCreationTest.php` 使用 Agent fake 与 `preventStrayPrompts` 验证 Agent 调用和工作流协议。

## 10. 推荐阅读顺序

1. 先读 `app/Ai/Agents`，了解 Agent、结构化输出、会话和流式调用。
2. 再读 `app/Services/AiWorkspace/AiWorkspaceModelRuntime.php`，了解模型选择、超时、Provider 失败和使用量记录。
3. 沿 `AiWorkspaceCoordinator`、`AiPlanCompiler`、`AiWorkflowEngine` 和 `AiCapabilityExecutor` 追工作流编排。
4. 读 `AiWorkspaceStateMachine`、`AiWorkspaceRun`、`AiWorkspaceStep` 和 `RecoverAiWorkspaceRunsCommand`，掌握状态、租约、取消和恢复。
5. 读 `KnowledgeChunkSyncService`、`KnowledgeRetrievalService` 和 `AdminHelpKnowledgeRetriever`，掌握 RAG 索引、Embedding、混合检索和 fallback。
6. 最后读 `EvaluateArticleAiQualityCommand`、golden dataset 和对应 Feature/Unit 测试，掌握评测开发方式。

## 11. 当前边界

- MCP Server / Client 产品集成没有代码证据，当前只能定位到依赖和开发工具配置。
- Laravel AI Tool Calling 只有 Agent 侧注入入口，仓库内没有具体 Tool 类实现。
- AI Workspace 的能力执行器已经覆盖多个受控业务动作，但 `AiWorkspaceDispatchGuard::capabilityAllows` 当前返回 `false`，外部分发发布能力仍处于拒绝状态。
- 真实 Provider 调用依赖后台模型配置、API URL、API Key 和执行身份。测试主要使用 Agent fake 或 `Http::fake`，不能据此推断生产 Provider 当前可用。
