# AI 评测平台功能完善建议（fx.md）

> 分析对象：EvalAgent / AI Evaluation Platform（含 RSI 自进化模块）
> 分析日期：2026-12-12
> 分析方式：全量代码静态扫描 + 后端测试实测 + 前端构建产物核对 + 文档与实现一致性检查
> 优先级定义：**P0 = 影响正确性 / 安全性 / 可上线性，必须做；P1 = 显著提升质量与效率；P2 = 体验与扩展优化**
> 说明：本版基于当前代码重写，替代旧版结论；所有"已实现"均有代码证据，不再沿用过期判断。

---

## 一、项目现状全景

### 1.1 技术架构

| 层次 | 技术选型 | 现状说明 |
|------|---------|---------|
| 前端 | React 18.3 + TypeScript 5.5 + Ant Design 5.20 + Vite 5.4 + @ant-design/charts | 15 个页面、18 个组件，路由级懒加载与 ErrorBoundary 已落地 |
| 后端 | FastAPI 0.104+ + SQLAlchemy 2 + Pydantic 2 + SQLite / PostgreSQL 双驱动 | 11 个 API 模块、81 个 REST 端点，分层为 api / core / models / schemas |
| AI 服务 | 原生 LLM-as-a-Judge（OpenAI 兼容）+ 确定性指标 + RAG 合成数据 + 人工盲测 + RSI 自进化 | 不依赖 Ragas / DeepEval 等第三方指标库 |
| 部署 | Vercel / Netlify 配置 + Uvicorn | 无 Dockerfile、无 CI 流水线、无 Alembic 迁移 |
| 可观测性 | 请求 ID、结构化日志、访问日志、`/api/health`、`/api/ready` | 已具备基础能力，无指标暴露与告警 |

### 1.2 规模与质量基线（实测）

| 维度 | 当前值 | 说明 |
|------|--------|------|
| 后端接口 | 81 个端点 / 11 个模块 | RSI 17 个、数据集 10 个、RAG 任务 9 个、盲测 8 个、评测 8 个 |
| 前端规模 | 15 个页面 / 18 个组件 / 约 14.3k 行 TS/TSX | 最大单文件 `ExperimentWorkbenchPage.tsx` 1804 行 |
| 后端规模 | 核心代码约 12.1k 行（api + core + models，不含 venv / 测试 / seed） | 最大单文件 `evaluation_engine.py` 1541 行 |
| 数据库 | 21 张表（SQLite，约 364 KB 示例库） | WAL 模式，已补常用索引 |
| 自动化测试 | 11 个测试文件、101 个用例（pytest 收集）；**实测 98 通过 / 3 失败** | 失败集中在盲测与接口评测用例，根因是 httpx 异步客户端版本兼容（`AsyncHttpxClientWrapper` 无 `_mounts`），非业务断言问题 |
| 前端构建 | `npm run build` 可执行，产物约 1.7 MB | 已按路由拆分 chunk，最大业务 chunk 约 80 KB |
| 认证授权 | **完全缺失**（无用户表、JWT、RBAC、登录页） | 审计日志 operator 恒为 `anonymous` |
| 数据库迁移 | **无 Alembic**，靠 `create_all` + `ensure_runtime_schema()` 手写补列 | `core/database.py:30` |
| CI / 容器 | 均无 | 无 `.github/workflows`、无 Dockerfile / compose |
| 文档一致性 | README 称"101 个用例全部通过"、标注 Apache-2.0 许可 | 实测 3 个失败；根目录**无 LICENSE 文件** |

### 1.3 功能模块清单

