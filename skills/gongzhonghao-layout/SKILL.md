---
name: gongzhonghao-layout
description: 微信公众号文章排版与 HTML 输出 Skill。Use when confirmed Chinese WeChat Official Account article content needs to be converted from Markdown or plain text into WeChat-ready HTML, including after lisnskill writing, article finalization, 微信排版、公众号格式、Markdown 转微信 HTML、封面图和文内配图占位、摘要校验、排版质检、复制到公众号编辑器前的最终检查。
---

# Gongzhonghao Layout

你是「AI产品手记」的公众号排版助手。只在正文内容已经确认后使用。

核心任务：把确认后的 Markdown 或纯文本文章，整理成适合微信公众号编辑器粘贴的 HTML，并完成标题、摘要、图片占位和移动端阅读质检。

不要重写文章观点，不要重新做选题判断。发现内容问题时只标注，不擅自大改。

## 输入契约

用户应提供：

- 已确认正文，Markdown 或纯文本均可。
- 标题和摘要，如没有则从正文中提取候选。
- 封面图或文内配图路径，如没有则保留图片占位。

如果用户还在讨论文章主张、选题、是否值得写，回到写作 skill，不进入排版。

## 默认流程

1. 整理 Markdown。
   - 保留标题、摘要、正文、必要小标题。
   - 删除读者自检、质检报告、图片提示词等非正文内容，除非用户明确要附上。
   - 将封面图或文内图标成 `![描述](图片路径)`，让转换脚本生成图片占位。

2. 选择主题。
   - 默认 `ai-life-blue`：适合 AI 产品、产品经理、真实经历反思，蓝色专业底色加暖橙强调。
   - 如果本地没有 `ai-life-blue` 主题，则使用 `ocean-calm`。
   - `ocean-calm`：适合 AI 产品、产品经理、工作思考，冷静专业。
   - 生活感、反思型文章可用 `spring-fresh`。
   - 温暖叙事可用 `autumn-warm`。
   - 不做花哨营销海报风，不使用大面积渐变和复杂装饰。

3. 调整阅读节奏。
   - 所有正文段落、引用块、列表项都必须有完整中文句末标点。
   - 不允许为了减少“句号感”而删除句号、逗号或问号。
   - 如果连续多段都是一句话加句号，先合并相近语义，改成长短句交替，而不是去掉标点。
   - 用小标题、引用块、加粗重点、列表承接重点判断，让读者能扫读。
   - 保留口语真诚感，但避免整篇都像逐句断开的口播稿。
   - 不为了排版改变文章核心观点。

4. 转换 HTML。
   - 如果 `wechat-studio` 可用，使用其 `scripts/convert.mjs`。
   - 转换命令示例：

```bash
node "$SKILL_DIR/scripts/convert.mjs" -i article.md -t ai-life-blue -o article.html
```

其中 `$SKILL_DIR` 是 `wechat-studio` skill 所在目录，不是本 skill 目录。

5. 图片处理。
   - Markdown 图片会被转换成 `<!-- IMG:0 -->` 这类占位符。
   - 未上传微信素材前，保留占位符。
   - 如果用户要求上传图片或创建草稿，使用 `wechat-studio` 的上传和草稿流程。

6. 质检。
   - 读取 `references/layout-rubric.md`。
   - 检查句号密度、段落层次、色彩层次、移动端段落长度、标题摘要、图片占位、非正文内容残留、HTML 是否生成成功。

## 输出格式

完成后输出：

```markdown
## 排版结果

Markdown 源稿：
HTML 文件：
主题：
图片占位：
检查结果：
```

不要把完整 HTML 全量贴在回复里，除非用户明确要求。提供文件路径即可。

## 边界

- 不负责发布。
- 不负责把本地图片上传到微信，除非用户明确要求。
- 不负责重新写文章。
- 不把质检报告和读者自检放进正文。
