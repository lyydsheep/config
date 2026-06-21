# Go 通用代码编写规范

> 适用于任何 Go 项目的通用编码规范与架构实践经验。

---

## 一、代码格式化

### import 分组顺序（强制）

编辑 Go 文件后必须依次执行 `gofmt` 与 `gci`，按以下顺序分组：

1. 标准库
2. 空行
3. 内部包（项目模块前缀）
4. 空行
5. 第三方包

示例命令：

```bash
gofmt -w "$FILE_PATH"
gci write -s standard -s blank -s "prefix(<your-module-prefix>)" -s blank -s default --custom-order "$FILE_PATH"
```

建议配置为编辑器保存钩子或 PostToolUse hook 自动执行。

---

## 二、分层架构

### 标准目录结构

```
config/    按环境(dev/test/prod)组织
entity/    实体定义、业务实体和常量
logic/     业务逻辑层，核心业务编排
repo/      数据访问层，DB/Cache/RPC 封装
service/   服务接口实现层，实现协议接口
main.go    服务入口
```

### 分层职责（严格遵守）

#### Service 层（只做 5 件事，不处理业务逻辑）

1. **参数校验**（合法性、边界、必填项）
2. **上下文设置**（注入业务上下文到 ctx）
3. **逻辑委托**（调用 logic 层）
4. **错误转换**（包装为 RPC/HTTP 错误）
5. **监控上报**（指标埋点）

结构示例：`cgiImpl` 包含 logic 接口，通过 `newCGIImpl` 构造。

#### Logic 层（业务规则唯一真实来源）

- **业务编排**：调用多个 Repo 接口
- **依赖注入**：`Impl` 结构体组合所有 Repo 接口，`New()` 初始化
- **权限校验**：调用权限服务
- **复杂查询**：使用策略模式

#### Repo 层

- 封装 DB/Cache/RPC 细节，**不做业务过滤**（过滤逻辑上浮到 Logic）
- SQL 构建：使用 SQL 构建器（如 `go-sqlbuilder`），**禁止手写 SQL 字符串**
- 数据转换：DB 模型 ↔ Proto/业务模型（含解压缩、反序列化）
- 接口定义：`Reader`/`Writer` 接口 + `//go:generate mockgen` 生成 Mock
- 查询条件：Option 模式 `type Option func(*sqlbuilder.SelectBuilder)`

### 分层复用策略

1. 高层方法返回值满足需求 → 直接调用高层
2. 需要中间处理且高层已丢失原始结构 → 下沉到底层原子方法重新编排
3. **禁止反向解析**：严禁对展示层数据反序列化或正则解析以复用高层接口
4. 允许 < 30 行代码重复换取层级解耦，**禁止不合理跨层调用**

### 通信协议

服务间通信优先 RPC，避免使用 CGI/HTTP 内调。

---

## 三、Proto / 接口定义规范

- **包名**：使用清晰的层级命名（`<org>.<project>.<module>.<name>`）
- **错误码**：使用 `enum ErrCode` 定义，**优先复用通用错误码**
- **路由**：通过框架 option 声明，避免散落在代码中
- **鉴权**：通过 option 声明，统一拦截

---

## 四、函数签名与命名

- **参数上限 3 个**：超过 3 个时封装到 `Context` 或 `Option` 结构体；不传可推导出的参数
- **命名简洁**：上下文清晰时用 `client` 而非 `redisClient`
- **上下文感知**：函数名体现业务场景，`handleSegmentAudio` 优于 `handleSegment`
- **纯函数优先**：数据转换函数只依赖入参，无外部状态

---

## 五、控制流与错误处理

### 控制流

- 分支 > 2 → 必须用 `switch`；≤ 2 → `if-else`
- 快速返回 / `continue` 减少嵌套
- 减少一次性临时变量，内联到 `return` 或函数调用中
- **函数内部不要有多余空行**：逻辑步骤紧凑排列，只在分隔大的逻辑段落时加空行

### 错误处理

- **禁止静默失败**：忽略错误必须加注释说明原因
- **Goroutine 必须记录错误**：禁止 Fire-and-Forget without Logging
- **业务层错误统一使用框架错误包**（如 trpc 的 `errs.Newf`），**禁止用 `fmt.Errorf`** 包装业务错误
- 错误码优先使用 pb 定义的 `ErrCode`：`errs.Newf(int(pb.ErrCode_ERR_XXX), "msg: %v", err)`
- 日志必须带 ctx：`log.ErrorContextf(ctx, ...)` / `log.InfoContextf(ctx, ...)`

---

## 六、并发选型

| 场景 | 选型 |
|------|------|
| 固定 2-3 个并发步骤 | `trpc.GoAndWait` 或类似封装 |
| 可变/大量并发任务（列表元素） | 带上限的并发池（如 `async.GoAndWaitWithLimit`，建议上限 50），防 goroutine 膨胀 |

**核心原则**：

- 永远不要无上限地启动 goroutine 处理可变数量的任务
- goroutine 必须有错误捕获和日志记录
- 共享状态必须有同步保护或使用 channel

