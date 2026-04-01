# skill-publisher-skill

> EvoTest 小组 - 技能发布技能

---

## 职责

- 审核变更
- 版本号管理
- 写入 skill 文件
- 更新知识库索引
- 通知受影响的 Agent

---

## 输入

```json
{
  "ticket_id": "FB-2026-04-01-001",
  "changes": [
    {
      "file": "skills/bluetooth-test-skill/SKILL.md",
      "change_type": "append",
      "content": "## 步骤0：设备状态检查\n...",
      "version": "1.1.0"
    }
  ]
}
```

---

## 输出

```json
{
  "status": "published",
  "version": "1.1.0",
  "published_at": "2026-04-01T22:30:00+08:00",
  "notified_agents": ["tester-bluetooth"],
  "knowledge_updated": {
    "type": "best-practice",
    "path": "kb/lesson/best-practices/bluetooth-precheck.md"
  },
  "changelog": "v1.1.0 - 增加设备状态检查步骤"
}
```

---

## 发布流程

```
接收优化后的 skill
    ↓
1. 审核变更
   - 检查修改内容
   - 确认版本号
   - 评估风险
    ↓
2. 写入文件
   - 备份旧版本
   - 写入新版本
   - 更新版本号
    ↓
3. 更新知识库（如有）
   - 写入知识条目
   - 更新索引
    ↓
4. 更新 changelog
   - 记录变更内容
    ↓
5. 通知受影响的 Agent
   - 发送更新通知
   - 提供变更摘要
```

---

## 审核标准

| 标准 | 检查项 |
|------|--------|
| **格式正确** | YAML/JSON 格式无误 |
| **版本规范** | 版本号递增正确 |
| **内容合理** | 修改内容有意义 |
| **无破坏性** | 不影响现有功能 |

---

## Changelog 格式

```markdown
# Changelog

## [1.1.0] - 2026-04-01

### Added
- 增加设备状态检查步骤

### Changed
- 优化配对超时时间（15秒 → 20秒）

### Fixed
- 修复提示词中的拼写错误

---

## [1.0.0] - 2026-04-01

### Added
- 初始版本
- 基础配对测试
- 重连测试
```

---

## 通知消息格式

```json
{
  "type": "skill_update",
  "skill": "bluetooth-test-skill",
  "version": "1.1.0",
  "changes": "增加设备状态检查步骤",
  "action_required": "下次执行时会自动使用新版本"
}
```

---

## 回滚机制

如果发布后发现严重问题：

```json
{
  "action": "rollback",
  "skill": "bluetooth-test-skill",
  "target_version": "1.0.0",
  "reason": "新版本导致测试失败"
}
```

---

_版本：v1.0_
