![ycx2004 · RAG、LoRA 与大模型智能体](./assets/layers.svg)

我做 **RAG 应用**，也针对推理和编程任务微调 **Qwen**。 &nbsp; [English](./README.md)

### RAG · 购物助手

> 想买副适合坐长途飞机的耳机，预算 100 美元。

我做了一个本地原型，用 Qdrant 从样例商品目录中检索耳机。重排模型判断每款耳机有多适合长途飞行，代码负责过滤超出预算的商品。评测时，我分别看排序质量（NDCG@5）、召回率（Recall@5）和违反硬性条件的次数。

### LoRA · Qwen3.5-9B

我用 ms-swift 分别训练推理和代码适配器。在推理任务上，我对比 **BF16 LoRA** 和 **NF4 QLoRA** 的峰值显存、训练吞吐量和验证损失。把适配器合并到基础模型后，我会再测一次验证损失。

### 开源项目

- **[Bilibili + YouTube Digest](https://github.com/ycx2004/bilibili-youtube-digest)** · 新增 B 站多分 P 视频支持，并为切换分 P 后的字幕错配问题写了[回归测试](https://github.com/ycx2004/bilibili-youtube-digest/blob/main/tests/bilibili-subtitle-mismatch.test.js)。
- **[Claude Profile Manager](https://github.com/ycx2004/claude-profile-manager)** · 修复了 zsh 中切换配置后旧凭据残留的问题。[网关认证修复](https://github.com/Evan-Huang-yf/cc-cli/pull/2)已被上游合并。
- **[Paper Notes Reader](https://github.com/ycx2004/paper-notes-reader)** · 为[机器人运动规划笔记](https://ycx2004.github.io/paper-notes-reader/)写的 Markdown 阅读器，支持搜索和 MathJax 公式渲染。