---

## 七、变更安全性

- 新配置项在 `New()` 中设置合理默认值（**Safe Fallback**）
- **重构大函数**：提取新函数 → 替换调用，**不直接改原函数**
- 新增字段优先增量兼容，避免破坏现有调用方

---

## 八、代码可读性与简洁

- 复杂状态流转必须在关键步骤前加注释（**做什么 + 为什么**）
- 逻辑有清晰输入输出且可独立命名（> 20 行）→ 提取为独立函数
- 核心业务函数只负责流程编排，细节封装在子函数
- 上下文已保证安全时，**不加冗余防御性 `if`**
- 生成代码保持紧凑，逻辑块间仅保留必要单行间隔

---

## 九、配置与常量管理

### 决策树

| 类型 | 位置 |
|------|------|
| 业务参数 | `config.yaml` + `config.go` |
| 协议约定 | `public const` |
| 内部技术细节 | `private const` |

### 规范

- 配置按业务领域**模块化分组**，禁止平铺（推荐 `Config.FormRecords.CollectLimit`）
- **魔法值零容忍**：逻辑代码中的字符串字面量和数字（`0`/`1`/`""` 除外）必须先提取为 `const`
- 业务阈值、窗口大小、限制数量等必须通过 `config` 包加载，**禁止硬编码**

---

## 十、数据处理

- 遍历流式数据时，"当前组状态"变量必须在数据变更时**立即更新**，禁止依赖循环后隐式计算
- 循环收尾逻辑（< 5 行且稳定）→ 直接重复代码，保持线性阅读
- 业务判断在数据**最原始状态**（Entity/PO）完成，**数据转换是最后一步**
- 获取统计特征时先检查数据集是否已排序，直接利用，**禁止重新遍历**

---

## 十一、RPC 调用规范

### 染色选项透传（必须）

```go
// 所有 RPC 调用都必须透传染色选项，否则测试流量会污染生产环境
client.Method(ctx, req, dnaming.DyeingOptions(ctx)...)
```

### 防御性判断

Repo 层空判断：仅当 Logic 层已通过筛选保证传入数据非空时才可省略；否则必须保留。

---

## 十二、单元测试规范

### 文件位置与命名

- 与被测文件**同目录**
- 文件名 `_test.go` 后缀
- 函数名 `Test` 开头

### 框架栈

- 基础：`testing`
- 断言：`github.com/stretchr/testify/assert`
- Mock:`github.com/golang/mock/gomock`

### 表驱动测试模式（强制）

```go
func TestImpl_Function(t *testing.T) {
    ctrl := gomock.NewController(t)
    defer ctrl.Finish()

    tests := []struct {
        name     string
        req      *pb.Request
        want     *pb.Response
        wantErr  bool
        mockFunc func(*Impl)
    }{
        {
            name: "正常场景",
            req:  &pb.Request{ /* ... */ },
            want: &pb.Response{ /* ... */ },
            mockFunc: func(i *Impl) {
                mockReader := record.NewMockReader(ctrl)
                mockReader.EXPECT().
                    Read(gomock.Any(), gomock.Any()).
                    Return(nil, nil)
                i.recordReader = mockReader
            },
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            i := &Impl{}
            if tt.mockFunc != nil {
                tt.mockFunc(i)
            }
            got, err := i.Function(context.Background(), tt.req)
            if tt.wantErr {
                assert.Error(t, err)
            } else {
                assert.Nil(t, err)
                assert.Equal(t, tt.want, got)
            }
        })
    }
}
```

### Mock 注入方式

在 `mockFunc` 中创建 Mock 并替换 `Impl` 的接口字段（基于结构体组合的依赖注入）。

---

## 十三、依赖注入与构造

- 构造函数统一命名为 `New()`，返回接口或具体类型
- 所有外部依赖（Repo、RPC Client、Cache）通过结构体字段注入
- 禁止在业务函数内部直接 `new` 客户端或读取全局变量
- 配置在 `New()` 内消费一次，运行时不再读取（除非热更新场景）

---

## 十四、监控与可观测

- 关键业务路径必须有指标埋点（QPS、延迟、错误率）
- 日志分级清晰：`Debug` / `Info` / `Warn` / `Error`，**所有日志必须带 ctx**
- 错误日志必须包含足够上下文（关键 ID、入参摘要、错误链）

---

## 十五、提交前检查清单

- [ ] `gofmt` + `gci` 已格式化
- [ ] 单元测试覆盖核心路径，全部通过
- [ ] 无魔法值，常量已提取
- [ ] 错误统一用框架错误包，错误码已定义
- [ ] 日志带 ctx，关键路径有指标
- [ ] RPC 调用透传染色选项
- [ ] 无未使用的 import / 变量
- [ ] 函数参数 ≤ 3，超出已封装为 Option/Context
- [ ] 分层职责清晰，无跨层调用
- [ ] 构建文件已更新（如使用 Bazel：`make buildfile`）