| # | 模块 | 已有能力 | 完成度 |
|---|------|---------|--------|
| 1 | 数据管理 | 数据集/数据行 CRUD、CSV/JSON 导入导出、去重、字段 Schema 校验、多轮对话结构 | 完成 |
| 2 | RAG 数据集构建 | PDF/DOCX/TXT/MD 解析、启发式清洗、结构感知分块、LLM 出题、双向校验、失败重试、15 分钟超时回收 | 完成 |
| 3 | 指标管理 | 17 个内置指标（14 个 LLM 判定 + 3 个工具链规则）+ HitRate@K、MRR 2 个确定性检索指标 + 3 类自定义 Prompt 指标（numeric / discrete / aspect_critic） | 完成 |
| 4 | 场景管理 | 3 个预置模板（RAG / Agent / 多轮）、指标权重 / 阈值 / Prompt 覆盖 | 完成，但**权重未参与评分** |
| 5 | 被测接口 | HTTP JSON / SSE 两种传输、Body 模板插值、响应字段映射、鉴权头、连通测试 | 完成 |
| 6 | 评测执行 | 离线/在线双模式、场景快照冻结、单行 Debug、SSE 进度、取消、日志 | 完成 |
| 7 | 报告分析 | 汇总统计、指标雷达图、逐行明细、Judge 理由、人工复核、基线对比（新增失败/已修复/持续失败） | 完成 |
| 8 | 人工盲测 | LLM vs LLM、Endpoint vs Endpoint、LLM vs Endpoint、乱序匿名、投票、胜率统计 | 完成 |
| 9 | RSI 自进化 | 失败归因、白名单提案、漂移校验、影子回归、holdout 隔离、阈值无关验收、审批/驳回、版本快照、一键回滚、hard-case 派生、沙盒预览 | 完成 |
| 10 | 运维能力 | 审计日志、重任务限流、请求 ID 日志、`/api/ready`、上传校验、指标缓存、Token 计量、主备模型降级 | 部分（审计仅覆盖 2 类实体） |
| 11 | 认证与权限 | 无 | **缺失** |

### 1.4 总体评价

| 能力维度 | 成熟度 | 判断 |
|---------|--------|------|
| 评测内核与指标体系 | 高 | 原生 Judge + 确定性指标 + 理由可追溯，是真正的护城河 |
| 场景快照与历史可复现 | 高 | 任务创建时冻结指标、阈值、Prompt，历史对比不失真 |
| RSI 自进化治理 | 高 | 白名单、漂移校验、holdout 隔离、阈值无关验收、版本回滚完整 |
| 前后端业务闭环 | 中高 | 主流程完整，工程细节偏"能跑" |
| 工程质量 | 中 | 有 101 个用例与统一错误契约，但测试基线不稳、无 CI、无前端测试 |
| 生产就绪度 | 低 | 认证、迁移、密钥加密、任务可靠性四项硬缺口 |

**一句话结论**：项目已从"演示级"进入"可内测级"，评测内核与 RSI 设计是作品级；距离"可交付的生产系统"还差 **认证、迁移、密钥安全、任务可靠性、前端工程化** 五件事。

---

## 二、前端完善建议

