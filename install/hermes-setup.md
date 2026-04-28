# Hermes Agent 安装指南

如何将 Command Safety Annotation skill 安装到 Hermes Agent 中。

---

## 前提条件

你已经安装了 Hermes Agent（[官方安装文档](https://hermes-agent.nousresearch.com/docs/)）。

---

## 安装步骤

### 方法一：复制 skill 文件

```bash
# 1. 克隆本项目
git clone https://github.com/<your-username>/command-safety-annotation.git

# 2. 复制 skill 到 Hermes skills 目录
cp command-safety-annotation/SKILL.md ~/.hermes/skills/software-development/command-safety-annotation/

# 3. 重启 Hermes Agent
hermes restart
```

### 方法二：使用 Hermes 的 skill 管理命令

```bash
# 如果使用 Hermes CLI 管理 skills
hermes skills import ./command-safety-annotation/SKILL.md
```

---

## 验证安装

```bash
# 查看已安装的 skills
hermes skills list

# 应该能看到 command-safety-annotation
```

---

## 如何工作

安装后，当你与 Hermes Agent 对话时，每次它输出命令行代码都会自动附带：

1. **危险等级标注** — 🔴 HIGH / 🟡 MEDIUM / 🟢 LOW
2. **参数拆解** — 每个参数的含义，危险参数 ⭐ 标注
3. **风险提示** — 后果说明 + 安全替代方案

无需任何触发词，skill 是自动生效的。

---

## 卸载

```bash
# 删除 skill 文件
rm -rf ~/.hermes/skills/software-development/command-safety-annotation/

# 重启 Hermes Agent
hermes restart
```
