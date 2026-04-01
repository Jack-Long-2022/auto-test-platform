# retriever-skill

> 知识检索技能，所有 tester 共享

---

## 职责

根据测试场景，智能检索知识库，提供：
- 领域知识（模块规格）
- 复用资产（历史用例）
- 避坑指南（踩坑记录）
- 最佳实践（经验总结）

---

## 输入

```json
{
  "module": "bluetooth",
  "scenario": "蓝牙配对测试",
  "context": "首次配对，设备A主动发起"
}
```

---

## 输出

```json
{
  "domain_knowledge": {
    "module_spec": "蓝牙4.0，支持BLE，配对超时15秒",
    "pairing_flow": "1. 开启蓝牙 2. 搜索设备 3. 发起配对 4. 确认配对"
  },
  "reusable_cases": [
    {
      "path": "kb/asset/test-cases/bluetooth/pairing-basic.md",
      "relevance": 0.95,
      "summary": "基础配对测试用例"
    }
  ],
  "pitfalls": [
    {
      "path": "kb/lesson/pitfalls/bluetooth-timeout.md",
      "relevance": 0.88,
      "summary": "某些设备需要5秒以上等待"
    }
  ],
  "best_practices": [
    {
      "path": "kb/lesson/best-practices/bluetooth-precheck.md",
      "relevance": 0.72,
      "summary": "建议先执行设备发现"
    }
  ]
}
```

---

## 检索策略

1. **模块匹配** → `kb/domain/modules/<module>.yaml`
2. **用例复用** → `kb/asset/test-cases/<module>/`
3. **避坑指南** → `kb/lesson/pitfalls/`
4. **最佳实践** → `kb/lesson/best-practices/`
5. **语义搜索** → 使用 embedding 相似度匹配

---

## 使用示例

### 示例：蓝牙配对测试

**输入**：
```
模块：bluetooth
场景：首次配对
上下文：设备A主动发起
```

**输出**：
```json
{
  "domain_knowledge": {
    "module_spec": "蓝牙4.0，支持BLE",
    "pairing_flow": "..."
  },
  "reusable_cases": [
    {
      "path": "kb/asset/test-cases/bluetooth/pairing-basic.md",
      "relevance": 0.95
    }
  ],
  "pitfalls": [
    {
      "path": "kb/lesson/pitfalls/bluetooth-timeout.md",
      "relevance": 0.88
    }
  ]
}
```

---

## 注意事项

- 优先返回 relevance > 0.8 的结果
- 最多返回 5 条相关内容
- 如果没有匹配结果，返回空数组

---

_版本：v1.0_
