# feedback-analyzer-skill

> EvoTest 小组 - 反馈分析技能

---

## 职责

- 分析人工反馈
- 归类问题类型
- 评估严重程度
- 生成改进建议

---

## 输入

```json
{
  "source": "report-review",
  "feedback": {
    "report_id": "RPT-2026-04-01-001",
    "reviewer": "善人",
    "comments": [
      {
        "section": "TC-BT-001",
        "issue": "测试步骤遗漏了设备状态检查",
        "severity": "high"
      }
    ],
    "overall": "测试覆盖不够全面"
  }
}
```

---

## 输出

```json
{
  "ticket_id": "FB-2026-04-01-001",
  "problem_type": "skill-logic",
  "severity": "high",
  "affected_agents": ["tester-bluetooth"],
  "affected_skills": ["bluetooth-test-skill"],
  "analysis": {
    "root_cause": "bluetooth-test-skill 缺少设备状态检查的步骤模板",
    "impact": "可能导致测试结果不准确"
  },
  "suggestions": [
    {
      "action": "update_skill",
      "skill": "bluetooth-test-skill",
      "change": "增加设备状态检查步骤",
      "details": "在测试用例模板中增加：步骤0 - 设备状态检查"
    }
  ],
  "knowledge_entry": {
    "type": "best-practice",
    "module": "bluetooth",
    "title": "配对前设备状态检查",
    "content": "在蓝牙配对测试前，应检查双方设备的蓝牙状态、历史配对记录等"
  }
}
```

---

## 问题类型分类

| 类型 | 说明 | 示例 |
|------|------|------|
| `skill-logic` | Skill 逻辑问题 | 测试步骤遗漏 |
| `strategy` | 测试策略问题 | 覆盖率不够 |
| `mcp-interface` | MCP 接口问题 | 接口调用失败 |
| `knowledge-gap` | 知识库缺失 | 缺少领域知识 |

---

## 严重程度评估

| 级别 | 条件 | 示例 |
|------|------|------|
| 🔴 **critical** | 导致测试完全失败 | MCP 接口崩溃 |
| 🟠 **high** | 影响测试准确性 | 测试步骤遗漏 |
| 🟡 **medium** | 影响测试效率 | 重复测试 |
| 🟢 **low** | 优化建议 | 提示词优化 |

---

## 分析流程

```
接收反馈
    ↓
1. 提取关键信息
   - 涉及的模块
   - 涉及的用例
   - 问题描述
    ↓
2. 归类问题类型
   - skill-logic
   - strategy
   - mcp-interface
   - knowledge-gap
    ↓
3. 定位受影响范围
   - 哪些 Agent 受影响
   - 哪些 Skill 需要更新
    ↓
4. 分析根因
   - 为什么会出现这个问题
    ↓
5. 生成改进建议
   - 具体的修改方案
    ↓
6. 提炼知识条目（如有）
   - 可沉淀的经验
    ↓
输出分析结果
```

---

## 使用示例

### 示例：测试步骤遗漏

**输入**：
```json
{
  "feedback": {
    "comments": [
      {
        "section": "TC-BT-001",
        "issue": "测试步骤遗漏了设备状态检查",
        "severity": "high"
      }
    ]
  }
}
```

**输出**：
```json
{
  "problem_type": "skill-logic",
  "severity": "high",
  "affected_skills": ["bluetooth-test-skill"],
  "suggestions": [
    {
      "action": "update_skill",
      "skill": "bluetooth-test-skill",
      "change": "增加设备状态检查步骤"
    }
  ]
}
```

---

_版本：v1.0_
