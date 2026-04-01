# 蓝牙测试前设备状态检查

> 在执行蓝牙测试前，应检查设备状态

---

## 背景

在多次测试中发现，蓝牙测试失败的原因往往是设备状态异常（如蓝牙未开启、历史配对缓存等）。

---

## 最佳实践

在执行任何蓝牙测试前，执行以下检查：

### 1. 蓝牙状态检查

```lua
serial_send("bt status")
response = wait_pattern("bluetooth enabled", 5000)
if not response then
    return {success = false, error = "蓝牙未开启"}
end
```

### 2. 历史配对清理

```lua
serial_send("bt clear history")
response = wait_pattern("history cleared", 3000)
-- 即使失败也继续，可能没有历史记录
```

### 3. 设备可见性检查

```lua
serial_send("bt discoverable on")
response = wait_pattern("discoverable enabled", 3000)
if not response then
    return {success = false, error = "无法设置为可发现"}
end
```

---

## 收益

- ✅ 减少因设备状态导致的测试失败
- ✅ 提高测试稳定性
- ✅ 减少 30% 的调试时间

---

## 适用场景

- 所有蓝牙配对测试
- 所有蓝牙连接测试
- 所有蓝牙数据传输测试

---

## 标签

#蓝牙 #最佳实践 #预检查 #稳定性

---

## 来源

- **来源**：人工反馈 + analyzer 分析
- **时间**：2026-04-01
