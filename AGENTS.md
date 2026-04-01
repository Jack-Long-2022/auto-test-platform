# AGENTS.md - Agent 协作规范

> 定义 Agent 之间的协作流程、消息格式、状态管理

---

## 🏗️ 团队架构

```
┌─────────────────────────────────────────────────┐
│         🧠 主控（总入口）                         │
│   接收用户需求 → 调度 test-coordinator           │
└────────────────────┬────────────────────────────┘
                     │ sessions_spawn
                     ▼
┌─────────────────────────────────────────────────┐
│     🔧 test-coordinator（测试指挥官）            │
│   拆解场景 → 并行派发 → 汇总报告 → 推送人工       │
└────────────────────┬────────────────────────────┘
                     │ sessions_spawn (并行)
        ┌────────────┼────────────┬────────────┐
        ▼            ▼            ▼            ▼
┌──────────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│tester-bluetooth│ │tester-wifi│ │tester-audio│ │tester-power│
└──────────────┘ └──────────┘ └──────────┘ └──────────┘
        │            │            │            │
        └────────────┼────────────┘            │
                     │                         │
                     ▼                         ▼
┌─────────────────────────────────────────────────┐
│          📚 Skills + MCP + KB（共享资源）         │
└─────────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│   🔧 EvoTest 小组（技能进化）                     │
│   analyzer → optimizer → publisher              │
└─────────────────────────────────────────────────┘
```

---

## 👥 Agent 清单

### Test Team

| Agent ID | 名称 | 工具权限 | 专属 Skill |
|----------|------|---------|-----------|
| `test-coordinator` | 测试指挥官 | read, write, exec, sessions_spawn | coordinator-skill |
| `tester-bluetooth` | 蓝牙测试员 | read, write, exec | bluetooth-test-skill |
| `tester-wifi` | WiFi测试员 | read, write, exec | wifi-test-skill |
| `tester-audio` | 音频测试员 | read, write, exec | audio-test-skill |
| `tester-power` | 电源测试员 | read, write, exec | power-test-skill |

### EvoTest Team

| Agent ID | 名称 | 工具权限 | 专属 Skill |
|----------|------|---------|-----------|
| `analyzer` | 反馈分析员 | read, write | feedback-analyzer-skill |
| `optimizer` | 技能优化员 | read, write, exec | skill-optimizer-skill |
| `publisher` | 技能发布员 | read, write, exec | skill-publisher-skill |

### 共享 Skill

- `retriever-skill` - 知识检索
- `contributor-skill` - 知识贡献
- `script-generator-skill` - 脚本生成

---

## 🔄 协作流程

### 主循环：测试作业

#### 1. 需求接收

**触发**：用户提交测试需求

**执行者**：主控

**流程**：
```
用户输入需求
    ↓
主控调用 sessions_spawn
    ↓
派发给 test-coordinator
```

**消息格式**：
```json
{
  "type": "test_request",
  "payload": {
    "requirement": "测试蓝牙配对和WiFi连接",
    "priority": "high",
    "deadline": "2026-04-02T18:00:00+08:00"
  }
}
```

---

#### 2. 需求拆解

**触发**：test-coordinator 接收到需求

**执行者**：test-coordinator

**流程**：
```
接收需求
    ↓
调用 coordinator-skill
    ↓
分析需求 → 拆解成 N 个测试场景
    ↓
生成 dispatch_plan
```

**输出**：
```json
{
  "scenarios": [
    {
      "id": "SC-001",
      "module": "bluetooth",
      "description": "蓝牙首次配对测试",
      "assigned_to": "tester-bluetooth",
      "priority": "high"
    },
    {
      "id": "SC-002",
      "module": "wifi",
      "description": "WiFi基础连接测试",
      "assigned_to": "tester-wifi",
      "priority": "medium"
    }
  ],
  "dispatch_plan": {
    "parallel": true,
    "timeout_minutes": 60
  }
}
```

---

#### 3. 并行派发

**触发**：test-coordinator 完成拆解

**执行者**：test-coordinator

**流程**：
```
遍历 scenarios
    ↓
为每个场景 sessions_spawn 对应的 tester
    ↓
等待所有 tester 完成（sessions_yield）
```

**代码示例**：
```python
# 伪代码
for scenario in scenarios:
    sessions_spawn(
        agentId=f"tester-{scenario.module}",
        task=scenario,
        mode="run"
    )

# 等待所有完成
results = sessions_yield()
```

---

#### 4. 测试执行

**触发**：tester 接收到场景

**执行者**：tester-XXX

**流程**：
```
接收场景
    ↓
① 检索知识库（retriever-skill）
    ↓
② 生成测试用例（专属 skill）
    ↓
③ 转换脚本（script-generator-skill）
    ↓
④ 执行 MCP 调用
    ↓
⑤ 分析结果
    ↓
⑥ (如有疑问) → 推送人工澄清
    ↓
⑦ (发现新知识) → 标记并推送
    ↓
返回报告给 coordinator
```

**人工澄清触发条件**：
- 需求描述模糊
- 测试过程中发现异常
- MCP 接口返回错误

**澄清消息格式**：
```json
{
  "type": "human_clarify",
  "payload": {
    "task_id": "TASK-2026-04-01-001",
    "question": "蓝牙配对超时，是否继续等待？",
    "context": "已等待15秒，设备B未响应",
    "options": [
      "继续等待（+10秒）",
      "标记失败，继续下一个用例",
      "终止测试"
    ]
  }
}
```

---

#### 5. 报告汇总

**触发**：所有 tester 完成任务

**执行者**：test-coordinator

**流程**：
```
收集所有 tester 的报告
    ↓
汇总成一份总报告
    ↓
生成 markdown 格式
    ↓
返回给主控
```

