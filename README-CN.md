<div align="center">
  
<a href="https://vectify.ai/pageindex" target="_blank">
  <img src="https://github.com/user-attachments/assets/46201e72-675b-43bc-bfbd-081cc6b65a1d" alt="PageIndex Banner" />
</a>

<br/>
<br/>

<p align="center">
  <a href="https://trendshift.io/repositories/14736" target="_blank"><img src="https://trendshift.io/api/badge/repositories/14736" alt="VectifyAI%2FPageIndex | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>
</p>

# PageIndex：无需向量、基于推理的 RAG

<p align="center"><b>基于推理的 RAG&nbsp; ◦ &nbsp;无需向量数据库&nbsp; ◦ &nbsp;无需切块&nbsp; ◦ &nbsp;像人一样检索</b></p>

<h4 align="center">
  <a href="https://vectify.ai">🌐 官网</a>&nbsp; • &nbsp;
  <a href="https://chat.pageindex.ai">🖥️ 对话平台</a>&nbsp; • &nbsp;
  <a href="https://pageindex.ai/developer">🔌 MCP 与 API</a>&nbsp; • &nbsp;
  <a href="https://docs.pageindex.ai">📖 文档</a>&nbsp; • &nbsp;
  <a href="https://discord.com/invite/VuXuf29EUj">💬 Discord</a>&nbsp; • &nbsp;
  <a href="https://ii2abc2jejf.typeform.com/to/tK3AXl8T">✉️ 联系我们</a>&nbsp;
</h4>
  
</div>

<details open>
<summary><h2>📢 最新动态</h2></summary>

