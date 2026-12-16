# Clawd 400 像素动图包（AstrBot Meme Pack）

基于 [khiqwq/clawd-400](https://github.com/khiqwq/clawd-400)（原作者：风花叶）整理的 **AstrBot Meme Manager** 标准化表情包仓库，包含全部 400 个 480×480 透明背景像素 GIF 动图，按原始主题分为 8 个分类（不含语义描述文件 `semantic_metadata.json`）。

## 目录结构

```text
astrbot-meme-pack-clawd-400/
├── manifest.json
├── LICENSE
├── README.md
└── memes/
    ├── video/      (40)
    ├── summer/     (13)
    ├── emotions/   (60)
    ├── life/       (59)
    ├── dev/        (60)
    ├── sports/     (60)
    ├── costumes/   (56)
    └── seasons/    (52)
```

## 许可协议

本表情包素材遵循 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 协议（署名即可商用），原作者为 **风花叶（[khiqwq/clawd-400](https://github.com/khiqwq/clawd-400)）**。

## 提交到 `astrbot-meme-pack-index` 的参考条目

将本仓库推送到你的 GitHub 公开仓库（例如 `<your-github>/astrbot-meme-pack-clawd-400`）后，可在 `community-index.json` 的 `packs` 中添加如下条目并提交 PR（`previews` 请替换为你的仓库实际 Raw 图片链接）：

```json
{
  "id": "clawd-400",
  "name": "Clawd 400 像素动图包",
  "maintainer": "<your-github-handle>",
  "description": "400 个 Clawd 透明背景像素动图（480×480），按编程、情绪、日常、运动等分为 8 类。",
  "verified": false,
  "source": {
    "type": "github",
    "repo": "<your-github-handle>/astrbot-meme-pack-clawd-400",
    "ref": "main",
    "subpath": "."
  },
  "previews": [
    "https://raw.githubusercontent.com/<your-github-handle>/astrbot-meme-pack-clawd-400/main/memes/video/008_phones_on.gif",
    "https://raw.githubusercontent.com/<your-github-handle>/astrbot-meme-pack-clawd-400/main/memes/video/001_cook_veggies.gif"
  ],
  "license": "CC-BY-4.0 (Original art by 风花叶 / khiqwq/clawd-400)",
  "tags": ["clawd", "pixel-art", "gif", "animated", "dev", "cute"]
}
```
