# PageIndex 项目架构与使用指南

## 项目架构

PageIndex 是一个无向量、基于推理的 RAG (Retrieval-Augmented Generation) 系统，专为处理长文档而设计。项目采用模块化架构，主要组件如下：

### 核心模块

- **pageindex/**：主要代码目录
  - __init__.py：导出主要函数和类
  - **page\_index.py**：核心功能实现，处理PDF文件并生成树结构
  - **page\_index\_md.py**：处理Markdown文件的模块
  - **retrieve.py**：提供文档检索功能
  - **client.py**：客户端类，用于与PageIndex服务交互
  - **utils.py**：工具函数集合
  - **config.yaml**：配置文件，定义默认参数
- **run\_pageindex.py**：主脚本，用于运行PageIndex处理文档
- **requirements.txt**：项目依赖文件

### 工作流程

1. **输入处理**：接收PDF或Markdown文件作为输入
2. **目录检测**：自动检测文档中的目录（TOC）
3. **结构提取**：根据目录或直接从文档内容提取层次结构
4. **树状索引生成**：将文档组织成树状结构，包含节点标题、页码范围和摘要
5. **验证与修复**：验证生成的索引准确性并修复错误
6. **结果输出**：将生成的树状结构保存为JSON文件

## 依赖关系

项目使用以下依赖库：

| 依赖项           | 版本     | 用途               |
| ------------- | ------ | ---------------- |
| litellm       | 1.82.0 | LLM调用库，支持多种LLM模型 |
| pymupdf       | 1.26.4 | PDF文件处理库         |
| PyPDF2        | 3.0.1  | PDF文件处理库         |
| python-dotenv | 1.1.0  | 环境变量管理           |
| pyyaml        | 6.0.2  | YAML配置文件处理       |
| openai-agents | 可选     | 用于示例代码中的代理功能     |

## 本地启动与使用

### 1. 环境准备

1. **克隆仓库**：
   ```bash
   git clone https://github.com/VectifyAI/PageIndex.git
   cd PageIndex
   ```
2. **安装依赖**：
   ```bash
   pip3 install --upgrade -r requirements.txt
   ```
3. **配置环境变量**：
   创建 `.env` 文件并添加您的LLM API密钥：
   ```bash
   OPENAI_API_KEY=your_openai_key_here
   ```

### 2. 基本使用

#### 处理PDF文件

```bash
python3 run_pageindex.py --pdf_path /path/to/your/document.pdf
```

#### 处理Markdown文件

```bash
python3 run_pageindex.py --md_path /path/to/your/document.md
```

### 3. 高级选项

| 参数                       | 描述              | 默认值               |
| ------------------------ | --------------- | ----------------- |
| --model                  | 使用的LLM模型        | gpt-4o-2024-11-20 |
| --toc-check-pages        | 检查目录的页数         | 20                |
| --max-pages-per-node     | 每个节点的最大页数       | 10                |
| --max-tokens-per-node    | 每个节点的最大 token 数 | 20000             |
| --if-add-node-id         | 是否添加节点ID        | yes               |
| --if-add-node-summary    | 是否添加节点摘要        | yes               |
| --if-add-doc-description | 是否添加文档描述        | yes               |
| --if-add-node-text       | 是否添加节点文本        | no                |

### 4. 示例使用

#### Agentic Vectorless RAG 示例

```bash
# 安装可选依赖
pip3 install openai-agents

# 运行演示
python3 examples/agentic_vectorless_rag_demo.py
```

### 5. 输出结果

处理完成后，生成的树状结构将保存到 `./results/` 目录，文件名格式为 `{document_name}_structure.json`。

示例输出结构：

```json
{
  "doc_name": "example-document",
  "doc_description": "This document discusses...",
  "structure": [
    {
      "title": "Introduction",
      "node_id": "0001",
      "start_index": 1,
      "end_index": 5,
      "summary": "The introduction provides an overview of...",
      "nodes": [
        {
          "title": "Background",
          "node_id": "0002",
          "start_index": 2,
          "end_index": 3,
          "summary": "The background section explains..."
        }
      ]
    }
  ]
}
```

## 核心功能

1. **无向量数据库**：使用文档结构和LLM推理进行检索，而非向量相似度搜索
2. **无分块处理**：文档按自然章节组织，而非人工分块
3. **类人检索**：模拟人类专家浏览和提取复杂文档知识的方式
4. **更好的可解释性**：基于推理的检索，可追踪且可解释，带有页面和章节引用
5. **支持多种文档格式**：支持PDF和Markdown文件
6. **智能摘要**：自动为文档和章节生成摘要

## 部署选项

1. **自托管**：使用本开源仓库在本地运行
2. **云服务**：使用官方 [Chat Platform](https://chat.pageindex.ai/)，或通过 [MCP](https://pageindex.ai/developer) 或 [API](https://pageindex.ai/developer) 集成
3. **企业部署**：私有或本地部署。请 [联系我们](https://ii2abc2jejf.typeform.com/to/tK3AXl8T) 了解更多详情

## 性能与应用

PageIndex 驱动的推理型 RAG 系统在 FinanceBench 基准测试中达到了 **98.7% 的准确率**，展示了在专业文档分析方面优于传统向量型 RAG 解决方案的性能。

适用于以下场景：

- 金融报告分析
- regulatory  filings 分析
- 学术教科书理解
- 法律或技术手册导航
- 任何超出 LLM 上下文限制的长文档

## 资源

- 📝 [Blog](https://pageindex.ai/blog)：技术文章、研究见解和产品更新
- 🔧 [Developer](https://pageindex.ai/developer)：MCP 设置、API 文档和集成指南
- 🧪 [Cookbooks](https://docs.pageindex.ai/cookbook)：实践示例和高级用例
- 📖 [Tutorials](https://docs.pageindex.ai/tutorials)：实用指南和策略，包括文档搜索和树搜索

## 支持与贡献

如果您喜欢这个项目，请给我们一个星标 ⭐！

如有问题或建议，请通过以下方式联系我们：

- [Discord](https://discord.com/invite/VuXuf29EUj)
- [Twitter](https://x.com/PageIndexAI)
- [LinkedIn](https://www.linkedin.com/company/vectify-ai/)

## 引用

请引用此工作：

```
Mingtian Zhang, Yu Tang and PageIndex Team,
"PageIndex: Next-Generation Vectorless, Reasoning-based RAG",
PageIndex Blog, Sep 2025.
```

或使用 BibTeX 引用：

```bibtex
@article{zhang2025pageindex,
  author = {Mingtian Zhang and Yu Tang and PageIndex Team},
  title = {PageIndex: Next-Generation Vectorless, Reasoning-based RAG},
  journal = {PageIndex Blog},
  year = {2025},
  month = {September},
  note = {https://pageindex.ai/blog/pageindex-intro},
}
```

© 2026 [Vectify AI](https://vectify.ai)
