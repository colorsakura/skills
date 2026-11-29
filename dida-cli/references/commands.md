# dida-cli 命令参考

所有命令都支持 `--json`（以单个 JSON 文档输出原始 API 结果）和 `-h/--help`。
**命令名一律写 `dida-cli`**：下文的用法行、示例和实际执行都不要使用其他别名或简写。
本文按 `@suibiji/dida-cli` `0.1.16` 的 `--help` 与行为校验；升级后如与本文件冲突，以 `--help` 为准。
日期时间一般写作 `yyyy-MM-ddTHH:mm:ssZ`，实际建议带偏移，如 `2026-03-10T09:00:00+0800`。
`projectId`、`taskId`、`columnId`、`groupId`、`habitId`、`focusId` 均为服务端 ID（任务/清单类为 24 位十六进制 ObjectId）。

## 认证与偏好

```bash
dida-cli auth login                 # OAuth PKCE，打开浏览器并等待回调（交互环境用）
dida-cli auth token <token>         # 直接写入 access token（无浏览器环境用）
dida-cli auth status                # 查看是否已登录
dida-cli auth logout                # 删除本地 token
dida-cli preference get             # 获取用户偏好（当前只返回 timeZone）
```

- token 保存在 `~/.config/dida-cli/config.json` 的 `access_token`（明文）。
- `auth login` 会阻塞等待本地回调，脚本/agent 中不要使用；用 `auth token`。

## 任务（task）

```bash
dida-cli task get [--json] <projectId> <taskId>
dida-cli task create [选项]
dida-cli task update [选项] <taskId>
dida-cli task complete <projectId> <taskId>
dida-cli task complete-batch [选项]
dida-cli task delete <projectId> <taskId>
dida-cli task move [选项]
dida-cli task assign [选项]
dida-cli task unassign [选项]
dida-cli task completed [选项]
dida-cli task filter [选项]
dida-cli task search [选项] [keywords]
dida-cli task comment list [--json] <projectId> <taskId>
dida-cli task comment add --title <内容> [--json] <projectId> <taskId>
dida-cli task comment delete <projectId> <taskId> <commentId>
```

### `task create`

| 选项 | 说明 |
| --- | --- |
| `--title <title>` | 任务标题（必填） |
| `--project <projectId>` | 清单 ID（必填） |
| `--parent-id <parentId>` | 父任务 ID；`null`/`none`/空表示无父任务 |
| `--content <content>` | 普通/笔记任务正文 |
| `--desc <desc>` | 清单类任务说明 |
| `--all-day` | 全天任务 |
| `--start-date <date>` | 开始时间 |
| `--due-date <date>` | 截止时间；与 `--start-date` 不同表示时间段 |
| `--time-zone <tz>` | 时区 |
| `--reminders <triggers>` | 提醒，逗号分隔（格式见 schemas.md） |
| `--repeat <rule>` | 重复规则 `RRULE:` / `ERULE:` |
| `--repeat-from <0\|1\|2>` | 重复起算：0=原截止日期，1=完成日，2=日历默认 |
| `--priority <0\|1\|3\|5>` | 优先级 |
| `--sort-order <n>` | 排序值 |
| `--items <json\|csv>` | 检查事项：JSON 数组或逗号分隔标题 |
| `--tags <tags>` | 标签，逗号分隔 |

`--json` 返回创建后的任务对象（含 `id`）。`--items` 非空时服务端把任务视为 CHECKLIST。

### `task update`

必须同时提供位置参数 `<taskId>`、`--id <taskId>` 和 `--project <projectId>`，三者都是必填。

与 `create` 共用大部分选项，此外还有：

