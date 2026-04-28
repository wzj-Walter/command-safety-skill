# 🛡️ Command Safety Annotation

> 给你的命令行代码加上「安全气囊」—— 让 AI 智能体输出的每条命令都附带危险等级标注和参数解释，新手也能安心使用命令行。

---

## 🤔 为什么需要这个？

如果你正在使用 AI 编程助手（如 Claude、Cursor、GitHub Copilot 等），你一定遇到过这样的情况：

```
$ rm -rf /project/cache/
```

AI 轻描淡写地丢给你一行命令。你复制、粘贴、回车……

**等等 —— 这个命令到底在做什么？`-rf` 是什么意思？路径写对了么？**

对于有经验的开发者，这些一目了然。但对于新手，或者忙起来的时候，一行不熟悉的命令可能造成：

- 🔥 **数据丢失** — `rm -rf` 删错了目录
- 💥 **系统损坏** — `dd` 写错了设备
- 🐛 **配置错误** — 不知道参数含义导致配置错乱
- 😰 **信任危机** — 不确定 AI 给的命令是否安全，不敢执行

**Command Safety Annotation 就是为了解决这个问题而生。**

它定义了一种 AI 智能体输出命令时的**规范格式**：每条命令都附带危险等级、参数拆解解释、风险提示。就像汽车的安全气囊——平时看不见，出问题的时候保护你。

---

## ✨ 功能特点

| 特性 | 说明 |
|------|------|
| 🔴🟡🟢 **三级危险等级** | HIGH（灾难级）/ MEDIUM（谨慎级）/ LOW（安全级），一目了然 |
| 🔍 **参数逐条拆解** | 每个参数单独解释，危险参数 ⭐ 标注 |
| 💡 **风险提示** | 每段命令附带后果说明和替代方案 |
| 📋 **高危速查表** | 16 种常见高危命令的即用警告模板 |
| 🌐 **场景覆盖** | 变量展开、通配符、管道、多行命令等边界情况 |

### 效果预览

```
─────────────────────────────────────────
  🖥️ 命令
─────────────────────────────────────────

$ docker-compose down -v

─────────────────────────────────────────
  ⚠️ 安全注解
─────────────────────────────────────────

【危险等级】🔴 HIGH

【命令拆解】
├── docker-compose ─ Docker 多容器编排工具
├── down ─ 停止并删除容器（但不删 volume）
└── -v ⭐ ─ 连带删除 volume！数据永久丢失！

【风险提示】
⚠️ 警告：-v 会删除所有持久化数据
✅ 安全替代：docker-compose down（不加 -v）
```

---

## 🚀 快速开始

### 方式一：用于 AI 智能体（推荐）

如果你使用 **Hermes Agent**，直接加载 skill：

```bash
# 将 skill 复制到你的 skills 目录
cp -r command-safety-annotation/skills/* ~/.hermes/skills/

# 重启 Hermes Agent
hermes restart
```

之后 AI 输出的每条命令都会自动附带安全注解。

### 方式二：用于 Claude / Cursor / Copilot 等

在项目的 `.clinerules` 或自定义指令文件中加入：

```markdown
## 命令安全规则

当你输出任何命令行代码时，必须遵循以下格式：

1. 标注危险等级：🔴 HIGH（灾难性）/ 🟡 MEDIUM（需谨慎）/ 🟢 LOW（安全）
2. 拆解每个参数的含义
3. 对危险参数标注 ⭐
4. 提供风险提示和安全替代方案
```

详细规则请见 [install/ai-assistant-rules.md](./install/ai-assistant-rules.md)

---

## 📂 项目结构

```
command-safety-annotation/
├── README.md                 # 本文件（中文）
├── README_EN.md              # English version
├── SKILL.md                  # Hermes Agent skill 源文件
├── examples/                 # 测试示例
│   ├── docker-examples.md    # Docker 命令示例
│   ├── git-examples.md       # Git 命令示例
│   ├── system-examples.md    # 系统管理命令示例
│   └── dangerous-examples.md # 高危命令演示（请勿执行！）
├── install/
│   ├── ai-assistant-rules.md # 用于其他 AI 工具的规则配置
│   └── hermes-setup.md       # Hermes Agent 安装指南
└── assets/
    └── preview.png           # 效果预览图（待添加）
```

---

## 🧪 测试示例

查看 [examples/dangerous-examples.md](./examples/dangerous-examples.md) 了解高危命令的标注效果（**仅供测试，请勿执行！**）

查看 [examples/docker-examples.md](./examples/docker-examples.md) 查看日常 Docker 操作的安全标注示例。

---

## 🤝 贡献

欢迎提交 Issue 和 PR！你可以：

- 📝 补充更多高危命令到速查表
- 🌍 添加其他语言的翻译
- 💡 提出更好的标注格式

---

## 📄 协议

MIT License

---

## 🙏 为什么分享这个？

[![GitHub stars](https://img.shields.io/github/stars/yourusername/command-safety-annotation?style=social)](https://github.com/yourusername/command-safety-annotation)

我刚开始使用 AI 编程助手的时候，因为不理解一条 `docker-compose down -v` 的含义，**丢失了所有配置和数据**。后来我发现，身边很多朋友也遇到过类似的问题。

这个项目不是为了替代你的判断力，而是给你多一层保护——在你按下回车之前，多看一眼。🌟

如果你的项目也用到了类似的思路，欢迎来交流！
