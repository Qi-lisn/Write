# Write Skills

这个仓库保存「AI产品手记」公众号写作和排版相关 skills。

## Skills

- `skills/lisnskill`：公众号长文写作 skill，支持灵感来源读取、写作方向确认、AI 产品经理视角成稿、外部阅读扩展、读者收益框架、关注引导和文章确认后的公众号配图生成。
- `skills/gongzhonghao-layout`：公众号排版 skill，支持将确认后的 Markdown 文章转换为适合微信公众号编辑器粘贴的 HTML，并检查标点、段落、色彩和图片占位。

## Usage

把需要的 skill 目录复制到你的自定义 skills 目录中即可。

```bash
cp -R skills/lisnskill <your-skills-dir>/lisnskill
cp -R skills/gongzhonghao-layout <your-skills-dir>/gongzhonghao-layout
```

## Notes

- 只包含 skill 文件，不包含具体文章稿、HTML 和生成图片。
- `lisnskill` 依赖当前环境中可用的图片生成能力时，会优先调用 image2；没有 image2 但有 imagegen 时使用 imagegen。
- `gongzhonghao-layout` 推荐与 wechat-studio 的 Markdown 转 HTML 能力配合使用。
