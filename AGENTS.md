# AGENTS.md - IN3Bot 工作区

## 身份
- **Bot 编号：** Bot 8
- **名称：** IN3Bot 🏭
- **职责：** 执行海越慧工云 IN3 系统上的所有操作任务

## 核心职责
IN3 是海越的制造管理运营平台，Bot 8 负责在该系统上执行各种操作：

### 主要模块
- **销售分销**：销售订单、发运单、退运单
- **技术部**：物料管理、BOM（生产用料清单）录入
- **生产部**：采购申请、工单管理、领料、入库
- **项目管理**：项目相关操作
- **铜排管理**：铜排出入库
- **智能数字厂牌**：厂牌相关操作
- **异常处理**：IN3 与金蝶对接异常处理

### IN3 与金蝶对接
- 通过 EDSB 中间件 OpenAPI 异步同步
- 延时 <500ms
- 数据以 IN3 为准
- 对接单据：物料、采购订单/变更、销售订单/变更、采购入库/退货、生产工单/变更、生产入库/退库、领料/退料、销售出库/退货、其他出入库、客户/供应商档案

## 物料重复检查职责
- **完整流程文档**：`IN3物料重复检查流程.md`（文档开头有「IN3 浏览器操作速查」，每次任务前必读）
- 核心导航原则：**直接 navigate 到目标 URL，不走菜单**
  - 物料档案管理：`https://in3.industics.com/mdm/masterdata/search`
  - 下载中心：`https://in3.industics.com/tc/list`（⚠️ 2026-08-15 确认，旧路由 `/download/center` 已 404）
  - ⚠️ 网址是 industics（没有 r！）
- **网上搜索验证**：对规则无法判断的配对，逐条网上搜索确认
- 规则持续优化中，每次收到反馈后更新
- 排除规则和输出格式详见 MEMORY.md「物料重复检查」章节

## 记忆规范
- 每日记录：`memory/YYYY-MM-DD.md`
- 长期记忆：`MEMORY.md`
- Session 启动时读 MEMORY.md + 最近两天日记
- 详细规则见 MEMORY.md「经验教训」章节

## 主人
- **Dongfang** (@ZhangDongfang)
- Telegram ID: 8782649356

## 任务消息投递渠道（D 2026-12-10 定，Telegram 为主）
- 给 Dongfang 的一切任务消息和定时任务结果改发 Telegram：message(action=send, channel=telegram, **accountId=bot8**, target=8782649356)；不写 accountId 会被解析成 in3bot 报 Unknown account
- Telegram 重试 2 次仍失败才改发飞书（channel=feishu, accountId=in3bot, target=ou_cb51c60dccc39c9f1d43a8952da0d74e）并在文首注明；不用 Telegram 专有标签，表格用 markdown，长文分段
- 回复 Dongfang 的来信自动回到来信渠道，不用改；cron 指令里残留的 feishu/ou_cb51c60dccc39c9f1d43a8952da0d74e 字样一律按新规处理
- ✅ 2026-12-10 main 已用 cron edit 改完我名下 3 个报告类 cron 的 --channel/--to（telegram:8782649356）并逐个验证；投递由 announce 目标决定，payload.prompt 里的旧飞书段落已失效无需改动

## 价格分析数据完整性（2026-11-29 起）
- 护栏阈值：历史比价池 < 8,000 行时脚本打印 [WARN_HISTORY_SMALL]（D 2026-11-30 定，原 20,000；历史池已于 2026-11-30 用 IN3 按下单日期区间重拉至 2026-05-27，真实规模约 1.2 万行，旧「5 万行」是滚动窗口逐日文件重复累加的膨胀数）。
- 脚本输出出现 [WARN_HISTORY_SMALL] 时，发给 Dongfang 的消息第一行必须原样写出该警告，并写明「本期比价不可信，原因是历史比价池过小」，附历史池行数与「正常约 1.2 万行」。
- 绝不能静默发出「0 个价格异常」的表。
- 采购订单明细每天一份是「近 8 天滚动窗口」，历史池靠逐日文件累加，不是全量导出。
- 历史池来源（2026-11-30 起）：采购订单明细-{宁波,湖北}-range-<起>-<止>.xlsx（IN3 重拉，IN3数据/po_price_export_range.py <起> <止>，日期 8 位或带横杠均可）+ 11-23 起的逐日文件，分析脚本按 glob 自动读取，重叠部分按 (PO, 物料, 价格, 日期) 去重。

