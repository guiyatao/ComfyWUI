# ComfyWUI 开发文档

## Docker 开发环境配置

### 新建文件：docker-compose.dev.yml

用于开发环境的 Docker Compose 配置，代码修改后无需重新构建镜像即可生效。

```yaml
version: '3.8'

services:
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: comfyui-webapp-backend-dev
    ports:
      - "8000:8000"
    environment:
      - COMFYUI_BASE_URL=https://nf5g7i3awc-8188.cnb.run/
      - DATA_PATH=/app/data
      - HOST=0.0.0.0
      - PORT=8000
    volumes:
      - ./backend/data:/app/data
      - ./backend/app:/app/app
    networks:
      - comfyui-network-dev
    restart: unless-stopped
    tty: true

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: comfyui-webapp-frontend-dev
    ports:
      - "3000:80"
    depends_on:
      - backend
    networks:
      - comfyui-network-dev
    restart: unless-stopped

networks:
  comfyui-network-dev:
    driver: bridge
```

### 启动命令

```bash
# 停止现有容器
docker compose down

# 启动开发版本
docker compose -f docker-compose.dev.yml up -d

# 重启后端（代码修改后）
docker restart comfyui-webapp-backend-dev
```

---

## Bug 修复记录

### 1. Seed 值超出范围导致验证失败

**问题描述：**
```
ComfyUI Error [prompt_outputs_failed_validation]: Prompt outputs failed validation
Failed to validate prompt for output 107:
* easy seed 99:
  - Value 9493946342113943986 bigger than max of 1125899906842624: seed
```

**原因分析：**
- 代码使用 `random.randint(0, 0xffffffffffffffff)` 生成 64 位随机种子
- ComfyUI 的 `easy seed` 节点最大只支持 `2^50 - 1 = 1125899906842623`

**修复文件：**
- `backend/app/core/comfyui_client.py`

**修复内容：**

1. 第 489 行：添加 `MAX_SEED` 常量定义
```python
MAX_SEED = 2**50 - 1  # 1125899906842623
```

2. 第 500 行：随机种子生成限制范围
```python
random_seed = random.randint(0, MAX_SEED)
```

3. 第 545-547 行：structured format 的 seed 值处理
```python
MAX_SEED = 2**50 - 1
if param_name in ['seed', 'noise_seed'] and actual_value == -1:
    actual_value = random.randint(0, MAX_SEED)
```

4. 第 572-574 行：auto-detected format 的 seed 值处理
```python
MAX_SEED = 2**50 - 1
if param_name in ['seed', 'noise_seed'] and value == -1:
    actual_value = random.randint(0, MAX_SEED)
```

### 2. WebSocket 二进制数据解析错误

**问题描述：**
```
Generation failed: 'utf-32-be' codec can't decode bytes in position 8-11: code point not in range(0x110000)
```

**原因分析：**
- ComfyUI WebSocket 可能发送二进制数据
- 代码直接使用 `json.loads()` 解析所有数据，导致解码错误

**修复文件：**
- `backend/app/core/comfyui_client.py`

**修复内容：**
```python
# 修改前
message_str = await asyncio.wait_for(
    websocket.recv(),
    timeout=5.0
)
message = json.loads(message_str)

# 修改后
message_data = await asyncio.wait_for(
    websocket.recv(),
    timeout=5.0
)

# Handle both string and binary messages
if isinstance(message_data, bytes):
    try:
        message_str = message_data.decode('utf-8')
    except UnicodeDecodeError:
        logger.warning("Received binary data, skipping...")
        continue
else:
    message_str = message_data

try:
    message = json.loads(message_str)
except json.JSONDecodeError as e:
    logger.warning(f"Failed to parse JSON message: {e}")
    continue
```

---

## 常用命令

```bash
# 查看后端日志
docker logs --tail 100 comfyui-webapp-backend-dev

# 进入后端容器
docker exec -it comfyui-webapp-backend-dev /bin/bash

# 查看容器状态
docker compose -f docker-compose.dev.yml ps

# 停止所有容器
docker compose -f docker-compose.dev.yml down
```
