# 分布式锁最佳实践

本文基于 `framework-lock` 和 `framework-starter-lock-redis`，定义跨进程互斥、锁键、超时和数据一致性约束。

## 分布式锁

分布式锁用于跨实例串行访问竞争资源。

- **强制 · 主题**：按锁过期、进程暂停、网络分区和重复执行仍可能发生设计。受保护的写入须有[独立正确性保护](bp_persistence.md#并发写与事务)。 <!-- LOCK-DEFENSE-001 -->
- **强制 · 主题**：统一注入 `LockExecutor`，通过 `LockContext(waitTime, lockNames)` 执行临界区；业务代码不得直接依赖 Redisson、Spring Integration Redis Lock 或自行操作 Redis 锁命令。 <!-- LOCK-PORT-001 -->
- **强制 · 主题**：同一竞争资源始终使用相同的稳定且唯一的业务 `lockNames`。 <!-- LOCK-KEY-STABILITY-001 -->
- **强制 · 主题**：业务只传非空白的业务键段，不预拼命名空间。`LockExecutor` 通过 `LockProvider.obtain` 取得锁对象，负责尝试加锁、执行回调和释放锁。`LockProvider` 适配器负责解析键段，Redis 适配器通过 `ResourceNameResolver` 按[单次注入规则](bp_resource_naming.md#资源键与命名空间)注入命名空间。 <!-- LOCK-KEY-RESOLUTION-001 -->
- **强制 · 主题**：`lockNames` 不得包含敏感数据，定义见[日志与敏感数据最佳实践](bp_logging.md#日志与敏感数据)。 <!-- LOCK-KEY-SENSITIVE-001 -->
- **强制 · 主题**：等待时间必须有界并按业务 SLA 配置，不得无限等待或在循环中无退避抢锁。 <!-- LOCK-WAIT-BOUND-001 -->
- **默认 · 主题**：获取锁默认优先立即尝试。 <!-- LOCK-WAIT-IMMEDIATE-001 -->
- **强制 · 主题**：在等待期限内未获锁时，回调不执行。`Callable<T>` 重载返回 `Optional.empty()`，`ThrowingRunnable` 重载返回 `false`。调用方必须将未获锁转换为明确的可重试、冲突或降级结果。 <!-- LOCK-WAIT-FAILURE-001 -->
- **强制 · 主题**：获锁后 `Callable<T>` 必须返回非空值，执行器以 `Optional.of(result)` 返回。回调返回 `null` 时执行器抛出非法状态异常，回调抛出的异常向调用方传播。两种情况下均须在 `finally` 中释放锁，禁止将已执行的操作当作未获锁重试。 <!-- LOCK-CALLBACK-RESULT-001 -->
- **强制 · 主题**：无返回值操作使用 `ThrowingRunnable`，正常执行完成返回 `true`。业务结果允许缺失时，在回调返回值中显式表达，例如返回 `Optional<T>`，此时外层 `Optional` 表示是否获锁执行，内层表示业务结果是否存在。 <!-- LOCK-CALLBACK-ABSENCE-001 -->
- **强制 · 主题**：租约必须覆盖正常临界区上界并留出安全余量；启用自动续租时仍须限制临界区时长。 <!-- LOCK-LEASE-BOUND-001 -->
- **强制 · 主题**：临界区应只包含必要的读改写，不执行可避免的远程调用、大批量处理或长事务。 <!-- LOCK-CRITICAL-SECTION-001 -->
- **强制 · 主题**：只允许持有锁的执行流在 `finally` 中解锁；必须使用 `LockExecutor` 的托管执行保证释放，不得跨线程移交锁所有权。 <!-- LOCK-RELEASE-001 -->
- **强制 · 主题**：先取锁，再开始受保护事务。提交或回滚后释放；存在外层事务或代理时须核实实际事务边界。 <!-- LOCK-TRANSACTION-BOUNDARY-001 -->
- **强制 · 主题**：多把锁必须定义并统一获取顺序；能通过一个聚合或业务唯一键收敛时不得获取多把锁，避免死锁和锁粒度扩大。 <!-- LOCK-ORDER-001 -->

## 验证

- **强制 · 主题**：冒烟阶段的集成测试必须使用真实 Redis 覆盖互斥、获取失败、异常释放、租约/续租和 namespace 隔离。 <!-- TEST-LOCK-INTEGRATION-001 -->
- **强制 · 主题**：并发写测试必须模拟锁失效或被绕过，验证业务不变量仍成立。例如重复创建只生效一次，余额条件更新始终保持余额非负。 <!-- TEST-LOCK-CORRECTNESS-001 -->