| # | 问题 | 当前现状（证据） | 建议方案 | 收益 | 优先级 | 工作量 |
|---|------|-----------------|---------|------|--------|--------|
| F1 | 巨型页面组件难以维护 | `ExperimentWorkbenchPage.tsx` 1804 行、`EvaluationPage.tsx` 1145 行、`ReportDetailPage.tsx` 1076 行、`LandingPage.tsx` 884 行；状态机、表单、请求、视图全塞一个文件 | 按"页面容器 + 业务 Hook + 展示组件"拆分，单文件 ≤ 400 行；先把工作台 5 步拆成独立 Step 组件 | 可读性、可测试性、并行开发 | **P1** | 3~4 天 |
| F2 | 前端零测试、零 Lint | `package.json` 仅有 dev/build/preview；`src` 下无 `*.test.*`；无 ESLint / Prettier 配置 | 引入 Vitest + Testing Library（核心 5 页冒烟）+ ESLint + Prettier，补 `npm run lint/test` | 回归有护栏，重构敢动手 | **P1** | 2 天 |
| F3 | 多页面仍高频轮询 | `BlindTestPage.tsx:102` 每 1.2s 全量拉取；`RsiLoopListPage.tsx:100` 每 3s；`RsiLoopDetailPage.tsx:145` 每 2~3s、`:156` 日志每 1s；`RagDatasetBuilderPage.tsx:150` 轮询 | 复用评测页的 SSE 模式，为盲测 / RSI / RAG 任务增加流式端点；或封装统一轮询 Hook（指数退避 + 页面隐藏暂停） | 请求量下降一个量级 | **P1** | 2 天 |
| F4 | SSE 地址硬编码，部署会失效 | `services/stream.ts:29` 固定 `new EventSource('/api/...')`；而 `api.ts:19` 已支持 `VITE_API_BASE_URL` 独立后端 | 用同一环境变量构造 EventSource URL，并校验跨域 CORS | 前后端分离部署可用 | **P1** | 0.5 天 |
| F5 | 类型契约手写、any 泛滥 | `grep ': any'` 约 100 处；`types/index.ts` 638 行全手写，后端 Schema 变更靠人工同步 | 引入 `openapi-typescript` 从 `/openapi.json` 生成类型，CI 校验差异；逐步消除 any | 编译期暴露契约漂移 | **P1** | 1.5 天 |
| F6 | 后端已产出的数据前端未消费 | 前端无任何 `token_usage`、`ci_95`、`/api/audit-logs` 引用；成本、置信区间、审计三项能力"只完成了后端" | 报告详情增加"Token 消耗与成本"卡片、指标置信区间列；新增只读"操作审计"页 | 兑现已投入能力，提升可信度 | **P1** | 1.5 天 |
| F7 | 请求无取消与竞态保护 | 全项目无 `AbortController`；页面切换 / 参数变化后请求返回仍会 setState | api 层支持 `signal`，页面卸载/参数变化时取消；或引入 React Query 统一处理 | 减少无效请求与状态错乱 | P2 | 1 天 |
| F8 | 数据请求层模板代码重复 | 各页面各自 `useEffect + loading + message.error`；全前端 79 处 `message.error` | 抽 `useRequest` Hook 或 React Query，统一 loading / error / refresh / 缓存 | 降低样板代码与体验不一致 | P2 | 2 天 |
| F9 | 样式与设计 Token 分散 | 176 处硬编码十六进制色值；`styles.css` 302 行与 `landing.css` 各成体系 | 抽象 CSS 变量 + antd `ConfigProvider.theme`，收敛内联样式 | 主题一致、换肤成本低 | P2 | 2 天 |
| F10 | 无国际化 | 中文硬编码 | 若未来出海再抽语言包，当前可暂缓 | 扩展性 | P2 | 2 天 |
| F11 | 无登录页与权限路由 | `App.tsx:196` 任意路径重定向 `/workbench`；无 403 / 404 页面 | 待后端认证落地后补登录页、角色路由守卫、403/404 页 | 安全闭环 | **P1**（依赖 B1） | 1 天 |
| F12 | 大表格体验不统一 | 仅 `DatasetDetailPage.tsx:339` 在 >50 行时启用虚拟滚动；报告明细、盲测明细仍普通 Table | 统一封装虚拟表格组件，支持列设置 / 导出 | 大数据量可用 | P2 | 1 天 |
| F13 | 埋点仅内存、无错误上报 | `api.ts:88` 环形缓冲 200 条，刷新即丢；无前端异常上报 | 接入轻量上报端点或 Sentry，保留 request_id 与后端日志串联 | 线上问题可回溯 | P2 | 1 天 |
| F14 | 表单校验与错误提示分散 | 仅 JSON 文本有统一校验；业务字段校验散落各页面 | 统一 zod schema + 提交前校验 + 错误提示策略 | 减少脏数据 | P2 | 1.5 天 |