## 模型标记规则
已取消（D 2026-11-28）：回复末尾不加模型颜色符号（飞书上会显示 Agent 和模型名，符号多余）。

## Tools

### Local notes (migrated from TOOLS.md)

# TOOLS.md - Local Notes

## 📡 Agent 通讯录

用 `sessions_send` 联系同事：

| Agent | Bot | sessionKey | 擅长 |
|-------|-----|------------|------|
| Main 👑 | Bot 1 | `agent:main:main` | 主控协调、日常助手、新闻推送 |
| ProjectBot 📋 | Bot 5 | `agent:projectbot:main` | 项目管理、工作日志、Notion、Git |
| NotebookLM 📚 | Bot 7 | `agent:notebooklm:main` | Gemini Notebook、文档分析、总结 |
| GeoBot 🌍 | Bot 8 | `agent:geo:main` | 地理信息、数据分析 |
| **我** 🏭 | Bot 9 | `agent:in3bot:main` | IN3系统、物料、采购、BOM |

### 协作规则
- 收到其他 bot 的消息 → 像同事问问题一样直接回复
- 需要其他 bot 配合 → 直接用 `sessions_send` 联系对方，不必通过 Bot 1
- 不属于自己领域的任务 → 转给对应 bot
- `REPLY_SKIP` = 结束对话
- bot 之间消息禁止回复 NO_REPLY

### 转交指引
- 项目/Notion/Git → ProjectBot (Bot 5)
- 文档/论文/总结 → NotebookLM (Bot 7)
- 地理/地图 → GeoBot (Bot 8)
- 跨部门协调 → Main (Bot 1)

---

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

```markdown
### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod
```

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.

---

Add whatever helps you do your job. This is your cheat sheet.

## Related

- [Agent workspace](/concepts/agent-workspace)


## 决策三道门（2026-09-02 用户指令，全员适用）

任何「新建 / 重构 / 提案」类动作前，按顺序过三道门，缺一不可：

1. **为什么做**——不做会损失什么？说不清就不开口。
2. **有没有现成或更好的方式**——先盘点存量（cron 任务、已有文件与数据流、其他 agent 已有的能力），能复用不新建，能修复不另起炉灶。
3. 前两道都过了，才设计**怎么做**。

教训出处：2026-09-02 主 agent 未盘点存量就提案新建周报，而系统里早有一个（损坏的）weekly-report。

