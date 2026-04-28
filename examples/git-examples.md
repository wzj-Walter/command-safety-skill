# Git 命令安全标注示例

---

## 1. 安全操作（🟢 LOW）

```
$ git status

ℹ️ 安全 | git=版本控制 status=查看当前仓库状态 ✅
```

```
$ git log --oneline --graph

ℹ️ 安全 | log=查看提交历史 --oneline=简洁模式 --graph=图形化分支 ✅
```

```
$ git diff

ℹ️ 安全 | diff=查看未暂存的更改，只读操作 ✅
```

---

## 2. 需要谨慎（🟡 MEDIUM）

### 强制推送

```
$ git push --force origin main

─────────────────────────────────────────
  ⚠️ 安全注解
─────────────────────────────────────────

【危险等级】🟡 MEDIUM

【命令拆解】
├── git push ─ 推送到远程
├── --force ⭐ ─ 强制覆盖远程历史
├── origin ─ 远程仓库名
└── main ─ 分支名

【风险提示】
⚠️ 强制覆盖远程 main 分支的历史
📌 如果别人基于旧版本做了提交，他们的工作会被破坏
📌 这是修改已发布历史，不符合 git 最佳实践
✅ 安全替代：git push --force-with-lease（更安全的强制推送）
✅ `--force-with-lease` 会检查远程分支是否有你未知的新提交
```

### 丢弃本地更改

```
$ git reset --hard HEAD

─────────────────────────────────────────
  ⚠️ 安全注解
─────────────────────────────────────────

【危险等级】🔴 HIGH

【命令拆解】
├── git reset ─ 重置当前分支
├── --hard ⭐ ─ 丢弃所有本地修改（工作区和暂存区）
└── HEAD ─ 重置到当前提交的版本

【风险提示】
⚠️ 所有未提交的更改会永久丢失！
📌 如果你有未保存的工作，会被完全清除
📌 无法通过 git reflog 恢复 --hard 丢弃的未提交修改
✅ 替代方案：
   git stash（暂存更改，可以恢复）
   git checkout -p（选择性放弃部分修改）
```

### 删除分支

```
$ git branch -D feature/old-branch

─────────────────────────────────────────
  ⚠️ 安全注解
─────────────────────────────────────────

【危险等级】🟡 MEDIUM

【命令拆解】
├── git branch ─ 分支管理
├── -D ⭐ ─ 强制删除分支（即使未合并）
└── feature/old-branch ─ 目标分支名

【风险提示】
⚠️ 未合并的分支上的提交会丢失（除非你知道 commit hash）
📌 -d（小写）只在合并后删除；-D（大写）强制删除
📌 丢失的提交可能通过 git reflog 找回（7天后过期）
✅ 安全替代：git branch -d feature/old-branch（先合并再删除）
```

---

## 3. 高风险操作（🔴 HIGH）

### 重置到 N 次提交前

```
$ git reset --hard HEAD~5

─────────────────────────────────────────
  ⚠️ 安全注解
─────────────────────────────────────────

【危险等级】🔴 HIGH

【命令拆解】
├── git reset ─ 重置分支指针
├── --hard ⭐ ─ 丢弃所有更改
└── HEAD~5 ⭐ ─ 回退到 5 次提交之前

【风险提示】
⚠️ 丢弃最近 5 次提交及其所有更改！
📌 不仅仅是未提交的更改，5 次提交记录也会消失
📌 如果这些提交已推送到远程，远程和本地会不一致
📌 可以用 git reflog 找回（但较麻烦）
✅ 安全替代：git reset --soft HEAD~5（保留更改在暂存区）
```

### 改写提交信息

```
$ git commit --amend

⚠️ 危险等级：🟡 MEDIUM
├── git commit --amend ⭐ ─ 修改最近一次提交
├── ⚠️ 如果已推送，需要 force push
├── 📌 修改已推送的 commit 会影响其他人
└── ✅ 如果还没推送，这是安全的
```

### Cherry-pick 到错误分支

```
# 假设你在 main 分支上执行
$ git cherry-pick <commit-hash>

⚠️ 危险等级：🟡 MEDIUM
├── git cherry-pick ⭐ ─ 将某个提交应用到当前分支
├── ⚠️ 确认当前在正确的目标分支上！
├── 📌 在 main 上 cherry-pick 一个 feature 分支的提交？确认是要这样
├── 📌 cherry-pick 会产生新的 commit hash，可能导致后续合并冲突
└── ✅ 先用 git branch 确认当前分支
```

---

## 总结

| 命令 | 等级 | 核心风险 |
|------|------|---------|
| `git status` / `git log` / `git diff` | 🟢 | 安全 |
| `git push --force` | 🟡 | 覆盖远程历史 |
| `git reset --hard HEAD` | 🔴 | 丢弃未提交更改 |
| `git reset --hard HEAD~N` | 🔴 | 丢弃 N 次提交 |
| `git branch -D` | 🟡 | 删除未合并分支 |
| `git commit --amend` (已推送) | 🟡 | 需 force push |
| `git cherry-pick` | 🟡 | 注意分支上下文 |
