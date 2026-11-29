# 数据结构与格式

`--json` 输出的是 API 原始对象，字段名为 camelCase。本文按 `@suibiji/dida-cli` `0.1.16` 的类型定义与 README 整理；判断"服务端到底怎么存"时以实际 `--json` 返回为准。下表的"只读"表示服务端返回但 CLI 不提供写入选项。

## 任务（Task）

出现在 `task get/create/update --json`、`task filter` / `search` / `completed` 的数组中、`project data --json` 的 `tasks` 里。

| 字段 | 类型 | 含义 | CLI |
| --- | --- | --- | --- |
| `id` | string | 任务 ID（ObjectId 十六进制） | `update`：位置参数 + `--id` |
| `projectId` | string | 所属清单 | `--project` |
| `parentId` | string | 父任务 ID | `--parent-id`（`none` 取消） |
| `childIds` | string[] | 子任务 ID | 只读 |
| `title` | string | 标题 | `--title` |
| `content` | string | 文本/笔记正文 | `--content` |
| `desc` | string | 清单类任务说明 | `--desc` |
| `startDate` / `dueDate` | string | 时间；两者不同表示区间 | `--start-date` / `--due-date`（`null`/`none` 清除） |
| `timeZone` | string | 时区 | `--time-zone` |
| `isAllDay` | boolean | 全天 | `--all-day` / `--no-all-day` |
| `priority` | number | `0` 无、`1` 低、`3` 中、`5` 高 | `--priority` |
| `status` | number | `-1` 已放弃、`0` 未完成、`2` 已完成 | `--status`（仅 update） |
| `completedTime` | string | 完成时间 | `--completed-time`（仅 update，已关闭任务，不可清除） |
| `reminders` | string[] | 提醒触发串 | `--reminders`（`""` 清空） |
| `repeatFlag` | string | `RRULE:` / `ERULE:` | `--repeat` |
| `repeatFrom` | string | `0`/`1`/`2` | `--repeat-from` |
| `sortOrder` | number | 排序 | `--sort-order` |
| `items` | ChecklistItem[] | 检查事项 | `--items` |
| `tags` | string[] | 标签 | `--tags`（`""` 清空） |
| `columnId` / `columnName` | string | 看板列 | `--column-id` / `--column-name` |
| `assigneeUsername` | string | 负责人 | 只读（用 `task assign`） |
| `assignor` | string | 分配者 | 只读，不是 update 可写字段 |
| `focusSummaries` | FocusSummary[] | 专注汇总 | 见下 |
| `etag` | string | 乐观锁 | 只读 |
| `kind` | string | `TEXT` / `NOTE` / `CHECKLIST` | `--kind`（`TASK` → `TEXT`） |
| `permission` | string | 权限 | 只读，不是 update 可写字段 |

### 检查事项（`items[]`）

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `id` | string | 检查事项 ID |
| `title` | string | 文案 |
| `status` | number | `0` 未完成、`1` 已完成 |
| `sortOrder` | number | 排序 |
| `startDate` / `isAllDay` / `timeZone` / `completedTime` | — | 可选时间与完成信息 |

`--items` 可传 JSON 数组（保留 `status` 等字段）或逗号分隔标题（按 `{title, status: 0}` 构造）。服务端按 `items` 是否为空决定任务为 `TEXT` 还是 `CHECKLIST`；切到 CHECKLIST 时同时传 `--items`。非法项会被丢弃并警告。

### 专注汇总（`focusSummaries[]`）

| 字段 | 类型 | 含义 | 可写 |
| --- | --- | --- | --- |
| `estimatedDuration` | number | 预计专注时长（**秒**） | `update --estimated-duration` |
| `estimatedPomo` | number | 预计番茄数（最大 60） | `update --estimated-pomo` |
| `pomoCount` | number | 已完成番茄数 | 只读 |
| `pomoDuration` | number | 番茄专注时长（秒） | 只读 |
| `stopwatchDuration` | number | 正计时时长（秒） | 只读 |

## 清单（Project）

| 字段 | 含义 | CLI |
| --- | --- | --- |
| `id` | 清单 ID | 各命令的 `<projectId>` |
| `name` | 名称 | `--name` |
| `color` | 颜色（如 `#F18181`） | `--color` |
| `sortOrder` | 侧栏顺序 | `--sort-order` |
| `closed` | 是否归档 | `--closed` / `--no-closed` |
| `groupId` | 文件夹 ID | `--group-id` |
| `viewMode` | `list` / `kanban` / `timeline` | `--view-mode` |
| `permission` | `read` / `comment` / `write` | 只读 |
| `kind` | `TASK` / `NOTE` | `--kind` |

`project data --json` 根对象：

| 字段 | 含义 |
| --- | --- |
| `project` | 清单对象 |
| `tasks` | 该清单下**未完成**的任务 |
| `columns` | 看板列数组 |

