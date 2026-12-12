placeholder-check
## 命名规范规则变更
- 「铜鼻子→接线端子」俗称告警已移除（D 2026-12-12 定：铜鼻子与接线端子是不同品类，公司确实有铜鼻子这一类，不再告警）。线鼻子→接线端子保留。price_analyze 的 COMPONENT_KEYWORDS 中铜鼻子仍为有效品类，勿删。
## CLI 优先铁律（2026-11-23 Dongfang 指令）
- **IN3 一切查询优先走 in3-cli（SDK/CLI），禁止爬网页**。网页 CDP 只在 CLI 完全不可用时兜底，且用完要报告原因。
- 老账号 18392180970 密码 grant 被拒（haiyue 走 SSO），用「浏览器会话抓 Bearer token → login --paste-token --token-stdin」登录；token 约 8h 过期。
- SDK 用法：in3_client.IN3.from_token(api_host, access_token, tenant_id, tenant_domain, user_id)，四参数都要传（漏 tenant_id 则 URL tenants/ 为空 → 404）。
- 跨公司实测（2026-11-23）：PO 12812（HY02 8306/HY01 4506）✅；采购合同 4834（HY02 2058/HY01 2776）✅；工单 5376/领料 8461/客户 1069/供应商 2393 ✅；**销售订单与销售合同只有 HY01（各480）⚠️ HY02 销售侧在 sd 接口查不到，需确认宁波销售单据在哪个组织/模块**。
- filter 不支持 company_code（声明外 key 报错防静默忽略），分公司统计用 all=True 拉全量本地分桶。
- material-doc/大表 SSL EOF 偶发：缩 size + 重试。

## HY02 销售单据缺失根因（2026-11-23 定案）
- 现象：sd.sales_order/sd.contract 全量只见 HY01；HY02 一张没有。
- 根因：**SDK/CLI 的 sd.contract filter_keys 声明漏了 company_id**（声明外 key 会被拒）；sd.sales_order 声明里有 company_id 可用。
- 后端实际支持：GET sales-orders/page?company_id=<HY02 id> → 1,499 张 ✅；GET contracts 端点 raw 带 company_id → 1,473 张 ✅（绕过 SDK 校验直打 HTTP 即可）。
- 结论：**不是宁波海越没有销售数据，是 in3-cli 1.5.0 的 sd.contract filter 声明不全**。已实证三单样例（SO2611040 浙江中云 等，今日仍有新单）。
- 公司 ID：HY01=562051706024898304，HY02=567646444086142720。
- 修复方向：给供应商反馈补 sd.contract filter_keys（+contract 端点）；临时方案用 http.get_page 直打。

## 飞书投递限制（2026-12-09 实证）
- **飞书 message send 单条只支持 1 个媒体附件**：attachments 给 2 个直接报错 "Feishu send supports a single media attachment"。摘要与多附件（PNG+Excel）必须逐条分开发；文本+单个 media 一条内可带（media 会拆成独立 part 正常送达）。

## 周六全量查重取证备忘（2026-12-12 实证）
- **in3_cli.py run 的选项写在脚本路径之前**：`run --timeout 600 <脚本> -- <出参>`。写成 `run <脚本> --timeout 600 -- <出参>` 时 `--timeout` 被透传给脚本当 argv[1]，导出文件会落成工作区根目录下名为 `--timeout` 的文件（12-12 实证，已归位）。
- **SDK `entity.list()` 默认 `all=True`**：`list(size=5)` 不是探活，会按每页 20 条遍历全表（10 分钟以上）。探活用 `list(all=False, size=5)`；全量拉取走 cli_pull_materials_v3_retry.py（size=1000 逐页重试，约 60~130s，exec timeoutSeconds 给 720）。
- **周六口径**（12-05/12-12 两次同法）：不跑新命名扫描，只对本周日报告已报编码复检（build_leftover_list.py + _leftover_spec_<日期>.json）；重复以 run_fullscan.py 的 fullscan_results json 为准；confirmed/review 均空则不生成《全量查重结果》表。

## 更新日志
- 2026-11-30：历史比价池护栏阈值 20,000 → 8,000（D 定），脚本/AGENTS.md/cron 三处一致。历史池已用 IN3 按下单日期区间重拉（05-27~11-22，2,782 单 / 12,274 行），range 文件由分析脚本 glob 自动读取；详见 memory/2026-11-30.md。
- 2026-12-12：周六全量查重 12-12 完成（确认重复 0 / 待人工 0；本周遗留命名 8 条未修正；上周遗留命名 55 码仍 53 个有问题）；新增 run 参数顺序与 list() 探活两条教训，详见 memory/2026-12-12.md。
- 2026-12-12：价格分析 12-12（周六）正常交付（护栏 13,992 行通过；仅 5 行软连接下单，可比 2 行 -8.3%/-9.3% 均 <10%，异常 0；明细表 PNG 因无 ≥10% 行按设计 NO_ROWS 不生成，同 12-08 先例）；本 cron（b6cce238）投递渠道为飞书，与 12-11 一致，详见 memory/2026-12-12.md。
- 2026-12-09：价格分析 12-09 正常交付（护栏 13,606 行通过，异常 5 均关注级）；新增飞书单附件限制经验；日记覆盖事故自愈（Step 1 节按文件实证重建），详见 memory/2026-12-09.md。
