# 01. 代码风格

## 目录

- 1.1 格式化
- 1.2 换行
- 1.3 括号和空格
- 1.4 import 规范
- 完整示例

## 1.1 格式化

### STYLE-001【必须】使用 `gofmt` 格式化

代码都必须用 `gofmt` 格式化。大部分格式问题可以通过 `gofmt` 解决。

### STYLE-016【必须】以 `gofmt` 结果裁定格式

所有格式有关问题都必须以 `gofmt` 的结果为准。

### STYLE-002【推荐】保存时自动格式化

建议配置编辑器保存钩子，保存 Go 文件时自动执行格式化。

如需进一步控制 import 分组顺序，可使用 `goimports` 或 `gci`：

```bash
gofmt -w "$FILE_PATH"
goimports -w "$FILE_PATH"
# 或使用 gci 按指定顺序分组
gci write -s standard -s blank -s "prefix(<your-module>)" -s blank -s default --custom-order "$FILE_PATH"
```

## 1.2 换行

### STYLE-003【推荐】一行代码不超过 120 列

一行代码建议不超过 120 列，超过时使用合理的换行方法换行。

**例外场景**（无需为满足列数而强行换行）：

- 函数签名
- 长字符串文字（如存在 `\n`，考虑使用 raw string literal）
- 注释中的文档链接
- import 模块语句
- 工具生成代码
- struct tag

```go
// 长的函数签名可以超过列数限制，不要在函数签名中为了满足列数换行
func (i *webImpl) GenerateAgentInstallLink(ctx context.Context, req *pb.GenerateAgentInstallLinkRequest) (*pb.GenerateAgentInstallLinkResponse, error) {
    // ...
}

// 长的字符串可以超过列数限制，不要拼接换行
pubkey := "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDPqE4yo8w7lezTpCkTt40whHoubL+0Qhsq1L3hF/lDW8zx1NpFTR9fC1HOqmUXj7tqPVg2xOAH+..."

// 长的多行文本可使用原始字符串字面量
tmpl := `some
long
tedious
template`
```

## 1.3 括号和空格

### STYLE-004【必须】在运算符和操作数之间保留空格

运算符和操作数之间必须保留 `gofmt` 生成的空格。

### STYLE-017【必须】紧凑展示输入参数和数组下标

输入参数或数组下标中的表达式必须保持 `gofmt` 生成的紧凑形式。

## 1.4 import 规范

### STYLE-005【必须】使用 `goimports` 或等价工具处理 import

提交前必须使用 `goimports` 或产生等价结果的工具处理 import，自动添加缺失的 import、删除未使用的 import 并完成格式化。不强制开发者交互式执行特定命令，但最终代码必须通过等价检查。

### STYLE-018【必须】以 `goimports` 规则处理 import

import 的增删、排序和分组必须以项目统一配置下的 `goimports` 输出为准。项目需单独分组内部包时，必须将当前 module path 配置为 local prefix（命令行中使用 `-local`）或使用产生等价分组的工具。

### STYLE-006【必须】按完整导入路径排序 import

同一 import 分组内的依赖包必须按完整 import path 的字典序排列。排序键不是包名、导入别名或路径末段。可以使用 `goimports` 自动完成排序。

### STYLE-007【必须】分隔不同来源的 import

标准库、第三方包和当前项目内部包必须按来源分组，不能混放在同一组中。

### STYLE-019【必须】使用空行分隔 import 分组

不同的 import 分组之间必须使用空行分隔。

### STYLE-020【必须】按 module path 识别项目内部包

以当前 module path 为前缀的 import path 必须识别为项目内部包，无论 module path 是否以域名开头。既不属于标准库、也不以当前 module path 为前缀的包视为第三方包。

### STYLE-008【必须】按固定顺序排列 import 分组

import 分组必须按 `goimports` 配置 local prefix 后的顺序排列：

1. 标准库；
2. 第三方包；
3. 项目内部包（以当前 module path 为前缀）。

匿名 import 不是独立的来源类型；默认归入其 import path 对应的来源分组，也可依 `STYLE-014` 单独分组。

### STYLE-009【可选】细分同一来源的 import

内部包或者第三方包内部可继续按实际情况细分不同子类。

### STYLE-010【必须】禁止使用相对路径 import

import 必须使用完整路径，不得使用相对路径。

```go
// 不要采用这种方式
import (
    "../net"
)

// 应该使用完整的路径引入
import (
    "xxxx.com/proj/net"
)
```

### STYLE-011【必须】仅在必要时使用 import 别名

仅当包名与导入路径名不一致，或者多个包的包名冲突时，才使用 import 别名。包名与导入路径名一致且不存在冲突时，不得使用别名。

### STYLE-012【必须】import 别名遵循包命名规范

import 别名必须遵循包命名规范。

```go
// 合理：包名和路径名不一致
import (
    opentracing "github.com/opentracing/opentracing-go"
)

// 合理：多个相同包名冲突
import (
    "fmt"
    "os"
    "runtime/trace"

    nettrace "golang.org/x/trace"
)

// 不合理：包名和路径名一致且无冲突，不应使用别名
import (
    "fmt"
    "os"

    nettrace "golang.org/x/trace"
)
```

### STYLE-013【可选】使用别名修正不规范的第三方包名

第三方包的包名不符合包命名规范时，可以使用符合规范的 import 别名。

```go
import (
    qzone "git.code.oa.com/trpcprotocol/qqconnect/share_to_qzone"
)
```

### STYLE-014【推荐】为匿名 import 使用独立分组

建议把匿名 import 放在独立的 import 分组中。

### STYLE-015【推荐】为匿名 import 添加说明注释

建议为匿名 import 添加注释，说明其副作用用途，`embed` 内嵌数据除外。

## 完整示例

```go
import (
    // standard package
    "encoding/json"
    "strings"

    // third-party package
    "git.obc.im/obc/utils"
    "git.obc.im/dep/beego"
    "git.obc.im/dep/mysql"
    opentracing "github.com/opentracing/opentracing-go"

    // project package (module path: example.com/myproject)
    "example.com/myproject/controller"
    "example.com/myproject/models"

    // anonymous import package
    // import filesystem storage driver
    _ "git.code.oa.com/org/repo/pkg/storage/filesystem"
)
```
