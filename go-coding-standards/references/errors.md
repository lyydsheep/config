# 04. 错误处理

## 目录

- 4.1 error 处理
- 4.2 panic 处理
- 4.3 recover 处理
- 4.4 其他错误处理规范
- 4.5 程序错误 vs 逻辑错误

阅读 https://go.dev/doc/effective_go#errors 学习 Go 错误处理机制的设计。

## 4.1 error 处理

### 基本规则

### ERROR-001【必须】处理或明确忽略返回的 error

函数返回的 `error` 必须被处理，或者将返回值赋给 `_` 明确忽略。`defer xx.Close()` 可以不用显式处理。

### ERROR-002【必须】将 error 放在返回值末尾

函数有多个返回值时，`error` 必须是最后一个返回值。

```go
// 不要采用这种方式
func do() (error, int) {
}

// 要采用下面的方式
func do() (int, error) {
}
```

### ERROR-003【必须】错误描述不使用结尾标点

错误描述不得使用结尾标点。

### 独立的错误流处理

### ERROR-004【必须】使用独立错误流

必须使用独立的错误流处理错误，禁止 `if err != nil { } else { }` 形式；错误分支应提前返回或继续循环。

```go
// 不要采用这种方式
if err != nil {
    // error handling
} else {
    // normal code
}

// 而要采用下面的方式
if err != nil {
    // error handling
    return // or continue, etc.
}
// normal code
```

如果返回值需要初始化：

```go
x, err := f()
if err != nil {
    // error handling
    return // or continue, etc.
}
// use x
```

### 错误判断独立处理

### ERROR-005【必须】独立判断 error

错误返回的判断必须独立处理，不得与其他变量组合逻辑判断。

```go
// 不要采用这种方式：
x, y, err := f()
if err != nil || y == nil {
    return err // 当 y 与 err 都为空时，调用者会出现错误的调用逻辑
}

// 应当使用如下方式：
x, y, err := f()
if err != nil {
    return err
}
if y == nil {
    return errors.New("some error")
}
```

### 错误生成方式

### ERROR-006【推荐】使用 `errors.New` 创建静态错误

对于不需要格式化的错误，推荐使用 `errors.New("xxxx")`。

### ERROR-007【推荐】使用 `%w` 包装错误

Go 1.13 以上推荐使用 `fmt.Errorf("module xxx: %w", err)` 包装错误。

### ERROR-008【必须】业务错误使用项目统一表示

项目已定义业务错误类型、错误码或框架错误包时，业务层错误必须使用该统一表示，不得绕过。例如，使用 trpc 的项目可使用 `errs.Newf`。项目没有统一业务错误机制时，使用 Go 标准错误链机制。

### ERROR-009【必须】包装业务错误时保留其语义

包装业务错误时必须保留原有错误类型、错误码和错误链。框架错误包提供专用包装 API 时必须使用该 API；使用 Go 标准错误链时，可使用 `fmt.Errorf("...: %w", err)`。不得使用 `%v` 或字符串拼接破坏错误链。

### ERROR-010【推荐】错误码使用统一类型定义

需要对外传递错误码时，推荐在项目的统一类型中定义，避免分散的数字常量。使用 Protobuf 定义 API 契约的项目可使用 Proto `ErrCode`；其他项目可使用自定义有类型常量。

### ERROR-011【必须】错误携带必要上下文

错误必须带上必要上下文信息，包括关键 ID、入参摘要和错误链。

## 4.2 panic 处理

### ERROR-012【必须】禁止用 panic 处理一般错误

不得使用 panic 进行一般的错误处理，应使用 error 和多返回值。

### ERROR-013【可选】使用 panic 断言不变量

可以使用 panic 对不变量（invariant）进行断言。

