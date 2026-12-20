# 校验与异常最佳实践

本文定义校验方式选择、Jakarta Bean Validation、Spring 校验启用、显式检查和异常体系约束。

## Bean Validation

- **默认 · 基础**：在依赖与运行时校验机制均已具备的前提下，可绑定 Bean 属性以及方法参数和返回值的非空、格式与范围约束优先使用 Jakarta Bean Validation。 <!-- JAVA-BEAN-VALIDATION-PREFERENCE-001 -->
- **强制 · 基础**：将约束声明在对应字段、属性、record component、参数或返回值上，确保实际调用触发校验。 <!-- JAVA-BEAN-VALIDATION-EXECUTION-001 -->
- **强制 · 基础**：`@Valid` 只标记嵌套对象的级联校验，本身不构成约束。 <!-- JAVA-VALIDATION-CASCADE-001 -->
- **强制 · 基础**：按约束本身的 null 语义声明必填。`@Valid`、`@Size`、`@Pattern` 接受 null。契约要求非 null 且已有约束未覆盖时，补 `@NotNull`。 <!-- JAVA-BEAN-VALIDATION-NULLABILITY-001 -->
- **强制 · 基础**：容器约束、元素约束与元素级联必须分别按契约声明，不得相互替代；例如 `@NotEmpty List<@NotNull @Valid ItemRequest>` 分别约束容器非空、元素非 null 和元素内部有效性。 <!-- JAVA-BEAN-VALIDATION-CONTAINER-001 -->
- **默认 · 主题**：公开 API 的方法参数和返回值约束优先声明在 API 接口或 API 数据类型上。 <!-- JAVA-VALIDATION-CONTRACT-001 -->
- **强制 · 主题**：继承或实现方法的参数约束及参数级联标记必须在上层契约声明；子类型不得新增、重复声明或强化。此限制不适用于返回值约束。 <!-- JAVA-VALIDATION-CONTRACT-002 -->
- **强制 · 主题**：Spring MVC 请求对象采用参数级绑定校验时，默认组使用参数上的 `@Valid`，指定组使用 `@Validated(Groups.class)`；不得无差别叠加两者，此选择不适用于普通 Bean 方法校验。 <!-- JAVA-MVC-OBJECT-VALIDATION-001 -->
- **强制 · 主题**：Spring MVC 方法直接声明参数或返回值约束时，使用 MVC 内置方法校验，对象内部约束通过 `@Valid` 级联；使用该机制的 Controller 不添加类级 `@Validated`。 <!-- JAVA-MVC-METHOD-VALIDATION-001 -->
- **强制 · 主题**：普通 Spring Bean 的方法校验由实现类上的 `@Validated` 启用，并经 Spring 代理调用。契约约束按继承规则声明。 <!-- JAVA-VALIDATION-SPRING-BEAN-001 -->
- **强制 · 主题**：方法校验需要指定组时，普通 Bean 在实现类或方法声明 `@Validated(Groups.class)`，方法声明覆盖类声明；MVC 内置方法校验在 handler 方法上声明。需要级联的对象参数或返回值仍使用 `@Valid`，不得以参数上的 `@Validated` 替代级联标记。 <!-- JAVA-METHOD-VALIDATION-GROUP-001 -->

## 显式检查

