# 医药代表学术信息系统

面向医药代表的学术信息系统：把经授权的学术会议记录、研究文献与产品合规口径统一入库，
依据拜访中记录的医生学术观点形成关注点画像，由本地私有化大模型生成**可溯源、受合规口径约束**的学术拜访话术。

四川轻化工大学 本科毕业设计（论文）· 医学院 · 医工 20232 · 闫俞霖 · 指导教师：殷杰

## 技术栈

| 层 | 选型 |
| --- | --- |
| 后端 | Python 3.13 · FastAPI · SQLAlchemy 2.x · Alembic |
| 前端 | Vue 3 · Vite 6 · Element Plus · Pinia · Vue Router · Axios |
| 业务库 | MySQL 8 |
| 向量库 | ChromaDB（本地持久化） |
| 大模型 | Ollama 本地部署 · qwen2.5:7b-instruct（生成） · bge-m3（向量化） |

## 目录结构

```
.
├── docs/
│   ├── design/        # 分册设计文档（12 篇，按主题拆分）
│   └── main/          # 版本管理文件 VERSION.md
├── code/
│   ├── backend/       # FastAPI 后端（.venv 不入库）
│   └── frontend/      # Vue 前端（node_modules 不入库）
├── data/              # 运行时数据：uploads/ 与 chroma/（不入库）
├── .tools/            # 本地工具库文档（按约定不提交）
├── .gitignore
└── .gitattributes
```

## 文档从哪里读起

1. [`docs/design/00-项目总览.md`](docs/design/00-项目总览.md) —— 系统定位、边界、角色、术语、完成标准
2. [`docs/design/01-需求分析.md`](docs/design/01-需求分析.md) —— 功能与非功能需求
3. [`docs/design/03-系统架构设计.md`](docs/design/03-系统架构设计.md) —— 架构与数据流
4. [`docs/main/VERSION.md`](docs/main/VERSION.md) —— 当前版本与变更记录

完整索引见 `00-项目总览.md` 第 8 节。

## 环境准备

> 以下步骤**当前未执行**。项目处于纯文档阶段，依赖只声明未安装；需要实际运行系统时再按此执行。
> 详细步骤、建库 SQL、配置项与排障见 [`docs/design/11-部署与环境.md`](docs/design/11-部署与环境.md)。

需要预装：Python 3.13、Node.js 22、MySQL 8、Ollama（含两个模型）。

后端：

```bash
cd code/backend
uv venv .venv --python 3.13
uv pip install --python .venv -r requirements-dev.txt
# 填好 .env 后
.venv/Scripts/python -m uvicorn app.main:app --port 8000 --reload
```

前端：

```bash
cd code/frontend
npm install
npm run dev
```

## 当前进度

**v0.1.1：设计文档阶段。**

- 已完成：`docs/design/` 12 篇设计文档、版本管理文件、仓库基础设施
- 已就位但**未安装**：`requirements.txt`、`package.json`（只是依赖声明）
- 未开始：后端 `app/`、前端 `src/` 源码

当前阶段刻意不安装任何依赖，`code/` 下只有清单文件。要跑起来时按
[`docs/design/11-部署与环境.md`](docs/design/11-部署与环境.md) 第 3 节逐步执行。
进度与变更详见 `docs/main/VERSION.md`。

## 说明

- `data/`、`.venv/`、`node_modules/`、`.env`、`.tools/` 均不入库，需在本地生成。
- `.tools/` 存放本机工具库文档与环境清单，按项目约定不提交到远程仓库。
