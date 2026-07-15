# 03. 注释规范

## 目录

- 3.1 包注释
- 3.2 结构体注释
- 3.3 方法注释
- 3.4 变量和常量注释
- 3.5 类型注释

在编码阶段同步写好变量、函数、包注释，注释可以通过 `godoc` 导出生成文档。

### COMMENT-001【必须】为导出名称编写文档注释

程序中每一个被导出的（大写的）名字都必须有文档注释。

非导出类型的方法（`func (*privateType) Method()`）可以没有文档注释。

### COMMENT-002【必须】提交前删除注释掉的代码

所有注释掉的代码在提交 Code Review 前都必须删除；如需保留，必须注释说明保留原因并标明后续处理建议，如删除计划。

## 3.1 包注释

### COMMENT-003【必须】为包编写包注释

每个包都应该有一个包注释（main 包除外）。

main 包不适用此规则。包有多个 Go 文件时，只需在一个文件中提供包注释，一般使用与包同名的文件。

### COMMENT-004【必须】包注释使用标准格式

包注释必须使用 `// Package 包名 包信息描述` 格式，或者等价的块注释格式。

```go
// Package math provides basic constants and mathematical functions.
package math
```

或者使用块注释：

```go
/*
Package template implements data-driven templates for generating textual
output such as HTML.
*/
package template
```

## 3.2 结构体注释

### COMMENT-005【必须】为导出的结构体和接口编写注释

每个需要导出的自定义结构体或者接口都必须有注释说明。

### COMMENT-006【必须】结构体注释放在定义前一行

结构体注释必须简要介绍结构，并放在结构体定义的前一行。

### COMMENT-007【必须】结构体注释以结构体名开头

结构体注释必须使用 `// 结构体名 结构体信息描述` 格式。

### COMMENT-008【必须】注释含义不明确的导出字段

结构体内的可导出成员变量名如果是生僻词或意义不明确的词，必须给出注释，放在成员变量前一行或同一行末尾。

```go
// User 用户结构定义了用户基础信息
type User struct {
    Name  string
    Email string
    // Demographic 族群
    Demographic string
}
```

## 3.3 方法注释

### COMMENT-009【必须】为导出的函数和方法编写注释

每个需要导出的函数或者方法都必须有注释。

### COMMENT-010【必须】函数注释描述功能和调用信息

函数或方法注释必须描述其功能、调用方等信息。

### COMMENT-011【必须】函数注释以函数名开头

函数或方法注释必须使用 `// 函数名 函数信息描述` 格式。

不可导出类型的导出方法可以不注释，但需要质疑该方法可导出的必要性。

```go
// NewAttrModel 是属性数据层操作类的工厂方法
func NewAttrModel(ctx *common.Context) *AttrModel {
    // TODO
}
```

以下常见接口方法可以不写注释：

- `Write` `Read`：常见 IO
- `ServeHTTP`：HTTP 服务
- `String`：打印
- `Unwrap` `Error`：错误处理
- `Len` `Less` `Swap`：排序

## 3.4 变量和常量注释

### COMMENT-012【必须】为导出的常量和变量编写注释

每个需要导出的常量和变量都必须有注释说明。

### COMMENT-013【必须】变量注释放在定义前一行

常量或变量注释必须简要介绍对象，并放在定义前一行。

### COMMENT-014【可选】成组声明使用总说明和行尾注释

大块常量或变量定义可以在前面注释一个总说明，并在每一行末尾添加详细注释。

### COMMENT-015【必须】变量注释使用标准格式

变量注释必须使用 `// 变量名 变量信息描述` 格式，斜线后紧跟一个空格。

```go
// FlagConfigFile 配置文件的命令行参数名
const FlagConfigFile = "--config"

// 命令行参数
const (
    FlagConfigFile1 = "--config" // 配置文件的命令行参数名1
    FlagConfigFile2 = "--config" // 配置文件的命令行参数名2
    FlagConfigFile3 = "--config" // 配置文件的命令行参数名3
    FlagConfigFile4 = "--config" // 配置文件的命令行参数名4
)

// FullName 返回指定用户名的完整名称
var FullName = func(username string) string {
    return fmt.Sprintf("fake-%s", username)
}
```

## 3.5 类型注释

### COMMENT-016【必须】为导出类型和类型别名编写注释

每个需要导出的类型定义（type definition）和类型别名（type aliases）都必须有注释说明。

### COMMENT-017【必须】类型注释放在定义前一行

类型注释必须简要介绍类型，并放在定义前一行。

### COMMENT-018【必须】类型注释以类型名开头

类型注释必须使用 `// 类型名 类型信息描述` 格式。

```go
// StorageClass 存储类型
type StorageClass string

// FakeTime 标准库时间的类型别名
type FakeTime = time.Time
```