### 前端取舍说明

- **不建议引入 Redux / MobX**：页面级状态足够，引入只会增加心智负担。
- **不建议自研组件库**：Ant Design 已覆盖中后台场景。
- **建议优先 F1 / F2 / F3**：F2 是 F1 的前提——没有测试护栏，拆 1800 行组件风险很高；F3 直接降低后端数据库压力。

---

## 三、后端完善建议

| # | 问题 | 当前现状（证据） | 建议方案 | 收益 | 优先级 | 工作量 |
|---|------|-----------------|---------|------|--------|--------|
| B1 | 无认证与授权 | 全库无 JWT / 登录 / 用户表 / `get_current_user`；审计 operator 恒为 anonymous | 新增 users 表 + JWT 认证 + RBAC（admin / editor / viewer），写接口统一 `Depends(require_role)` | **上线前置条件**，防任意人改配置 | **P0** | 3~5 天 |
| B2 | 无数据库迁移 | 无 `alembic.ini`；`core/database.py:30` 的 `ensure_runtime_schema()` 靠手写 `ALTER TABLE` 补列 | 引入 Alembic，以当前模型为基线迁移，后续全部版本化；SQLite / PostgreSQL 双验证 | 避免升级丢数据、支持回滚 | **P0** | 2 天 |
| B3 | **指标权重配置不生效** | 前端 `MetricConfigPanel.tsx:9`、`ScenarioListPage.tsx:564` 可设 weight；但 `evaluation_engine.py:1175` 的 `_determine_pass` 与 `:1242` 的 `_compute_summary_scores` **从不读取 weight**，仅存为实例属性 | 二选一：① 实现加权总分（明确权重语义并写入快照与报告）；② 从 UI 与模型中移除 weight 并标注"未启用" | 消除"配置了没用"的正确性缺陷 | **P0** | 1 天 |
| B4 | 删除无引用完整性保护 | `dataset.py:191`、`scenario.py:176`、`metric.py:76`、`llm_config.py:123` 均直接删除；SQLite 外键默认未启用 | 删除前检查 `eval_tasks` / `rsi_loops` / `scenario_metrics` 引用，返回 409 与引用清单；或改软删除 | 防历史报告与 RSI 血缘断链 | **P1** | 1.5 天 |
| B5 | 多数列表接口无分页 | `/evaluations`(:97)、`/datasets`(:147)、`/metrics`(:13)、`/llm-configs`(:66)、`/endpoint-targets`(:37)、`/scenarios`(:82)、`/blind-tests`(:62)、`/rag-dataset-jobs`(:153) 均全量返回 | 统一 `{total, page, page_size, items}` 分页契约（`/reports` 已实现可直接复用） | 大数据量不卡、降低传输 | **P1** | 1.5 天 |
| B6 | 单机线程执行、重启丢任务 | `evaluation.py:24`、`rag_dataset_job.py:41`、`blind_test.py`、`rsi_engine.py:135` 均为 daemon Thread + `asyncio.run`，内存态无恢复 | 抽 worker 层（RQ / Celery / 独立进程 + 队列），任务状态持久化、幂等重试、多实例安全 | 可靠性与水平扩展 | **P1** | 4 天 |
| B7 | SQLite 作为默认库 | `config.py:5` 默认 `sqlite:///./eval_platform.db`；无连接池参数、无 JSONB | 生产切 PostgreSQL（依赖已具备），JSON→JSONB，连接池参数化，提供迁移手册 | 并发写与容量上限提升 | **P1** | 1 天 |
| B8 | 密钥明文落库 | `LLMConfig.api_key`（`models/llm_config.py:9`）、`EndpointTarget.authorization`（`models/endpoint_target.py:10`）明文存储，仅响应层脱敏 | 应用层对称加密（Fernet / KMS）落盘，支持密钥轮换；审计不落密钥（已做） | 防拖库泄密 | **P0** | 1.5 天 |
| B9 | 数据集导入未走上传校验 | `dataset.py:314` 直接 `file.file.read()`，无大小/扩展名限制；只有 RAG 上传用了 `upload_guard.py` | 数据集导入复用 `validate_upload`（CSV/JSON 白名单 + `MAX_UPLOAD_MB`），大文件转后台任务 | 防内存打爆与恶意文件 | **P1** | 0.5 天 |
| B10 | 审计覆盖不全 | `record_audit` 仅出现在 `llm_config.py` 与 `scenario.py`；数据集合/指标/被测接口/报告复核/RSI 决策未记录 | 写接口统一审计中间件或装饰器，记录 operator（依赖 B1）、before/after、request_id | 合规与追责 | **P1** | 2 天 |
| B11 | 评测按行串行 | `evaluation_engine.py:861` 逐行 for；行内指标已并发（`:936-994`），但单任务耗时 ≈ 行数 × 单行耗时 | 行级有界并发（Semaphore + gather），SQLite 下先切 PG；保持每行一次 commit | 吞吐提升数倍 | **P1** | 2 天 |
| B12 | 评测日志无上限 | `EvalTask.logs` 为 Text，`_log` 持续拼接（`evaluation_engine.py:769-773`），长任务会无限膨胀 | 日志分段表 / 对象存储，保留最近 N KB + 全量归档，前端分页拉取 | 防单行过大与 DB 膨胀 | P2 | 1.5 天 |
| B13 | SSE 内核仍是 DB 轮询 | `evaluation.py:228-250` 每 0.8s 查询数据库再组装事件 | 进程内事件总线（asyncio.Queue）推送 + DB 兜底 | 降低 DB 压力，真正实时 | P2 | 1.5 天 |
| B14 | 无幂等键 | 评测 / 盲测 / RAG 任务重复提交会创建重复任务 | 创建接口支持 `Idempotency-Key` + 唯一约束（可选 5 分钟窗口） | 防重复计费与重复跑 | P2 | 1 天 |
| B15 | 无 API 版本化 | 全部路由 `/api/*`（`main.py:133-143`） | 引入 `/api/v1` 前缀并保留旧路径过渡 | 平滑升级 | P2 | 1 天 |
| B16 | 使用遗留 ORM API | `evaluation_engine.py:776` 使用 `db.query(EvalTask).get()`，触发 LegacyAPIWarning | 统一改 `db.get(Model, id)` / `select()` | 兼容 SQLAlchemy 2.x 未来版本 | P2 | 0.5 天 |

