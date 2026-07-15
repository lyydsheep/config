# 06. 函数规范

## 目录

- 6.1 函数参数
- 6.2 defer
- 6.3 方法的接收器
- 6.4 代码行数
- 6.5 嵌套
- 6.6 变量声明
- 6.7 魔法数字
- 6.8 函数可读性与简洁

## 6.1 函数参数

### 命名返回

### FUNC-001【推荐】在返回值含义不清时使用命名返回

函数返回相同类型的两个或三个参数，或者从上下文中不清楚结果含义时，推荐使用命名返回。

### FUNC-002【推荐】其他情况避免命名返回

其他情况不建议使用命名返回。

```go
// Parent1 ...
func (n *Node) Parent1() *Node

// Parent2 ...
func (n *Node) Parent2() (*Node, error)

// Location ...
func (f *Foo) Location() (lat, long float64, err error)
```

### 参数规范

### FUNC-003【推荐】参数和返回值以小写字母开头

传入变量和返回变量推荐以小写字母开头。

### FUNC-004【必须】函数参数不超过五个

项目自主设计的函数参数数量不得超过五个。实现外部接口、框架回调、cgo 边界或生成代码而必须保持既定签名时不适用本规则。

### FUNC-028【推荐】函数参数不超过三个

函数参数数量推荐不超过三个。

### FUNC-029【必须】封装过多的函数参数

项目自主设计的函数参数超过 `FUNC-004` 限制时，必须重新划分职责，或将属于同一概念的参数封装到明确命名的参数结构体、options 或等价抽象中。不得仅为减少数量而创建无语义的参数袋。

### FUNC-005【推荐】不传递可推导参数

不传递可以从其他信息推导出的参数。

### FUNC-006【推荐】优先使用值传递

参数尽量使用值传递而非指针传递。

### FUNC-007【必须】引用类型参数不使用指针

map、slice、chan、interface 参数不得使用指针传递。

### 命名规范

### FUNC-008【推荐】名称保持简洁

上下文清晰时使用 `client` 而非 `redisClient`。

### FUNC-009【推荐】函数名体现业务场景

函数名应体现业务场景，如 `handleSegmentAudio` 优于 `handleSegment`。

### FUNC-010【推荐】数据转换优先使用纯函数

数据转换函数应只依赖入参，不依赖外部状态。

## 6.2 defer

### 资源管理

### FUNC-011【必须】获取资源后立即安排释放

成功获取需要管理的资源后，必须紧跟 defer 安排释放。

### FUNC-030【必须】确认资源获取成功后再 defer

必须先判断获取资源是否出错，再 defer 释放资源。

```go
resp, err := http.Get(url)
if err != nil {
    return err
}
// 如果操作成功，再 defer Close()
defer resp.Body.Close()
```

### FUNC-012【必须】禁止在循环体中直接使用 defer

不得在循环体中直接使用 defer，以免资源累积到函数结束才释放；应提取函数或使用立即调用函数缩小 defer 作用域。

```go
// 不要这样使用
func filterSomething(values []string) {
    for _, v := range values {
        fields, err := db.Query(v)
        if err != nil {
            // xxx
        }
        defer fields.Close() // 禁止！资源会累积到函数结束才释放
        // 继续使用 fields
    }
}

// 应当使用如下的方式：
func filterSomething(values []string) {
    for _, v := range values {
        func() {
            fields, err := db.Query(v)
            if err != nil {
                // ...
            }
            defer fields.Close()
            // 继续使用 fields
        }()
    }
}
```

### 锁的释放

### FUNC-013【必须】使用 defer 释放锁

锁需要持有到当前函数或闭包返回时，必须立即使用 defer 安排释放，避免分支遗漏解锁。为缩小临界区而需要更早解锁时可显式释放，但解锁点必须单一且清晰：

```go
// 推荐
i.l.Lock()
defer i.l.Unlock()

var err error
ip, err = getNetIP(cardName)
if err != nil {
    return "127.0.0.1"
}

i.m[cardName] = ip
return ip
```

## 6.3 方法的接收器

### FUNC-014【推荐】接收器使用类型名首字母

推荐以类型名第一个英文首字母的小写作为接收器名称。

