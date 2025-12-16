# 多模态AI算法工程师转型学习计划

## 📋 计划概览

- **转型目标**: 从后台开发成功转向多模态AI算法应用研究岗位
- **学习周期**: 12个月
- **学习风格**: 项目驱动、理论实践并重、发挥工程优势

---

## 第一阶段：基础突击（第1-3个月）

### 🎯 核心目标
掌握深度学习与多模态核心理论，能用代码实现经典模型

### 📚 知识点模块

#### 1. 深度学习基础
**目录**: `01-deep-learning-basics/`

**核心知识点**:
- 神经网络原理与反向传播
- 卷积神经网络（CNN）
- 循环神经网络（RNN/LSTM/GRU）
- 优化算法（SGD、Adam等）
- 正则化技术（Dropout、Batch Normalization）
- 损失函数设计

**学习资源**:
- 📖 [动手学深度学习（PyTorch版）](https://zh.d2l.ai/) - 李沐团队出品，中文友好
- 🎥 [李沐深度学习课程](https://space.bilibili.com/1567748478) - B站完整视频
- 📝 [PyTorch官方教程](https://pytorch.org/tutorials/)
- 💻 [CS231n: CNN for Visual Recognition](http://cs231n.stanford.edu/)

**实践任务**:
- [ ] 从零实现MLP、CNN、RNN
- [ ] 在MNIST/CIFAR-10上训练分类模型
- [ ] 使用PyTorch完成图像分类项目
- [ ] 理解并可视化卷积层、激活函数

---

#### 2. Transformer与注意力机制
**目录**: `02-transformer-attention/`

**核心知识点**:
- Self-Attention机制原理
- Multi-Head Attention
- Position Encoding
- Transformer架构详解
- BERT、GPT系列模型

**学习资源**:
- 📄 [Attention Is All You Need](https://arxiv.org/abs/1706.03762) - 必读原论文
- 📖 [The Illustrated Transformer](http://jalammar.github.io/illustrated-transformer/) - 可视化讲解
- 📖 [The Annotated Transformer](http://nlp.seas.harvard.edu/annotated-transformer/) - 带注释的代码实现
- 🎥 [李宏毅Transformer讲解](https://www.bilibili.com/video/BV1Wv411h7kN/)
- 💻 [Hugging Face Transformers教程](https://huggingface.co/docs/transformers/index)

**实践任务**:
- [ ] 从零实现标准Transformer
- [ ] 使用Hugging Face加载预训练BERT模型
- [ ] 完成文本分类任务微调
- [ ] 可视化注意力权重

---

#### 3. 对比学习与多模态基础
**目录**: `03-contrastive-multimodal/`

**核心知识点**:
- 对比学习原理（Contrastive Learning）
- InfoNCE损失函数
- 视觉-语言预训练
- 跨模态对齐方法
- 零样本学习（Zero-shot Learning）

**学习资源**:
- 📄 [SimCLR论文](https://arxiv.org/abs/2002.05709) - 对比学习经典
- 📄 [CLIP论文](https://arxiv.org/abs/2103.00020) - 必读
- 📖 [OpenAI CLIP博客](https://openai.com/research/clip)
- 📖 [对比学习综述](https://lilianweng.github.io/posts/2021-05-31-contrastive/)
- 💻 [CLIP官方代码](https://github.com/openai/CLIP)

**实践任务**:
- [ ] 理解并复现SimCLR核心代码
- [ ] 在Hugging Face上跑通CLIP模型
- [ ] 实现图文相似度检索
- [ ] 测试CLIP的零样本分类能力

---

#### 4. 多模态预训练模型实践
**目录**: `04-multimodal-models/`

**核心知识点**:
- CLIP模型架构与训练
- BLIP/BLIP-2模型原理
- 视觉编码器（ViT、ResNet）
- 文本编码器（BERT、GPT）
- 模态融合策略

**学习资源**:
- 📄 [BLIP论文](https://arxiv.org/abs/2201.12086)
- 📄 [BLIP-2论文](https://arxiv.org/abs/2301.12597)
- 💻 [LAVIS库](https://github.com/salesforce/LAVIS) - Salesforce多模态工具库
- 💻 [Hugging Face BLIP示例](https://huggingface.co/docs/transformers/model_doc/blip)
- 📖 [ViT论文解读](https://arxiv.org/abs/2010.11929)

**实践任务**:
- [ ] 跑通BLIP图像描述生成
- [ ] 微调CLIP/BLIP在自定义数据集
- [ ] 对比不同视觉编码器性能
- [ ] 完成图像问答任务

---

### 📦 第一阶段必须产出
1. ✅ 可运行的经典模型代码仓库（包含CNN、Transformer、CLIP）
2. ✅ CLIP/BLIP原理与微调实践总结文档（3000字+）
3. ✅ 个人学习笔记与代码注释（放入对应目录）

---

## 第二阶段：工程化实战（第4-9个月）

### 🎯 核心目标
主导端到端项目，将算法能力与工程优势结合，解决实际问题

### 📚 知识点模块

#### 5. 大语言模型与指令微调
**目录**: `05-llm-instruction-tuning/`

**核心知识点**:
- LLaMA/Qwen/GLM等开源大模型
- 指令微调（Instruction Tuning）
- LoRA、QLoRA等高效微调
- RLHF原理与实践
- Prompt Engineering

**学习资源**:
- 📄 [LoRA论文](https://arxiv.org/abs/2106.09685)
- 📄 [LLaMA论文](https://arxiv.org/abs/2302.13971)
- 💻 [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory) - 国内优秀微调框架
- 💻 [Alpaca-LoRA](https://github.com/tloen/alpaca-lora)
- 📖 [Prompt Engineering Guide](https://www.promptingguide.ai/zh)
- 🎥 [LLM微调实战课程](https://www.bilibili.com/video/BV1ts4y1T7UH/)

**实践任务**:
- [ ] 使用LLaMA-Factory微调Qwen模型
- [ ] 构建垂直领域指令数据集
- [ ] 对比LoRA、全量微调效果
- [ ] 实现模型推理服务

---

#### 6. 多模态大模型（VLM）
**目录**: `06-vision-language-models/`

**核心知识点**:
- LLaVA模型架构与训练
- MiniGPT-4、InstructBLIP
- 视觉指令微调
- 多模态对话系统
- 幻觉问题与解决方案

**学习资源**:
- 📄 [LLaVA论文](https://arxiv.org/abs/2304.08485)
- 💻 [LLaVA官方代码](https://github.com/haotian-liu/LLaVA)
- 💻 [nanoVLM项目](https://github.com/MBZUAI-LLM/nanoVLM) - 轻量级实现
- 📄 [MiniGPT-4论文](https://arxiv.org/abs/2304.10592)
- 📖 [多模态大模型综述](https://arxiv.org/abs/2311.18618)

**实践任务**:
- [ ] 部署LLaVA模型并测试
- [ ] 微调LLaVA处理特定领域图像
- [ ] 构建多模态对话数据集
- [ ] 评估模型在多模态任务上的表现

---

#### 7. 向量数据库与RAG系统
**目录**: `07-vector-db-rag/`

**核心知识点**:
- 向量数据库原理（Milvus、Qdrant、Faiss）
- Embedding模型选择与优化
- RAG架构设计
- 检索策略（稠密、稀疏、混合）
- 重排序（Rerank）技术

**学习资源**:
- 💻 [LangChain官方文档](https://python.langchain.com/docs/get_started/introduction)
- 💻 [LlamaIndex教程](https://docs.llamaindex.ai/)
- 💻 [Milvus文档](https://milvus.io/docs)
- 💻 [RAGFlow](https://github.com/infiniflow/ragflow) - 国内开源RAG引擎
- 📖 [RAG最佳实践](https://arxiv.org/abs/2312.10997)
- 🎥 [RAG系统构建教程](https://www.bilibili.com/video/BV1tM4y1L7W4/)

**实践任务**:
- [ ] 搭建基础RAG系统
- [ ] 对比不同Embedding模型效果
- [ ] 实现多模态RAG（图文混合检索）
- [ ] 优化检索准确率与延迟

---

#### 8. 多模态RAG项目实战
**目录**: `08-multimodal-rag-project/`

**核心知识点**:
- 多模态数据管道设计
- 图像OCR与信息提取
- 表格、图表理解
- 文档解析与分块策略
- 混合检索与融合

**学习资源**:
- 💻 [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) - 强大的OCR工具
- 💻 [Unstructured](https://github.com/Unstructured-IO/unstructured) - 文档解析库
- 💻 [GPT4V-RAG示例](https://github.com/run-llama/llama_index/blob/main/docs/examples/multi_modal/multi_modal_retrieval.ipynb)
- 📖 [ColPali: 多模态检索](https://arxiv.org/abs/2407.01449)

**实践任务**:
- [ ] 设计领域知识多模态问答系统架构
- [ ] 构建数据处理pipeline（PDF、图像、表格）
- [ ] 实现向量存储与检索模块
- [ ] 集成LLaVA/BLIP进行多模态理解
- [ ] 实现对话历史管理

---

#### 9. 模型部署与优化
**目录**: `09-model-deployment/`

**核心知识点**:
- 模型量化（INT8、INT4）
- 推理加速（TensorRT、ONNX）
- 模型服务化（FastAPI、vLLM）
- 批处理与动态batching
- GPU显存优化
- 分布式推理

**学习资源**:
- 💻 [vLLM](https://github.com/vllm-project/vllm) - 高性能LLM推理引擎
- 💻 [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)
- 💻 [llama.cpp](https://github.com/ggerganov/llama.cpp) - CPU推理优化
- 📖 [模型量化技术详解](https://huggingface.co/docs/transformers/main/en/quantization)
- 💻 [FastAPI官方文档](https://fastapi.tiangolo.com/zh/)

**实践任务**:
- [ ] 使用vLLM部署LLM推理服务
- [ ] 对比量化前后性能差异
- [ ] 实现RESTful API接口
- [ ] 进行压力测试与性能调优
- [ ] 实现请求队列与负载均衡

---

#### 10. 前后端集成与系统架构
**目录**: `10-fullstack-integration/`

**核心知识点**:
- Web框架（Flask/FastAPI）
- WebSocket实时通信
- 前端界面设计（React/Vue）
- Docker容器化
- 微服务架构
- 监控与日志系统

**学习资源**:
- 💻 [Streamlit](https://streamlit.io/) - 快速构建AI应用界面
- 💻 [Gradio](https://www.gradio.app/) - ML模型Demo工具
- 💻 [Docker官方文档](https://docs.docker.com/)
- 📖 [系统设计入门](https://github.com/donnemartin/system-design-primer)

**实践任务**:
- [ ] 使用Streamlit/Gradio构建演示界面
- [ ] 实现完整的前后端分离架构
- [ ] Docker容器化部署
- [ ] 添加用户管理与权限控制
- [ ] 实现日志监控与告警

---

### 📦 第二阶段必须产出
1. ✅ **完整的多模态RAG问答系统**:
   - 支持PDF、图像、表格等多格式输入
   - 可视化Web界面
   - Docker一键部署
   - 完整的技术文档与README
2. ✅ 项目代码仓库（包含注释与单元测试）
3. ✅ 系统架构设计文档
4. ✅ 性能测试报告（QPS、延迟、准确率）

---

## 第三阶段：深化与内化（第10-12个月）

### 🎯 核心目标
形成深度认知，能独立负责算法模块，并融入团队

### 📚 知识点模块

#### 11. 模型评估与实验管理
**目录**: `11-evaluation-experiment/`

**核心知识点**:
- 评估指标设计（BLEU、ROUGE、BERTScore）
- A/B测试方法
- 实验追踪（MLflow、Weights & Biases）
- 数据集构建与标注
- Bad case分析

**学习资源**:
- 💻 [MLflow文档](https://mlflow.org/docs/latest/index.html)
- 💻 [Weights & Biases教程](https://docs.wandb.ai/)
- 📖 [评估指标综述](https://huggingface.co/docs/evaluate/index)
- 💻 [Label Studio](https://labelstud.io/) - 数据标注工具

**实践任务**:
- [ ] 建立完整评估体系
- [ ] 构建测试数据集（100+样本）
- [ ] 进行消融实验（Ablation Study）
- [ ] 分析并优化Bad case
- [ ] 使用MLflow管理实验

---

#### 12. 模型性能优化
**目录**: `12-performance-optimization/`

**核心知识点**:
- 准确率提升策略
- 延迟优化技术
- 显存优化方法
- 模型蒸馏
- 混合精度训练
- 梯度累积与检查点

**学习资源**:
- 📄 [Knowledge Distillation论文](https://arxiv.org/abs/1503.02531)
- 💻 [DeepSpeed](https://github.com/microsoft/DeepSpeed) - 大模型训练优化
- 💻 [Flash Attention](https://github.com/Dao-AILab/flash-attention)
- 📖 [PyTorch性能调优指南](https://pytorch.org/tutorials/recipes/recipes/tuning_guide.html)

**实践任务**:
- [ ] 将模型准确率提升5%+
- [ ] 推理延迟降低30%+
- [ ] 显存占用优化50%+
- [ ] 编写性能优化报告
- [ ] 对比不同优化策略效果

---

#### 13. 前沿论文跟踪与复现
**目录**: `13-frontier-research/`

**核心知识点**:
- 论文阅读方法论
- 实验复现技巧
- 前沿趋势跟踪
- 学术写作基础

**推荐关注领域**:
- 🔥 多模态大模型新架构
- 🔥 高效微调方法
- 🔥 多模态RAG优化
- 🔥 Agent与工具使用
- 🔥 长文本理解

**学习资源**:
- 📖 [Papers With Code](https://paperswithcode.com/)
- 📖 [Hugging Face Daily Papers](https://huggingface.co/papers)
- 📖 [arXiv Sanity](http://www.arxiv-sanity.com/)
- 🎥 [沐神论文精读](https://space.bilibili.com/1567748478)

**实践任务**:
- [ ] 精读并复现1-2篇前沿论文
- [ ] 撰写论文解读文章
- [ ] 尝试改进或应用到项目中
- [ ] 参与开源社区讨论

---

#### 14. 技术分享与答辩准备
**目录**: `14-presentation/`

**核心知识点**:
- 技术演讲技巧
- PPT制作规范
- 项目成果展示
- 问题应答策略

**实践任务**:
- [ ] 准备30分钟技术分享PPT
- [ ] 梳理项目亮点与技术难点
- [ ] 准备常见问题答案
- [ ] 进行模拟答辩
- [ ] 完成内部技术分享

---

### 📦 第三阶段必须产出
1. ✅ 项目V2.0版本（性能大幅优化）
2. ✅ 实验优化报告（含A/B测试结果）
3. ✅ 1-2篇论文复现报告
4. ✅ 成功的内部技术分享（录屏+PPT）
5. ✅ 转岗答辩材料

---

## 📂 目录结构规划

```
LLM-learn/
├── plan.md                              # 本学习计划
├── tapd.md                              # 原始需求单
│
├── 01-deep-learning-basics/            # 深度学习基础
│   ├── README.md                        # 模块学习笔记
│   ├── notebooks/                       # Jupyter笔记本
│   ├── code/                            # 代码实现
│   │   ├── mlp.py
│   │   ├── cnn.py
│   │   └── rnn.py
│   └── projects/                        # 实践项目
│       └── image-classification/
│
├── 02-transformer-attention/            # Transformer与注意力机制
│   ├── README.md
│   ├── papers/                          # 论文笔记
│   ├── code/
│   │   ├── transformer.py
│   │   └── attention_visualization.py
│   └── projects/
│       └── text-classification/
│
├── 03-contrastive-multimodal/          # 对比学习与多模态基础
│   ├── README.md
│   ├── papers/
│   ├── code/
│   │   ├── simclr.py
│   │   └── clip_demo.py
│   └── projects/
│       └── image-text-retrieval/
│
├── 04-multimodal-models/               # 多模态预训练模型
│   ├── README.md
│   ├── papers/
│   ├── code/
│   │   ├── clip_finetune.py
│   │   └── blip_demo.py
│   └── projects/
│       └── image-captioning/
│
├── 05-llm-instruction-tuning/          # 大语言模型与指令微调
│   ├── README.md
│   ├── papers/
│   ├── code/
│   │   ├── lora_finetune.py
│   │   └── inference_server.py
│   ├── data/                            # 微调数据集
│   └── models/                          # 模型checkpoints
│
├── 06-vision-language-models/          # 多模态大模型
│   ├── README.md
│   ├── papers/
│   ├── code/
│   │   ├── llava_deploy.py
│   │   └── llava_finetune.py
│   └── projects/
│       └── visual-qa/
│
├── 07-vector-db-rag/                   # 向量数据库与RAG
│   ├── README.md
│   ├── code/
│   │   ├── vector_store.py
│   │   ├── embedding_compare.py
│   │   └── basic_rag.py
│   └── projects/
│       └── simple-rag-demo/
│
├── 08-multimodal-rag-project/          # 多模态RAG项目（核心项目）
│   ├── README.md
│   ├── docs/                            # 项目文档
│   │   ├── architecture.md
│   │   ├── api.md
│   │   └── deployment.md
│   ├── src/                             # 源代码
│   │   ├── data_pipeline/              # 数据处理
│   │   ├── vector_store/               # 向量存储
│   │   ├── retrieval/                  # 检索模块
│   │   ├── llm_service/                # 大模型服务
│   │   └── api/                        # API接口
│   ├── frontend/                        # 前端界面
│   ├── tests/                           # 测试代码
│   ├── data/                            # 数据集
│   ├── docker/                          # Docker配置
│   └── requirements.txt
│
├── 09-model-deployment/                # 模型部署与优化
│   ├── README.md
│   ├── code/
│   │   ├── quantization.py
│   │   ├── vllm_server.py
│   │   └── benchmark.py
│   └── configs/                         # 部署配置
│
├── 10-fullstack-integration/           # 前后端集成
│   ├── README.md
│   ├── code/
│   │   ├── streamlit_app.py
│   │   └── gradio_app.py
│   └── projects/
│       └── demo-system/
│
├── 11-evaluation-experiment/           # 模型评估与实验管理
│   ├── README.md
│   ├── code/
│   │   ├── evaluation.py
│   │   └── mlflow_tracking.py
│   ├── data/
│   │   └── test_dataset/
│   └── reports/                         # 实验报告
│
├── 12-performance-optimization/        # 性能优化
│   ├── README.md
│   ├── code/
│   │   ├── optimization_strategies.py
│   │   └── ablation_study.py
│   └── reports/
│       ├── optimization_v1.md
│       └── optimization_v2.md
│
├── 13-frontier-research/               # 前沿论文
│   ├── README.md
│   ├── papers/                          # 论文笔记
│   │   ├── paper1_review.md
│   │   └── paper2_review.md
│   └── reproduction/                    # 复现代码
│
└── 14-presentation/                    # 技术分享
    ├── README.md
    ├── slides/                          # PPT
    ├── demo_video/                      # 演示视频
    └── qa_preparation.md                # 问答准备

```

---

## 🎯 关键成功因素

### 1. 时间管理建议
- **每周投入**: 25-30小时（工作日晚上2-3h，周末8-10h）
- **每日计划**: 
  - 理论学习 40%
  - 代码实践 40%
  - 项目开发 20%（第二阶段后占比提升至60%）

### 2. 学习方法
- ✅ **费曼学习法**: 每学完一个知识点，用自己的话写笔记
- ✅ **刻意练习**: 不看答案独立实现代码
- ✅ **项目驱动**: 学即用，边学边做
- ✅ **定期复盘**: 每月总结学习成果与不足

### 3. 工程优势发挥点
- 🔧 系统架构设计（微服务、容器化、CI/CD）
- 🔧 性能优化（推理加速、并发处理、资源调度）
- 🔧 工程化能力（代码规范、测试、文档）
- 🔧 问题排查（日志分析、监控告警、调试能力）

### 4. 阶段性检查点
- **第1个月末**: 完成深度学习基础，能独立训练CNN
- **第3个月末**: 理解并微调CLIP/BLIP，完成第一阶段产出
- **第6个月末**: RAG系统基本功能完成，可演示
- **第9个月末**: 完整项目上线，具备生产级质量
- **第12个月末**: 完成优化与分享，准备转岗

---

## 🔗 资源汇总

### 综合学习平台
- [Hugging Face Learn](https://huggingface.co/learn) - 官方教程
- [动手学深度学习](https://zh.d2l.ai/)
- [Papers With Code](https://paperswithcode.com/)
- [GitHub Trending](https://github.com/trending/python)

### 社区与论坛
- [知乎 - AI话题](https://www.zhihu.com/topic/19551275)
- [机器之心](https://www.jiqizhixin.com/)
- [量子位](https://www.qbitai.com/)
- [Reddit - r/MachineLearning](https://www.reddit.com/r/MachineLearning/)

### 开源项目推荐
- [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory) - LLM微调
- [vLLM](https://github.com/vllm-project/vllm) - 推理优化
- [RAGFlow](https://github.com/infiniflow/ragflow) - RAG系统
- [LAVIS](https://github.com/salesforce/LAVIS) - 多模态工具库

### YouTube/B站频道
- [李沐](https://space.bilibili.com/1567748478)
- [跟李沐学AI](https://space.bilibili.com/1567748478)
- [3Blue1Brown](https://www.youtube.com/@3blue1brown) - 数学可视化

---

## 📊 进度追踪模板

| 阶段 | 开始日期 | 完成日期 | 完成度 | 核心产出 | 备注 |
|------|---------|---------|--------|---------|------|
| 第一阶段 | YYYY-MM-DD | YYYY-MM-DD | 0% | - | - |
| 第二阶段 | YYYY-MM-DD | YYYY-MM-DD | 0% | - | - |
| 第三阶段 | YYYY-MM-DD | YYYY-MM-DD | 0% | - | - |

---

## 💡 最后的话

这份计划是一个**高强度、项目驱动**的转型路线图。关键在于：

1. **保持节奏**: 每天进步一点，坚持12个月
2. **动手实践**: 代码量 > 理论量
3. **项目为王**: 第二阶段的多模态RAG项目是核心竞争力
4. **发挥优势**: 工程能力是你的差异化优势
5. **持续迭代**: 不求完美，先完成再优化

**转型成功的标志不是学会所有知识点，而是能够独立交付一个解决实际问题的完整AI系统。**

祝学习顺利！💪

---

---

## 📖 使用指南

### 如何开始学习

#### 第一步：环境准备
1. 配置Python开发环境（Python 3.9+）
2. 安装PyTorch和CUDA
3. 注册Hugging Face账号
4. 准备GPU环境（云GPU或本地）

#### 第二步：目录组织
每个模块的目录结构：
```
模块目录/
├── README.md           # 学习笔记
├── papers/            # 论文笔记
├── code/              # 代码实现
│   ├── xxx.py        # 具体实现
│   └── xxx.ipynb     # Jupyter笔记本
├── notebooks/         # 实验笔记本
└── projects/          # 实践项目
    └── project-name/  # 具体项目
```

#### 第三步：学习节奏

**每日时间安排（工作日）**:
- 晚上 8:00-9:00: 理论学习（视频/文档）
- 晚上 9:00-11:00: 代码实践

**周末时间安排**:
- 上午 9:00-12:00: 深入学习或项目开发
- 下午 2:00-6:00: 项目实践或论文阅读
- 晚上 8:00-10:00: 总结复盘

**每周目标**:
- 完成 1-2 个知识点的学习
- 编写至少 200 行代码
- 记录学习笔记
- 复盘本周收获

**每月检查点**:
- 回顾本月学习内容
- 完成阶段性项目
- 更新学习计划
- 调整学习策略

### 如何记录学习笔记

每个模块的 `README.md` 都包含学习笔记模板，建议：
1. 每日记录学习内容
2. 记录遇到的问题和解决方案
3. 总结核心概念
4. 链接相关代码

### 如何追踪进度

在每个模块的 README.md 中：
- 使用 `- [ ]` 标记待完成任务
- 完成后改为 `- [x]`
- 填写开始和完成日期
- 记录关键成果

### 三个阶段的学习重点

#### 第一阶段（1-3月）：打好基础
**目标**: 理解核心理论，能复现经典模型
- ⚠️ 不要急于求成，扎实掌握基础
- ✅ 动手实现比看懂更重要
- ✅ 边学边做，及时实践

#### 第二阶段（4-9月）：项目实战 ⭐
**目标**: 完成多模态RAG系统（核心项目）
- ⚠️ 这是最重要的阶段，决定转型成败
- ✅ 充分发挥工程优势
- ✅ 注重系统的完整性和工程质量
- ✅ 做好项目文档和代码规范

#### 第三阶段（10-12月）：深化提升
**目标**: 优化项目，准备答辩
- ✅ 深度优化而非广度扩展
- ✅ 跟踪1-2个前沿方向
- ✅ 准备技术分享材料

---

## 🎯 快速参考

### 时间线总览

```
月份    │ 第1月    │ 第2月    │ 第3月    │ 第4-6月  │ 第7-9月  │ 第10-12月
阶段    │    第一阶段：基础突击     │      第二阶段：工程实战      │  第三阶段：深化
重点    │ 深度学习 │ Transform│ 多模态   │ LLM微调  │ RAG项目  │ 优化+论文
        │ + CNN    │ + CLIP   │ + BLIP   │ + VLM    │ + 部署   │ + 答辩
```

### 14个学习模块速查

| # | 模块名称 | 阶段 | 核心产出 | 预计时长 |
|---|---------|------|---------|---------|
| 01 | 深度学习基础 | 1 | CNN/RNN实现 | 3-4周 |
| 02 | Transformer | 1 | Transformer实现 | 3-4周 |
| 03 | 对比学习 | 1 | CLIP应用 | 2-3周 |
| 04 | 多模态模型 | 1 | BLIP微调 | 2-3周 |
| 05 | LLM微调 | 2 | LoRA微调项目 | 4周 |
| 06 | 视觉语言模型 | 2 | LLaVA部署 | 3-4周 |
| 07 | 向量数据库 | 2 | RAG系统 | 3周 |
| 08 | 多模态RAG⭐ | 2 | **核心项目** | 8-10周 |
| 09 | 模型部署 | 2 | vLLM服务 | 2-3周 |
| 10 | 全栈集成 | 2 | Web应用 | 2-3周 |
| 11 | 模型评估 | 3 | 测试框架 | 2周 |
| 12 | 性能优化 | 3 | 优化报告 | 3-4周 |
| 13 | 前沿论文 | 3 | 论文复现 | 4周 |
| 14 | 技术分享 | 3 | 答辩材料 | 2周 |

### 每月目标检查点

**第1个月**:
- ✅ 完成深度学习基础
- ✅ 能独立训练CNN模型
- ✅ 理解反向传播原理

**第3个月**:
- ✅ 理解Transformer、CLIP、BLIP
- ✅ 完成多模态模型微调
- ✅ 交付第一阶段总结文档

**第6个月**:
- ✅ 掌握LoRA等微调方法
- ✅ RAG系统基本功能完成
- ✅ 核心项目可演示

**第9个月**:
- ✅ 多模态RAG系统上线
- ✅ 性能达到生产级
- ✅ 完整技术文档

**第12个月**:
- ✅ 项目V2.0优化完成
- ✅ 复现1-2篇论文
- ✅ 完成技术分享
- ✅ 准备转岗答辩

### 核心项目技术栈

```
前端: Streamlit / Gradio / React
│
API: FastAPI
│
├─ 数据处理
│  ├─ PaddleOCR (图像)
│  ├─ PyPDF2 (文档)
│  └─ Pandas (表格)
│
├─ 模型服务
│  ├─ Qwen/LLaMA (LLM)
│  ├─ LLaVA (VLM)
│  └─ BGE/CLIP (Embedding)
│
├─ 向量检索
│  └─ Milvus / Qdrant
│
└─ 部署优化
   ├─ vLLM (推理)
   ├─ Docker (容器)
   └─ Redis (缓存)
```

### 关键技术难点

1. **多模态数据处理** (难度: ⭐⭐⭐⭐)
   - PDF复杂布局解析
   - 图像OCR准确率
   - 解决方案: PaddleOCR + 后处理

2. **检索准确率** (难度: ⭐⭐⭐⭐⭐)
   - 语义理解不准
   - 解决方案: Hybrid Search + Rerank

3. **推理性能** (难度: ⭐⭐⭐⭐)
   - 延迟高、显存不足
   - 解决方案: vLLM + 量化

4. **LLM幻觉** (难度: ⭐⭐⭐⭐)
   - 回答不准确
   - 解决方案: RAG + Prompt工程

### 性能目标

| 指标 | 目标值 | 优秀值 |
|------|--------|--------|
| 检索延迟 | < 500ms | < 200ms |
| 生成延迟 | < 3s | < 1.5s |
| Recall@10 | > 85% | > 90% |
| 系统QPS | > 10 | > 50 |
| 显存占用 | < 16GB | < 12GB |

### 常见问题速查

**Q1: 没有GPU怎么办？**
- 使用Google Colab免费GPU
- 使用AutoDL、恒源云等云GPU
- 先学理论，关键实验用云GPU

**Q2: 时间不够怎么办？**
- 优先完成核心模块（01-04, 05-08）
- 减少非核心模块深度
- 但第8模块（核心项目）必须完成

**Q3: 遇到bug调不出来？**
- 先Google/百度搜索错误信息
- 查看GitHub Issues
- 在Stack Overflow提问
- 加入相关社区求助

**Q4: 感觉进度慢怎么办？**
- 复盘学习方法是否有效
- 是否陷入理论过深
- 及时调整，保持节奏

---

## 📝 进度追踪表

建议创建一个学习日志来追踪每日进度：

| 日期 | 学习模块 | 学习内容 | 时长 | 代码量 | 核心收获 | 遇到的问题 |
|------|---------|---------|------|--------|---------|-----------|
| 2025-12-16 | 01 | 神经网络基础 | 2h | 50行 | 理解反向传播 | - |

---

*最后更新时间: 2025-12-15*

