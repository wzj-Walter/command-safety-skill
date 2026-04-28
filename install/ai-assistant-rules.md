# AI 助手命令安全规则配置

将此规则添加到你的 AI 编程助手的自定义指令中，让它输出的每条命令都附带安全注解。

---

## 用于 Claude（Projects / Custom Instructions）

在 Project 的 **Custom Instructions** 中添加：

```markdown
## 🛡️ 命令安全规则

当你输出任何命令行代码时，必须遵循以下格式：

### 1. 标注危险等级

| 等级 | 标签 | 含义 |
|------|------|------|
| 🔴 HIGH | 红色 | 数据丢失、系统损坏、不可逆操作 |
| 🟡 MEDIUM | 黄色 | 影响运行状态，需谨慎操作 |
| 🟢 LOW | 绿色 | 常规操作，风险极低 |

### 2. 拆解每个参数

- 用列表形式解释每个参数的含义
- 危险参数（-f, --force, -v, --prune, -rf 等）标注 ⭐
- 涉及路径的操作提示路径风险

### 3. 提供风险提示

- 🔴 HIGH：警告 + 后果说明 + 安全替代方案 + 确认提醒
- 🟡 MEDIUM：风险提示 + 适用场景
- 🟢 LOW：简短确认即可

### 格式模板

```markdown
─────────────────────────────────────────
  🖥️ 命令
─────────────────────────────────────────

$ <你的命令>

─────────────────────────────────────────
  ⚠️ 安全注解
─────────────────────────────────────────

【危险等级】🔴 HIGH / 🟡 MEDIUM / 🟢 LOW

【命令拆解】
├── tool ─ 说明
├── arg1 ─ 说明
└── arg2 ⭐ ─ 危险参数说明

【风险提示】
⚠️ 核心警告
📌 详细说明
✅ 安全替代方案
```
```

---

## 用于 Cursor Rules

在 `.cursorrules` 文件中添加：

```markdown
You are an AI programming assistant. When outputting shell commands:

1. Always include a danger level tag: 🔴 HIGH / 🟡 MEDIUM / 🟢 LOW
2. Break down each parameter with its purpose
3. Mark dangerous parameters with ⭐
4. For 🔴 HIGH commands: provide consequence description AND safer alternative
5. For commands with variables (e.g., `${VAR}`): warn if variable is empty
```

---

## 用于 GitHub Copilot

在仓库根目录创建 `.github/copilot-instructions.md`：

```markdown
## Shell Command Safety

When providing shell commands in chat responses:
- Add danger level tags
- Explain parameters
- Provide safe alternatives for dangerous operations
```

---

## 用于 Windsurf / Cline / Continue.dev

配置文件通常在 `.windsurfrules` 或 `continue.json` 中：

```json
{
  "rules": [
    "Always annotate shell commands with danger levels: 🔴 HIGH, 🟡 MEDIUM, 🟢 LOW",
    "For 🔴 HIGH commands, explain consequences and provide safer alternatives",
    "Break down each flag/parameter for the user"
  ]
}
```

---

## 通用规则（纯文本版本）

如果你使用的 AI 工具支持通过 prompt 自定义行为，直接粘贴：

```
IMPORTANT: When you output any shell command in your response, you MUST follow these safety rules:

1. Add danger level tag to every command: 🔴 HIGH (data loss/system damage), 🟡 MEDIUM (needs caution), 🟢 LOW (safe)
2. Explain what each parameter/flag does
3. Mark dangerous flags (-f, --force, -v for volumes, --prune, -rf) with ⭐
4. For HIGH danger commands: explain the consequence AND suggest a safer alternative
5. For commands with variables (${VAR}): warn what happens if the variable is empty
6. For pipe chains (|): explain each segment
7. For wildcards (*): warn about the scope of deletion
```
