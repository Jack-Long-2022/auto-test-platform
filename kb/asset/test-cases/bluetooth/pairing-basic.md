# TC-BT-001：蓝牙首次配对测试

## 基本信息

- **模块**：蓝牙
- **优先级**：P0
- **类型**：功能测试
- **预估时间**：2分钟

---

## 前置条件

1. 设备A蓝牙已开启
2. 设备B蓝牙已开启
3. 两设备未配对过

---

## 测试步骤

1. 设备A执行蓝牙扫描
2. 等待发现设备B（超时10秒）
3. 发起配对请求
4. 等待设备B确认（超时15秒）
5. 验证配对状态

---

## 预期结果

- 配对成功
- 设备A和B互相可见
- 配对信息已保存

---

## 验证方法

### 串口日志验证

```lua
serial_send("bt status")
wait_pattern("status: paired", 5000)
```

### 日志匹配

```
pattern: "pairing success"
timeout: 15s
```

---

## MCP 脚本

```lua
-- TC-BT-001 自动化脚本

-- 步骤1：扫描设备
serial_send("bt scan start")
response = wait_pattern("device found: DeviceB", 10000)
if not response then
    return {success = false, error = "扫描超时"}
end

-- 步骤2：发起配对
serial_send("bt pair DeviceB")
response = wait_pattern("pairing success", 15000)
if not response then
    return {success = false, error = "配对超时"}
end

-- 步骤3：验证状态
serial_send("bt status")
response = wait_pattern("status: paired", 5000)
if not response then
    return {success = false, error = "状态验证失败"}
end

return {success = true}
```

---

## 历史记录

| 日期 | 结果 | 执行者 | 备注 |
|------|------|--------|------|
| 2026-04-01 | ✅ | tester-bluetooth | 首次执行 |

---

## 关联知识

- 避坑：[[bluetooth-timeout]]
- 最佳实践：[[bluetooth-precheck]]
