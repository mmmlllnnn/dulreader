<div align="center">
  <img src="assets/logo.svg" alt="Dulreader Logo" width="84" height="84" />
  <h1>Dulreader</h1>
  <p>A single-file dual-pane reader for reading academic PDFs alongside sentence-by-sentence Markdown notes.</p>
  <p><a href="https://handsome.eu.org/Dulreader/dulreader.html"><strong>在线体验 · Live Demo</strong></a></p>
  <p><a href="#english">English</a> · <a href="#中文">中文</a></p>
  <p><a href="assets/dulreader-hero.webp"><img src="assets/dulreader-hero.webp" alt="Dulreader in Sepia mode in the foreground, with Light and Dark modes behind it. 护眼模式居中，亮色和暗色模式分列两侧。" width="960" /></a></p>
  <p><a href="assets/screenshots/dulreader-light.png">亮色 · Light</a> · <a href="assets/screenshots/dulreader-dark.png">暗色 · Dark</a> · <a href="assets/screenshots/dulreader-sepia.png">护眼 · Sepia</a></p>
</div>

---

<h2 id="english">English</h2>

### Why Dulreader

When reading papers alongside AI-generated or personal Markdown notes, switching back and forth between a PDF viewer and a Markdown file makes it easy to lose track of which note matches which sentence. Dulreader puts both side by side with direct sentence-level linking—packed into a single HTML file that runs locally in your browser.

### Features

- **Sentence-level bidirectional sync**: Click a sentence in the PDF to highlight it and jump to its Markdown card, or click a card to jump back to the PDF, joined by a live connecting curve.
- **Manual binding**: Drag-select text in the PDF to manually bind any unlocated sentence.
- **Cross-pane search**: Search across both PDF text and Markdown notes (`/` or `Ctrl+K`).
- **Local multi-paper shelf**: Keep multiple `PDF + .md` pairs, reading positions, and manual bindings in IndexedDB.
- **Reading controls**: Left/right pane swap, light/dark theme, PDF filters (Normal / Sepia / Dark), focus mode (`F`), and a collapsible TOC (click the top-left logo).

### Quick Start

1. Open `index.html` in a modern browser (or deploy on GitHub Pages).
2. Drag and drop a paper `.pdf` and its `.md` note file into the window.
3. Include a line starting with `Original:` or `原文：` in each Markdown entry:

```markdown
### Sentence 2.1
- **Original**: Consider a network of $N$ agents distributed over $L$ communication layers.
- **Notes**: Your translation or explanation here.
```

### License

Dulreader's source is available under the [PolyForm Noncommercial License 1.0.0](LICENSE).

- The license permits noncommercial use, modification, and redistribution under its terms. Permitted uses include personal study without an anticipated commercial application and use by educational institutions and public research organizations, regardless of their funding source.
- If you share a copy, include the license text or its official URL and keep the required copyright notice.
- For commercial uses outside the scope of the public license, contact the Dulreader maintainers for separate licensing. Third-party components are governed by their own licenses.

---

<h2 id="中文">中文</h2>

### 为什么做 Dulreader

对照论文 PDF 和逐句 Markdown 解析（如 AI 精读笔记或个人笔记）时，在两个窗口间反复找“这段解析对应原文哪一句”非常打断阅读思路。Dulreader 将 PDF 与解析放在同一屏并建立逐句双向联动，单 HTML 文件本地运行，无需安装。

### 功能

- **逐句双向联动**：点击 PDF 句子高亮并跳转对应解析卡片，点击卡片反查原文，两栏以实时曲线相连。
- **手动划选绑定**：遇到未自动定位的句子，可在 PDF 中划选原文手动绑定。
- **跨双栏搜索**：同时检索 PDF 原文与 `.md` 笔记（`/` 或 `Ctrl+K`）。
- **本地多论文书架**：在浏览器本地（IndexedDB）保存多组 `PDF + .md` 配对、阅读位置与手动绑定，随时切换。
- **视图控制**：支持左右栏互换、明暗主题、PDF 滤镜（原色 / 护眼 / 暗色）、专注模式（`F`）和目录大纲（点击左上角图标）。

### 快速使用

1. 用浏览器直接打开 `index.html`（或部署到 GitHub Pages）。
2. 将论文 `.pdf` 和对应的 `.md` 精读文件拖入窗口。
3. `.md` 中每条解析包含一行以 `原文：` 或 `Original:` 开头即可自动识别：

```markdown
### 句子 2.1
- **原文**：Consider a network of $N$ agents distributed over $L$ communication layers.
- **译文**：考虑一个由 $N$ 个智能体组成、分布在 $L$ 个通信层上的网络。
```

### 快捷键

| 快捷键 | 说明 |
| :--- | :--- |
| `J` / `K` | 下一句 / 上一句 |
| `/` 或 `Ctrl+K` | 跨双栏全文搜索 |
| `F` | 进入 / 退出专注模式 |
| `Esc` | 取消绑定 / 关闭弹窗 / 退出专注 / 取消选中 |

### 许可证

Dulreader 采用 [PolyForm Noncommercial License 1.0.0](LICENSE)，源码可供查阅。

- 可依照许可证条款使用、修改和再分发软件。许可范围包括非商业用途，例如无预期商业用途的个人学习，也包括教育机构及公共研究机构的使用，无论其经费来源如何。
- 再分发时须随附许可证全文或其官方网址，并保留指定的版权声明。
- 如需开展公开许可范围之外的商业使用，请联系 Dulreader 维护者另行取得授权。第三方组件适用各自的许可证。