防御性复制的责任归属与保存边界遵循[Java 最佳实践](bp_java.md#集合所有权与防御性复制)；本节定义校验语义及工具选择。

**失败语义与工具**

- **强制 · 基础**：当 Jakarta Bean Validation 无法表达约束、调用路径不能保证触发校验，或必须返回明确的业务错误语义时，使用显式检查；包括不经过框架绑定链路、需要快速失败的构造函数和工厂方法。 <!-- JAVA-VALIDATION-002 -->
- **强制 · 基础**：按失败语义分类：违反业务契约为业务失败，程序错误或内部技术不变量被破坏为技术失败；不得按代码位置、变量数量、工具或是否继承 `BaseException` 分类。 <!-- JAVA-EXCEPTION-SEMANTICS-001 -->
- **强制 · 基础**：通用技术检查使用 `Require` 时，参数检查方法（如 `notNull`、`notBlank`、`satisfies`）的默认或字符串重载抛 `FrameworkException.illegalArgument`，非法状态用 `Require.state` 的字符串重载抛 `FrameworkException.illegalState`。已有 JDK 异常契约沿用原类型，特定能力失败使用对应技术异常。 <!-- JAVA-VALIDATION-TECHNICAL-001 -->
- **强制 · 主题**：业务契约失败必须抛出携带稳定业务错误码的对应业务异常，不得用通用 `FrameworkException` 加业务文案替代；业务异常基类遵循[异常与消息](#异常与消息)。 <!-- JAVA-VALIDATION-REQUIRE-001 -->
- **强制 · 基础**：业务检查使用 kernel `Require` 的业务异常供应器重载或显式业务守卫。`Require.state` 专用于技术状态，其异常供应器类型为 `Supplier<? extends FrameworkException>`。 <!-- JAVA-BUSINESS-CHECK-TOOL-001 -->
- **强制 · 基础**：通用技术防御优先使用 `com.cloud.framework.kernel.validation.Require`；仅当 `Require` 不可用或不能满足约束或异常契约，且 module 已依赖 Spring 时，使用语义匹配的 `org.springframework.util.Assert`。两者都不适用时，使用显式技术守卫；不得手写可用工具已经满足的等价检查。 <!-- JAVA-DEFENSIVE-CHECK-TOOL-001 -->
- **强制 · 基础**：禁止在生产及测试代码中使用 `org.apache.commons.lang3.Validate`；此禁令不影响 Commons Lang 的其它能力。 <!-- JAVA-VALIDATION-NO-COMMONS-VALIDATE-001 -->
- **强制 · 基础**：检查工具的依赖准入遵循[依赖管理最佳实践](bp_dependencies.md#scope-与版本)；可以按需直接依赖 `framework-kernel`，不得仅为校验引入 Spring、`framework-core`、starter 或其他工具库。 <!-- JAVA-VALIDATION-003 -->

**诊断消息与 null 防御**

- **默认 · 基础**：技术检查优先提供显式诊断消息；使用默认消息须有具体理由，例如统一封装已提供等价上下文。消息偏好不改变异常语义。 <!-- JAVA-CHECK-ERROR-MESSAGE-001 -->
- **强制 · 基础**：显式技术诊断消息必须非空白，说明检查对象及违反的约束，不得仅写 `invalid`、`required` 等泛化文案；敏感值保护遵循[日志与敏感数据最佳实践](bp_logging.md#日志与敏感数据)。 <!-- JAVA-CHECK-DIAGNOSTIC-CONTENT-001 -->
- **强制 · 基础**：不得主动抛 NPE 或依赖隐式 NPE 完成校验，禁止用 `Objects.requireNonNull` 做参数或状态校验。可预见的 null 必须在解引用或调用拒绝 null 的 API 前按契约拒绝或归一化。 <!-- JAVA-VALIDATION-NPE-001 -->

**Require 与集合检查**

- **强制 · 主题**：`Require.notNull` 用于业务非空检查时必须传入业务异常供应器。技术性非空检查遵循技术失败规则。 <!-- JAVA-REQUIRE-NONNULL-SCOPE-001 -->
- **强制 · 主题**：`Require.satisfies` 的谓词必须无副作用，仅依赖当前 `value`、不可变的 `static final` 常量、类字面量和仅由当前值派生的不可变值。null 直接判定失败。 <!-- JAVA-REQUIRE-VALID-PURITY-001 -->
- **强制 · 主题**：跨变量或依赖外部状态的判断使用显式守卫。 <!-- JAVA-CROSS-VARIABLE-GUARD-001 -->
- **强制 · 主题**：选择集合检查方法必须区分容器非 null、非空、元素非 null 与唯一性，遵循下表；不得以其中一项代替其他约束。 <!-- JAVA-REQUIRE-COLLECTION-CONTRACT-001 -->

| 方法 | 检查范围 | 空容器及返回结果 |
| --- | --- | --- |
| `Require.notEmpty` | 容器非 null 且至少有一个元素，不检查元素非 null | 拒绝空容器；返回原容器 |
| `Require.noNulls` | 容器和元素非 null；Map 同时检查 key/value | 允许空容器；返回原容器 |
| `Require.noDuplicates` | 容器、元素非 null，元素不重复 | 允许空容器；返回可变 Set |
| 带 `keyMapper` 的 `noDuplicates` | 容器、元素和映射结果非 null，映射键不重复 | 允许空容器；返回可变 Map |

以上方法的异常供应器覆盖各自的结构校验失败；返回结果不等于已完成不可变防御性复制。

- **强制 · 主题**：技术性元素非空检查必须同时覆盖 Map 的 key/value，失败使用匹配语义的技术异常；不得以技术完整性检查代替业务有效性检查。 <!-- JAVA-COLLECTION-NULL-EXCEPTION-001 -->
- **默认 · 主题**：已使用 `framework-kernel`，且元素或 Map key/value 非空确为业务契约时，优先使用 `Require.noNulls` 的业务异常供应器重载；额外业务约束另行保证。 <!-- JAVA-REQUIRE-COLLECTION-BUSINESS-GUARD-001 -->
- **强制 · 主题**：业务要求拒绝重复项时，必须检查唯一性，不得以 Set 转换的静默去重代替。 <!-- JAVA-COLLECTION-DUPLICATE-REJECTION-001 -->
- **强制 · 主题**：不得假定异常供应器会转换回调异常；`Require` 的谓词、`keyMapper` 及 `NullSafe` 的 consumer 自身抛出的异常原样传播。 <!-- JAVA-VALIDATION-CALLBACK-EXCEPTION-001 -->

**NullSafe 与容器契约**

- **强制 · 主题**：只有 null 与空容器均有效且语义等价时，才使用 `NullSafe.visit` 或 `copyTo*`。已保证非 null 的输入直接遍历或复制。 <!-- JAVA-CONTAINER-NULL-SEMANTICS-001 -->
- **强制 · 主题**：`NullSafe` 的异常供应器只处理 null 元素或 Map 的 null key/value，不负责拒绝 null 容器。业务性元素检查必须提供业务异常供应器；默认技术异常仅适用于契约接受框架错误码的场景。 <!-- JAVA-NULLSAFE-EXCEPTION-SCOPE-001 -->
- **默认 · 主题**：已依赖 framework-core，满足本节 NullSafe 适用条件且异常语义匹配时，需要不可变浅拷贝优先使用 `NullSafe.copyTo*`；保留输入迭代顺序时使用 `copyToOrdered*`。方法已检查元素非 null，无需重复调用 `Require.noNulls`；Set 复制会去重。 <!-- JAVA-NULLSAFE-COPY-SELECTION-001 -->

- **强制 · 主题**：`NullSafe.visit` 先校验 consumer 非 null，再遍历非 null 容器。复制方法可省略 consumer，并将 null 容器复制为空。 <!-- JAVA-NULLSAFE-CALLBACK-CONTRACT-001 -->

- **强制 · 主题**：构造器的集合和 Map 参数默认拒绝 null。允许 null 时，在 Javadoc 的 `@param` 标明处理语义与适用条件。使用 `NullSafe` 须符合该参数契约。 <!-- JAVA-CONSTRUCTOR-CONTAINER-NULLABILITY-001 -->

**检查责任边界**

- **默认 · 主题**：API 请求的字段形态优先用 Jakarta Bean Validation 校验。只有公开契约承诺业务错误语义时，才返回相应业务错误。执行位置按检查内容决定。 <!-- JAVA-VALIDATION-API-001 -->
- **强制 · 主题**：依赖领域状态、持久化数据或用例上下文的规则由 application 或 domain 校验，不得前移到协议绑定层。 <!-- JAVA-VALIDATION-LAYER-001 -->

## 异常与消息

异常分类遵循[显式检查](#显式检查)的失败语义规则。错误类型及标准消息遵循[服务错误码最佳实践](bp_error_codes.md#错误码)。`framework-kernel` 的 `BaseException` 是密封类，仅允许 `BizException` 和 `TechException` 直接继承。
业务错误的中文模板及稳定性遵循[服务错误码最佳实践](bp_error_codes.md#错误码)。

- **强制 · 基础**：意外 NPE 须作为程序缺陷定位和修复。统一异常边界可记录诊断并返回系统失败，禁止将其映射为业务拒绝。 <!-- JAVA-NPE-DEFECT-001 -->
- **强制 · 基础**：`FrameworkError` 等框架通用技术错误的默认消息、工程自行声明的技术诊断消息和 Bean Validation 提示使用英文；第三方原始异常消息不受此语言约束。 <!-- JAVA-EXCEPTION-LANGUAGE-001 -->
- **强制 · 基础**：调用方以稳定业务错误码判断业务结果，任何异常 message 都不得作为稳定业务协议解析。 <!-- JAVA-EXCEPTION-PROTOCOL-001 -->
- **强制 · 主题**：在统一边界按来源处理校验失败。外部入参违约返回约定的参数错误。返回值违约、约束声明或校验配置错误按服务端缺陷处理。允许直接生成错误响应，无需先重抛框架异常。 <!-- JAVA-BEAN-VALIDATION-EXCEPTION-001 -->
- **强制 · 主题**：服务自定义业务异常（如表达业务拒绝的 `DomainException`、`ApplicationException`）必须继承 `BizException`，传入 `BizError` 和可选的异常原因。`getMessage()` 与 `getErrorMessage()` 均返回该业务错误定义的消息。 <!-- JAVA-BUSINESS-EXCEPTION-BASE-001 -->
- **强制 · 主题**：服务自定义技术异常必须继承 `TechException` 并传入 `TechError`。`FrameworkException` 是框架提供的技术异常。已有 JDK 或第三方异常按既有契约处理，无需统一包装。 <!-- JAVA-TECHNICAL-EXCEPTION-BASE-001 -->
- **强制 · 主题**：统一异常处理边界按 `BizException` 和 `TechException` 分支识别业务拒绝与技术失败。不得只识别 `FrameworkException` 就将其余 `BaseException` 视为业务拒绝。 <!-- JAVA-EXCEPTION-BOUNDARY-001 -->
- **强制 · 主题**：将 `BaseException` 转为外部响应时，使用异常保存的 `getErrorCode()` 和对外消息 `getErrorMessage()`。技术异常的对外消息取自 `TechError` 的标准消息；`getMessage()` 可包含内部诊断，仅供受控诊断使用，禁止直接对外返回。 <!-- JAVA-EXCEPTION-RESPONSE-001 -->
- **默认 · 主题**：将 `BaseException` 转为框架响应时优先使用 `Result.failure(exception)` 或 `PageResult.failure(exception)`，避免手工提取错误码和消息。 <!-- JAVA-EXCEPTION-RESULT-001 -->
- **强制 · 主题**：表达领域规则或领域有效性的守卫抛出对应领域的 `DomainException`，不得使用 `IllegalArgumentException`、`IllegalStateException` 等通用异常替代；领域内部的程序错误或技术性前置条件仍按技术异常处理。 <!-- JAVA-DOMAIN-GUARD-001 -->
- **强制 · 主题**：每个领域的 `DomainException` 必须提供 `invalidEntityId()` 静态工厂方法，用于领域实体 ID 有效性校验失败；对应 `DOMAIN_ENTITY_ID_INVALID` 的码位仅由[服务错误码最佳实践](bp_error_codes.md#错误码)定义。 <!-- JAVA-DOMAIN-EXCEPTION-FACTORY-001 -->
- **强制 · 基础**：异常按契约处理、转换或继续传播，不得静默吞掉；日志要求遵循[日志与敏感数据最佳实践](bp_logging.md#日志与敏感数据)。 <!-- JAVA-EXCEPTION-003 -->
