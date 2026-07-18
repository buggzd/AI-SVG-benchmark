# AI SVG Benchmark

一个面向浏览器的 AI SVG 电子展：不同生成模型围绕同一个视觉母题创作 SVG，前端以在线展览的方式展示、对比和索引这些作品。

当前展览主题是 **MIKU/01 · 合成声场**。项目是纯静态页面，不需要构建步骤，打开 `index.html` 即可预览。

## 在线预览

如果启用 GitHub Pages，可以把发布源设置为 `main` 分支根目录，然后访问仓库的 Pages 地址。

## 项目结构

```text
.
├── index.html          # 电子展前端页面
└── miku/
    ├── Prompts.txt     # 生成提示词记录
    └── *.svg           # AI 生成的 SVG 作品
```

## 如何贡献

欢迎提交 PR：

1. 新增 SVG 作品请放在 `miku/` 目录。
2. 不要覆盖或重写已有 SVG，除非 PR 明确说明是在更新某个模型的同名作品。
3. 在 `index.html` 的 `artworks` 数组中补充作品标题、模型名、文件路径、说明、主题色和画幅尺寸。
4. 如果使用了新的生成提示词，也请同步更新 `miku/Prompts.txt`。
5. 请确保 SVG 可以直接在浏览器中打开，并尽量避免外链资源。

## 本地预览

可以直接双击 `index.html`，或启动一个本地静态服务：

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 版权与说明

本项目是 AI SVG 生成效果展示与前端展览实验。请只提交你有权分享的作品和提示词。

项目中的网站代码按 MIT License 开源。SVG 作品与提示词默认也按 MIT License 分享，除非具体文件或 PR 中另有说明。

“初音未来 / Hatsune Miku / MIKU” 等名称和形象可能涉及其各自权利方的商标或版权；本项目为非官方 fan-art / benchmark 展示项目，与相关权利方无隶属、赞助或背书关系。
