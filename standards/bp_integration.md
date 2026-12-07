# 集成测试最佳实践

本文定义集成测试的阶段边界、独立 module、结构、文档和观测约束，覆盖开发回归与冒烟验证。

## 集成测试

- **强制 · 主题**：开发和 PR 可运行针对性集成回归。冒烟阶段验证关键路径与部署环境。 <!-- TEST-PHASE-002 -->
- **强制 · 主题**：同时验证多个 module 的真实实现协作、完整自动装配或依赖真实数据库、中间件的场景属于集成测试；仅引用其他 module 的接口或 DTO 不因此构成集成测试。 <!-- TEST-INTEGRATION-CLASSIFICATION-001 -->
- **强制 · 主题**：服务集成测试放入[模块职责](bp_layered_service.md#模块职责)定义的独立测试 module。 <!-- TEST-INTEGRATION-PLACEMENT-001 -->
- **默认 · 主题**：真实基础设施优先使用 Testcontainers 获得隔离且可重复的环境。 <!-- TEST-CONTAINERS-001 -->
- **默认 · 主题**：满足生产一致性与架构要求时，优先用官方维护的标准镜像。 <!-- TEST-CONTAINER-IMAGE-001 -->
- **强制 · 主题**：显式指定测试镜像版本，并与生产约定的来源、版本和变体一致。禁止用 `latest`、任意本地标签或不匹配的变体代替。 <!-- TEST-CONTAINER-PRODUCTION-PARITY-001 -->
- **默认 · 主题**：优先复用符合选定来源、版本、变体和目标架构的本地镜像。缓存缺失、不匹配或明确要求刷新时才拉取。 <!-- TEST-CONTAINER-LOCAL-CACHE-001 -->
- **强制 · 主题**：必须确认镜像 manifest 支持本地开发环境和 CI 执行节点的目标架构。 <!-- TEST-CONTAINER-ARCH-001 -->
- **默认 · 主题**：优先使用同时支持本地开发环境和 CI 执行节点的多架构镜像。 <!-- TEST-CONTAINER-MULTIARCH-001 -->
- **默认 · 主题**：集成测试场景保持自包含，容器、测试应用、配置、探针和生命周期管理优先放入对应 `*IT`。 <!-- TEST-SELF-CONTAINED-001 -->
- **强制 · 主题**：集成测试命名为 `*IT`；测试方法命名遵循[单元测试最佳实践](bp_unit_testing.md#单元测试)。 <!-- TEST-IT-CLASS-NAME-001 -->
- **强制 · 主题**：集成测试由 Maven Failsafe 在 `integration-test` 和 `verify` 阶段执行。 <!-- TEST-IT-RUNNER-001 -->
- **默认 · 主题**：外部基础设施优先通过 `@Testcontainers` 和 `@Container` 管理。 <!-- TEST-CLEANUP-001 -->
- **强制 · 主题**：测试创建的应用上下文、执行器和其他资源必须在 `@AfterEach` 或等效生命周期边界释放。 <!-- TEST-RESOURCE-CLEANUP-001 -->
- **强制 · 主题**：故障演练或人工判读场景须有同名文档，说明目标、条件、执行命令、观察入口和预期结果。其余自动化回归可用测试报告。 <!-- TEST-DOC-001 -->
- **强制 · 主题**：独立测试 module 的根 `README.md` 只保留覆盖范围、环境要求、统一执行、报告位置和文档索引。 <!-- TEST-MODULE-README-001 -->
- **强制 · 主题**：详细集成测试场景文档放在独立测试 module 的 `docs/<测试类名>.md`。 <!-- TEST-SCENARIO-DOC-LOCATION-001 -->
- **强制 · 主题**：故障演练和人工判读场景必须提供关键过程与结果的观察步骤。自动化回归通过可复现的断言和失败诊断验证结果。 <!-- TEST-OBSERVABLE-001 -->
