# Python TCP 文本协议服务器

## 项目简介

这是一个使用 Python 实现的简单 TCP 文本协议通信项目。服务端监听 TCP 连接，接收客户端发来的文本命令，按照协议规则处理后返回响应。

## 我完成的内容

- 阅读 `TASK.md` 和 `protocol.py`，理解协议要求和现有代码结构
- 分析测试用例 `tests/test_protocol.py`，明确每个命令的预期行为
- 在 `protocol.py` 中补全了 `ECHO`、`UPPER`、`ADD` 三个命令的处理逻辑
- 对 `ADD` 命令增加了参数校验和异常处理
- 运行测试验证全部通过

## 协议说明

服务端支持以下命令：

| 命令 | 格式 | 说明 | 示例 |
|------|------|------|------|
| PING | `PING` | 心跳检测 | `PING` -> `PONG` |
| ECHO | `ECHO <text>` | 原样返回文本 | `ECHO hello` -> `hello` |
| UPPER | `UPPER <text>` | 返回大写文本 | `UPPER hello world` -> `HELLO WORLD` |
| ADD | `ADD <a> <b>` | 返回两个整数之和 | `ADD 2 3` -> `5` |

## 项目结构

```
.
├── server.py            # TCP 服务端，监听连接并调用协议处理
├── protocol.py          # 协议处理逻辑（主要修改的文件）
├── client_example.py    # 客户端示例，用于手动测试
├── tests/
│   └── test_protocol.py # 单元测试
├── requirements.txt     # 依赖
├── report.md            # 完成报告
└── TASK.md              # 任务说明
```

## 运行方式

### 1. 创建并激活虚拟环境

```bash
python -m venv .venv

# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

### 2. 安装依赖

```bash
pip install -r requirements.txt
```

### 3. 运行测试

```bash
pytest tests/test_protocol.py -v
```

### 4. 启动服务端

```bash
python server.py
```

### 5. 使用客户端测试

```bash
python client_example.py
```

## 实现思路

1. 先运行了 `pytest`，发现 `test_echo`、`test_upper`、`test_add`、`test_add_invalid_args` 四个测试失败
2. 阅读 `protocol.py`，发现 `ECHO`、`UPPER`、`ADD` 三个命令只有 TODO 注释，返回值是空字符串或固定值
3. 对照测试用例的期望输出，逐个实现：
   - `ECHO`：用 `" ".join(parts[1:])` 把命令后面的文本拼接返回
   - `UPPER`：同样拼接后再调用 `.upper()` 转大写
   - `ADD`：先校验参数个数必须为 2 个，再用 `int()` 转换并相加，用 `try/except` 处理非法输入
4. 再次运行测试，7 个测试全部通过
