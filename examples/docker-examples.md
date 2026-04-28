# Docker 命令安全标注示例

日常生活中常见的 Docker 操作，看看 Command Safety Annotation 如何标注。

---

## 1. 安全操作（🟢 LOW）

### 查看容器列表

```
$ docker ps -a

ℹ️ 危险等级：🟢 LOW | docker=容器管理工具 ps=列出容器 -a=包括已停止的 ✅
```

### 查看日志

```
$ docker logs -f --tail 100 my-container

ℹ️ 危险等级：🟢 LOW
├── docker logs ─ 查看容器日志
├── -f ─ 持续跟踪新输出（类似 tail -f）
└── --tail 100 ─ 只显示最后 100 行
✅ 安全命令，不会修改任何数据
```

### 进入容器

```
$ docker exec -it my-container bash

ℹ️ 危险等级：🟢 LOW
├── docker exec ─ 在运行中的容器里执行命令
├── -it ─ 交互模式 + 终端
├── my-container ─ 目标容器名
└── bash ─ 启动 bash shell
✅ 安全命令，只读操作（除非你在容器里执行破坏性命令）
```

---

## 2. 需要谨慎（🟡 MEDIUM）

### 重启容器

```
$ docker restart my-container

⚠️ 危险等级：🟡 MEDIUM
├── docker restart ─ 重启容器
├── ⚠️ 重启期间服务会中断几秒到几十秒
├── 📌 如果容器内有未写入数据库的数据可能会丢失
└── ✅ 已确认：这对生产环境是安全操作（会 graceful shutdown）
```

### 删除特定容器

```
$ docker rm my-container

⚠️ 危险等级：🟡 MEDIUM
├── docker rm ─ 删除容器
├── ⚠️ 删除后容器无法再启动，但 volume 数据保留
├── 📌 确认目标容器名正确：docker ps -a
└── ✅ 容器日志和文件系统会丢失，但 volume 数据安全
```

### 停止所有容器

```
$ docker stop $(docker ps -q)

⚠️ 危险等级：🟡 MEDIUM
├── docker stop ─ 优雅停止容器
├── $(docker ps -q) ─ 获取所有运行中的容器 ID
├── ⚠️ 会停止所有正在运行的服务
├── 📌 如果数据库正在写入，可能会中断连接
└── ✅ 相比 kill，stop 会发送 SIGTERM 让程序优雅退出
```

---

## 3. 高风险操作（🔴 HIGH）

### 删除所有停止的容器

```
$ docker container prune

─────────────────────────────────────────
  ⚠️ 安全注解
─────────────────────────────────────────

【危险等级】🔴 HIGH

【命令拆解】
├── docker container prune ⭐ ─ 删除所有已停止的容器
└── ⚠️ 容器被删除后无法恢复

【风险提示】
⚠️ 所有已停止的容器会被一次性删除
📌 容器内的未提交更改会丢失
📌 容器日志也会被删除
✅ 先 docker ps -a 看看哪些容器会被删
✅ 如果想保留某些容器，先 docker start <container>
```

### 强制删除镜像

```
$ docker rmi -f $(docker images -q)

─────────────────────────────────────────
  ⚠️ 安全注解
─────────────────────────────────────────

【危险等级】🔴 HIGH

【命令拆解】
├── docker rmi ─ 删除镜像
├── -f ⭐ ─ 强制删除（即使有容器在使用）
└── $(docker images -q) ─ 获取所有镜像 ID

【风险提示】
⚠️ 删除所有 Docker 镜像！
📌 所有镜像需要重新 pull 或 build
📌 如果网络慢，重建环境可能需要数小时
✅ 先 docker images 看看有哪些镜像
✅ 通常只删除特定镜像：docker rmi <image-name>
```

---

## 4. 综合场景

### 彻底清理 + 重建

```
$ docker-compose down -v && \
  docker-compose build --no-cache && \
  docker-compose up -d

─────────────────────────────────────────
  ⚠️ 安全注解
─────────────────────────────────────────

第1段：docker-compose down -v ← 🔴 HIGH
├── docker-compose ─ Docker 编排工具
├── down ─ 停止并删除：容器 + 网络
└── -v ⭐ ─ 删除所有 volume！数据永久丢失！

第2段：docker-compose build --no-cache ← 🟡 MEDIUM
├── build ─ 重新构建镜像
├── --no-cache ⭐ ─ 不使用缓存，从头构建
└── ⚠️ 构建时间会很长，所有层都重新下载

第3段：docker-compose up -d ← 🟢 LOW
├── up ─ 创建并启动容器
├── -d ─ 后台运行
└── ✅ 安全操作

【整体风险提示】
⚠️ 这是「拆了重建」组合拳
📌 第 1 步的 -v 会删除所有持久化数据（数据库、配置文件等）
📌 第 2 步的 --no-cache 会让构建变慢但不会丢数据
📌 整体效果：新的空容器，所有数据从零开始
✅ 如果你只是想重启：docker-compose restart 就够了
✅ 如果你只是想重新构建：docker-compose up -d --build
```
