# Lin · AmazingZ-sys

**全栈工程师 · Web / 跨端应用 / AI Agent**

有 **7 年研发经验**，前端主要使用 **TypeScript、Vue 和 React**，后端与桌面端服务使用 **Node.js 和 Python**。

- **跨端交付** · 主导 React Native 到 UniApp 3 的迁移，统一 iOS、Android、鸿蒙 NEXT 和小程序的开发与打包流程。
- **后端与桌面端** · 参与 Node.js PDF 导出服务重构，用 Flask 和 Django REST Framework 开发后台与 AI 工具接口，并将 Python 本地服务随 Electron 应用打包分发。
- **AI Agent** · 在 WonderCV 主导 Web 和移动端的流式交互，设计能处理跨分片响应的 SSE 解析器和 ReAct 串行工具调用队列，并实现多模态附件解析。

**邮箱** `amazingzsys@gmail.com` · [个人网站](https://www.113324.xyz)

## 代表项目

- **ColabPulse** · 基于 Google Colab CLI 的跨平台桌面控制台，支持多账号管理、GPU 实例实时监控、Google Drive 自动挂载和 SSH 多端口转发。[源码](https://github.com/AmazingZ-sys/colab-pulse) · [安装包](https://github.com/AmazingZ-sys/colab-pulse/releases)
- **Psyduck** · 个人作品集与内容发布平台，已搭建可独立运行的 Next.js Web 和 Hono API，产品功能仍在开发中。[项目仓库](https://github.com/AmazingZ-sys/Psyduck)
- **Trip Monitoring Client** · 使用 Electron 和 Python 构建跨平台票价监控客户端，支持机票与 12306 动车票价格对比、定时查询和 Docker 自托管。[源码](https://github.com/AmazingZ-sys/trip-monitoring-client) · [安装包](https://github.com/AmazingZ-sys/trip-monitoring-client/releases)
- **Financial Radar** · 金融与链上数据研究工作台，使用 Vue 3 和 Hono 提供数据查询与规则告警，由 PostgreSQL 保存原始证据，Redis/BullMQ 调度采集任务。[项目仓库](https://github.com/AmazingZ-sys/financial-radar)
- **Kazumi（独立维护的 fork）** · 基于 Flutter 和 Dart 增加剧集搜索与 TVBox 配置导入，维护 Android、iOS、macOS 和 Windows 的 GitHub Actions 构建与发布流程。[源码](https://github.com/AmazingZ-sys/Kazumi) · [发布版本](https://github.com/AmazingZ-sys/Kazumi/releases)

## 开源贡献

以下修复已合并到 QuantDinger 上游。

- 将请求超时上限传递到 AI 意图分类，并在前端为 AI 复核请求单独配置超时。[QuantDinger #373](https://github.com/OpenByteInc/QuantDinger/pull/373) · [QuantDinger-Vue #15](https://github.com/OpenByteInc/QuantDinger-Vue/pull/15)
- 自定义模型网关明确拒绝 JSON 格式参数时，移除该参数并用同一模型重试。[QuantDinger #372](https://github.com/OpenByteInc/QuantDinger/pull/372)
- 修复实盘策略复核的持仓查询，使其能读取未平仓仓位和浮动盈亏。[QuantDinger #371](https://github.com/OpenByteInc/QuantDinger/pull/371)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AmazingZ-sys/AmazingZ-sys/output/contribution-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AmazingZ-sys/AmazingZ-sys/output/contribution-snake.svg">
  <img alt="贪吃蛇逐格吃掉 GitHub 贡献日历的动画" src="https://raw.githubusercontent.com/AmazingZ-sys/AmazingZ-sys/output/contribution-snake.svg">
</picture>
