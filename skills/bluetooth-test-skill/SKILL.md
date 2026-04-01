# bluetooth-test-skill

> 蓝牙测试员专属技能

---

## 职责

- 分析蓝牙测试场景
- 设计测试用例
- 定义验证方法
- 生成测试脚本

---

## 输入

```json
{
  "task_id": "TASK-2026-04-01-001",
  "scenario": {
    "id": "SC-001",
    "description": "蓝牙首次配对测试"
  },
  "knowledge": {
    "domain": { ... },
    "reusable_cases": [ ... ],
    "pitfalls": [ ... ]
  }
}
```

---

## 输出

```json
{
  "test_cases": [
    {
      "id": "TC-BT-001",
      "title": "蓝牙首次配对",
      "priority": "P0",
      "preconditions": [
        "设备A蓝牙已开启",
        "设备B蓝牙已开启",
        "两设备未配对过"
      ],
      "steps": [
        "1. 设备A发起蓝牙扫描",
        "2. 等待发现设备B（超时10秒）",
        "3. 发起配对请求",
        "4. 等待设备B确认（超时15秒）",
        "5. 验证配对状态"
      ],
      "expected_result": "配对成功，设备互相可见",
      "verification": {
        "method": "serial-log",
        "pattern": "pairing success"
      }
    }
  ]
}
```

---

## 测试场景覆盖

### 基础功能
- 首次配对
- 重连配对
- 断开重连

### 异常场景
- 配对超时
- 配对失败
- 设备未响应

### 边界场景
- 多设备配对
- 快速切换

### 性能场景
- 配对耗时
- 连接稳定性

---

## 验证方法

### 串口日志验证

```json
{
  "method": "serial-log",
  "adapter": "serial-mcp",
  "pattern": "pairing success",
  "timeout_ms": 15000
}
```

### 状态查询验证

```json
{
  "method": "state-query",
  "command": "bt status",
  "expected": "paired"
}
```

---

## 使用示例

### 示例：首次配对测试

**输入**：
```json
{
  "scenario": {
    "id": "SC-001",
    "description": "蓝牙首次配对测试"
  },
  "knowledge": {
    "pitfalls": [
      {
        "summary": "某些设备需要5秒以上等待"
      }
    ]
  }
}
```

**输出**：
```json
{
  "test_cases": [
    {
      "id": "TC-BT-001",
      "title": "蓝牙首次配对",
      "steps": [
        "1. 设备A发起蓝牙扫描",
        "2. 等待发现设备B（超时10秒）",
        "3. 发起配对请求",
        "4. 等待设备B确认（超时20秒）",  // 注意：根据 pitfall 调整超时
        "5. 验证配对状态"
      ],
      "verification": {
        "method": "serial-log",
        "pattern": "pairing success"
      }
    }
  ]
}
```

---

_版本：v1.0_
