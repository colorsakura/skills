---
name: dida-cli
description: Use the `dida-cli` command-line tool to read and change Dida365 (滴答清单) / TickTick data. Trigger whenever the user asks to list, read, create, update, complete, delete, move, assign, tag or comment on tasks; to manage projects, folders, kanban columns, tags, habits, check-ins, focus/pomodoro records, countdowns, or connected calendar events; or to audit completed history and productivity stats. Always invoke the binary as `dida-cli`.
---

# dida-cli

`dida-cli` 是 [DIDA Open API v1](https://developer.dida365.com/docs#/openapi) 的 CLI 封装，当前版本 `0.1.16`。

> **命令名约束：只使用 `dida-cli`。** 该包还注册了另一个更短的别名，但本 skill 禁止使用它——所有示例、脚本和实际调用都必须写成 `dida-cli <子命令>`，不要写别名或自行简化命令名。

- 能用它做什么：任务、清单、文件夹（project group）、看板列、标签、习惯与打卡、专注记录、倒数日、第三方日历事件、用户偏好。
- 不能做什么：没有回收站/恢复命令（删除直接调用 DELETE 接口，CLI 无法撤销），也没有账户级设置、通知、共享邀请等 Open API 之外的接口。

## 1. 开工前检查

```bash
command -v dida-cli || bun install -g @suibiji/dida-cli
dida-cli --version
dida-cli auth status
```

- 已登录会输出 `✓ 已登录` 和 token 前后缀；未登录输出 `未登录`。
- Token 存放在 `~/.config/dida-cli/config.json` 的 `access_token`（**明文**），没有环境变量可以覆盖；不要把该文件内容打印到日志或回复里。
- **无浏览器环境（agent / CI）不要执行 `dida-cli auth login`**：它会打开浏览器并阻塞在回调端口。改用：

```bash
dida-cli auth token <API口令>
```

口令来源：网页版滴答清单 → 头像 → 设置 → 账户与安全 → API 口令。`auth token` 要求长度 ≥ 10 个字符，否则报"无效 token"。需要退出登录时用 `dida-cli auth logout`。

## 2. 工作方式（务必遵守）

**命令名固定为 `dida-cli`**：每一次调用都必须是 `dida-cli ...`，不要使用其他别名、缩写或包装后的命令名。

1. **先解析 ID，再操作。** 所有写操作都需要清单 ID / 任务 ID（服务端 ID，通常为 24 位十六进制 ObjectId）。先 `dida-cli project list --json` 拿清单，再 `dida-cli project data <projectId> --json` 拿任务。按名称匹配时要精确或大小写不敏感地比较；出现多个候选或没有候选时，问用户，不要猜。
2. **机器解析一律加 `--json`。** 输出是**一个完整 JSON 文档**（对象或数组，缩进 2 空格），不是 JSONL。直接解析整个 stdout。
3. **写后验证。** `create` 会返回新任务 ID；`update` / `complete` 之后用 `dida-cli task get <projectId> <taskId> --json` 或 `project data --json` 复核结果。
4. **`task create` / `task update` 的 `--project` 是必填项**，不会默认落到某个清单；只有 `task complete-batch` 省略 `--project` 时才按收件箱（Inbox）处理。
5. **破坏性操作先征得同意**：`task delete`、`task move`、`task complete-batch`、`project delete`、`project group delete`、`tag rename`、`tag delete`。
6. **时区**：先跑 `dida-cli preference get --json` 看账户时区，再构造带偏移的时间串（例如 `2026-03-10T09:00:00+0800`）。省略偏移时由服务端按账户时区解释。

## 3. 标准流程

```bash
# 1) 定位清单与任务
dida-cli project list --json
dida-cli project data <projectId> --json        # project + tasks（仅未完成）+ columns

# 2) 创建（返回真实任务 ID）
dida-cli task create --title "买牛奶" --project <projectId> --due-date "2026-03-10T09:00:00+0800" --json

# 3) 更新（位置参数和 --id 都要给）
dida-cli task update <taskId> --id <taskId> --project <projectId> --priority 5 --json

# 4) 复核
dida-cli task get <projectId> <taskId> --json
```

## 4. 命令地图

| 域 | 子命令（均以 `dida-cli` 调用） |
| --- | --- |
| 认证 | `auth login` / `auth token <token>` / `auth status` / `auth logout` |
| 偏好 | `preference get` |
| 任务 | `task get` · `create` · `update` · `complete` · `complete-batch` · `delete` · `move` · `assign` · `unassign` · `completed` · `filter` · `search` · `comment list/add/delete` |
| 清单 | `project list` · `get` · `data` · `members` · `create` · `update` · `delete` |
| 文件夹 | `project group list` · `create` · `update` · `delete` |
| 看板列 | `project column list` · `create` · `update` |
| 标签 | `tag list` · `create` · `update` · `rename` · `delete` |
| 习惯 | `habit list` · `get` · `create` · `update` · `checkin` · `checkins` · `section list` |
| 专注 | `focus get` · `list` · `create` · `update` · `delete` |
| 倒数日 | `countdown list` |
| 日历 | `calendar account list` · `calendar event query` |

完整选项见 [references/commands.md](references/commands.md)；返回字段、枚举、时间/重复/提醒格式见 [references/schemas.md](references/schemas.md)。

## 5. 高频模式

```bash
# 今天到期的未完成任务
dida-cli task filter --status 0 --start-date "2026-03-10T00:00:00+0800" --end-date "2026-03-10T23:59:59+0800" --json

# 关键词搜索（可只给时间范围）
dida-cli task search "季度报告" --projects <projectId> --status 0 --json

# 本周已完成（复盘/周报）
dida-cli task completed --projects <projectId> --start-date "2026-03-09T00:00:00+0800" --end-date "2026-03-15T23:59:59+0800" --json

# 批量完成同一清单的一批任务（≤50）
dida-cli task complete-batch --project <projectId> --tasks <id1>,<id2> --json

# 建子任务：先建父任务，再挂 parentId
dida-cli task create --title "子任务" --project <projectId> --parent-id <parentTaskId> --json

# 清单型任务（检查事项）：服务端按 items 是否为空决定 TEXT/CHECKLIST
dida-cli task create --title "出差清单" --project <projectId> --items "护照,充电器,机票" --json

# 看板归列
dida-cli project column list <projectId> --json
dida-cli task update <taskId> --id <taskId> --project <projectId> --column-id <columnId> --json

# 习惯打卡（日期戳 YYYYMMDD）
dida-cli habit list --json
dida-cli habit checkin <habitId> --stamp 20260424 --value 1 --goal 1 --json

# 专注记录查询（≤30 天）
dida-cli focus list --from "2026-04-01T00:00:00+0800" --to "2026-04-07T23:59:59+0800" --type pomodoro --json
```

## 6. 易错点

- **`task update` 必须同时给位置参数、`--id` 和 `--project`**：`dida-cli task update <taskId> --id <taskId> --project <projectId> ...`。缺任一项 commander 会直接报缺必填选项。
- **focus 系列命令全部必填 `--type`**；`focus list` 还必填 `--from`/`--to`。
- **负数字段要写等号**：`--status=-1,0`，否则 `-1` 会被当成新选项。
- **清除 vs 未指定（仅 `task update`）**：`--start-date null` / `--due-date none` 清除日期；`--parent-id none` 解除父子关系；`--tags ""`、`--reminders ""` 清空；**完全没写的字段不会发送**，不会覆盖原值。
- **清空 `columnId` / `groupId` 服务端会忽略**：CLI 重新查询确认未生效后会直接报错，不要反复重试，向用户说明限制。
- **完成时间只在任务已关闭（`--status 2` 或 `-1`）时生效，且不能清除。**
- **任务 `kind` 与清单 `kind` 是两套枚举**：任务 `TEXT` / `NOTE` / `CHECKLIST`（`TASK` 是 `TEXT` 的别名）；清单 `TASK` / `NOTE`。
- **`project data` 只返回未完成任务**；历史/已放弃任务用 `task completed` 或 `task filter --status`。
- **`task complete-batch` 最多 50 个**，超出会截断并警告；有失败项时退出码为 1，`--json` 输出 `{completed, failed}`。
- **`task move` 的 `--from` / `--to` / `--task` 必须一一对应且数量相同**，每三个值组成一次移动；CLI 不发送目标位置 `sortOrder`。
- **时间段上限**：`focus list` 最多 30 天；`calendar event query` 最多 3 个月，不传范围时查所有账号从当前时间起未来三个月。
- **`tag create` 的 `--label` 小写后必须等于 `--name`**（`name` 会转小写存储，`label` 保留大小写）；改名用 `tag rename`，`--scope 1` 只影响非共享任务。
- **暂无"列出所有任务"的命令**；用 `project data`、`task filter` 或 `task search` 组合。
- 失败统一走 stderr 并返回退出码 1（`complete-batch` 部分失败也是 1）。先读报错原文再调整参数，不要盲目重试写操作。

## 7. 输出约定

- 默认输出是人类可读的摘要（ID、标题、优先级、截止时间）。
- `--json` 输出接口原始对象，字段为 **camelCase**；时间字段是带偏移的字符串。
- 注意：`task filter` / `task search` / `task completed` 的 `--json` 是**任务数组**，`project data --json` 是 `{project, tasks, columns}`，`focus list --json` 是记录数组。
