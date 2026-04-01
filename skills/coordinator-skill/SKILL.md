# coordinator-skill

> 测试指挥官的协调技能

---

## 职责

- 分析用户需求
- 拆解成测试场景
- 分配给对应的 tester
- 汇总所有 tester 的报告

---

## 输入

```json
{
  "requirement": "测试蓝牙配对和WiFi连接功能",
  "priority": "high",
  "deadline": "2026-04-02T18:00:00+08:00"
}
```

---

## 输出

```json
{
  "summary": "测试蓝牙配对和WiFi连接",
  "scope": ["蓝牙配对", "WiFi连接"],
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

## 派发逻辑

### 1. 需求分析

```
用户需求
    ↓
提取关键词：蓝牙、WiFi、配对、连接
    ↓
识别模块：bluetooth, wifi
    ↓
生成测试范围
```

### 2. 场景拆解

```
蓝牙模块
    ↓
拆解场景：
- SC-001: 首次配对
- SC-002: 重连配对
- SC-003: 多设备配对
```

### 3. 任务分配

```
SC-001 → tester-bluetooth
SC-002 → tester-wifi
```

### 4. 并行派发

```python
# 使用 sessions_spawn 并行派发
tasks = []
for scenario in scenarios:
    task = sessions_spawn(
        agentId=f"tester-{scenario.module}",
        task=scenario,
        mode="run"
    )
    tasks.append(task)

# 等待所有完成
results = sessions_yield()
```

---

## 汇总报告

### 输入

```json
{
  "results": [
    {
      "from": "tester-bluetooth",
      "status": "completed",
      "report": "..."
    },
    {
      "from": "tester-wifi",
      "status": "completed",
      "report": "..."
    }
  ]
}
```

### 输出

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

_版本：v1.0_