| 选项 | 说明 |
| --- | --- |
| `--id <id>` | 任务 ID（body 必填） |
| `--status <n>` | `-1` 已放弃，`0` 未完成，`2` 已完成（负数写成 `--status=-1`） |
| `--completed-time <date>` | 完成时间；仅已关闭任务可改，不可清除 |
| `--estimated-duration <seconds>` | 预计专注时长（秒） |
| `--estimated-pomo <0-60>` | 预计番茄数 |
| `--column-id <columnId>` | 看板列 ID；空/`null`/`none` 尝试清除（服务端通常忽略，CLI 会报错） |
| `--column-name <name>` | 按名称找列，CLI 解析成 ID 后只发送 `columnId` |
| `--no-all-day` | 取消全天 |
| `--kind <TEXT\|TASK\|NOTE\|CHECKLIST>` | 任务类型（`TASK` 等同 `TEXT`） |
| `--start-date null\|none` | 清除开始时间 |
| `--due-date null\|none` | 清除截止时间 |
| `--parent-id null\|none` | 取消父子关联 |
| `--tags ""` / `--reminders ""` | 清空标签 / 提醒 |

未出现的选项不会发送，不会覆盖原值。`focusSummaries` 只在传入 `--estimated-*` 时发送。

### 查询与批量

| 命令 | 选项 / 说明 |
| --- | --- |
| `task completed` | `--projects <ids>`、`--start-date`、`--end-date`；按完成时间过滤 |
| `task filter` | `--projects`、`--start-date`/`--end-date`（按 **dueDate**）、`--priority 0,1,3,5`、`--tag`、`--kind TEXT,NOTE,CHECKLIST`、`--status=-1,0` |
| `task search [keywords]` | `--projects`、`--tags`、`--status`、`--due-from`、`--due-to` |
| `task complete-batch` | `--project`（省略则收件箱）、`--tasks <ids>`（必填）；最多 50 个，超出截断并警告；有失败项时退出码 1，`--json` 为 `{completed, failed}` |
| `task move` | `--from`、`--to`、`--task` 均为可重复选项，数量必须相等，三者按位置配对；不发送目标 `sortOrder` |
| `task assign` | `--project`、`--task`、`--assignee <username>`（username 来自 `project members`） |
| `task unassign` | `--project`、`--task` |

`filter` / `search` / `completed` 的 `--json` 输出**任务数组**。

## 清单（project）

```bash
dida-cli project list [--json]
dida-cli project get [--json] <projectId>
dida-cli project data [--json] <projectId>       # { project, tasks（未完成）, columns }
dida-cli project members [--json] <projectId>    # username / displayName / self
dida-cli project create --name "工作" [--color "#F18181"] [--view-mode list|kanban|timeline] [--kind TASK|NOTE] [--sort-order n] [--json]
dida-cli project update <projectId> [--name] [--color] [--sort-order] [--view-mode] [--kind] [--group-id <groupId>] [--closed|--no-closed] [--json]
dida-cli project delete <projectId>
```

- 清单 `kind` 是 `TASK` / `NOTE`，与任务 `kind`（`TEXT`/`NOTE`/`CHECKLIST`）不是一套枚举。
- `--group-id` 传空/`null`/`none` 表示移出文件夹；CLI 会重新查询，服务端未生效时报错。
- `--closed` 归档，`--no-closed` 取消归档。

### 文件夹（project group）

```bash
dida-cli project group list [--json]
dida-cli project group create --name "工作" [--json]      # 名称最多 64 字符
dida-cli project group update <groupId> --name "个人" [--json]
dida-cli project group delete <groupId>
```

### 看板列（project column）

```bash
dida-cli project column list [--json] <projectId>
dida-cli project column create <projectId> --name "进行中" [--json]
dida-cli project column update <projectId> <columnId> --name "已完成" [--json]
```

把任务放进列：`task update --column-id`（或 `--column-name`）。

## 标签（tag）

```bash
dida-cli tag list [--json]
dida-cli tag create --name urgent --label urgent [--color "#F18181"] [--sort-order n] [--sort-type project|dueDate|createdTime|priority|modifiedTime] [--parent <name>] [--json]
dida-cli tag update --name work [--color] [--sort-order] [--sort-type] [--parent] [--type 1|2] [--json]
dida-cli tag rename --name work --new-name office [--scope 0|1] [--json]
dida-cli tag delete --name office [--scope 0|1]
```

