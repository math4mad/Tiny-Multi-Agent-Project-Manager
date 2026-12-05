# Tiny Multi-Agent Project Manager

本项目为 `/Users/mac/Programming/TinyJS/Tiny-Todo` 的重构版，从 **Stage11** 分支迁出。
代码基线就停在 Stage11 快照，之后的一切演进都在本仓库里发生。

## 考虑

1. 多 Agent 同时在一台机器开发会互相污染代码（已实际发生过）。所以迁出到独立目录，
   用 **git worktree** 给每个 Agent / 每个分支一个独立接入文件夹。
2. 项目从 Todo List 演化为 Multi-Agent-Project-Manager，文档要相应改变。

## 目录结构（git worktree 布局）

```
Tiny-Multi-Agent-Project-Manager/     ← 仓库根，HEAD 在 meta 分支
├── .git/                             ← 唯一的 git 目录
├── .gitignore                        ← 忽略 /Main/ 与 /worktree/
├── AGENTS.MD                         ← 本文件（根目录只放它 + git 元数据）
├── Main/                             ← worktree，分支 main —— 主开发线
└── worktree/
    ├── w1/                           ← worktree，分支 w1 —— Agent 1
    └── w2/                           ← worktree，分支 w2 —— Agent 2
```

- **根目录只放 git 初始化文件和 AGENTS.MD**，不放任何代码。
- 根工作区在 `meta` 分支上，只跟踪 `AGENTS.MD`、`.gitignore`、`.agents/`（项目技能）。
- `Main/`、`worktree/*` 是真正的 git worktree，`node_modules` / `.env` / `dist` / `.build`
  各目录独立，不跨 worktree 共享。

### 常用命令

```sh
git worktree list                                   # 谁在哪个分支、哪个目录
git worktree add -b w3 worktree/w3 main             # 新开一个 Agent 工作区
git worktree remove worktree/w3                     # 用完回收（分支保留）
git -C Main status                                  # 进入某个 worktree 前先看状态
```

新 worktree 是干净检出：没有 `node_modules`、没有 `.env`。开工前在**该 worktree 内**
执行 `npm install`，并从 `Main/.env` 复制密钥文件（`.env` 不会进 git）。

## 要求

根据提示词访问 `Main/Stage/` 目录下对应的 Stage 文件。

---
> 以下是操作信息

## Todo link (human ↔ agent)

This project is tracked by the Todo app under a reserved project key.

- Project key: `tiny-mapm`
- Board: `tiny-todo://projects/tiny-mapm/tasks`
- Repo: `/Users/mac/Programming/Tiny-Multi-Agent-Project-Manager`

Keep the two sides in sync. The Todo app lives in `Main/`:

```sh
cd Main
node scripts/todo-init.mjs   # ensure_project: idempotent, safe to re-run
```

Agents read and write tasks through the app's built-in MCP server. The port is
**random per launch** — read the live URL/token from:

```sh
~/Library/Application\ Support/com.todo.desktop/mcp.json
```

Address the project by key (`tiny-mapm`), by its `tiny-todo://` link, or by title
in `todo` tool calls. When work is planned or finished, add/complete the matching
task in that project instead of keeping a parallel list.

## iCloud

同名同步文件夹：
`~/Library/Mobile Documents/com~apple~CloudDocs/Tiny-Multi-Agent-Project-Manager`

这里面是 **App 的 json**，不是源码：

| 文件 | 作用 | 谁写 |
| --- | --- | --- |
| `todo.json` | 整个库（任务/项目/备忘录/链接/Agent），App 的 iCloud 同步文件 | App 自动读写 |
| `tiny-todo.json` | App 链接配置（`projectKey` / `title` / `notes` / `color`），当前指向 `tiny-mapm` | `scripts/icloud-sync.sh` |

App 的同步目录由 `Main/backend/main.ts` 的 `FOLDER_NAME` 决定（现已改为
`Tiny-Multi-Agent-Project-Manager`），所以 Settings → iCloud Sync 里显示的路径就指向这个文件夹。
**改 `FOLDER_NAME` 时先把旧的 `todo.json` 拷过来**，否则 App 开机会当成空库。

```sh
cd Main
npm run icloud:sync              # tiny-todo.json → iCloud
./scripts/icloud-sync.sh --pull  # 反过来：iCloud 那侧改过，拉回仓库
./scripts/icloud-sync.sh --dry-run
```

- `todo.json` 由 App 自己管，**不要用 `icloud:sync` 覆盖**，也不要手改。
- 写 iCloud 已知子路径不需要特殊权限；**列父目录**需要给终端 **完全磁盘访问**，
  否则 `ls ~/Library/Mobile Documents/com~apple~CloudDocs` 报 *Operation not permitted*。
  验证用 `ls "$HOME/Library/Mobile Documents/com~apple~CloudDocs/Tiny-Multi-Agent-Project-Manager"`。