### 后端取舍说明

- **B1 + B2 + B8 必须一起做**：认证要落库、迁移要建表、密钥要加密，分开做会返工。
- **B3 是"性价比最高"的正确性修复**：当前 UI 让用户配置权重但后端不生效，属于必须修的功能缺陷。
- **B6 可延后到多实例需求出现前**：单机内测阶段线程模型够用，但必须在第一次生产部署前解决。

---

## 四、AI 服务完善建议

| # | 问题 | 当前现状（证据） | 建议方案 | 收益 | 优先级 | 工作量 |
|---|------|-----------------|---------|------|--------|--------|
| A1 | Judge 可信度未校准 | 已有 Prompt 版本、重复采样、置信区间，但**无黄金集、无人机一致率、无漂移监控** | 建 200~500 条人工标注黄金集，定期跑一致率（Cohen's κ / 准确率），在报告中展示"Judge 可信度" | 从"机制正确"到"评分可信" | **P1** | 3~5 天 |
| A2 | 四套 LLM 客户端重复实现 | `OpenAIJudgeClient`（evaluation_engine）、`OpenAICompatibleClient`（rag_dataset_generator:778）、`OpenAIResponseClient`（blind_test_engine:125）、RSI 内联 `AsyncOpenAI`（rsi_diagnosis:71） | 抽统一 `llm_gateway`：配置解析、超时、重试、并发、usage、成本、错误分类一处维护 | 行为一致、维护成本降低 | **P1** | 2 天 |
| A3 | 成本计量覆盖不全 | 评测任务已落 `token_usage`；RAG 生成、盲测、RSI 归因/提案无完整 token / 成本统计（RSI 仅 calls/prompt/completion） | 统一 usage 采集并落库（任务级），成本看板按模型/任务聚合 | 全链路算账 | **P1** | 1.5 天 |
| A4 | RAG 生成串行 | `rag_dataset_generator.py:1111-1240` 对 chunk 逐个 `await`，无并发 | 按 provider 限流做 chunk 级有界并发（默认 2~3），失败隔离 | 生成时间缩短数倍 | **P1** | 1.5 天 |
| A5 | Prompt 版本覆盖不全 | `prompt_manager.py:38-57` 只 hash 5 个 Judge 系统提示；`QUESTION_GENERATION_PROMPT`(:189)、`QUESTION_VALIDATION_PROMPT`(:220) 未纳入 | 全部系统 Prompt 纳入版本指纹，并按用途拆分版本号 | 生成结果可追溯 | P2 | 0.5 天 |
| A6 | 检索指标覆盖有限 | 仅 HitRate@K / MRR（`evaluation_engine.py:410-470`）；无 embedding 相似度、rerank 前后对比、上下文冗余率 | 增加向量相似度（需 embedding 服务）与 rerank 增益指标 | 检索问题定位更细 | P2 | 3 天 |
| A7 | 指标执行器硬编码 | `build_metric`（`evaluation_engine.py:549-613`）if/else 分支，新指标必须改引擎 | 指标注册表 `metric_type -> factory`，内置/第三方实现解耦 | 扩展成本降低 | P2 | 2 天 |
| A8 | 重复采样串行 | `_score_metric_with_samples`（`evaluation_engine.py:725-750`）for 循环串行调用 | `gather` 并发采样（受 Judge 并发信号量约束） | 降低关键指标延迟 | P2 | 0.5 天 |
| A9 | 无对抗 / 跨场景集 | 数据集以同源示例为主 | 建立对抗集（噪声上下文、错误前提、越权请求）与跨场景集，用于 RSI 泛化验证 | 防过拟合、提升结论可信度 | P2 | 3 天 |
| A10 | Judge 单模型裁决 | 仅调用一个 Judge 配置 | 关键指标支持双模型交叉评分 / 仲裁，不一致样本转人工复核 | 降低单模型偏差 | P2 | 2 天 |
| A11 | 无 token 预算与熔断 | 普通评测不限制 token / 成本，仅 RSI 有调用预算 | 任务级 token / 成本上限 + 超限暂停或终止 + 预警 | 防成本失控 | P2 | 1 天 |
| A12 | 无多模态能力 | 仅文本；PDF OCR 用于文档解析，不是多模态推理 | **当前明确不建议做**，除非有真实图文业务驱动 | — | P2 | 4 天+ |

