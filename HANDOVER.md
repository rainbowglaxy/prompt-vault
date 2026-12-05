# Prompt Vault 交接说明

## 项目形态
- 单文件 `index.html`（HTML + CSS + JS 内联），约 27KB
- 不引入构建工具，不引入外部脚本和字体；保持单文件

## 数据模型
每条记录：
`{id, title, category, type: 'prompt'|'skill', content, desc, fav, uses, lastUsed, history[], createdAt, updatedAt}`
- `history` 最多 5 条：`{t, title, content}`
- 变量语法：`{{变量名}}`，正则 `VAR_RE`，允许中文，不含 `{}"'<>`

## 存储
- 本机：localStorage，键 `prompt_vault_items_v2`（兼容读取 `_v1`）
- 云端：`claude.use('db')`，路径 `data/users/<uid>/<id>`，每条一个文档（私有）
- 首次同步：按 `updatedAt` 合并，较新者胜出；之后以云端快照为准
- 保存统一走 `persist(item, isDelete)`，返回 `{ok, msg}`，调用方负责提示

## 平台能力（claude.ai 发布页）
发布时需声明：`{db:{}, user:{}, downloads:true, sample:{}}`
- `db` + `user`：云同步
- `downloads`：导出 JSON / SKILL.md
- `sample`：AI 测试，参数 `modelTier`
所有 `claude.use()` 调用都有 null 降级分支，必须保留。

## 平台约束
- 无 `alert` / `confirm` / `prompt`（删除用“二次点击确认”）
- 外部脚本只允许白名单 CDN；本项目不使用
- 页面内路由 hash 只用 `#sheet`（用于系统返回键关闭面板）
- 用户内容一律经 `escapeHtml` 或 `textContent` 输出

## 未完成项
- 标签系统
- AI 测试的多轮追问、自定义系统提示词
- 导入时的冲突预览

## 已知风险
- 首次同步时，在其他设备上已删除、但本机仍保留的条目会被恢复
- 云同步依赖登录态；未登录时仅本机存储，需提醒用户定期导出备份

## 迁移到其他平台
需替换两处：
1. 云同步（`initCloud` / `persist` 中的 `dbCol`）→ 自有后端（如 Supabase）
2. AI 测试（`getSample` / `testBtn`）→ 对应厂商 API
下载（`saveFile`）已有剪贴板降级，可改为 `<a download>`。
