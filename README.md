# Literature Map

脑影像与科研 AI 的论文关系图谱，整理 60 篇论文和 86 条论文关系。仓库包含可编辑网页、Draw.io 图、Obsidian Canvas、Kumu 导入表和论文笔记。

## 打开网页

可直接打开 `index.html`。若浏览器限制本地文件访问，在仓库目录运行：

```bash
python3 -m http.server 8000
```

然后访问 <http://127.0.0.1:8000/>。

网页中的编辑内容保存在当前浏览器。使用页面上的 JSON 导出和导入按钮备份或迁移编辑。

## 文件

- `index.html` 是可交互的论文关系图。支持筛选、缩放、论文多选和编辑关系。
- `research-literature.drawio` 是 diagrams.net / Draw.io 源图。
- `research-literature.canvas` 和 `papers/` 可用于 Obsidian。
- `kumu-paper-graph.xlsx` 可导入 Kumu。
- `papers/` 保存各论文的结构化笔记。
- [使用说明](使用说明.md) 介绍关系类型及图谱来源。

本仓库不包含论文 PDF。笔记和网页中的本地 PDF 引用需要原始论文文件，独立克隆本仓库时这些本地链接无法打开。网页中已有的在线来源链接仍可访问。