### FUNC-015【推荐】长方法使用多字符接收器名

方法超过 20 行时，接收器不推荐使用单字符名称。

### FUNC-016【必须】禁止混淆性的接收器名

接收器不得命名为 `me`、`this`、`self`。

## 6.4 代码行数

### FUNC-017【必须】文件不超过 800 行

普通文件长度不得超过 800 行，超过时必须考虑拆分文件。

### FUNC-018【推荐】函数不超过 80 行

普通函数长度推荐不超过 80 行，从函数签名左括号下一行到右括号上一行计算，包括代码行、注释行和空行。

单测文件和单测函数的行数限制分别为 1600 行和 160 行；圈复杂度、列数限制、import 分组等其他规范与普通文件一致。

## 6.5 嵌套

### FUNC-019【必须】嵌套不超过四层

**嵌套深度不能超过 4 层**，超过应通过提取子函数、early return 等方式重构：

```go
// AddArea 添加成功或出错
func (s *BookingService) AddArea(areas ...string) error {
    s.Lock()
    defer s.Unlock()

    for _, area := range areas {
        for _, has := range s.areas {
            if area == has {
                return srverr.ErrAreaConflict
            }
        }
        s.areas = append(s.areas, area)
        s.areaOrders[area] = new(order.AreaOrder)
    }
    return nil
}

// 建议调整为这样：
func (s *BookingService) AddArea(areas ...string) error {
    s.Lock()
    defer s.Unlock()

    for _, area := range areas {
        if s.HasArea(area) {
            return srverr.ErrAreaConflict
        }
        s.areas = append(s.areas, area)
        s.areaOrders[area] = new(order.AreaOrder)
    }
    return nil
}

// HasArea ...
func (s *BookingService) HasArea(area string) bool {
    for _, has := range s.areas {
        if area == has {
            return true
        }
    }
    return false
}
```

## 6.6 变量声明

### FUNC-020【推荐】变量就近声明

变量声明尽量放在变量第一次使用前面，**就近原则**。

## 6.7 魔法数字

### FUNC-021【必须】使用命名量替代魔数

魔数应使用常量或变量做替代。

**魔数的特征**：

- 缺乏解释或命名的表示相同含义的独特数值，对读者来说难以理解
- 在程序中出现多次，当数值改变时可能要改不只一个地方

```go
// 不要
total := 1.05 * price

// 应改写为
const TaxRate = 0.05
total := (1.0 + TaxRate) * price
```

### 命名量的代价

正确使用命名量替代魔数可以改善可读性，但也存在代价：

- 命名量与使用处距离很远，会破坏代码的局部性
- 可能使代码更加冗长
- 可能使代码运行更慢（从编译时计算变成运行时计算）

### 不视为魔数的场景

只要在上下文中能让人一眼明白其含义，且基本没有改变的可能，就不被认为是魔数：

```go
d = b*b - 4*a*c              // 一元二次方程判别式公式中的 4
if x%2 == 0 {}               // 中的 2
for i := 0; i < max; i += 1  // 中的 0 和 1
os.Exit(1)                   // 表示程序错误的 1
scn.Buffer(nil, 10<<20)      // 中的 10<<20
strings.Index(s, ":") == -1  // 中的 ":" 和 -1
```

## 6.8 函数可读性与简洁

### FUNC-022【必须】注释复杂状态流转

复杂状态流转必须在关键步骤前添加注释，说明做什么和为什么。

### FUNC-023【推荐】提取可独立命名的长逻辑

具有清晰输入输出且可独立命名的逻辑超过 20 行时，推荐提取为独立函数。

### FUNC-024【推荐】核心业务函数只负责编排

核心业务函数应只负责流程编排，将细节封装在子函数中。

### FUNC-025【推荐】避免冗余防御性判断

上下文已有明确契约保证安全时，推荐不添加冗余防御性 `if`。边界层、不可信输入和并发状态检查不属于冗余判断。

### FUNC-026【推荐】生成代码保持紧凑

生成代码应保持紧凑，逻辑块间仅保留必要的单行间隔。

### FUNC-027【推荐】函数内部避免多余空行

函数内部不得有多余空行；逻辑步骤紧凑排列，只在分隔大的逻辑段落时添加空行。
