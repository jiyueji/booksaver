# 参与开发

欢迎提 Issue 和 PR。这个项目的目标是「单二进制、自托管、不依赖外部服务」，改动前请先确认没有引入新的外部依赖。

## 环境

- Go **1.26+**（`go.mod` 里写死了版本，低于它编不过）
- Node **22+**（前端在 `web/`，构建产物 embed 进二进制）
- 不需要 CGO，SQLite 用的是纯 Go 驱动

## 本地跑起来

```bash
# 1. 编前端（产物进 internal/web/dist）
cd web && npm ci && npm run build && cd ..

# 2. 起后端，默认 :8080
go run ./cmd/booksaver
```

首次启动没有管理员时会引导你在网页上创建，也可以直接用环境变量预置：

```bash
BOOKSAVER_ADMIN_USER=admin BOOKSAVER_ADMIN_PASSWORD=你的密码 go run ./cmd/booksaver
```

## 提交前自查

```bash
gofmt -w ./cmd ./internal          # 格式
go vet ./...                       # 静态检查
go test ./...                      # 单测
cd web && npm run build            # 前端能编过
```

前端改动记得顺手看一眼移动端：窄屏下工具栏、弹窗按钮不能溢出。

## 目录结构

```
cmd/booksaver/     入口，子命令（serve / migrate / user / invite / tgsync / version）
internal/
  ├── api/         HTTP 路由与处理器
  ├── store/       SQLite 访问层
  ├── search/      多源聚合与 SSE
  ├── source/      Legado 书源适配
  ├── drive/       网盘驱动（夸克 / 百度 / 115）
  ├── telegram/    电报频道抓取
  └── web/         前端 embed 产物
web/               Vue 3 源码
docs/              截图与快速开始
```

## 提交信息

用 `type: 一句话` 的形式，和现有历史保持一致：

```
feat: 支持导出 EPUB 封面
fix: 转存弹窗只列能用的网盘账号
docs: 快速开始补充反馈入口
```

一个提交只做一件事。修 bug 时如果能补一条测试，优先补。

## PR

- 说明「改了什么、为什么改、怎么验证」
- 涉及 UI 的，附一张截图
- 不要顺手格式化无关文件，diff 越干净越好

## 安全

发现漏洞请不要开公开 Issue，按 [SECURITY.md](SECURITY.md) 里的方式私密上报。
