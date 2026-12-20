# 分布式消息最佳实践

本文基于 `framework-message`、RabbitMQ starter 和可靠 outbox，定义事件发布、分区、消费、延迟及失败恢复约束。

## 事件与发布

- **强制 · 主题**：application 只能通过 `IntegrationEventOutbox` 提交集成事件，不得直接依赖 RabbitMQ template 或具体 broker API。 <!-- MESSAGE-OUTBOX-PORT-001 -->
- **强制 · 主题**：数据状态和 outbox 记录必须在同一本地事务提交，不得使用直接发送替代需要可靠性的 outbox。 <!-- MESSAGE-OUTBOX-TRANSACTION-001 -->
- **强制 · 主题**：outbox 发布信号只能在事务提交后触发。 <!-- MESSAGE-OUTBOX-SIGNAL-001 -->
- **强制 · 主题**：集成事件的 `eventId`、`eventType`、`aggregateType`、`aggregateId` 必须为非空白字符串，`occurredAt` 必须为非空 `Instant`。事件创建方保证 `eventId` 全局唯一。 <!-- MESSAGE-CONTRACT-FIELDS-001 -->
- **强制 · 主题**：按 `IntegrationEventHeaders` 的映射将四个身份字段的原值分别写入 `x-event-id`、`x-event-type`、`x-aggregate-type`、`x-aggregate-id`。发生时间 `occurredAt` 仅随事件载荷传输。 <!-- MESSAGE-CONTRACT-HEADERS-001 -->
- **强制 · 主题**：集成事件不得直接序列化领域实体，其类型与领域事件的边界遵循[服务分层最佳实践](bp_layered_service.md#api)。 <!-- MESSAGE-CONTRACT-MODEL-001 -->
- **强制 · 主题**：发送或追加 outbox 前校验事件。批次不得为 `null` 或空列表，不得含 `null` 元素。首次发送或写入前必须完成整批校验，任一事件无效时整批不发送、不写入。覆盖默认方法时也须保留校验。无有效方法级联校验时，适配器调用 `IntegrationEventValidator.validate` 或 `validateBatch`。 <!-- MESSAGE-PUBLICATION-VALIDATION-001 -->
- **强制 · 主题**：`IntegrationEventPublisher.publishAll` 按输入顺序逐条发布。发送抛出异常时停止后续发送并传播异常。已发送的事件不会自动撤回，重试须考虑部分成功及[重复投递](#消费与可靠性)。 <!-- MESSAGE-PUBLISH-BATCH-001 -->
- **强制 · 主题**：`IntegrationEventOutbox.appendAll` 每批只追加同一聚合的事件。调用方按聚合分批，适配器在写入前核对整批的 `aggregateType` 和 `aggregateId` 均一致，按输入顺序追加并保留批次序号。 <!-- MESSAGE-BATCH-001 -->

`validateBatch` 只检查批次结构和事件必填字段。它不验证全局唯一性或聚合归属。单一聚合限制适用于 outbox 追加，通用批量发布没有此限制。

- **强制 · 主题**：事件契约必须向后兼容演进；新增字段提供兼容默认语义，删除、改名或改变字段含义必须走版本迁移。事件类型默认取类名时，重命名类须显式保留原线上类型或安排版本迁移。收紧校验前须评估存量 outbox 记录、在途及积压消息和历史重放的兼容性。 <!-- MESSAGE-EVOLUTION-001 -->

## 分区与顺序

- **强制 · 主题**：需要聚合内顺序时，以稳定的聚合 ID 作为 `PartitionedOperations` 分区键。协议不依赖全局顺序。 <!-- MESSAGE-PARTITION-001 -->
- **强制 · 主题**：destination、分区数、权重和路由算法必须集中配置并在启动时校验；不得在业务代码动态创建未治理的 destination。 <!-- MESSAGE-DESTINATION-CONFIG-001 -->
- **强制 · 主题**：调整分区数或路由算法前必须评估在途消息和顺序影响，并制定迁移方案。 <!-- MESSAGE-PARTITION-MIGRATION-001 -->

## 消费与可靠性

- **强制 · 主题**：按至少一次投递设计消费，使用事件 ID 或稳定业务幂等键去重。 <!-- MESSAGE-IDEMPOTENCY-001 -->
- **强制 · 主题**：在同一事务中提交去重完成记录和业务写入。 <!-- MESSAGE-LOCAL-IDEMPOTENCY-ATOMIC-001 -->
- **强制 · 主题**：消费处理涉及非事务性外部副作用时，必须通过可恢复的幂等协议保证失败重试不会遗漏处理或重复产生副作用。 <!-- MESSAGE-EXTERNAL-IDEMPOTENCY-001 -->
- **强制 · 主题**：只有业务处理和本地事务成功后才确认消息。 <!-- MESSAGE-ACK-COMMIT-001 -->
- **强制 · 主题**：消费失败必须按分类执行有界重试和退避。 <!-- MESSAGE-CONSUMER-RETRY-001 -->
- **强制 · 主题**：不可恢复或超过重试阈值的消息必须进入死信或人工处置链路。 <!-- MESSAGE-CONSUMER-DEADLETTER-001 -->
- **强制 · 主题**：listener 必须完成反序列化、校验和幂等入口，并且不得吞掉异常后确认消息；其分层职责遵循[服务分层最佳实践](bp_layered_service.md#interfacesclient-与-boot)。 <!-- MESSAGE-LISTENER-001 -->
- **强制 · 主题**：必须监控发布确认/退回、outbox 积压、重试次数、消费延迟和死信数量。 <!-- MESSAGE-METRICS-001 -->
- **强制 · 主题**：消息处理必须用 event ID、aggregate ID、destination 建立可追踪上下文。 <!-- MESSAGE-TRACE-CONTEXT-001 -->

## 延迟消息

- **强制 · 主题**：延迟消息只用于可容忍误差的重试、提醒和辅助流程，不得作为精确定时器或核心业务截止时间的唯一保证。 <!-- MESSAGE-DELAY-PURPOSE-001 -->
- **强制 · 主题**：使用 `DelayedOperations` 并明确每条消息的延迟；不得在业务代码直接依赖 RabbitMQ 延迟拓扑细节。 <!-- MESSAGE-DELAY-PORT-001 -->
- **强制 · 主题**：需要至少一次延迟投递时，必须使用支持该语义的 quorum 配置。 <!-- MESSAGE-DELAY-QUORUM-001 -->
- **强制 · 主题**：延迟层级、tick 和最大 TTL 必须在支持范围内，并在启动时校验。 <!-- MESSAGE-DELAY-PARAMETER-001 -->
- **强制 · 主题**：延迟消息到达后仍必须执行状态检查和幂等校验，过期或已完成业务不得产生重复副作用。 <!-- MESSAGE-DELAY-STATE-001 -->

## 验证

- **强制 · 主题**：冒烟阶段使用真实 broker 的集成测试覆盖提交后发布、发布失败重试、重复投递、同聚合顺序、死信和延迟误差范围。 <!-- TEST-MESSAGE-INTEGRATION-001 -->
- **强制 · 主题**：冒烟阶段的故障演练必须覆盖数据库提交后 broker 暂不可用、消费者处理中断以及恢复后的积压清理。 <!-- TEST-MESSAGE-RECOVERY-001 -->
