# 多模态RAG项目（核心项目）

## 项目概述
这是学习计划中的核心项目，目标是构建一个完整的、生产级的多模态知识问答系统。

## 项目目标
- 支持PDF、图像、表格等多格式文档
- 实现高效的多模态检索
- 提供友好的Web交互界面
- Docker一键部署
- 性能达到生产级要求

## 技术栈
- **后端**: FastAPI / Flask
- **LLM**: Qwen / LLaMA系列
- **VLM**: LLaVA / Qwen-VL
- **向量数据库**: Milvus / Qdrant
- **Embedding**: BGE / CLIP
- **前端**: Streamlit / Gradio / React
- **部署**: Docker + docker-compose

## 系统架构

```
┌─────────────────────────────────────────────────────┐
│                   前端界面                            │
│           (Streamlit / Gradio / React)              │
└─────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────┐
│                   API网关层                          │
│                   (FastAPI)                         │
└─────────────────────────────────────────────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ 数据处理模块  │  │  检索模块     │  │  LLM服务     │
│ - PDF解析    │  │ - 向量检索    │  │ - 推理引擎   │
│ - OCR识别    │  │ - 重排序      │  │ - Prompt管理 │
│ - 表格提取    │  │ - 混合检索    │  │ - 历史管理   │
└──────────────┘  └──────────────┘  └──────────────┘
                          │
                          ▼
                  ┌──────────────┐
                  │  向量数据库   │
                  │   (Milvus)   │
                  └──────────────┘
```

## 目录结构

```
08-multimodal-rag-project/
├── README.md                    # 本文件
├── requirements.txt             # Python依赖
├── docker-compose.yml           # Docker编排
├── .env.example                # 环境变量示例
│
├── docs/                        # 项目文档
│   ├── architecture.md         # 架构设计
│   ├── api.md                  # API文档
│   ├── deployment.md           # 部署文档
│   └── performance.md          # 性能测试报告
│
├── src/                         # 源代码
│   ├── __init__.py
│   ├── config.py               # 配置管理
│   │
│   ├── data_pipeline/          # 数据处理
│   │   ├── __init__.py
│   │   ├── pdf_parser.py      # PDF解析
│   │   ├── image_ocr.py       # 图像OCR
│   │   ├── table_extractor.py # 表格提取
│   │   └── chunker.py         # 文档分块
│   │
│   ├── vector_store/           # 向量存储
│   │   ├── __init__.py
│   │   ├── milvus_client.py   # Milvus客户端
│   │   └── embedding.py       # Embedding封装
│   │
│   ├── retrieval/              # 检索模块
│   │   ├── __init__.py
│   │   ├── retriever.py       # 检索器
│   │   ├── reranker.py        # 重排序
│   │   └── hybrid_search.py   # 混合检索
│   │
│   ├── llm_service/            # LLM服务
│   │   ├── __init__.py
│   │   ├── llm_client.py      # LLM客户端
│   │   ├── vlm_client.py      # VLM客户端
│   │   ├── prompt_manager.py  # Prompt管理
│   │   └── chat_history.py    # 对话历史
│   │
│   ├── api/                    # API接口
│   │   ├── __init__.py
│   │   ├── main.py            # FastAPI主入口
│   │   ├── routes.py          # 路由定义
│   │   └── models.py          # 数据模型
│   │
│   └── utils/                  # 工具函数
│       ├── __init__.py
│       ├── logger.py
│       └── metrics.py
│
├── frontend/                    # 前端界面
│   ├── streamlit_app.py        # Streamlit界面
│   └── gradio_app.py           # Gradio界面
│
├── tests/                       # 测试代码
│   ├── __init__.py
│   ├── test_data_pipeline.py
│   ├── test_retrieval.py
│   └── test_api.py
│
├── data/                        # 数据目录
│   ├── raw/                    # 原始文档
│   ├── processed/              # 处理后的数据
│   └── test/                   # 测试数据
│
├── docker/                      # Docker配置
│   ├── Dockerfile
│   └── docker-compose.yml
│
└── scripts/                     # 脚本工具
    ├── setup.sh                # 环境配置
    ├── ingest_data.py         # 数据导入
    └── benchmark.py           # 性能测试
```

## 开发计划

### 第一阶段：基础搭建（2-3周）
- [ ] 项目结构初始化
- [ ] 数据处理pipeline（PDF、图像、表格）
- [ ] 向量数据库集成
- [ ] 基础检索功能

### 第二阶段：核心功能（4-6周）
- [ ] LLM服务集成
- [ ] VLM服务集成
- [ ] 多模态检索实现
- [ ] API接口开发
- [ ] 对话历史管理

### 第三阶段：界面与优化（3-4周）
- [ ] 前端界面开发
- [ ] 性能优化
- [ ] 错误处理与日志
- [ ] 单元测试

### 第四阶段：部署与文档（1-2周）
- [ ] Docker容器化
- [ ] 部署文档编写
- [ ] API文档生成
- [ ] 性能测试报告

## 关键技术难点

1. **多模态数据处理**
   - PDF复杂布局解析
   - 图像OCR准确率
   - 表格结构识别

2. **检索性能优化**
   - 向量检索速度
   - 重排序效果
   - 混合检索策略

3. **LLM集成**
   - 显存优化
   - 推理加速
   - 幻觉问题处理

4. **系统稳定性**
   - 并发处理
   - 错误重试
   - 资源管理

## 性能指标

| 指标 | 目标值 | 当前值 |
|------|--------|--------|
| 检索延迟 | < 500ms | - |
| 生成延迟 | < 3s | - |
| 检索准确率(Recall@10) | > 85% | - |
| 系统QPS | > 10 | - |
| 显存占用 | < 16GB | - |

## 学习笔记

### 日期: YYYY-MM-DD
#### 今日开发内容
- 

#### 遇到的问题
- 

#### 解决方案
- 

#### 性能优化
- 

---

## 参考资料
- LangChain: https://python.langchain.com/
- LlamaIndex: https://docs.llamaindex.ai/
- RAGFlow: https://github.com/infiniflow/ragflow
- FastAPI: https://fastapi.tiangolo.com/

## 项目成果
- 代码仓库:
- 在线Demo:
- 技术文档:
- 演示视频:

