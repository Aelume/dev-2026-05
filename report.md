# report

## 基本信息

- 你的仓库地址：https://github.com/Aelume/dev-2026-05
- 开发分支名：dev-xiugai
- Pull Request 链接：https://github.com/Aelume/dev-2026-05/pull/1

## 我做了什么

1. 先阅读了 `TASK.md` 和 `README.md`，了解项目背景和任务要求
2. 阅读了 `protocol.py`，看到里面有三个 TODO 待实现的命令
3. 阅读了 `tests/test_protocol.py`，搞清楚每个命令的输入输出期望
4. 运行 `pytest`，确认哪些测试是失败的
5. 修改 `protocol.py`，补全了 ECHO、UPPER、ADD 三个命令的逻辑
6. 再次运行测试，确认 7 个测试全部通过

## 我遇到的问题

- 刚开始 README 里写的是"主要修改 server.py"，但实际看代码发现 server.py 已经是完整的，真正需要改的是 protocol.py
- ADD 命令需要考虑参数不够的情况，比如只传一个数字 `ADD 1`，这时候要返回 `ERROR invalid arguments`，不能直接崩溃

## 我如何验证

```bash
# 激活虚拟环境后运行测试
pytest tests/test_protocol.py -v
```

测试结果：7 passed

## 总结

- 学到了 Python TCP socket 通信的基本流程：server 监听 -> accept 连接 -> recv 数据 -> 处理 -> sendall 返回
- 学到了简单文本协议的设计思路：按空格分割命令和参数，逐个匹配处理
- 最难的部分是理解项目结构，一开始以为要改 server.py，后来通过阅读测试代码才定位到真正要改的是 protocol.py