- `create`：`--name` 与 `--label` 均必填；`name` 会被转成小写存储，`label` 保留大小写但**小写后必须与 `name` 相等**。两者都不能包含空白或 `\ / " # : * ? < > |`。
- `update` 不能改 name/label，且**必须至少给一个** `--color` / `--sort-order` / `--sort-type` / `--parent` / `--type`；改 name 用 `rename`。
- `rename --scope`：`0`=全部可访问任务同步改名（默认）；`1`=仅非共享任务改名，共享清单保留旧名。
- `delete --scope`：`0`=删除标签并从全部可访问任务移除（默认）；`1`=只从非共享任务移除，保留标签记录。

## 习惯（habit）

```bash
dida-cli habit list [--json]
dida-cli habit get [--json] <habitId>
dida-cli habit section list [--json]
dida-cli habit create [选项]
dida-cli habit update <habitId> [选项]
dida-cli habit checkin <habitId> [选项]
dida-cli habit checkins --habits <ids> --from <YYYYMMDD> --to <YYYYMMDD> [--json]
```

`create` / `update` 共用选项：

| 选项 | 说明 |
| --- | --- |
| `--name <name>` | 习惯名称（create 必填） |
| `--icon-res <id>` / `--color <hex>` / `--style <n>` | 外观 |
| `--sort-order <n>` / `--status <n>` | 排序 / 状态码 |
| `--encouragement <text>` / `--type <type>` | 鼓励语 / 习惯类型字符串 |
| `--goal <n>` / `--step <n>` / `--unit <u>` | 目标值、步长、单位 |
| `--repeat <rrule>` | 例如 `RRULE:FREQ=DAILY;INTERVAL=1` |
| `--reminders <list>` | 逗号分隔 |
| `--record-enable true\|false` | 是否启用记录 |
| `--section-id <id>` | 分区 ID（见 `habit section list`） |
| `--target-days <n>` | 目标天数 |
| `--target-start-date <YYYYMMDD>` | 目标开始日期 |
| `--completed-cycles <n>` / `--ex-dates <list>` | 已完成周期数 / 排除日期 |

打卡选项（`checkin`）：

| 选项 | 说明 |
| --- | --- |
| `--stamp <YYYYMMDD>` | 日期戳，如 `20260407`（必填；日期用数字戳而非 ISO） |
| `--time <iso>` / `--op-time <iso>` | 打卡时间 / 操作时间 |
| `--value <n>` | 值，默认 `1.0` |
| `--goal <n>` / `--status <n>` | 该条目标值 / 状态 |

## 专注（focus）

```bash
dida-cli focus get --type <...> [--json] <focusId>
dida-cli focus list --from <iso> --to <iso> --type <...> [--json]      # 区间最多 30 天
dida-cli focus create --type <...> --start-time <iso> --end-time <iso> [选项] [--json]
dida-cli focus update --type <...> <focusId> [选项] [--json]
dida-cli focus delete --type <...> <focusId> [--json]
```

- `--type` 在 `focus` 的 **get / list / create / update / delete 上都是必填**；`0`/`pomodoro` 番茄钟，`1`/`timing` 正计时。
- `focus list` 的 `--from` / `--to` 也必填。
- `create` 必填 `--type`、`--start-time`、`--end-time`；时间建议带偏移（`+0800`）。
- `update` 必填 `--type`。
- 其他选项：`--task-id`、`--note`（≤5000 字）、`--tasks <json>`（关联任务 briefs 数组，≤1 项）、`--pause-duration <秒>`、`--adjust-time <秒>`、`--added true|false`、`--status <n>`（仅番茄）、`--duration <秒>`、`--relation-type <整数逗号列表>`（仅 create）。
- 番茄补录通常同时给 `--duration`（秒）与起止时间；README 示例中 25 分钟番茄写作 `--duration 1500`。

