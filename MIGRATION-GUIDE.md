# 迁移指南

> 如何将 Auto Test Platform 迁移到另一台 OpenClaw 机器

---

## 📦 打包项目

```bash
# 进入项目父目录
cd /home/node/.openclaw/workspace/user-data/projects/

# 打包项目
tar -czf auto-test-platform.tar.gz auto-test-platform/

# 查看打包大小
ls -lh auto-test-platform.tar.gz
```

---

## 🚚 传输到目标机器

### 方式1：SCP

```bash
scp auto-test-platform.tar.gz user@target-machine:/home/user/
```

### 方式2：U盘

```bash
# 复制到U盘
cp auto-test-platform.tar.gz /media/usb/

# 在目标机器上复制
cp /media/usb/auto-test-platform.tar.gz /home/user/
```

---

## 📥 解压和配置

```bash
# 解压
cd /home/user/
tar -xzf auto-test-platform.tar.gz

# 进入项目目录
cd auto-test-platform

# 查看文件
ls -la
```

---

## ⚙️ 配置 OpenClaw

### 方式1：环境变量

```bash
# 在 ~/.bashrc 或 ~/.zshrc 中添加
export PROJECT_ROOT=/home/user/auto-test-platform

# 生效
source ~/.bashrc
```

### 方式2：符号链接（推荐）

```bash
# 创建符号链接到 OpenClaw 工作空间
ln -s /home/user/auto-test-platform ~/.openclaw/workspace/projects/auto-test-platform
```

### 方式3：修改主配置

```bash
# 编辑 ~/.openclaw/openclaw.json
{
  "agents": {
    "list": [
      {
        "id": "test-coordinator",
        "cwd": "/home/user/auto-test-platform",
        ...
      }
    ]
  }
}
```

---

## ✅ 验证安装

### 1. 检查文件完整性

```bash
cd /home/user/auto-test-platform
ls -la

# 应该看到：
# .openclaw/
# AGENTS.md
# SOUL.md
# README.md
# skills/
# kb/
# ...
```

### 2. 检查配置

```bash
cat .openclaw/config.json

# 应该看到 9 个 Agent 的配置
```

### 3. 测试 Agent

```bash
# 启动 OpenClaw
openclaw chat

# 测试对话
用户: "你是谁？"

# 应该回复：
# "我是 Auto Test Platform 的总控..."
```

---

## 🔧 可选：安装依赖

如果需要运行 MCP 适配器：

```bash
# 安装 Python 依赖
pip install pyserial paramiko httpx pyyaml

# 或使用项目提供的 requirements.txt（如果有）
cd mcp-adapters/serial-mcp
pip install -r requirements.txt
```

---

## 📋 迁移检查清单

| 检查项 | 命令 | 期望结果 |
|--------|------|---------|
| 文件完整性 | `ls -la` | 看到所有目录 |
| 配置正确 | `cat .openclaw/config.json` | 9 个 Agent |
| SOUL.md 存在 | `cat SOUL.md` | 项目灵魂定义 |
| 知识库存在 | `ls kb/` | domain/asset/lesson |
| 技能存在 | `ls skills/` | 6+ 个 skill |

---

## 🚀 启动测试

```bash
# 与 Agent 对话
用户: "帮我测试蓝牙配对功能"

# Agent 会：
# 1. 读取 SOUL.md 知道身份
# 2. 读取 AGENTS.md 知道团队
# 3. 读取 skills/ 调用技能
# 4. 读取 kb/ 检索知识
# 5. 返回测试报告
```

---

## ⚠️ 注意事项

1. **路径问题**：确保 `.openclaw/config.json` 中的 `cwd` 路径正确
2. **权限问题**：确保有读写权限
3. **MCP 依赖**：如果要运行 MCP，需要安装对应依赖
4. **时区设置**：USER.md 中设置了 Asia/Shanghai，可根据需要修改

---

## 📞 问题排查

### 问题1：Agent 找不到技能

```bash
# 检查技能路径
ls skills/coordinator-skill/SKILL.md

# 检查配置
cat .openclaw/config.json | grep -A5 "test-coordinator"
```

### 问题2：知识库检索失败

```bash
# 检查知识库
ls kb/domain/modules/bluetooth.yaml
ls kb/asset/test-cases/bluetooth/
```

### 问题3：MCP 调用失败

```bash
# 检查 MCP 配置
cat .openclaw/config.json | grep -A10 "mcp"

# 检查依赖
pip list | grep pyserial
```

---

_版本：v1.0_
_创建时间：2026-04-01_
