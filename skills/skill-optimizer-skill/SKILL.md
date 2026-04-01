# skill-optimizer-skill

> EvoTest 小组 - 技能优化技能

---

## 职责

- 定位受影响的 skill
- 修改 skill 逻辑
- 测试验证（可选）
- 提交给 publisher

---

## 输入

```json
{
  "ticket_id": "FB-2026-04-01-001",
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

## 输出

```json
{
  "status": "optimized",
  "changes": [
    {
      "file": "skills/bluetooth-test-skill/SKILL.md",
      "change_type": "append",
      "content": "## 步骤0：设备状态检查\n\n在执行任何蓝牙测试前，执行以下检查：\n1. 检查蓝牙是否开启\n2. 检查历史配对记录\n3. 清除旧的配对信息（如有）",
      "version": "1.1.0"
    }
  ],
  "submitted_to": "publisher"
}
```

---

## 优化类型

| 类型 | 操作 | 示例 |
|------|------|------|
| `update_prompt` | 修改提示词 | 增加设备状态检查指令 |
| `add_example` | 增加示例 | 增加异常场景示例 |
| `update_template` | 修改模板 | 修改测试用例模板 |
| `add_knowledge` | 增加知识引用 | 引用新的避坑指南 |

---

## 优化流程

```
接收改进建议
    ↓
1. 定位受影响的 skill
   - 根据 affected_skills 列表
   - 读取 skill 文件
    ↓
2. 分析修改点
   - 哪些部分需要修改
   - 如何修改
    ↓
3. 执行修改
   - update_prompt: 修改提示词
   - add_example: 增加示例
   - update_template: 修改模板
    ↓
4. (可选) 测试验证
   - 用示例场景测试
   - 验证输出是否符合预期
    ↓
5. 版本号递增
   - 主版本号：重大变更
   - 次版本号：功能增加
   - 修订号：bug 修复
    ↓
提交给 publisher
```

---

## 版本规范

```
主版本号.次版本号.修订号

示例：
1.0.0 → 1.1.0（增加设备状态检查）
1.1.0 → 1.1.1（修复提示词错误）
1.1.1 → 2.0.0（重大架构调整）
```

---

## 修改示例

### 示例：增加设备状态检查

**修改前**（bluetooth-test-skill/SKILL.md）：
```markdown
## 测试场景覆盖

### 基础功能
- 首次配对
- 重连配对
```

**修改后**：
```markdown
## 测试场景覆盖

### 前置检查
- 设备状态检查
- 历史配对清理

### 基础功能
- 首次配对
- 重连配对
```

---

_版本：v1.0_
