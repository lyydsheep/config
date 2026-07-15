# 08. 单元测试

## 目录

- 8.1 命名规范
- 8.2 测试要求
- 8.3 mock 规范
- 8.4 测试数据
- 8.5 表格驱动测试
- 8.6 HTTP 单元测试
- 8.7 依赖资源的测试

## 8.1 命名规范

### TEST-001【必须】测试文件使用 `_test.go` 后缀

单元测试文件名必须使用 `example_test.go` 形式。

### TEST-002【必须】测试函数以 Test 开头

测试用例函数名必须以 `Test` 开头，如 `TestExample`。

### TEST-003【可选】函数测试名使用 `Test_Foo`

存在 `func Foo` 时，单测函数可以命名为 `func Test_Foo`。

### TEST-004【可选】方法测试名使用 `TestBar_Foo`

存在 `func (b *Bar) Foo` 时，单测函数可以命名为 `func TestBar_Foo`。

### TEST-005【必须】限制测试函数名中的下划线

测试函数名中的下划线只能用于前述函数或方法命名形式。

### 文件位置

### TEST-006【必须】测试文件与被测文件同级

测试文件必须放在待测试文件的同级目录。

### TEST-007【必须】测试文件沿用被测文件名

测试文件名必须为待测试文件名加 `_test.go`。

### TEST-008【推荐】外部测试使用 `_test` 包

仅测试导出 API 时，包名推荐为被测试包名加 `_test` 后缀。

### TEST-009【可选】内部测试使用被测试包名

需要测试复杂内部方法时，可以使用与被测试包相同的包名。

### 行数限制

### TEST-010【推荐】测试文件不超过 1600 行

单测文件推荐不超过 1600 行；超过时应按被测行为或场景拆分。

### TEST-011【推荐】测试函数不超过 160 行

单测函数推荐不超过 160 行；表格数据或大量简单用例可作为例外，但主体流程应保持易读。

### TEST-012【必须】测试代码遵循其他普通代码规范

测试代码的圈复杂度、列数限制、import 分组等规范必须与普通代码一致。

## 8.2 测试要求

### TEST-013【必须】重要导出函数先编写测试

每个重要的导出函数都必须先编写测试用例。

### TEST-014【必须】测试与生产代码一同提交

测试用例必须和生产代码一起提交，以便回归测试。

### TEST-015【推荐】测试辅助结构体不导出

单测文件中的结构体定义应尽量不导出。

### TEST-037【可选】测试文件中的导出函数省略注释

测试文件中的导出函数可以没有注释。

## 8.3 mock 规范

### 基础组件

### TEST-016【推荐】存储访问使用可替换抽象

业务代码需在单元测试中替换存储依赖时，推荐通过 store、repository 或等价接口抽象访问存储，并为该抽象提供测试替身。

### TEST-017【可选】RPC mock 使用 gomock

