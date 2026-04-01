# README.md - Auto Test Platform

> 基于 Agent + Skill + MCP 的智能测试平台

---

## 🎯 项目定位

**让测试团队自己跑起来**：
- 输入：用户需求（自然语言）
- 输出：测试报告（markdown）
- 中间：Agent 团队协作 + 技能调用 + MCP 执行

---

## 🏗️ 架构

```
用户需求
    ↓
主控 → test-coordinator（测试指挥官）
    ↓
并行派发：
  - tester-bluetooth（蓝牙测试员）
  - tester-wifi（WiFi测试员）
  - tester-audio（音频测试员）
  - tester-power（电源测试员）
    ↓
执行测试（Skills + MCP + KB）
    ↓
汇总报告 → 人工复核
    ↓
反馈 → EvoTest 小组进化
```

---

## 👥 团队成员

### Test Team（9人）

| Agent | 职责 |
|-------|------|
| test-coordinator | 需求分析、场景拆解、并行派发、汇总报告 |
| tester-bluetooth | 蓝牙模块测试 |
| tester-wifi | WiFi模块测试 |
| tester-audio | 音频模块测试 |
| tester-power | 电源模块测试 |

### EvoTest Team（3人）

| Agent | 职责 |
|-------|------|
| analyzer | 分析反馈、归类问题 |
| optimizer | 修改技能、测试验证 |
| publisher | 审核变更、版本发布 |

---

## 📂 项目结构

```
auto-test-platform/
├── .openclaw/
│   └── config.json          # Agent 注册配置
├── agents/                   # Agent 定义（可选）
├── skills/                   # 技能库
│   ├── coordinator-skill/
│   ├── retriever-skill/
│   ├── bluetooth-test-skill/
│   ├── feedback-analyzer-skill/
│   ├── skill-optimizer-skill/
│   └── skill-publisher-skill/
├── mcp-adapters/             # MCP 适配器（待开发）
│   ├── serial-mcp/
│   ├── ssh-mcp/
│   └── http-mcp/
├── kb/                       # 知识库
│   ├── domain/modules/
│   ├── asset/test-cases/
│   └── lesson/
├── memory/                   # 记忆（可选）
├── docs/                     # 文档
├── SOUL.md                   # 项目灵魂
├── AGENTS.md                 # 协作规范
├── MEMORY.md                 # 记忆索引
├── USER.md                   # 用户信息
└── README.md                 # 本文件
```

---

## 🚀 快速开始

### 1. 复制到目标机器

```bash
# 打包项目
tar -czf auto-test-platform.tar.gz auto-test-platform/

# 复制到目标机器
scp auto-test-platform.tar.gz user@target-machine:~/

# 解压
ssh user@target-machine
tar -xzf auto-test-platform.tar.gz
cd auto-test-platform
```

### 2. 配置 OpenClaw

```bash
# 设置项目根目录为环境变量
export PROJECT_ROOT=/home/user/auto-test-platform

# 或者在 openclaw.json 中配置
# 参考 .openclaw/config.json
```

### 3. 启动测试

```
用户: "帮我测试蓝牙配对功能"
```

平台会自动：
1. test-coordinator 拆解需求
2. 派发给 tester-bluetooth
3. 执行测试
4. 返回报告

---

## 📋 配置清单

| 配置项 | 文件 | 状态 |
|--------|------|------|
| Agent 注册 | `.openclaw/config.json` | ✅ |
| 项目灵魂 | `SOUL.md` | ✅ |
| 协作规范 | `AGENTS.md` | ✅ |
| 核心技能 | `skills/*/SKILL.md` | ✅ |
| 知识库 | `kb/` | ✅ 基础 |
| MCP 适配器 | `mcp-adapters/` | 🟡 待开发 |

---

## 🎯 核心特性

### 1. Agent 团队模式

- ✅ 真正的并行执行
- ✅ 独立状态管理
- ✅ 容错隔离
- ✅ 独立进化

### 2. 知识驱动

- 领域知识：模块规格
- 复用资产：历史用例
- 避坑指南：踩坑记录
- 最佳实践：经验总结

### 3. 人机协作

- AI：90% 重复性工作
- 人工：10% 关键决策

### 4. 持续进化

- 反馈分析
- 技能优化
- 版本发布
- 知识沉淀

---

## 📚 文档

- [SOUL.md](./SOUL.md) - 项目灵魂
- [AGENTS.md](./AGENTS.md) - Agent 协作规范
- [MEMORY.md](./MEMORY.md) - 记忆索引
- [USER.md](./USER.md) - 用户信息

---

## 🔧 待开发

1. **MCP 适配器**
   - serial-mcp（串口通信）
   - ssh-mcp（SSH 远程执行）
   - http-mcp（HTTP API）

2. **其他模块技能**
   - wifi-test-skill
   - audio-test-skill
   - power-test-skill

3. **更多知识库**
   - WiFi 模块规格
   - 音频模块规格
   - 电源模块规格

---

## 📞 支持

- 项目位置：`user-data/projects/auto-test-platform/`
- 配置文件：`.openclaw/config.json`
- 核心文档：`SOUL.md`, `AGENTS.md`

---

_版本：v1.0_
_创建时间：2026-04-01_
