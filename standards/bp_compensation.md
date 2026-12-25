# 业务补偿与兜底最佳实践

补偿可由 XXL-JOB、消息、启动恢复或人工操作触发。

## 业务补偿与兜底

- **强制 · 主题**：补偿负责兜底、对账、修复、清理等辅助流程。核心实时链路须能独立于补偿的执行时机成立。 <!-- SERVICE-SCHEDULER-001 -->
- **强制 · 主题**：触发入口只解析参数和适配框架，将处理委托给 application 用例或 infrastructure 通用补偿服务。XXL-JOB 的 scheduler 实现 module 只承载触发适配。 <!-- JOB-BOUNDARY-001 -->
- **强制 · 主题**：任务须能重入、重试并保持幂等，以应对重复触发。写入保护遵循[并发写与事务](bp_persistence.md#并发写与事务)。 <!-- JOB-IDEMPOTENCY-001 -->
- **强制 · 主题**：同一资源需要由单个执行流处理时，必须通过稳定且互斥的资源归属方式收敛执行实例；分片键必须稳定映射到资源，无法仅靠分片保证互斥时使用分布式锁。无论触发平台提供何种路由或阻塞策略，数据写入仍必须具有独立的幂等或并发保护。 <!-- COMPENSATION-CONCURRENCY-001 -->
- **强制 · 主题**：按页或分片使用稳定排序游标，限制单批数量和单次运行时间，避免一次加载全量。 <!-- JOB-BATCH-BOUND-001 -->
- **强制 · 主题**：批处理不得持有跨批次长事务。 <!-- JOB-BATCH-TRANSACTION-001 -->
- **强制 · 主题**：每批提交后记录检查点，失败后从最近的已记录边界继续。提交成功但检查点未保存时，重放该批次须保持副作用不变。 <!-- JOB-CHECKPOINT-001 -->
- **强制 · 主题**：任务参数只承载可校验的业务范围、游标或开关，缺失或非法必须快速失败。 <!-- COMPENSATION-PARAMETER-VALIDITY-001 -->
- **强制 · 主题**：任务参数不得包含密钥。 <!-- COMPENSATION-PARAMETER-SECRET-001 -->
- **强制 · 主题**：必须配置执行超时、告警、日志保留和失败处置。 <!-- JOB-OPERATIONS-001 -->
- **强制 · 主题**：任务日志包含任务名、调度实例、分片、批次、处理数量和结果；日志级别与限频遵循[日志与审计最佳实践](bp_logging_audit.md#日志与审计)。 <!-- JOB-LOG-CONTEXT-001 -->

## XXL-JOB 触发实现

- **强制 · 主题**：`scheduler.xxljob.enabled`、admin 地址、namespace、端口和 access token 由环境配置；生产环境不得依赖 starter 默认值完成关键连接配置。 <!-- COMPENSATION-XXLJOB-CONFIG-001 -->

## 验证

- **强制 · 主题**：冒烟阶段的测试必须覆盖重复触发、部分批次失败后恢复、并发实例竞争、空数据和非法参数。 <!-- TEST-COMPENSATION-BEHAVIOR-001 -->
- **强制 · 主题**：使用 XXL-JOB 等实际运行技术时，冒烟阶段必须验证 executor 注册、namespace 隔离、超时及失败告警链路。 <!-- TEST-COMPENSATION-RUNTIME-001 -->