```go
// 不要对用户输入进行断言，使用错误返回！
v, err := strconv.Atoi(userInputFromKeyboard)
if err != nil {
    panic(fmt.Errorf("invalid user input: %v", err)) // 错误做法
}

// 可以对不变量进行断言
// readText 读取 n 中的文本内容。Node 必须为 TextNode 或 CommentNode。
func readText(n Node) string {
    switch n := n.(type) {
    case *TextNode:
        return n.Text
    case *CommentNode:
        return n.Comment
    default:
        panic(fmt.Errorf("unexpected node type: %T", n))
    }
}
```

### 允许 panic 的场景

### ERROR-014【可选】初始化失败时使用 panic

在 `func init()`、其调用的函数或全局变量初始化所调用的函数中，当初始化失败影响程序运行时，可以使用 panic，如 `regexp.MustCompile`、`template.Must`。

### ERROR-015【必须】限制导出方法 panic

导出的方法一般不得 panic。

### ERROR-027【必须】会 panic 的导出方法使用 `MustXXX` 命名

特殊情况下必须 panic 的导出方法必须使用 `MustXXX` 命名。

### ERROR-028【必须】记录导出方法的 panic 行为

会 panic 的导出方法必须在文档中说明其 panic 行为。

### ERROR-016【推荐】避免使用 `log.Fatal`

不建议使用 `log.Fatal`：log 库必须初始化才可以使用，可能无法正确显示堆栈信息，并可能在 panic 时无法有效保留错误信息。

## 4.3 recover 处理

### ERROR-017【必须】仅在 defer 中调用 recover

recover 必须在 defer 中调用。

### ERROR-018【推荐】业务逻辑避免使用 recover

业务逻辑中一般不需要使用 recover。

### ERROR-019【必须】recover 只捕获明确类型的 panic

recover 必须用于捕获具有明确类型的 panic，禁止滥用 recover 捕获全部类型的异常。

```go
// FatalError 为包内定义的错误类型
type FatalError string

func (e FatalError) Error() string { return string(e) }

func main() {
    defer func() {
        // 注意：recover 返回的是 interface{}，不要假设其是 error，因此不要将返回值命名为 err
        e := recover()
        if e != nil {
            err, ok := e.(FatalError)
            if !ok {
                // 继续抛出不认识的异常
                panic(e)
            }
            // 响应抛出的错误
        }
    }()
    panic(FatalError("错误信息"))
}
```

## 4.4 其他错误处理规范

### ERROR-020【必须】禁止静默失败

忽略错误时必须添加注释说明原因。

### ERROR-021【必须】Goroutine 不得静默丢失错误

Goroutine 中可能失败的操作必须通过返回 channel、errgroup、回调、状态记录或日志中的至少一种方式传递或处理错误。只有明确不会失败或错误已被上层机制统一收集的 Goroutine 才可不单独记录。

### ERROR-022【必须】日志关联请求上下文

当调用链具有 `context.Context` 且日志库支持上下文 API 时，日志必须携带 `ctx`，如 `log.ErrorContextf(ctx, ...)`、`log.InfoContextf(ctx, ...)`。无 `ctx` 或日志库不支持时，必须以结构化字段携带可用的 trace ID、request ID 或等价关联信息；非请求相关且没有关联信息的日志不适用本规则。

### ERROR-023【必须】错误日志携带足够上下文

错误日志必须包含足够上下文，包括关键 ID、入参摘要和错误链。

## 4.5 程序错误 vs 逻辑错误

### ERROR-024【必须】尽早暴露程序错误

程序错误必须在问题最早出现的位置收集必要信息并明确告知开发者，不得掩盖。

### ERROR-025【必须】使用指标监控逻辑错误

长期运行、已接入 metrics 和告警系统的服务中，可被自动识别的逻辑错误必须通过 metrics 统计并设置合理告警。命令行工具、库或尚无 metrics 基础设施的项目不适用本规则，但仍必须通过错误返回、结构化日志或等价机制暴露问题。

### ERROR-026【必须】错误传递不得丢失信息

不得使用会丢失信息的中间 catch 机制再向上传递错误。
