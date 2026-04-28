# 🛡️ Command Safety Annotation

> Put an "airbag" on your command lines — every AI-generated command comes with danger level labels and parameter explanations, so beginners can use the terminal with confidence.

---

## 🤔 Why Do You Need This?

If you're using AI coding assistants (Claude, Cursor, GitHub Copilot, etc.), you've probably seen this:

```
$ rm -rf /project/cache/
```

The AI casually drops a command. You copy, paste, hit Enter...

**Wait — what does this command actually do? What does `-rf` mean? Is the path correct?**

For experienced developers, this is obvious. But for beginners — or even experienced devs in a hurry — an unfamiliar command can cause:

- 🔥 **Data loss** — `rm -rf` deleted the wrong directory
- 💥 **System corruption** — `dd` wrote to the wrong device
- 🐛 **Misconfiguration** — didn't understand what a flag did
- 😰 **Trust crisis** — unsure if the AI's command is safe to run

**Command Safety Annotation solves this problem.**

It defines a **standard format** for AI assistants when outputting commands: every command comes with a danger level tag, per-parameter explanation, and risk warnings. Like a car's airbag — invisible when you don't need it, life-saving when you do.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🔴🟡🟢 **Three-level danger rating** | HIGH (disaster) / MEDIUM (caution) / LOW (safe), at a glance |
| 🔍 **Per-parameter breakdown** | Each argument explained individually, dangerous ones marked ⭐ |
| 💡 **Risk warnings** | Consequences and safer alternatives for every command |
| 📋 **High-risk cheat sheet** | 16 common dangerous commands with ready-to-use warning templates |
| 🌐 **Edge cases covered** | Variable expansion, wildcards, pipes, multi-line commands and more |

### Preview

```
─────────────────────────────────────────
  🖥️ COMMAND
─────────────────────────────────────────

$ docker-compose down -v

─────────────────────────────────────────
  ⚠️ SAFETY ANNOTATION
─────────────────────────────────────────

【Danger Level】🔴 HIGH

【Command Breakdown】
├── docker-compose ─ Docker multi-container orchestration tool
├── down ─ Stop and remove containers (volumes excluded by default)
└── -v ⭐ ─ Also delete volumes! Persistent data will be LOST!

【Risk Warning】
⚠️ The -v flag deletes ALL volume data permanently
✅ Safer alternative: docker-compose down (without -v)
```

---

## 🚀 Quick Start

### Option 1: For Hermes Agent (recommended)

```bash
# Copy the skill to your Hermes skills directory
cp -r command-safety-annotation/skills/* ~/.hermes/skills/

# Restart Hermes Agent
hermes restart
```

Every command from your AI assistant will now include safety annotations automatically.

### Option 2: For Claude / Cursor / Copilot etc.

Add this to your project's `.clinerules` or custom instructions:

```markdown
## Command Safety Rules

When you output any shell command, follow this format:

1. Mark danger level: 🔴 HIGH / 🟡 MEDIUM / 🟢 LOW
2. Break down each parameter's meaning
3. Mark dangerous flags with ⭐
4. Provide risk warnings and safer alternatives
```

See [install/ai-assistant-rules.md](./install/ai-assistant-rules.md) for full rules.

---

## 📂 Project Structure

```
command-safety-annotation/
├── README.md                 # This file (English)
├── README_CN.md              # 中文版本
├── SKILL.md                  # Hermes Agent skill source file
├── examples/                 # Test examples
│   ├── docker-examples.md    # Docker command examples
│   ├── git-examples.md       # Git command examples
│   ├── system-examples.md    # System admin examples
│   └── dangerous-examples.md # High-risk command demos (DO NOT EXECUTE!)
├── install/
│   ├── ai-assistant-rules.md # Rules config for other AI tools
│   └── hermes-setup.md       # Hermes Agent setup guide
└── assets/
    └── preview.png           # Preview image (coming soon)
```

---

## 🧪 Test Examples

Check [examples/dangerous-examples.md](./examples/dangerous-examples.md) for how high-risk commands are annotated (**for testing only — DO NOT EXECUTE!**)

Check [examples/docker-examples.md](./examples/docker-examples.md) for daily Docker operations with safety annotations.

---

## 🤝 Contributing

PRs and Issues are welcome! You can:

- 📝 Add more dangerous commands to the cheat sheet
- 🌍 Translate into other languages
- 💡 Suggest better annotation formats

---

## 📄 License

MIT License

---

## 🙏 Why Share This?

[![GitHub stars](https://img.shields.io/github/stars/yourusername/command-safety-annotation?style=social)](https://github.com/yourusername/command-safety-annotation)

When I first started using AI coding assistants, I didn't understand what `docker-compose down -v` meant — and **lost all my configuration and data**. Later, I found many friends had similar experiences.

This project isn't meant to replace your judgment. It's an extra layer of protection — one more look before you hit Enter. 🌟

If your project uses a similar approach, feel free to reach out!