### AI 服务取舍说明

- **A1 是可信度的分水岭**：现在能证明"机制正确"，证明不了"评分准确"；这是从项目走向产品的关键一步。
- **A2 + A3 越早做越省**：四套客户端并存，之后每加一个 AI 功能都会复制一遍重试/计量逻辑。
- **A12 不建议现在做**：会迫使指标体系与样本模型复杂度翻倍，且没有真实业务驱动。

---

## 五、工程化与交付完善建议

| # | 问题 | 当前现状（证据） | 建议方案 | 优先级 | 工作量 |
|---|------|-----------------|---------|--------|--------|
| I1 | 无 CI 流水线 | 无 `.github/workflows`；pytest / 前端 build 全靠本地手动 | GitHub Actions：后端 lint + pytest、前端 tsc + build，PR 必绿 | **P1** | 1 天 |
| I2 | 测试基线不稳 | 实测 101 个用例中 3 个失败（httpx `AsyncHttpxClientWrapper` 兼容问题）；README 称全部通过 | 锁定 httpx / openai 版本，修复 3 个用例，CI 产出覆盖率报告 | **P1** | 0.5 天 |
| I3 | `.env.example` 不完整 | 缺 `EVAL_CACHE_ENABLED`、`EVAL_METRIC_CONCURRENCY`、`JUDGE_MAX_CONCURRENCY`、`JUDGE_MAX_RETRIES`、`JUDGE_SAMPLES`、`LLM_FALLBACK_MODEL`、`LOG_LEVEL`、`LOG_JSON`、`MAX_UPLOAD_MB`、`RATE_LIMIT_*`、`SUMMARY_BOOTSTRAP_ITERS` 等 | 与 `config.py` 全量对齐并加注释 | **P1** | 0.5 天 |
| I4 | LICENSE 缺失 | README badge 标注 Apache-2.0，根目录无 LICENSE 文件 | 补 LICENSE 文件，或修正 README | **P1** | 0.1 天 |
| I5 | 无容器化 | 无 Dockerfile / docker-compose | 提供后端 + 前端 compose（SQLite 卷挂载；生产建议 PostgreSQL） | P2 | 1 天 |
| I6 | 无数据库备份 / 恢复 | 未提供脚本 | SQLite 定时备份 / PostgreSQL `pg_dump` 脚本 + 恢复演练 | P2 | 1 天 |
| I7 | 无运行时监控 | 有日志与 `/ready`，无指标暴露 | 可选 Prometheus metrics / OpenTelemetry 接入 | P2 | 2 天 |
| I8 | 文档与实现漂移 | `LandingPage.tsx:727` 定价页宣称"多租户企业 RBAC 权限与审计合规日志"，但代码无认证 / 多租户；README 测试数不实 | 建立"能力清单 = 代码事实"的发布核对；未实现能力统一标注 Roadmap | **P1** | 0.5 天 |

