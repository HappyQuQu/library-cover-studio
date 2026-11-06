# Library Cover Studio 项目规则

- 先读 [贡献指南](CONTRIBUTING.md)。`web/` 是前端，`backend/` 是后端；界面沿用 `web/src/index.css` 和现有编辑器、模板、自动化组件。
- 界面改动同步简体中文和英文词典。语言切换应保留画布、输入和撤销历史；用户内容和模板原文按贡献指南处理。
- 使用项目锁定的 Node.js 和 pnpm，按改动运行 `pnpm check:i18n`、`pnpm test`、`pnpm build`。双语界面验收按 [I18n_QA](doc/I18n_QA.md) 检查状态和不同宽度。
