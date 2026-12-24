# 参与 impulse-brake / Contributing

[README.en.md](README.en.md) · [README.md](README.md) · [Pull Requests](https://github.com/zxbdzh/impulse-brake/pulls)

从 `master` 建分支。先标明是哪一层：对话技能、提示注入、工具 Hook，还是网关中间件。不要在真实工作区运行破坏性命令。

| 改动 | 验证 |
| --- | --- |
| 触发词或命令规则 | 在 `hooks/test.mjs` 加一条应触发的例子和一条相似但应放行的反例；运行 `node hooks/test.mjs` |
| 中间件 | 检查是否需要同步规则，运行 `node middleware/test.mjs` |
| 客户端适配 | 记录输入输出契约、失效时行为和停用方法，同步两份支持矩阵 |

**English** · Branch from `master`. Identify the layer, give a synthetic trigger and a near miss, then run the relevant Node checks above. Explain compatibility and disable steps. Never run a destructive command as a test or attach a real session.