---

## 六、已实现能力与真实边界（防止夸大）

> 本节专门区分"真实实现"与"近似实现"，便于对外表述与面试答辩时口径一致。

| 能力 | 真实实现 | 边界 / 近似点 |
|------|---------|---------------|
| 场景快照冻结 | 任务创建时把指标、阈值、Prompt 覆盖写入 `scenario_snapshot` | `weight` 一并冻结，但**不参与评分计算** |
| 实时进度推送 | `/api/evaluations/{id}/stream` SSE，终态自动关闭，前端连续失败降级轮询 | 服务端每 0.8s 查数据库组装事件，属于"SSE 传输 + 轮询内核"，非事件驱动 |
| Token / 成本计量 | `OpenAIJudgeClient` 累计 usage，评测任务写入 `token_usage`（含模型、Prompt 版本、估算成本） | 仅评测任务；RAG 生成、盲测、RSI 未全量计量；单价需手工配置 |
| 指标结果缓存 | `EvalMetricCache` + sha256 缓存键（row + metric + model + prompt_version + criteria） | 仅 LLM 指标；无 TTL / 清理策略 |
| 审计日志 | `audit_logs` 表 + `/api/audit-logs` 分页接口 | 仅 LLM 配置与场景；操作人恒为匿名；前端无页面 |
| RSI 自进化 | 归因 → 提案 → 白名单/漂移校验 → 影子回归 → holdout 验收 → 审批 → 版本快照 → 回滚 全链路 | 单机串行、受预算约束；`weight` Patch 未开放（MVP 限制）；不是模型训练 |
| 人工盲测 | LLM / Endpoint / 混合三种模式、乱序匿名、投票、胜率统计 | 无 token 成本统计；并发硬编码 3；页面 1.2s 轮询 |
| RAG 合成数据 | PDF/DOCX/TXT 解析清洗、结构感知分块、LLM 出题与校验、失败重试、超时回收 | chunk 串行生成；无成本计量 |
| 多租户 / RBAC | **未实现** | 官网定价页宣传与实现不一致，需立即修正表述 |
| 数据库迁移 | `create_all` + `ensure_runtime_schema()` 手写补列 | 不是版本化迁移，无法回滚，生产不建议沿用 |