## 倒数日与日历

```bash
dida-cli countdown list [--json]
dida-cli calendar account list [--json]
dida-cli calendar event query [--account <accountId>] [--begin <iso>] [--end <iso>] [--json]
```

- `calendar event query` 无筛选条件时，服务端查询所有已连接账号从当前时间起未来三个月的事件；显式范围最多三个月。
- `--json` 保留完整响应：`begin`、`end`、`events`、`status`（`complete` / `partial` / `failed`）、`accountErrors`、`errorAccountIds`。非 JSON 输出展示实际范围、状态、事件和账号错误。

## 退出码与错误

- 成功 `0`；失败 `1`（错误信息写 stderr，来自 `err.message`）。
- `task complete-batch` 有未完成项时退出码 `1`，但已完成项仍会生效。
- CLI 会在本地校验枚举和数字（如 `--status` 只接受 `-1/0/2`、`--priority` 只接受 `0/1/3/5`），非法值直接报错，不会发请求。

## API 映射

| 命令 | Endpoint |
| --- | --- |
| `preference get` | `POST /preference` |
| `task get` | `GET /project/{projectId}/task/{taskId}` |
| `task create` | `POST /task` |
| `task update` | `POST /task/{taskId}` |
| `task complete` | `POST /project/{projectId}/task/{taskId}/complete` |
| `task complete-batch` | `POST /task/completeTasks` |
| `task delete` | `DELETE /project/{projectId}/task/{taskId}` |
| `task move` | `POST /task/move` |
| `task assign` | `POST /task/assign` |
| `task unassign` | `POST /task/unassign` |
| `task completed` | `POST /task/completed` |
| `task filter` | `POST /task/filter` |
| `task search` | `POST /task/search` |
| `task comment list` | `GET /project/{projectId}/task/{taskId}/comments` |
| `task comment add` | `POST /project/{projectId}/task/{taskId}/comment` |
| `task comment delete` | `DELETE /project/{projectId}/task/{taskId}/comment/{id}` |
| `project list` | `GET /project` |
| `project get` | `GET /project/{projectId}` |
| `project data` | `GET /project/{projectId}/data` |
| `project members` | `GET /project/{projectId}/members` |
| `project create` | `POST /project` |
| `project update` | `POST /project/{projectId}` |
| `project delete` | `DELETE /project/{projectId}` |
| `project group list` | `GET /project/group` |
| `project group create` | `POST /project/group` |
| `project group update` | `POST /project/group/{projectGroupId}` |
| `project group delete` | `DELETE /project/group/{projectGroupId}` |
| `project column list` | `GET /project/{projectId}/column` |
| `project column create` | `POST /project/{projectId}/column` |
| `project column update` | `POST /project/{projectId}/column/{columnId}` |
| `tag list` | `GET /tag` |
| `tag create` | `POST /tag` |
| `tag update` | `PUT /tag` |
| `tag rename` | `PUT /tag/rename?scope=` |
| `tag delete` | `DELETE /tag/delete?scope=` |
| `habit get` | `GET /habit/{habitId}` |
| `habit list` | `GET /habit` |
| `habit section list` | `GET /habit/sections` |
| `habit create` | `POST /habit` |
| `habit update` | `POST /habit/{habitId}` |
| `habit checkin` | `POST /habit/{habitId}/checkin` |
| `habit checkins` | `GET /habit/checkins` |
| `focus get` | `GET /focus/{focusId}?type=` |
| `focus list` | `GET /focus?from=&to=&type=` |
| `focus create` | `POST /focus` |
| `focus update` | `POST /focus/{focusId}` |
| `focus delete` | `DELETE /focus/{focusId}?type=` |
| `calendar account list` | `GET /calendar/account` |
| `calendar event query` | `POST /calendar/event/query` |
| `countdown list` | `GET /countdown` |
