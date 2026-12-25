# 依赖管理最佳实践

本文定义 Maven 依赖、module 边界、版本管理、公共类库发布和服务技术装配约束。

## Module 依赖

- **强制 · 基础**：每个 module 只声明编译和运行所需的依赖。 <!-- DEP-MINIMAL-001 -->
- **强制 · 基础**：module 之间禁止循环依赖；必须通过调整职责边界或抽取公共 module 消除循环，不得用反射或事件隐藏编译期循环。 <!-- DEP-CYCLE-002 -->
- **强制 · 基础**：服务父 POM 必须在 `<dependencyManagement><dependencies>` 中以 `${project.version}` 管理除测试专用 module 和 boot module 外的全部服务 module；不得将它们声明为父 POM 的直接依赖。 <!-- DEP-SERVICE-MODULE-MANAGEMENT-001 -->
- **强制 · 基础**：只有具体技术实现、运行时适配和最终打包装配 module 可以引入聚合 starter。 <!-- DEP-STARTER-001 -->
- **强制 · 基础**：技术中立的 domain、application 等 module 只依赖最小 framework 契约。 <!-- SERVICE-NEUTRAL-001 -->
- **强制 · 基础**：`framework-kernel` 生产代码只依赖 JDK。 <!-- DEP-KERNEL-FOUNDATION-001 -->
- **强制 · 基础**：`framework-core` 和其它 module 按实际用途依赖 `framework-kernel`；只需要错误码、异常或 `Require` 时直接依赖 kernel，不为此引入 core 或 starter。 <!-- DEP-KERNEL-MINIMAL-001 -->

## Scope 与版本

- **默认 · 基础**：构建和验证优先使用工程已有的语言、构建工具与运行环境。仅为测试或验证引入额外语言或运行环境时，说明现有工具无法满足的需求。 <!-- DEP-BUILD-TOOLCHAIN-001 -->
- **强制 · 基础**：引入新依赖前必须评估维护活跃度、安全性、许可证和依赖成本。 <!-- DEP-ADMISSION-REVIEW-001 -->
- **强制 · 基础**：实际使用某库 API 的 module 须直接声明该依赖，并选择对应 scope。 <!-- DEP-MANAGED-DEPENDENCY-DECLARATION-001 -->
- **强制 · 基础**：已有依赖能满足需求时，不得引入功能重叠的库。 <!-- DEP-OVERLAP-001 -->
- **强制 · 基础**：scope 必须匹配实际用途：编译及运行均需要且由制品传递的依赖使用 `compile`，仅运行时需要的使用 `runtime`，仅测试使用 `test`。只有运行环境或使用方按明确契约提供时才使用 `provided`。 <!-- DEP-SCOPE-USAGE-001 -->
- **强制 · 基础**：只有能力确实可选时才声明依赖为 `optional`；不得将其作为 scope 选择的替代。 <!-- DEP-OPTIONAL-001 -->
- **强制 · 基础**：SNAPSHOT 依赖仅供本地或未发布分支临时使用。发布分支和生产构建使用发布版本。 <!-- DEP-SNAPSHOT-001 -->
- **强制 · 基础**：三方依赖版本必须通过统一 dependency management 管理，业务和功能 module 不得单独覆盖版本。 <!-- DEP-VERSION-001 -->

## 公共类库与 BOM

本节适用于独立发布的公共类库和配套 BOM。服务父 POM 的模块管理、服务技术版本组合与 boot 装配要求适用于服务工程，不要求公共类库继承服务父 POM 或引入服务运行栈。

- **强制 · 主题**：公共契约模块只依赖表达和实现契约所需的最小类型集。核心抽象不得反向依赖具体适配器、自动装配或最终应用。例如锁执行器依赖 `LockProvider`，Redis 客户端由适配器引入。 <!-- DEP-LIBRARY-BOUNDARY-001 -->
- **强制 · 主题**：对公共 API 的父类型、签名、泛型及必要注解涉及的外部类型，明确使用方如何获得编译和运行所需的依赖。使用 `provided` 或 `optional` 时，记录适用条件、由谁提供及必要的显式依赖。不得依赖测试类路径或无关 starter 偶然引入的类型。 <!-- DEP-LIBRARY-API-001 -->
- **强制 · 主题**：提供 BOM 时，新增、移除或调整对外模块须同步核对构建模块清单、实际发布制品和 BOM 管理范围。每个承诺托管的制品均须解析到预期版本。导入 BOM 只管理版本，使用方仍须显式声明所需依赖。 <!-- DEP-BOM-COVERAGE-001 -->
- **强制 · 主题**：公共 API 依赖、传递性或 BOM 管理范围变化时，使用独立消费工程或等价的隔离类路径验证发布 POM 和制品。仅按接入文档声明依赖，编译调用受影响 API 的最小代码。涉及运行时依赖时执行相应调用，检查缺失类型和意外引入的实现。 <!-- DEP-CONSUMER-VERIFICATION-001 -->

例如，验证 framework 模块版本时，分别导入 `framework-bom` 和 `framework-dependencies`，对受影响的能力模块省略版本号，核对两条接入路径解析的实际版本。不要同时导入两者，以免掩盖某个入口缺失的版本管理。

## 服务技术基线

- **强制 · 基础**：服务技术版本必须采用下表中的统一组合。 <!-- SERVICE-SPRING-VERSION-PAIR-001 -->

| Spring Boot | Spring Cloud |
| --- | --- |
| `3.5.16` | `2025.0.3` |

- **强制 · 基础**：服务技术版本随 `framework-dependencies` 升级统一调整，升级发布时必须同步修订版本组合。 <!-- SERVICE-SPRING-VERSION-UPGRADE-001 -->
- **强制 · 基础**：使用 `framework-dependencies`、`framework-starter-dependencies` 统一版本，并按需选择 `framework-*` 契约和 `framework-starter-*` 实现。 <!-- SERVICE-BOM-001 -->
- **强制 · 基础**：持久化、消息和调度等可替换技术由 boot 的打包依赖选择运行时实现。 <!-- SERVICE-ASSEMBLY-001 -->
- **强制 · 基础**：不得在同一制品内通过运行时属性切换多套实现。实现 module 的位置和职责遵循[服务分层最佳实践](bp_layered_service.md#模块职责)。 <!-- SERVICE-ASSEMBLY-002 -->

| 框架契约 | 典型实现 starter | 最佳实践文档 |
| --- | --- | --- |
| `framework-kernel` | — | [显式检查](bp_validation.md#显式检查)、[错误码](bp_error_codes.md#错误码) |
| `framework-core` | — | [请求与响应契约](bp_layered_service.md#api)、[集合处理](bp_validation.md#显式检查) |
| `framework-audit` | `framework-starter-audit`（方法拦截）、`framework-starter-audit-actuator`（Actuator 写入） | [方法审计](bp_logging_audit.md#方法审计) |
| `framework-domain` | — | [服务分层最佳实践](bp_layered_service.md#层内约定) |
| `framework-id` | `framework-starter-id-cosid` | [分布式 ID 最佳实践](bp_ids.md#分布式-id) |
| `framework-lock` | `framework-starter-lock-redis` | [分布式锁最佳实践](bp_lock.md#分布式锁) |
| `framework-message` | `framework-starter-message-rabbitmq` | [分布式消息最佳实践](bp_messaging.md#事件与发布) |
| `framework-persistence` | JPA、MyBatis、MyBatis-Plus starter | [数据持久化最佳实践](bp_persistence.md#持久化边界) |
