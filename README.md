# GPU 算力调度与运维自动化

我是一名全栈开发工程师，主要用 **Go** 和 **Python（Django）** 开发运维平台。早期做主机资产管理、批量运维和自动化发布，现在专注于 **GPU 资源调度**。

我希望团队共享 GPU 时，不用逐台登录服务器查找空闲显卡。选好镜像和资源规格后，平台会自动匹配节点、创建容器，用户可以直接从浏览器进入开发环境。

## 最新提交

<!-- recent-commits:start -->
| 北京时间 | 仓库 | 提交 |
| --- | --- | --- |
| 2026-12-29 14:26 | [go-micro-services-admin](https://github.com/hequan2017/go-micro-services-admin/commits/) | [`b2892d4`](https://github.com/hequan2017/go-micro-services-admin/commit/b2892d45bfd3759762de78ab27456d87cd13416d) perf: load user roles in one query, and stop reloading the dictionary list on every item c |
| 2026-12-28 18:19 | [go-micro-services-admin](https://github.com/hequan2017/go-micro-services-admin/commits/) | [`8667bdd`](https://github.com/hequan2017/go-micro-services-admin/commit/8667bdd038444f3f5fbbd6cf205802947ea51077) docs: add API and error-code references, and catch the docs up with dictionaries |
| 2026-12-25 15:15 | [go-micro-services-admin](https://github.com/hequan2017/go-micro-services-admin/commits/) | [`ca834b7`](https://github.com/hequan2017/go-micro-services-admin/commit/ca834b70bb35e2d0b47283f50b9fd68f6dcce8eb) 更新 61 个文件（+5428 / −111） |
| 2026-12-25 13:16 | [go-micro-services-admin](https://github.com/hequan2017/go-micro-services-admin/commits/) | [`ebcff49`](https://github.com/hequan2017/go-micro-services-admin/commit/ebcff49a195c2bace1672b60f7c546bfc257d941) fix(test): stop the operation log test from depending on the time of day |
| 2026-12-25 12:22 | [go-micro-services-admin](https://github.com/hequan2017/go-micro-services-admin/commits/) | [`7d31d2f`](https://github.com/hequan2017/go-micro-services-admin/commit/7d31d2fd05e6ca6b7d7de4b474d72837783c9523) ci: test on every push and publish Releases from version tags |
<!-- recent-commits:end -->

[查看全部公开提交](https://github.com/search?q=author%3Ahequan2017+is%3Apublic+-repo%3Ahequan2017%2Fhequan2017&type=commits&s=committer-date&o=desc)

## 项目精选

以下是各项目的代表性改动，点击提交号可查看详情。

| 项目 | 代码改动 | 提交记录 |
| --- | --- | --- |
| [go-micro-services-admin](https://github.com/hequan2017/go-micro-services-admin)<br>go-zero + Vue 3 微服务后台 | 新增数据字典管理页面、接口和测试。 | 2026-12-25<br>[`ca834b7`](https://github.com/hequan2017/go-micro-services-admin/commit/ca834b70bb35e2d0b47283f50b9fd68f6dcce8eb) |
| [go-docker-manage](https://github.com/hequan2017/go-docker-manage)<br>基于 Windows GPU-P 和 WebRTC 的云游戏平台 | 支持通过环境变量配置 STUN/TURN 服务器，并增加配置校验。 | 2026-12-13<br>[`2d289b3`](https://github.com/hequan2017/go-docker-manage/commit/2d289b37e410fc4ef56583e904bba0e417369e29) |
| [new-ops](https://github.com/hequan2017/new-ops)<br>白泽运维平台，整合主机管理、批量作业和发布流水线 | 统一大模型运维模块中 120 处错误响应，方便客户端按错误码处理。 | 2026-12-12<br>[`d16a3bf`](https://github.com/hequan2017/new-ops/commit/d16a3bf2a9e2a64f671c9b998c708e70cd7fe6d0) |
| [Terminator-Agent](https://github.com/hequan2017/Terminator-Agent)<br>通过 SSH 排查 Linux 故障的 AI 助手 | 加入对话式排障、命令审批、操作审计和滚动发布。 | 2026-11-17<br>[`9e52452`](https://github.com/hequan2017/Terminator-Agent/commit/9e524529ce1045e47c39c1a962332ff37d4af1ee) |
| [bigmodel](https://github.com/hequan2017/bigmodel)<br>基于 Go 和 pgvector 的知识问答与在线考试原型 | 按文档结构切分内容，减少标题和表格被拆散的情况。 | 2026-11-15<br>[`affc118`](https://github.com/hequan2017/bigmodel/commit/affc118a1354ba63b79d22f31d9f408f3ffa807a) |

## GPU 与容器平台

| 项目 | 适用场景 |
| --- | --- |
| [tianqi](https://github.com/hequan2017/tianqi) | **共享 GPU 算力池**。统一调度多台服务器上的 GPU，支持显存切分、模型微调和推理服务部署。 |
| [DockerGPU](https://github.com/hequan2017/DockerGPU) | **GPU 实例租赁**。管理员按显卡、CPU 和内存配置可租规格，用户选择镜像和规格后即可创建 Docker 实例。 |
| [k8s-stack](https://github.com/hequan2017/k8s-stack) | **Kubernetes 沙箱**。在控制台创建带 CPU、内存和 GPU 配额的开发环境，到期自动回收。 |

## 发布与主机运维

- [new-jenkins](https://github.com/hequan2017/new-jenkins) 内置声明式流水线，工单审批通过后自动触发发布，可实时查看执行日志，无需单独部署 Jenkins。
- [go-webssh](https://github.com/hequan2017/go-webssh) 是轻量级 SSH 跳板机，支持在浏览器中登录主机、传输文件和回放终端会话。部署时只需一个可执行文件和一个数据目录。

## 开发示例与早期项目

[seal](https://github.com/hequan2017/seal) 提供 Django 开发示例，既可以参考如何用模板渲染页面，也可以查看 REST 和 GraphQL 接口的实现。

以下项目已停止维护，保留源码供学习参考。

| 项目 | 源码阅读指南 |
| --- | --- |
| [go-admin](https://github.com/hequan2017/go-admin) | 如何在 Gin 中用 JWT 验证身份，用 Casbin 控制接口访问权限。 |
| [autoops](https://github.com/hequan2017/autoops) | 如何按用户组分配主机和数据库权限，并将 SQL 审核与代码发布集成到运维平台。 |
| [chain](https://github.com/hequan2017/chain) | 如何按项目管理 Linux 主机，批量执行脚本并跟踪任务日志。 |
| [cmdb](https://github.com/hequan2017/cmdb) | 如何用 Ansible 采集主机配置，用 Celery 定时采集性能数据，再用 ECharts 绘图。 |

---

<details>
<summary>English · GPU scheduling and infrastructure automation</summary>

I’m a full-stack engineer building infrastructure tools in **Go** and **Python (Django)**. I started with server inventory, batch operations, and deployment automation. My current focus is **GPU scheduling**.

I want teams to spend less time looking for an idle GPU and setting up a development environment. Users choose an image and a resource profile. The platform finds a suitable host and starts a container that users can access from their browser.

### [Latest commits](#最新提交) · Project highlights

One selected change per project. Dates are in UTC+8. Select a commit to see the diff.

| Project | Change | Commit |
| --- | --- | --- |
| [go-micro-services-admin](https://github.com/hequan2017/go-micro-services-admin)<br>Microservice admin starter built with go-zero and Vue 3 | Added the data dictionary UI, API, and tests. | 2026-12-25<br>[`ca834b7`](https://github.com/hequan2017/go-micro-services-admin/commit/ca834b70bb35e2d0b47283f50b9fd68f6dcce8eb) |
| [go-docker-manage](https://github.com/hequan2017/go-docker-manage)<br>Cloud gaming with Windows GPU-P and WebRTC | Added environment overrides and validation for STUN/TURN servers. | 2026-12-13<br>[`2d289b3`](https://github.com/hequan2017/go-docker-manage/commit/2d289b37e410fc4ef56583e904bba0e417369e29) |
| [new-ops](https://github.com/hequan2017/new-ops)<br>Modular platform for inventory, batch jobs, and releases | Standardized error codes at 120 response sites in the LLM operations API. | 2026-12-12<br>[`d16a3bf`](https://github.com/hequan2017/new-ops/commit/d16a3bf2a9e2a64f671c9b998c708e70cd7fe6d0) |
| [Terminator-Agent](https://github.com/hequan2017/Terminator-Agent)<br>AI assistant for troubleshooting Linux hosts over SSH | Introduced conversational diagnostics, command approvals, audit logs, and rolling deployments. | 2026-11-17<br>[`9e52452`](https://github.com/hequan2017/Terminator-Agent/commit/9e524529ce1045e47c39c1a962332ff37d4af1ee) |
| [bigmodel](https://github.com/hequan2017/bigmodel)<br>Document Q&A and exam prototype built with Go and pgvector | Grouped text by document structure to keep headings and tables intact. | 2026-11-15<br>[`affc118`](https://github.com/hequan2017/bigmodel/commit/affc118a1354ba63b79d22f31d9f408f3ffa807a) |

### GPU and container platforms

- [tianqi](https://github.com/hequan2017/tianqi) pools GPUs across servers and supports GPU memory partitioning, model fine-tuning, and inference deployment.
- [DockerGPU](https://github.com/hequan2017/DockerGPU) lets operators offer GPU instances for rent. Users pick an image and a hardware profile to launch a Docker container.
- [k8s-stack](https://github.com/hequan2017/k8s-stack) is a Kubernetes console for creating sandboxes with CPU, memory, and GPU quotas. It removes sandboxes when they expire.

### Deployments and server access

- [new-jenkins](https://github.com/hequan2017/new-jenkins) runs declarative pipelines when release requests are approved and streams the logs. It runs without a separate Jenkins server.
- [go-webssh](https://github.com/hequan2017/go-webssh) is a browser-based SSH bastion with file transfers and session replay. It runs from a single binary and a data directory.

### Code examples and earlier projects

[seal](https://github.com/hequan2017/seal) shows how to render pages with Django templates and build REST and GraphQL APIs.

These four projects are no longer maintained. Their source code is available for reference.

| Project | What to explore |
| --- | --- |
| [go-admin](https://github.com/hequan2017/go-admin) | JWT authentication and Casbin authorization in a Gin API |
| [autoops](https://github.com/hequan2017/autoops) | Group-based access to servers and databases, SQL review, and deployment workflows |
| [chain](https://github.com/hequan2017/chain) | Managing Linux hosts by project, running scripts in bulk, and tracking job logs |
| [cmdb](https://github.com/hequan2017/cmdb) | Collecting inventory with Ansible, scheduling metrics collection with Celery, and plotting data with ECharts |

</details>
