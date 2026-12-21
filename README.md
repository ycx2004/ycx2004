![ycx2004 · RAG, LoRA and LLM agents](./assets/layers.svg)

I build **RAG applications** and fine-tune **Qwen** for reasoning and code. &nbsp; [简体中文](./README.zh-CN.md)

### RAG · A shopping agent

> Find me headphones for a long flight, $100 max.

In my local prototype, Qdrant retrieves candidates from a sample catalog. A reranker scores how well they suit a long flight, and code filters out anything over budget. I measure ranking quality (NDCG@5), coverage (Recall@5), and constraint violations separately.

### LoRA · Qwen3.5-9B

I use ms-swift to train separate adapters for reasoning and code. On the reasoning task, I compare **BF16 LoRA** with **NF4 QLoRA** by tracking peak GPU memory, training throughput, and validation loss. I recheck the loss after merging the adapter into the base model.

### Open source

- **[Bilibili + YouTube Digest](https://github.com/ycx2004/bilibili-youtube-digest)** · Added multi-part video support and [regression tests](https://github.com/ycx2004/bilibili-youtube-digest/blob/main/tests/bilibili-subtitle-mismatch.test.js) for mismatched Bilibili subtitles.
- **[Claude Profile Manager](https://github.com/ycx2004/claude-profile-manager)** · Fixed profile switching in zsh and [gateway authentication upstream](https://github.com/Evan-Huang-yf/cc-cli/pull/2).
- **[Paper Notes Reader](https://github.com/ycx2004/paper-notes-reader)** · A searchable Markdown reader with MathJax for my [motion planning notes](https://ycx2004.github.io/paper-notes-reader/).
