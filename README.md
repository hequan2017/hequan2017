# GPU 算力调度与运维自动化

我是一名全栈开发工程师，主要用 **Go** 和 **Python（Django）** 开发运维平台。早期做主机资产管理、批量运维和自动化发布，现在专注于 **GPU 资源调度**。

我希望团队共享 GPU 时，不用逐台登录服务器查找空闲显卡。选好镜像和资源规格后，平台会自动匹配节点、创建容器，用户可以直接从浏览器进入开发环境。

## 最近更新 · 2026 年 11–12 月

| 项目 | 简介 |
| --- | --- |
| [go-micro-services-admin](https://github.com/hequan2017/go-micro-services-admin) | **微服务后台模板**。用 go-zero 和 Vue 3 搭建管理后台，通过一个 REST 入口调用两个 gRPC 服务，内置角色权限和操作日志。 |
| [go-docker-manage](https://github.com/hequan2017/go-docker-manage) | **云游戏平台**。用 Windows GPU-P 为每个会话分配独立虚拟机，通过 NVENC 编码和 WebRTC 串流游戏画面。 |
| [new-ops](https://github.com/hequan2017/new-ops) | **白泽运维平台**。资产管理、WebSSH、批量作业和发布流水线以插件形式接入，共用一套资产数据和权限系统。 |
| [Terminator-Agent](https://github.com/hequan2017/Terminator-Agent) | **Linux 运维助手**。用自然语言描述故障，助手通过 SSH 收集诊断信息。修改操作需要人工审批，全程保留审计记录。 |
| [bigmodel](https://github.com/hequan2017/bigmodel) | **知识问答与在线考试原型**。用 Go、PostgreSQL 和 pgvector 构建问答应用，探索如何在文档切分时保留标题和表格。 |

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

### Recent updates · November–December 2026

| Project | Overview |
| --- | --- |
| [go-micro-services-admin](https://github.com/hequan2017/go-micro-services-admin) | A go-zero and Vue 3 admin starter with a REST gateway, two gRPC services, role-based access control, and audit logs. |
| [go-docker-manage](https://github.com/hequan2017/go-docker-manage) | A cloud gaming platform that assigns each session a Windows GPU-P virtual machine and streams NVENC-encoded video over WebRTC. |
| [new-ops](https://github.com/hequan2017/new-ops) | A modular operations platform where browser terminals, batch jobs, and release pipelines share one inventory and permission model. |
| [Terminator-Agent](https://github.com/hequan2017/Terminator-Agent) | A Linux troubleshooting assistant that gathers evidence over SSH, requests approval for changes, and logs its actions. |
| [bigmodel](https://github.com/hequan2017/bigmodel) | A Go prototype for document Q&A and online exams using PostgreSQL and pgvector. It preserves headings and tables when splitting documents for retrieval. |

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
