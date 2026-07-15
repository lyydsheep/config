# 05. 控制结构

## 目录

- 5.1 if
- 5.2 for
- 5.3 range
- 5.4 switch
- 5.5 return
- 5.6 goto
- 5.7 分支选择

## 5.1 if

### 接受初始化语句

### CONTROL-001【推荐】在 if 初始化语句中建立局部变量

推荐在 if 初始化语句中建立仅供判断使用的局部变量：

```go
if err := file.Chmod(0664); err != nil {
    return err
}
```

### 判断顺序

### CONTROL-002【推荐】比较时变量在左、常量在右

if 对两个值进行判断时，推荐将变量放在左侧、常量放在右侧，与 Go 社区常见写法保持一致。

```go
// 不要采用这种方式
if nil != err {
    // error handling
}

// 不要采用这种方式
if 0 == errorCode {
    // do something
}

// 而要采用下面的方式
if err != nil {
    // error handling
}

// 而要采用下面的方式
if errorCode == 0 {
    // do something
}
```

### bool 类型判断

### CONTROL-003【推荐】直接判断 bool 变量

对于 bool 类型的变量，推荐直接进行真假判断，不与 `true` 或 `false` 比较：

```go
var allowUserLogin bool

// 不要采用这种方式
if allowUserLogin == true {
    // do something
}

// 不要采用这种方式
if allowUserLogin == false {
    // do something
}

// 而要采用下面的方式
if allowUserLogin {
    // do something
}

// 而要采用下面的方式
if !allowUserLogin {
    // do something
}
```

## 5.2 for

### CONTROL-004【推荐】在 for 中使用短声明

推荐采用短声明建立 for 循环的局部变量：

```go
sum := 0
for i := 0; i < 10; i++ {
    sum += 1
}
```

## 5.3 range

### CONTROL-005【必须】只使用 key 时省略 value

range 只需要第一项 key 时，必须省略第二项：

```go
for key := range m {
    if key.expired() {
        delete(m, key)
    }
}
```

### CONTROL-006【必须】只使用 value 时忽略 key

range 只需要第二项 value 时，必须把第一项置为下划线：

```go
sum := 0
for _, value := range array {
    sum += value
}
```

## 5.4 switch

### CONTROL-007【必须】需要兜底的 switch 包含 default

未匹配值需要兜底处理时，`switch` 必须包含 `default`。有意枚举当前已知值、希望新值在测试或审查中暴露，或者未匹配时无需任何行为的 `switch` 可不写 `default`，但意图应当清晰。

```go
switch os := runtime.GOOS; os {
    case "darwin":
        fmt.Println("OS X.")
    case "linux":
        fmt.Println("Linux.")
    default:
        // freebsd, openbsd, plan9, windows...
        fmt.Printf("%s.\n", os)
}
```

## 5.5 return

### CONTROL-008【推荐】尽早返回错误

推荐尽早 return，一旦有错误发生马上返回：

```go
f, err := os.Open(name)
if err != nil {
    return err
}
defer f.Close()

d, err := f.Stat()
if err != nil {
    return err
}
codeUsing(f, d)
```

### CONTROL-009【推荐】使用 early return 减少分支耦合

通过 early return 把两端代码从逻辑上解耦：

```go
// 不要这样写
if !needContinue {
    doA()
    return
} else {
    doB()
    return
}

// 应该这样写
if !needContinue {
    doA()
    return
}

doB()
return
```

## 5.6 goto

### CONTROL-010【必须】业务代码禁止使用 goto

业务代码禁止使用 goto。

### CONTROL-011【推荐】框架或底层代码避免使用 goto

框架或底层源码推荐尽量不使用 goto。

## 5.7 分支选择

### CONTROL-012【推荐】同一判定维度超过两个分支时使用 switch

围绕同一值或同一判定维度存在三个及以上互斥分支时，推荐使用 `switch`。各分支判定条件异质、存在明显的 early return，或 `if` 更容易表达时可继续使用 `if`。

### CONTROL-013【推荐】不超过两个分支时使用 if-else

分支不超过两个时推荐使用 `if-else`。

### CONTROL-014【推荐】使用快速返回或 continue 减少嵌套

推荐使用快速返回或 `continue` 减少嵌套。

### CONTROL-015【推荐】内联一次性临时变量

推荐减少一次性临时变量，将其内联到 `return` 或函数调用中。
