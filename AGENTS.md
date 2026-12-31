# 仓库协作规范

流程、授权、验证和 Git 遵循全局协作规范。修改前依次阅读本文件、[项目地图](PROJECT_MAP.md) 和 [README](README.md)，同步更新本次改动涉及的文档。

## 修改原则

- 这是个人 QQ 机器人 SDK，公共 API 集中在根包 `qbot`，保持 API 简洁、协议明确和向后兼容。
- 相邻 SDK 属于独立仓库。
- 复用 `core/restx`、`core/codec/json`、`core/errx`，不引入无明确收益的依赖或抽象。
- 遵循相邻 SDK 的代码布局；函数声明和调用参数列表保持一行，复杂结构体字面量按层级展开。
- 注释和维护文档使用简体中文，只说明最终设计、业务含义和关键约束。

## 协议与安全

- 以腾讯 [API v2 文档](https://bot.q.qq.com/wiki/develop/api-v2/) 为 HTTP 契约基线，以 [botgo](https://github.com/tencent-connect/botgo) 为回调协议及沙箱地址参考。
- SDK 自身不输出凭证、签名、消息正文、媒体链接或完整 HTTP 响应；错误仅保留状态及错误码，追踪 ID 供调用方主动读取。
- `restx` 调试日志和自定义客户端由调用方控制，启用前必须评估 Header、请求体中的凭证和消息泄露风险。
- Webhook 必须对包括地址验证在内的每次请求验签，使用原始请求体，不得先重新编码 JSON。
- Token 只在内存缓存，不启动后台刷新协程；SDK 不自动重试消息发送。
- 当前能力及调用方职责由 [README 的支持边界](README.md#支持边界) 统一定义。

## 验证边界

- 仅对改动文件运行 `gofmt`。确认可离线执行后，用 `golangci-lint run --timeout 5m` 检查，按需用 `go build -mod=readonly ./...` 纯编译。
- `make lint`、`make test` 和真实接口测试目标均先执行 `go mod tidy`，须获准整理依赖。测试、联网和发送真实消息按各自范围明确授权。
- 真实测试由用例检查环境变量，默认跳过，只有对应开关为 `1` 时才执行。参数只从 `QBOT_*` 环境变量读取，必须关闭 HTTP 调试且不输出凭证、目标 OpenID 或消息内容。
