# MEMORY.md - 记忆索引

> 最后更新：2026-04-01

---

## 🎯 项目信息

- **项目名称**：Auto Test Platform
- **项目类型**：智能测试平台（Agent 团队模式）
- **启动时间**：2026-04-01

---

## 👥 团队成员

### Test Team（执行测试）

| Agent | 名称 | 状态 |
|-------|------|------|
| test-coordinator | 测试指挥官 | ✅ 已配置 |
| tester-bluetooth | 蓝牙测试员 | ✅ 已配置 |
| tester-wifi | WiFi测试员 | 🟡 待配置 |
| tester-audio | 音频测试员 | 🟡 待配置 |
| tester-power | 电源测试员 | 🟡 待配置 |

### EvoTest Team（技能进化）

| Agent | 名称 | 状态 |
|-------|------|------|
| analyzer | 反馈分析员 | ✅ 已配置 |
| optimizer | 技能优化员 | ✅ 已配置 |
| publisher | 技能发布员 | ✅ 已配置 |

---

## 📚 已配置资源

### Skills（9个）

- ✅ coordinator-skill
- ✅ retriever-skill
- ✅ bluetooth-test-skill
- 🟡 wifi-test-skill（待创建）
- 🟡 audio-test-skill（待创建）
- 🟡 power-test-skill（待创建）
- ✅ feedback-analyzer-skill
- ✅ skill-optimizer-skill
- ✅ skill-publisher-skill

### 知识库

- ✅ 蓝牙模块规格
- ✅ 蓝牙配对基础用例
- ✅ 蓝牙超时避坑指南
- ✅ 蓝牙预检查最佳实践

### MCP 适配器

- 🟡 serial-mcp（待开发）
- 🟡 ssh-mcp（待开发）
- 🟡 http-mcp（待开发）

---

## 📅 重要事件

### 2026-04-01

- ✅ 项目创建
- ✅ 架构设计完成（Agent 团队模式）
- ✅ 核心文档编写完成
- ✅ 核心技能配置完成
- ✅ 示例知识库导入完成

---

## 🎯 下一步

1. 开发 MCP 适配器
2. 创建其他模块的测试技能
3. 导入更多知识库
4. 部署到目标机器测试

---

## 📂 文件位置

- 配置：`.openclaw/config.json`
- 文档：`docs/`
- 技能：`skills/`
- 知识库：`kb/`
