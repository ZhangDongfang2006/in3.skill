placeholder-check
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

## 更新日志
- 2026-11-30：历史比价池护栏阈值 20,000 → 8,000（D 定），脚本/AGENTS.md/cron 三处一致。历史池已用 IN3 按下单日期区间重拉（05-27~11-22，2,782 单 / 12,274 行），range 文件由分析脚本 glob 自动读取；详见 memory/2026-11-30.md。
- 2026-12-09：价格分析 12-09 正常交付（护栏 13,606 行通过，异常 5 均关注级）；新增飞书单附件限制经验；日记覆盖事故自愈（Step 1 节按文件实证重建），详见 memory/2026-12-09.md。