- 🔥 [**Agentic Vectorless RAG**](https://github.com/VectifyAI/PageIndex/blob/main/examples/agentic_vectorless_rag_demo.py) —— 一个简单的、可运行的 *智能体式无向量 RAG* [示例](https://github.com/VectifyAI/PageIndex/blob/main/examples/agentic_vectorless_rag_demo.py)，基于自托管的 PageIndex，并使用 OpenAI Agents SDK。
- [PageIndex Chat](https://chat.pageindex.ai) —— 面向专业长文档的人类式文档分析智能体[平台](https://chat.pageindex.ai)，也可通过 [MCP](https://pageindex.ai/developer) 或 [API](https://pageindex.ai/developer) 使用。
- [PageIndex Framework](https://pageindex.ai/blog/pageindex-intro) —— 深入介绍 PageIndex：一种 *智能体式、依赖上下文的树状索引* 框架，让 LLM 能够对长文档执行 *基于推理、接近人类方式的检索*。

</details>

---

# 📑 PageIndex 简介

如果你一直对向量数据库在长篇专业文档上的检索准确率不满意，那么 PageIndex 就是为这个问题而设计的。传统的向量型 RAG，本质上依赖的是语义“相似度”，而不是真正的“相关性”。但 **相似不等于相关**。真正有效的检索依赖的是 **相关性判断**，而相关性判断离不开 **推理能力**。尤其是在处理需要领域知识和多步推理的专业文档时，单纯的相似度搜索往往不够可靠。

受 AlphaGo 启发，我们提出了 **[PageIndex](https://vectify.ai/pageindex)**：一个 **无需向量**、**以推理为核心** 的 RAG 系统。它会先从长文档中构建出一个 **层级化树状索引**，再让 LLM **在这个索引之上进行推理**，从而完成 **具备智能体特征、具备上下文感知能力的检索**。

它模拟的是人类专家在复杂文档中定位、理解并提取知识的方式：通过树搜索逐层缩小范围，最终找到最相关的内容。PageIndex 的检索过程分为两步：

1. 为文档生成类似“目录”的 **树状结构索引**
2. 通过 **树搜索** 执行基于推理的检索

<div align="center">
  <a href="https://pageindex.ai/blog/pageindex-intro" target="_blank" title="The PageIndex Framework">
    <img src="https://docs.pageindex.ai/images/cookbook/vectorless-rag.png" width="70%">
  </a>
</div>

### 🎯 核心特性

与传统基于向量的 RAG 相比，**PageIndex** 具备以下特点：

- **无需向量数据库**：不依赖向量相似度搜索，而是通过文档结构和 LLM 推理完成检索。
- **无需切块**：文档按自然章节组织，而不是被机械拆成若干片段。
- **类人的检索方式**：模拟人类专家阅读复杂文档时的导航与信息提取过程。
- **更强的可解释性与可追踪性**：检索路径基于推理，可解释、可回溯，并带有页码和章节引用；不再依赖那种黑盒、近似性的向量搜索。

PageIndex 支撑的推理型 RAG 系统在 FinanceBench 上取得了 **98.7% 的 SOTA 准确率**，在专业文档分析场景中明显优于传统向量型 RAG。详情可参见我们的[博客文章](https://vectify.ai/blog/Mafin2.5)。

### 📍 进一步了解 PageIndex

如果你想更系统地了解它，可以阅读 [PageIndex 框架介绍](https://pageindex.ai/blog/pageindex-intro)。本仓库提供了开源代码，另外还可以查看 [cookbooks](https://docs.pageindex.ai/cookbook)、[tutorials](https://docs.pageindex.ai/tutorials) 和 [blog](https://pageindex.ai/blog)，获取更多使用指南与案例。

PageIndex 服务既可以作为类似 ChatGPT 的[对话平台](https://chat.pageindex.ai)直接使用，也可以通过 [MCP](https://pageindex.ai/developer) 或 [API](https://pageindex.ai/developer) 集成到你的系统中。

### 🛠️ 部署方式

- 自托管：通过本开源仓库在本地运行
- 云服务：直接使用我们的 [Chat Platform](https://chat.pageindex.ai/)，或通过 [MCP](https://pageindex.ai/developer) / [API](https://pageindex.ai/developer) 接入
- _企业版_：支持私有部署或本地化部署。详情可[联系我们](https://ii2abc2jejf.typeform.com/to/tK3AXl8T)或[预约演示](https://calendly.com/pageindex/meet)

### 🧪 快速上手

- 🔥 [**Agentic Vectorless RAG**](examples/agentic_vectorless_rag_demo.py)（**最新**）—— 一个简单但完整的 **智能体式无向量 RAG** [示例](https://github.com/VectifyAI/PageIndex/blob/main/examples/agentic_vectorless_rag_demo.py)，基于 *自托管* 的 PageIndex，使用 OpenAI Agents SDK。
- 试试 [Vectorless RAG](https://github.com/VectifyAI/PageIndex/blob/main/cookbook/pageindex_RAG_simple.ipynb) notebook —— 一个最小可运行的、基于 PageIndex 的推理型 RAG 示例。
- 查看 [Vision-based Vectorless RAG](https://github.com/VectifyAI/PageIndex/blob/main/cookbook/vision_RAG_pageindex.ipynb) —— 不依赖 OCR，直接基于页面图像完成视觉式、原生推理式 RAG 流程。
  
<div align="center">
  <a href="https://github.com/VectifyAI/PageIndex/blob/main/examples/agentic_vectorless_rag_demo.py" target="_blank" rel="noopener">
    <img src="https://img.shields.io/badge/View_on_GitHub-Agentic_Vectorless_RAG-blue?style=for-the-badge&logo=github" alt="View on GitHub: Agentic Vectorless RAG" />
  </a>
  <br/>
  <a href="https://colab.research.google.com/github/VectifyAI/PageIndex/blob/main/cookbook/pageindex_RAG_simple.ipynb" target="_blank" rel="noopener">
    <img src="https://img.shields.io/badge/Open_In_Colab-Vectorless_RAG-orange?style=for-the-badge&logo=googlecolab" alt="Open in Colab: Vectorless RAG" />
  </a>
  &nbsp;&nbsp;
  <a href="https://colab.research.google.com/github/VectifyAI/PageIndex/blob/main/cookbook/vision_RAG_pageindex.ipynb" target="_blank" rel="noopener">
    <img src="https://img.shields.io/badge/Open_In_Colab-Vision_RAG-orange?style=for-the-badge&logo=googlecolab" alt="Open in Colab: Vision RAG" />
  </a>
</div>

---

# 🌲 PageIndex 的树状结构

PageIndex 可以把很长的 PDF 文档转换成一种具有语义层次的 **树状结构**。它有点像“目录”，但不是给人看的传统目录，而是专门为大语言模型（LLM）优化过的结构表示。它尤其适合处理以下文档：

财报、监管披露文件、学术教材、法律文档、技术手册，以及任何超过 LLM 上下文窗口长度限制的长文档。

下面是一个 PageIndex 树结构的示例。你也可以查看更多[示例文档](https://github.com/VectifyAI/PageIndex/tree/main/examples/documents)以及自动生成的[树结构结果](https://github.com/VectifyAI/PageIndex/tree/main/examples/documents/results)。

```jsonc
...
{
  "title": "Financial Stability",
  "node_id": "0006",
  "start_index": 21,
  "end_index": 22,
  "summary": "The Federal Reserve ...",
  "nodes": [
    {
      "title": "Monitoring Financial Vulnerabilities",
      "node_id": "0007",
      "start_index": 22,
      "end_index": 28,
      "summary": "The Federal Reserve's monitoring ..."
    },
    {
      "title": "Domestic and International Cooperation and Coordination",
      "node_id": "0008",
      "start_index": 28,
      "end_index": 31,
      "summary": "In 2023, the Federal Reserve collaborated ..."
    }
  ]
}
...
```

你可以通过本开源仓库生成 PageIndex 树结构，也可以直接使用我们的 [API](https://pageindex.ai/developer)。

---

# ⚙️ 包的使用方法

你可以按照下面的步骤，为一个 PDF 文档生成 PageIndex 树。

### 1. 安装依赖

```bash
pip3 install --upgrade -r requirements.txt
```

### 2. 配置你的 LLM API Key

在项目根目录创建一个 `.env` 文件，填入你的 LLM API Key。项目通过 [LiteLLM](https://docs.litellm.ai/docs/providers) 支持多种 LLM 提供方：

```bash
OPENAI_API_KEY=your_openai_key_here
```

### 3. 为 PDF 生成 PageIndex 结构

```bash
python3 run_pageindex.py --pdf_path /path/to/your/document.pdf
```

<details>
<summary>可选参数</summary>
<br>
你可以通过额外参数自定义处理过程：

```
--model                  使用的 LLM 模型（默认：gpt-4o-2024-11-20）
--toc-check-pages        用于检测目录页的页数范围（默认：20）
--max-pages-per-node     每个节点允许的最大页数（默认：10）
--max-tokens-per-node    每个节点允许的最大 token 数（默认：20000）
--if-add-node-id         是否添加节点 ID（yes/no，默认：yes）
--if-add-node-summary    是否添加节点摘要（yes/no，默认：yes）
--if-add-doc-description 是否添加文档说明（yes/no，默认：yes）
```
</details>

<details>
<summary>Markdown 支持</summary>
<br>
PageIndex 也支持 Markdown 文件。你可以使用 `--md_path` 参数为 Markdown 文件生成树结构：

```bash
python3 run_pageindex.py --md_path /path/to/your/document.md
```

> 注意：在这个模式下，我们通过 Markdown 标题层级来判断节点结构，例如 `##` 表示二级标题，`###` 表示三级标题。因此请确保 Markdown 文件本身的层级是正确的。如果你的 Markdown 是由 PDF 或 HTML 转换而来，我们一般不建议使用这种方式，因为多数现有转换工具并不能很好地保留原始层级结构。更推荐先使用我们的 [PageIndex OCR](https://pageindex.ai/blog/ocr) 将 PDF 转为能保留原始层级的 Markdown，再配合这个模式使用。
</details>

## Agentic Vectorless RAG：示例

如果你想看一个基于 PageIndex 与 OpenAI Agents SDK 的完整端到端 **智能体式无向量 RAG** 示例，请参考 [`examples/agentic_vectorless_rag_demo.py`](examples/agentic_vectorless_rag_demo.py)。

```bash
# 安装可选依赖
pip3 install openai-agents

# 运行示例
python3 examples/agentic_vectorless_rag_demo.py
```

---

# 📈 案例研究：PageIndex 在金融问答基准中领先

[Mafin 2.5](https://vectify.ai/mafin) 是一个面向金融文档分析的推理型 RAG 系统，其核心能力由 **PageIndex** 提供。它在 [FinanceBench](https://arxiv.org/abs/2311.11944) 基准上取得了 **98.7% 准确率** 的 SOTA 成绩，显著超过传统向量型 RAG 系统。

PageIndex 的层级索引能力和推理驱动的检索机制，使它能够在 SEC 披露、财报和业绩说明等复杂金融文档中，更准确地定位并提取与问题最相关的上下文。

你可以查看完整的[基准测试结果](https://github.com/VectifyAI/Mafin2.5-FinanceBench)，以及我们的[博客文章](https://vectify.ai/blog/Mafin2.5)，了解更详细的对比与性能指标。

<div align="center">
  <a href="https://github.com/VectifyAI/Mafin2.5-FinanceBench">
    <img src="https://github.com/user-attachments/assets/571aa074-d803-43c7-80c4-a04254b782a3" width="70%">
  </a>
</div>

---

# 🧭 资源

* 📝 [Blog](https://pageindex.ai/blog)：技术文章、研究洞察和产品更新
* 🔧 [Developer](https://pageindex.ai/developer)：MCP 配置、API 文档与集成指南
* 🧪 [Cookbooks](https://docs.pageindex.ai/cookbook)：可直接运行的实战示例和进阶用法
* 📖 [Tutorials](https://docs.pageindex.ai/tutorials)：实用指南与方法策略，包括 *Document Search* 和 *Tree Search*

---

# ⭐ 支持我们

如果你喜欢这个项目，欢迎给我们点一个 Star 🌟。感谢支持！

<p>
  <img src="https://github.com/user-attachments/assets/eae4ff38-48ae-4a7c-b19f-eab81201d794" width="80%">
</p>

如果你在论文或项目中引用本工作，请使用以下格式：

```
Mingtian Zhang, Yu Tang and PageIndex Team,
"PageIndex: Next-Generation Vectorless, Reasoning-based RAG",
PageIndex Blog, Sep 2025.
```
