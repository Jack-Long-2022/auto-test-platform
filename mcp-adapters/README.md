# MCP 开发快速参考

> 本项目的 MCP 适配器开发参考

---

## 🔧 MCP 适配器清单

| 适配器 | 状态 | 用途 |
|--------|------|------|
| serial-mcp | 🟡 待开发 | 串口通信（嵌入式设备） |
| ssh-mcp | 🟡 待开发 | SSH 远程执行 |
| http-mcp | 🟡 待开发 | HTTP API 调用 |

---

## 📋 开发步骤

### 1. 创建目录结构

```bash
mkdir -p mcp-adapters/serial-mcp/src
cd mcp-adapters/serial-mcp
```

### 2. 创建配置文件

```yaml
# config.yaml
adapter:
  id: serial-mcp
  name: 串口适配器
  version: 1.0.0

default_config:
  baud_rate: 115200
  timeout_seconds: 5
```

### 3. 实现适配器

参考：`docs/MCP-DEVELOPMENT-GUIDE.md`

---

## 🚀 快速开发模板

```python
# src/adapter.py
import serial
from typing import Dict

class SerialAdapter:
    def __init__(self):
        self.connections: Dict[str, serial.Serial] = {}

    async def open(self, port: str, baud_rate: int = 115200):
        """打开串口"""
        conn = serial.Serial(port, baud_rate)
        self.connections[port] = conn
        return {"success": True, "port": port}

    async def send(self, port: str, data: str):
        """发送数据"""
        self.connections[port].write(data.encode())
        return {"success": True}

    async def close(self, port: str):
        """关闭串口"""
        self.connections[port].close()
        del self.connections[port]
        return {"success": True}
```

---

## 📚 参考文档

详细开发指南见：
- `user-data/skills/auto-test-team/docs/MCP-DEVELOPMENT-GUIDE.md`
- `user-data/skills/auto-test-team/docs/MCP-SPEC.md`

---

_版本：v1.0_