## 看板列（Column）与文件夹（ProjectGroup）

| Column 字段 | 含义 |
| --- | --- |
| `id` | 列 ID |
| `projectId` | 所属清单 |
| `name` | 列名 |
| `sortOrder` | 看板顺序 |

| ProjectGroup 字段 | 含义 |
| --- | --- |
| `id` | 文件夹 ID |
| `name` | 名称（≤64 字符） |
| `sortOrder` / `showAll` / `viewMode` | 排序 / 显示全部 / 视图模式 |

## 标签（Tag）

| 字段 | 含义 |
| --- | --- |
| `name` | 标签名（小写，≤64 字符） |
| `label` | 显示名（≤64 字符，小写后须等于 `name`） |
| `color` | 颜色 |
| `sortOrder` | 排序 |
| `sortType` | `project` / `dueDate` / `createdTime` / `priority` / `modifiedTime` |
| `parent` | 父标签 `name`（嵌套标签） |
| `type` | `1` 个人、`2` 共享 |

## 习惯（Habit）

| 字段 | 含义 |
| --- | --- |
| `id` / `name` | ID / 名称 |
| `iconRes` / `color` / `style` | 图标资源 / 颜色 / 样式 |
| `sortOrder` / `status` | 排序 / 状态码 |
| `encouragement` / `type` | 鼓励语 / 类型字符串 |
| `goal` / `step` / `unit` | 目标值 / 步长 / 单位 |
| `repeatRule` | 重复规则（`RRULE:`） |
| `reminders` | 提醒数组 |
| `recordEnable` | 是否启用记录 |
| `sectionId` | 分区 ID |
| `targetDays` / `targetStartDate` | 目标天数 / 目标开始（数字戳 `YYYYMMDD`） |
| `completedCycles` / `exDates` | 已完成周期数 / 排除日期数组 |
| `totalCheckIns` / `createdTime` / `modifiedTime` / `archivedTime` / `etag` | 只读统计与元数据 |

`HabitSection`：`id`、`name`、`sortOrder`、`createdTime`、`modifiedTime`、`etag`。

打卡聚合（`habit checkins --json`）：

| 字段 | 含义 |
| --- | --- |
| `id` / `habitId` | 聚合 ID / 习惯 ID |
| `year` | 年份 |
| `checkins` | 打卡项数组 |
| `createdTime` / `modifiedTime` / `etag` | 元数据 |

打卡项：`stamp`（数字 `YYYYMMDD`）、`time`、`opTime`、`value`、`goal`、`status`。

## 专注（Focus）

| 字段 | 含义 |
| --- | --- |
| `id` / `type` | ID / `0` 番茄、`1` 正计时 |
| `taskId` | 关联任务 |
| `tasks` | 关联任务 briefs 数组：`taskId`、`title`、`habitId`、`timerId`、`timerName`、`projectName`、`tags`、`startTime`、`endTime` |
| `note` | 备注（≤5000 字符） |
| `status` | 番茄状态 |
| `startTime` / `endTime` | 起止时间 |
| `pauseDuration` / `adjustTime` | 暂停秒数 / 手动调整秒数 |
| `duration` | 专注时长（秒） |
| `added` | 是否手动添加 |
| `relationType` | 关联类型整数数组 |
| `createdTime` / `modifiedTime` / `etimestamp` / `etag` | 元数据 |

## 其他

| 类型 | 字段 |
| --- | --- |
| `ProjectMember` | `username`、`displayName`、`self` |
| `Comment` | `id`、`userId`、`title`、`createdTime`、`modifiedTime`、`replyCommentId`、`replyUserId` |
| `Preference` | `timeZone` |
| `Countdown` | `id`、`type`、`iconRes`、`name`、`color`、`date`（数字）、`ignoreYear`、`showCalendarType`、`reminders` 等 |
| 日历事件 | 账号/日历 ID、标题、起止时间、全天标记、地点、重复信息 |
| 日历响应 | `begin`、`end`、`events`、`status`（`complete`/`partial`/`failed`）、`accountErrors`、`errorAccountIds` |

## 时间格式

- 任务 / 清单 / 专注：`yyyy-MM-ddTHH:mm:ssZ`，实际建议带偏移，如 `2026-03-10T09:00:00+0800`。`focus` 与日历参数明确要求 `yyyy-MM-ddTHH:mm:ss+ZZZZ`。
- 习惯打卡与目标开始日期：**数字日期戳** `YYYYMMDD`（如 `20260424`）。
- 不传时区的任务时间由服务端按账户时区解释；先 `dida-cli preference get --json` 取 `timeZone`。
- `task filter` 的 `--start-date` / `--end-date` 过滤的是 **dueDate**；`task completed` 过滤的是完成时间。
- `focus list` 区间最大 30 天，`calendar event query` 最大 3 个月。

## 枚举速查