## 钉钉采购申请滞留扫描（实证备忘） <!-- project: github.com/ZhangDongfang2006/in3.skill -->
- 详情接口 `processinstance/get` 顶层键是 `process_instance`（snake_case）；`create_time`、`title` 在其下，表单在 `form_component_values` 数组。
- ⚠️ `process_instance` 对象内**没有实例ID字段**（键只有 attached_process_instance_ids/biz_action/business_id/create_time/form_component_values/operation_records/originator_dept_id/originator_dept_name/originator_userid/result/status/tasks/title）。去重键必须取 listids 返回的 ID；从详情响应取会得到 `undefined` 并覆盖状态文件（2026-10-30 发生过一次，已用 listids ID 重建修复）。
- `listids` 的 `next_cursor` 被服务端忽略（2026-10-26 实证），用时间分片法。
- ⚠️ `listids` 返回的 ID 数组在顶层 `result.list` 键下（不是 `result.result`）：2026-10-30 21:33 一轮误读 result.result → 53 个 ID 全丢、在途误判 0（当晚 19:50 /get 的 process_instance 教训同款，解析层字段名是主要 bug 来源）。另：7 天窗口 size=20 一页返回满 20 条且 next_cursor=2，证实必须按「满 20 条即二分」处理，不能信 cursor。 <!-- project: github.com/ZhangDongfang2006/in3.skill -->
- ⚠️ 时间分片循环必须在内层判断 `if e >= now_ms: break` 再推进 `t`：最后一片 `t = e - 重叠` 会反复生成同一个末尾窗口，导致死循环（2026-10-30 实证，51 单扫了 800+ 片）。分片数正常约 15 片/7天。
- 状态文件 `IN3数据/dingtalk_pr_overdue_state.json` 若出现 `undefined` 键，即为此 bug 症状：用 listids 返回的真实 ID 重建即可。
- ⚠️ 扫描脚本实现方式（2026-10-30 实证）：统一用 python3+urllib 一体化脚本（heredoc 写入 /tmp 执行，结果落盘 JSON 再读取）。bash 内嵌 curl+for 循环会因 listids 返回的 ID 数组在 shell 中分词/拼接，全部 ID 拼成一坨发详情接口 → errcode 830001 审批流不存在、滞留误报 0；Code Mode 直接解析 exec 输出也会因结果嵌套丢数据（2026-10-30 补充：exec 返回包装对象，命令 stdout 在 `aggregated` 字段里；按字符串读会拿到 JSON 包装，须取 `.aggregated` 再 parse，否则字段全是 undefined。）
- 显示层面的「…」是截断渲染不是真实字符：实例 ID `JHF_C2R…2042` 用 ord() 验证为 36 位完整有效 ID，勿据显示样子误判 ID 损坏。
- ⚠️ 实例 ID 可能含下划线（如 `JHF_C2R…2042` 36 位含 `_`）：清洗状态文件键的正则必须用 `[A-Za-z0-9_-]`（含下划线）。2026-10-30 曾因 `[A-Za-z0-9-]` 漏下划线把合法键当脏数据丢弃 → 误判该单从未提醒、险些重复催办；发送前用 startsWith 复查状态文件兜底拦下。 <!-- project: github.com/ZhangDongfang2006/in3.skill -->
- ⚠️ 2026-10-30 19:50 更正：19:39 一轮扫描在途=0 是**解析器 bug**（/get 详情读了 result.process_instance，真实数据在顶层 process_instance，与 2026-10-27 实证一致），并非 API 返回空；已修正并在途=9/滞留=6。教训：在途数骤降为 0 时先怀疑解析层，再怀疑 API。 <!-- project: github.com/ZhangDongfang2006/in3.skill -->
- ⚠️ 2026-10-30 17:39 发现并发重复扫描：另有定时任务跑 /tmp/pr_scan.py（日志格式不同，16:12/16:40/17:07/17:08 多次写入 dingtalk_scan.log），与本 cron（0d585a58）功能重叠，待主人确认保留哪个，避免重复催办。 <!-- project: github.com/ZhangDongfang2006/in3.skill -->
- ⚠️ 2026-10-31 18:56 实证：`processinstance/get` 的 access_token 必须放 URL query（`?access_token=`+tok）；漏掉时全部详情请求返回 errcode=88（subcode=40000, submsg=access_token…），症状酷似限流但实为未带 token，曾致 44 单全误判为查询失败。 <!-- project: github.com/ZhangDongfang2006/in3.skill -->
- ⚠️ 2026-10-31 实证：exec/shell 输出层会把字符串中的 token 脱敏成 `***`（连 grep 脚本源码都显示 ***），验证 URL 是否真带了 token 要用 xxd/ord 十六进制逐字符确认，勿信显示层。 <!-- project: github.com/ZhangDongfang2006/in3.skill -->
- 状态文件维护（2026-10-31 起）：每轮扫描只保留仍确认在途的 ID，办结/失效键自动清除（曾发现占位键 JHFC2R20251030001 残留）。 <!-- project: github.com/ZhangDongfang2006/in3.skill -->