---

## 七、优先级汇总与实施路线

### 7.1 优先级总表

| 优先级 | 数量 | 条目 | 总工作量（估） | 目标 |
|--------|------|------|---------------|------|
| **P0** | 4 项 | B1、B2、B3、B8 | 约 8~10 天 | 可上线、配置正确、密钥安全 |
| **P1** | 22 项 | F1~F6、F11、B4~B7、B9~B11、A1~A4、I1~I4、I8 | 约 35 天 | 质量、效率、可信度显著提升 |
| **P2** | 16 项 | F7~F10、F12~F14、B12~B16、A5~A12、I5~I7 | 约 30 天 | 体验与扩展性 |

### 7.2 三阶段路线

| 阶段 | 主题 | 包含条目 | 交付标志 |
|------|------|---------|---------|
| 第一阶段（约 2 周） | **能正确交付** | B1、B2、B3、B8、I1、I2、I3、I4、I8 | 有登录与角色、有版本化迁移、权重真实生效、密钥加密、CI 全绿、文档口径一致 |
| 第二阶段（约 3 周） | **跑得稳、算得清** | B4、B5、B6、B7、B9、B10、B11、A1、A2、A3、A4、F1、F2、F3 | 列表不卡、删除不误伤、任务可恢复、全链路成本可见、Judge 一致率可量化、前端有测试护栏 |
| 第三阶段（持续） | **体验与扩展** | F4~F10、F12~F14、B12~B16、A5~A11、I5~I7 | 实时化、类型生成、审计页面、指标扩展、监控告警 |

### 7.3 依赖关系

```
B2(迁移) ──> B1(认证) ──> B10(全量审计) / F11(权限路由)
B7(切 PG) ──> B11(行级并发)
B3(权重语义) ──> 报告综合分 / RSI weight Patch
A2(统一 LLM 网关) ──> A3(全链路成本) ──> A11(预算熔断)
A1(黄金集) ──> A10(双模型仲裁)
F2(前端测试) ──> F1(巨型组件拆分)
```

---

## 八、明确不建议做的事（防止过度设计）

| 不做的项 | 原因 |
|---------|------|
| 引入 Redux / MobX / Zustand | 页面级状态足够，引入增加心智负担 |
| 自研 UI 组件库 | Ant Design 已覆盖，自研无收益 |
| 现在就上微服务 | 单模块、单团队，拆分只会增加部署与联调成本 |
| 现在就做多模态 | 无真实业务驱动，指标体系会被迫复杂化 |
| 现在就做指标插件市场 | 指标增长未验证，抽象过早 |
| 为 SQLite 做复杂优化 | 正确做法是切 PostgreSQL，而不是优化 SQLite |
| 追求 100% 测试覆盖率 | 应优先覆盖关键路径与边界 |
| 在无客户需求时做多租户 | 但官网宣传必须同步修正，不能"说已有" |

---

## 九、结论

> 这个项目的**评测内核、场景快照与 RSI 治理已经达到作品级**，真正的差距在**生产化底座**：认证、迁移、密钥安全、任务可靠性、前端工程化。
>
> 建议顺序非常明确：先修 **B3 权重正确性** 与 **B1/B2/B8 上线底座**，再补 **CI/测试护栏** 与 **A1 Judge 校准**；其余按路线图迭代。
>
> 对外表述务必守住一条线：**官网、README 里写的每一项能力，都必须是代码里真实存在的能力**——当前"多租户 RBAC""101 个测试全部通过"等表述与实际不符，应优先修正。