项目需要生成 RPC mock 且没有统一 mock 框架时，可使用 [gomock](https://github.com/golang/mock/) 作为基础组件。项目已统一其他框架时应遵循项目约定。

### TEST-018【可选】使用 testify/assert 断言

项目没有统一断言方式时，可使用 `github.com/stretchr/testify/assert`。也可使用标准库 `testing` 直接断言或遵循项目已有约定。

### 禁用方式

### TEST-019【必须】禁止运行时函数地址替换 mock

禁止基于运行时函数地址替换的 function mock 做法：

  - 需要禁用 golang 的函数内联优化，使用麻烦
  - 在并发场景会运行不正常
  - 实现方式过于 trick，不能保证在后续开源技术发展中保持稳定

### TEST-020【推荐】无外部依赖时不使用 mock

没有网络、存储、时钟或其他需要隔离的外部依赖时，推荐直接测试真实逻辑，不为了使用 mock 而添加 mock，以免降低测试强度。

### 项目内 RPC mock 规范

以下规则仅适用于采用“集中外部 RPC 接口 + 生成 mock”组织模型的项目。

### TEST-021【推荐】集中声明 server 的外部 RPC 接口

每个 server 内推荐使用一个 interface 集中声明所有对外 RPC，如 `API`、`External`、`ExternalRPC`。

```go
// API 用到的外部 rpc 接口实例，明确在此列出
type API interface {
    meta.GetMetaAPI
    aff.GetUserInfoAPI
    b05.QueryAPI
    transowner.TransNewDirectAPI
    notify.SendAPI
}

// DefaultAPI 默认的API
type DefaultAPI int

// NewAPI 创建API对象
func NewAPI() *DefaultAPI {
    return new(DefaultAPI)
}

// QuerySimpleDocInfo 简单查询文档信息
func (api *DefaultAPI) QuerySimpleDocInfo(ctx context.Context, headerUID uint64,
    docIDList []*docs.DocId) ([]*docs.DocInfo, error) {
    return b05.QuerySimpleDocInfo(ctx, headerUID, docIDList)
}
```

### TEST-022【推荐】RPC interface 定义放在 wrapper 中

每个 RPC 的 interface 定义必须放在 wrapper 中，避免重复定义。

### TEST-023【推荐】为需要 mock 的外部能力提供接口

wrapper package 提供多个对外函数时，推荐只为消费方需要替换或 mock 的能力定义最小接口，不要为每个函数机械地创建单方法接口。

### TEST-024【必须】mock 文件使用 `_mock.go` 后缀

生成的 mock 文件名必须使用 `xxx_mock.go` 格式。

### TEST-025【必须】mock 包名不包含下划线

生成的 mock package 名不得包含 `_`。

### TEST-026【推荐】长 mock 生成命令使用脚本

生成 mock 的命令过长或包含多个步骤时，推荐放入独立脚本或项目任务配置中；简短且稳定的命令可使用 `//go:generate`。

## 8.4 测试数据

### TEST-027【推荐】复杂测试数据放在 testdata

简单单元测试可以在测试代码中构造数据，复杂测试数据推荐放在 Go 工具会忽略的 `testdata` 子目录。

### TEST-028【推荐】测试数据使用约定扩展名

文件形式的输入测试数据推荐使用 `.input` 后缀，预期输出推荐使用 `.golden` 后缀。项目已有其他明确约定时应保持一致。

```go
func TestCRLF(t *testing.T) {
    const input = "testdata/crlf.input"   // must contain CR/LF's
    const golden = "testdata/crlf.golden" // must not contain any CR's

    data, err := ioutil.ReadFile(input)
    if err != nil {
        t.Error(err)
    }
    // ...
}
```

## 8.5 表格驱动测试

### TEST-029【推荐】使用表格驱动测试

表格驱动测试是 golang 官方推崇的测试代码编写方式：

```go
func TestSecondsToUTC(t *testing.T) {
    for _, test := range utctests {
        sec := test.seconds
        golden := &test.golden
        tm := Unix(sec, 0).UTC()
        // ...
    }
}
```

### TEST-030【推荐】表格驱动测试遵循统一模式

表格驱动测试推荐使用包含用例名、输入、预期结果和可选依赖配置的统一模式，例如：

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

### TEST-031【推荐】通过显式依赖注入 mock

需要 mock 依赖时，推荐通过构造函数、接口字段或其他显式依赖注入方式替换实现，不要修改运行时函数地址。

## 8.6 HTTP 单元测试

### TEST-032【必须】HTTP 测试使用 httptest

使用 `net/http` handler 进行单元测试时，必须使用标准库 `net/http/httptest` 或等价的标准测试能力构造请求、记录响应并检查结果。

### 测试 GET 方法

```go
func TestGetRobots(t *testing.T) {
    req, err := http.NewRequest("GET", "/robots", nil)
    if err != nil {
        t.Fatal(err)
    }
    rsp := httptest.NewRecorder()
    handler := http.HandlerFunc(GetRobots)

    handler.ServeHTTP(rsp, req)
    if status := rsp.Code; status != http.StatusOK {
        t.Errorf("handler returned wrong status code: got %v want %v",
            status, http.StatusOK)
    }

    expected := `[{"id":1,"name":"Tom","email":"tom@qq.com"}]`
    if rsp.Body.String() != expected {
        t.Errorf("handler returned unexpected body: got %v want %v", rsp.Body.String(), expected)
    }
}
```

### 测试 POST 方法

```go
func TestCreateRobot(t *testing.T) {
    var json = []byte(`{"id":3,"name":"Shelly","email":"shelly@qq.com"}`)
    req, err := http.NewRequest("POST", "/entry", bytes.NewBuffer(json))
    if err != nil {
        t.Fatal(err)
    }
    req.Header.Set("Content-Type", "application/json")
    rr := httptest.NewRecorder()
    handler := http.HandlerFunc(CreateRobot)

    handler.ServeHTTP(rr, req)
    if status := rr.Code; status != http.StatusOK {
        t.Errorf("handler returned wrong status code: got %v want %v",
            status, http.StatusOK)
    }
}
```

## 8.7 依赖资源的测试（A1 用例）

针对依赖本地资源（如 DB）的测试：

### TEST-033【推荐】资源测试覆盖数据库访问方法

项目包含 SQL、MongoDB、ES 等资源访问时，推荐使用集成测试覆盖关键访问方法，弥补 mock 的不足。

### TEST-034【推荐】提供可重复的测试资源环境

资源测试推荐使用 Docker Compose、Testcontainers 或项目统一的等价方案提供隔离、可重复的测试环境。

### TEST-038【必须】资源测试支持项目标准测试入口

资源测试必须能通过项目文档化的标准测试入口运行。Go 项目必须支持 `go test`；使用 Bazel 的项目还必须支持 `bazel test`。

### TEST-035【可选】使用 testify/suite 组织资源测试

资源测试共享较多初始化和清理逻辑时，可使用 `testify/suite` 组织测试套件：

  - `SetupSuite`：完成数据库和表的初始化
  - `BeforeTest`：完成表的清理以及公共数据的导入

### TEST-036【推荐】通过显式开关控制资源测试

资源测试不适合在所有环境默认运行时，推荐通过环境变量、build tag 或命令行参数显式控制，并在项目文档中说明。

```go
// TestVipStoreA1 vip pkg A1测试入口
func TestVipStoreA1(t *testing.T) {
    if !a1.IsEnabled() {
        return
    }
    suite.Run(t, new(vipTestSuite))
}
```
