# New clone to Todo 

本项目为 /Users/mac/Programming/TinyJS/Tiny-Todo 的 重构版从 Stage11 分支迁出

##  考虑
1. 没有考虑到多Agent 同时在一台机器开发的问题， 今早发生了代码的污染， 所以迁出 使用git worktree +bench 目录的方法来为多Agent提供接入文件夹
2. 从刚开始的Todo List 演化为 Multi-Agent-Project-Manager 项目，所以文档也要相应改变
因此单独切换到这个目录

## 要求

根据提示词访问Stage 目录对应文件


---
>以下是操作信息

## Todo link (human ↔ agent)

This project is tracked by the Todo app under a reserved project key.

- Project key: `tiny-todo`
- Board: `tiny-todo://projects/tiny-todo/tasks`
- Config: [`tiny-todo.json`](tiny-todo.json)

Keep the two sides in sync:

```sh
node scripts/todo-init.mjs   # ensure_project: idempotent, safe to re-run
```

Agents read and write tasks through the app's MCP server
(`http://127.0.0.1:7317/mcp`, token in Todo → Settings → MCP). Address the
project by key (`tiny-todo`), by its `tiny-todo://` link, or by title in
`todo` tool calls. When work is planned or finished, add/complete the matching
task in that project instead of keeping a parallel list.