**报告格式**：
```markdown
# 测试报告

**任务ID**：TASK-2026-04-01-001
**执行时间**：2026-04-01 22:30:00

## 概览

| 模块 | 用例数 | 通过 | 失败 | 跳过 |
|------|--------|------|------|------|
| 蓝牙 | 10 | 8 | 1 | 1 |
| WiFi | 5 | 5 | 0 | 0 |
| **总计** | **15** | **13** | **1** | **1** |

## 详情

### 蓝牙模块
...

### WiFi模块
...
```

---

### 副循环：技能进化

#### 1. 反馈分析

**触发**：接收到人工反馈 / tester 标记的知识

**执行者**：analyzer

**流程**：
```
接收反馈
    ↓
调用 feedback-analyzer-skill
    ↓
分析问题类型
    ↓
评估严重程度
    ↓
生成改进建议
    ↓
推送给 optimizer
```

**问题类型**：
| 类型 | 说明 |
|------|------|
| `skill-logic` | Skill 逻辑问题 |
| `strategy` | 测试策略问题 |
| `mcp-interface` | MCP 接口问题 |
| `knowledge-gap` | 知识库缺失 |

---

#### 2. 技能优化

**触发**：接收到 analyzer 的改进建议

**执行者**：optimizer

**流程**：
```
接收改进建议
    ↓
定位受影响的 skill
    ↓
修改 skill 文件
    ↓
测试验证（可选）
    ↓
提交给 publisher
```

---

#### 3. 技能发布

**触发**：接收到 optimizer 提交

**执行者**：publisher

**流程**：
```
接收优化后的 skill
    ↓
审核变更
    ↓
版本号递增
    ↓
写入 skill 文件
    ↓
更新知识库索引
    ↓
通知受影响的 tester
```

---

## 📋 消息类型汇总

| 类型 | 方向 | 说明 |
|------|------|------|
| `test_request` | 主控 → test-coordinator | 测试请求 |
| `task_dispatch` | test-coordinator → tester | 任务派发 |
| `task_complete` | tester → test-coordinator | 任务完成 |
| `human_clarify` | tester → 人工 | 请求澄清 |
| `human_response` | 人工 → tester | 澄清响应 |
| `report_submit` | test-coordinator → 主控 | 报告提交 |
| `feedback_submit` | 人工 → analyzer | 反馈提交 |
| `skill_update` | publisher → tester | 技能更新通知 |

---

## 🔧 Agent 注册配置

```json
{
  "agents": {
    "list": [
      {
        "id": "test-coordinator",
        "name": "测试指挥官",
        "model": "zai/glm-5",
        "tools": ["read", "write", "exec", "sessions_spawn"],
        "skills": ["coordinator-skill"],
        "cwd": "${PROJECT_ROOT}"
      },
      {
        "id": "tester-bluetooth",
        "name": "蓝牙测试员",
        "model": "zai/glm-5",
        "tools": ["read", "write", "exec"],
        "skills": ["bluetooth-test-skill", "retriever-skill", "contributor-skill"],
        "cwd": "${PROJECT_ROOT}"
      },
      {
        "id": "tester-wifi",
        "name": "WiFi测试员",
        "model": "zai/glm-5",
        "tools": ["read", "write", "exec"],
        "skills": ["wifi-test-skill", "retriever-skill", "contributor-skill"],
        "cwd": "${PROJECT_ROOT}"
      },
      {
        "id": "tester-audio",
        "name": "音频测试员",
        "model": "zai/glm-5",
        "tools": ["read", "write", "exec"],
        "skills": ["audio-test-skill", "retriever-skill", "contributor-skill"],
        "cwd": "${PROJECT_ROOT}"
      },
      {
        "id": "tester-power",
        "name": "电源测试员",
        "model": "zai/glm-5",
        "tools": ["read", "write", "exec"],
        "skills": ["power-test-skill", "retriever-skill", "contributor-skill"],
        "cwd": "${PROJECT_ROOT}"
      },
      {
        "id": "analyzer",
        "name": "反馈分析员",
        "model": "zai/glm-5",
        "tools": ["read", "write"],
        "skills": ["feedback-analyzer-skill"],
        "cwd": "${PROJECT_ROOT}"
      },
      {
        "id": "optimizer",
        "name": "技能优化员",
        "model": "zai/glm-5",
        "tools": ["read", "write", "exec"],
        "skills": ["skill-optimizer-skill"],
        "cwd": "${PROJECT_ROOT}"
      },
      {
        "id": "publisher",
        "name": "技能发布员",
        "model": "zai/glm-5",
        "tools": ["read", "write", "exec"],
        "skills": ["skill-publisher-skill"],
        "cwd": "${PROJECT_ROOT}"
      }
    ]
  }
}
```

---

## 📂 目录结构

```
auto-test-platform/
├── .openclaw/
│   └── config.json          # Agent 注册配置
├── agents/
│   ├── test-team/
│   │   ├── test-coordinator/
│   │   │   └── SKILL.md
│   │   ├── tester-bluetooth/
│   │   │   └── SKILL.md
│   │   └── ...
│   └── evo-test/
│       ├── analyzer/
│       │   └── SKILL.md
│       └── ...
├── skills/
│   ├── retriever-skill/
│   │   └── SKILL.md
│   └── ...
├── mcp-adapters/
│   ├── serial-mcp/
│   └── ...
├── kb/
│   ├── domain/
│   ├── asset/
│   └── lesson/
├── memory/
│   └── ...
├── SOUL.md
├── AGENTS.md
└── README.md
```

---

_版本：v1.0_
_创建时间：2026-04-01_
