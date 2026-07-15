# 07. 依赖管理

## 目录

- 7.1 Go modules
- 7.2 代码提交
- 7.3 应用服务
- 7.4 主干开发

## 7.1 go modules

### DEP-001【必须】使用 Go modules

作为独立 module 构建和发布的现代 Go 项目必须使用 Go modules。标准库源码树、被其他构建系统管理的嵌入式源码或仅用于文档的独立片段不适用本规则：

```bash
go mod init git.woa.com/group/myrepo
```

## 7.2 代码提交

### DEP-002【推荐】module path 使用组织统一前缀

组织内部工程推荐使用组织统一、可解析的代码托管前缀，如 `<git-host>/<group>/<repo>`，方便其他项目引用。对外发布的 module 应使用其公开的规范 import path。

### DEP-003【推荐】Go modules 项目不提交 vendor

使用 Go modules 管理依赖的项目推荐不提交 vendor 目录。

### DEP-004【必须】提交 go.sum

使用 Go modules 管理依赖的项目必须提交 `go.sum`，不得把它加入 `.gitignore`。

## 7.3 应用服务

### README

### DEP-005【推荐】应用服务提供 README

应用服务接口推荐提供 `README.md`，其中建议包括：

- 服务基本描述
- 使用方法
- 部署时的限制与要求
- 基础环境依赖（如最低 Go 版本、最低外部通用包版本等）

### 接口测试

### DEP-006【必须】应用服务提供接口测试

应用服务必须提供接口测试。

## 7.4 主干开发

### DEP-007【推荐】单次 Code Review 不超过 500 行

每次提交 Code Review 的代码推荐不超过 500 行，便于 reviewer 快速看完且不漏看。

- 超过 500 行 reviewer 只能大概浏览，无法仔细审查
- 调整 500 行代码内的逻辑比调整 3000+ 行容易得多，降低的负担是一到两个数量级
- 有问题在刚出现时就调整，不给作者带来大的修改负担
