# Open CodeWiki

> 🚀 智能代码库分析和文档生成平台

Open CodeWiki 是一个基于 AI 的代码库分析和文档生成系统，帮助开发者快速理解和导航大型代码库。

## ✨ 核心功能

- 🔍 **智能代码分析**: 使用 AI 深度分析代码结构和依赖关系
- 📚 **自动文档生成**: 自动生成美观的交互式文档
- 💬 **代码问答**: 通过自然语言与代码库对话
- 🎯 **语义搜索**: 基于 RAG 的智能代码搜索
- 📊 **可视化**: 自动生成架构图和依赖关系图

## 🏗️ 架构

Open CodeWiki 采用微服务架构，由以下服务组成：

| 服务 | 说明 | 技术栈 |
|------|------|--------|
| [backend](https://github.com/open-codewiki/backend) | FastAPI 后端服务 | Python, FastAPI, Celery |
| [frontend](https://github.com/open-codewiki/frontend) | React 前端应用 | React, TypeScript, Vite |
| [deepwiki](https://github.com/open-codewiki/deepwiki) | 文档生成服务 | Python, Next.js |
| [rag-service](https://github.com/open-codewiki/rag-service) | 向量检索服务 | Python, ChromaDB |
| [sdk](https://github.com/open-codewiki/sdk) | Claude Agent SDK | Python, FastAPI, MCP |
| [core](https://github.com/open-codewiki/core) | 核心分析库 | Python |
| [k8s-manifests](https://github.com/open-codewiki/k8s-manifests) | K8s 部署配置 | Kubernetes |
| [docs](https://github.com/open-codewiki/docs) | 统一文档站点 | MkDocs |

## 🚀 快速开始

### 使用 Docker Compose

```bash
# 克隆仓库
git clone https://github.com/open-codewiki/backend.git
git clone https://github.com/open-codewiki/frontend.git

# 配置环境变量
cp .env.example .env

# 启动所有服务
docker-compose up -d
```

### 使用 Kubernetes

```bash
# 克隆 K8s 配置
git clone https://github.com/open-codewiki/k8s-manifests.git
cd k8s-manifests

# 修改配置
vim secrets.yaml

# 部署
kubectl apply -f .
```

## 📚 文档

- [快速开始指南](https://github.com/open-codewiki/docs)
- [架构设计](https://github.com/open-codewiki/docs/blob/main/architecture/overview.md)
- [API 文档](https://github.com/open-codewiki/docs/blob/main/api/)
- [部署指南](https://github.com/open-codewiki/docs/blob/main/deployment/)

## 🛠️ 技术栈

### 后端
- **Python 3.10+**
- **FastAPI**: 高性能 Web 框架
- **Celery**: 异步任务队列
- **SQLAlchemy**: ORM
- **MySQL**: 关系数据库
- **Redis**: 缓存和消息队列

### 前端
- **React 18**
- **TypeScript**
- **Vite**: 构建工具
- **TailwindCSS**: UI 框架

### AI/ML
- **OpenAI GPT-4**: 代码分析和生成
- **Claude 3.5 Sonnet**: Agent 对话
- **ChromaDB**: 向量数据库
- **LangChain**: RAG 框架

### 基础设施
- **Docker**: 容器化
- **Kubernetes**: 容器编排
- **Nginx**: 反向代理

## 🤝 贡献

我们欢迎所有形式的贡献！

- 🐛 报告 Bug
- 💡 提出新功能
- 📝 改进文档
- 🔧 提交代码

请查看 [贡献指南](https://github.com/open-codewiki/docs/blob/main/guides/contributing.md)。

## 📄 许可证

本项目采用 MIT 许可证 - 详见各仓库的 [LICENSE](LICENSE) 文件。

## 🌟 Star History

如果这个项目对你有帮助，请给我们一个 Star ⭐️

## 📧 联系我们

- 📮 Email: contact@open-codewiki.com
- 💬 Discord: [加入我们的社区](https://discord.gg/open-codewiki)
- 🐦 Twitter: [@OpenCodeWiki](https://twitter.com/OpenCodeWiki)

---

<p align="center">Made with ❤️ by the Open CodeWiki Team</p>

