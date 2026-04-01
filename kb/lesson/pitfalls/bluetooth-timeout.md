# 蓝牙配对超时坑

> 某些设备配对时需要更长等待时间

---

## 现象

在测试蓝牙配对时，使用默认的 15 秒超时，某些旧设备会超时失败。

---

## 原因

旧设备的蓝牙固件响应较慢，需要额外的处理时间。

---

## 解决方案

### 方案1：增加超时时间

```lua
-- 修改前
wait_pattern("pairing success", 15000)

-- 修改后
wait_pattern("pairing success", 25000)
```

### 方案2：预热设备

```lua
-- 在配对前先发送 ping 命令
serial_send("bt ping DeviceB")
wait_pattern("pong", 5000)
```

---

## 影响范围

- tester-bluetooth
- bluetooth-test-skill
- TC-BT-001
- TC-BT-002

---

## 严重程度

🟡 **中**

---

## 标签

#蓝牙 #超时 #配对 #旧设备

---

## 发现记录

- **发现时间**：2026-04-01
- **发现者**：tester-bluetooth
- **场景**：测试蓝牙配对时
