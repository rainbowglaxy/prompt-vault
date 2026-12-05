# Prompt Vault

单文件 HTML 应用，用来收藏、整理和测试 Prompt 与 Skill。

## 功能
- Prompt / Skill 管理：分类、搜索、收藏、克隆、最近 5 个历史版本
- `{{变量}}` 占位符（支持中文），详情页逐个填写并实时预览，一键复制
- Skill 触发描述，可导出 `SKILL.md`
- JSON 导出 / 导入
- AI 测试（快速 / 标准 / 深度三档）
- 亮色 / 暗色自适应，手机优先

## 运行
直接用浏览器打开 `index.html` 即可，无构建步骤、无依赖。

完整功能（账号云同步、文件下载、AI 测试）依赖 claude.ai 发布页提供的 `claude.use(...)` 能力。在其他环境运行时会自动降级：数据只存 localStorage，导出改为复制到剪贴板，AI 测试提示不可用。

接手开发请先阅读 [HANDOVER.md](HANDOVER.md)。
