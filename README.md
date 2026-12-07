# formula-page-answers

一个 Claude skill：问到带公式的知识点时，Claude 不在聊天里写公式，而是生成一个渲染好的公式页面（Claude artifact），并在页面里直接追问。

A Claude skill: for concept questions involving formulas, Claude answers on a rendered formula page (a Claude artifact) instead of plain-text chat, with in-page follow-up questions.

## 功能

- **公式正确显示**：MathJax 3（SVG 输出），下标、希腊字母都是真正的 LaTeX 排版。
- **可复制 LaTeX**：选中后 Ctrl/⌘+C 得到含 `$...$` 的源码；点一下公式复制该公式；「复制全文（含 LaTeX）」按钮。
- **可信度标签**：每条关键结论标「公认 / 原文 / 推断 / 待定」。
- **符号表和白话读法**：第一个公式前列出符号含义；每个独立公式下一句「读作：…」，可一键隐藏。
- **示意图和函数图**：膜构造示意图、坐标几何、函数图像等，用一段 JSON 描述，由页面画成 SVG；标签里可以写 LaTeX。追问窗口里的 AI 也能画。
- **页面内追问窗口**：选中原文点「追问」，右侧开临时窗口；可同时开多个，像标签页一样叠放、每次显示一个；新窗口只能从原文打开。窗口内可连续追问、选模型、拖动调宽，正文会被推开不被遮挡；刷新或离开再回来仍在，点 × 才丢弃。
- **联网搜索**：窗口里的 AI 可通过用户连接的 Parallel Search 连接器搜索并附来源；也可一键把记录带到新对话里联网核对。
- **正确性优先**：提示词要求 AI 依据教科书和公认文献独立回答，不把用户笔记当权威，不确定就明说。

## 文件

```
formula-page-answers/
├── SKILL.md                    # skill 说明（规则、页面结构、检查方法）
└── references/template.html    # 完整、测试过的页面模板
example.html                    # 模板的独立副本，便于直接查看代码
```

## 安装

- **Claude.ai**：下载仓库根目录的 `formula-page-answers.skill`，在 Claude 的 Skills 设置里上传。
- **Claude Code**：把 `formula-page-answers/` 复制到 `~/.claude/skills/`。

## 依赖与限制

- 面向 Claude artifact：追问窗口依赖 artifact 的 `sample` 能力，联网依赖 `mcp` 能力和 Parallel Search 连接器。在普通浏览器里直接打开 `example.html`，公式和复制功能可用，但追问窗口不会出现。
- 追问记录只存在当前浏览器的 localStorage，不跨设备。
- 公式渲染从 cdnjs 加载 MathJax 3.2.2。

## 致谢

可信度标签、符号表和白话读法的思路参考了 [terrylica/cc-skills](https://github.com/terrylica/cc-skills) 中的 `teachback` skill。