| 域 | 字段 | 取值 |
| --- | --- | --- |
| 任务 | `priority` | `0` 无、`1` 低、`3` 中、`5` 高 |
| 任务 | `status` | `-1` 已放弃、`0` 未完成、`2` 已完成 |
| 任务 | `kind` | `TEXT`、`NOTE`、`CHECKLIST`（`TASK` 别名到 `TEXT`） |
| 任务 | `repeatFrom` | `0` 原截止日期、`1` 完成日、`2` 日历默认 |
| 清单 | `kind` | `TASK`、`NOTE` |
| 清单 | `viewMode` | `list`、`kanban`、`timeline` |
| 清单 | `permission` | `read`、`comment`、`write` |
| 标签 | `sortType` | `project`、`dueDate`、`createdTime`、`priority`、`modifiedTime` |
| 标签 | `type` | `1` 个人、`2` 共享 |
| 专注 | `type` | `0` 番茄（pomodoro）、`1` 正计时（timing） |

## 提醒格式（`reminders[]`）

每项须匹配：

```
TRIGGER(;RELATED=START|END)?:(-)?P[nY][nM][nW][nD][T[nH][nM][nS]]
```

- `TRIGGER` 必填前缀；`;RELATED=START|END` 指定相对开始或结束时间。
- 冒号后的 `-` 表示在参考时间**之前**触发；不写表示之后。
- `P` 后接 `nY nM nW nD`，`T` 分隔日期与时间，再接 `nH nM nS`。

| 字符串 | 含义 |
| --- | --- |
| `TRIGGER:-PT60M` | 参考时间前 60 分钟 |
| `TRIGGER:-P1DT2H` | 参考时间前 1 天 2 小时 |
| `TRIGGER;RELATED=END:-PT15M` | 结束时间前 15 分钟 |
| `TRIGGER:PT0S` | 准时 |

CLI 传逗号分隔的多个串，例如 `--reminders "TRIGGER:-PT30M,TRIGGER;RELATED=END:-PT5M"`。

## 重复格式（`repeatFlag`）

- `RRULE`：类 RFC 规则，如 `RRULE:FREQ=DAILY`、`RRULE:FREQ=WEEKLY;BYDAY=MO,WE`。
- `ERULE`：自定义/高级重复，如 `ERULE:NAME=CUSTOM;BYDATE=20260325,20260330`。
- **不要**在同一条里混用 `RRULE` 与 `ERULE`。
- 设置 `--repeat-from` 时应有重复规则：`create` 需同时传 `--repeat`；`update` 可依赖任务已有规则；否则 CLI 会警告但仍提交该字段。

## 写接口请求体对照

`task filter`（`POST /task/filter`）：

| JSON | CLI |
| --- | --- |
| `projectIds` | `--projects` |
| `startDate` / `endDate` | `--start-date` / `--end-date`（按 dueDate） |
| `priority` | `--priority`（`0,1,3,5`） |
| `tag` | `--tag` |
| `kind` | `--kind`（`TEXT,NOTE,CHECKLIST`） |
| `status` | `--status`（`-1,0,2`，负数用 `=`） |

`task search`（`POST /task/search`）：`keywords`（位置参数）、`projectIds`（`--projects`）、`tags`（`--tags`）、`status`（`--status`）、`dueFrom` / `dueTo`（`--due-from` / `--due-to`）。

`task completed`（`POST /task/completed`）：`projectIds`（`--projects`）、`startDate` / `endDate`（`--start-date` / `--end-date`）。

`task complete-batch`（`POST /task/completeTasks`）：`projectId`（`--project`，省略则收件箱）、`taskIds`（`--tasks`，>50 截断）。

`task assign` / `task unassign`：`projectId`（`--project`）、`taskId`（`--task`）、`assigneeUsername`（`--assignee`，仅 assign）。

`task move`（`POST /task/move`）：`--from`、`--to`、`--task` 按顺序配对成 `{fromProjectId, toProjectId, taskId}`；接口支持 `sortOrder`，CLI 不传。

`tag rename` / `tag delete` 的 `scope` 走 query 参数（`?scope=`）。

## 清除字段对照

| 字段 | 清除写法 | 说明 |
| --- | --- | --- |
| `startDate` | `--start-date null\|none` | 发 JSON `null` |
| `dueDate` | `--due-date null\|none` | 发 JSON `null` |
| `parentId` | `--parent-id null\|none\|""` | 取消父子关联 |
| `tags` | `--tags ""` | 清空数组 |
| `reminders` | `--reminders ""` | 清空数组 |
| `columnId` | `--column-id null\|none\|""` | 服务端通常忽略；CLI 复查后报错 |
| `groupId` | `--group-id null\|none\|""` | 服务端通常忽略；CLI 复查后报错 |
| `completedTime` | — | 不可清除 |

未在命令行出现的字段一律不发送，因此不会覆盖原值。
