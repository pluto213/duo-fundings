---
name: fund-onboarding
description: 当用户要求新增一只基金到系统（添加基金代码、导入基金档案/净值/重仓股数据、或配置联接基金到 ETF 的映射）时使用。触发词包括"新增基金""加基金""接入一只基金""把这只基金加进系统"
---

# 新增基金标准作业流程（fund-onboarding）

## 适用边界

- 用于把**新的 6 位基金代码**完整接入 duo-fundings，使它出现在持仓接口和盘中估值中
- 不适用于：已接入基金的季度持仓更新（走数据导入规则中的顺序重跑即可）、个人交易流水导入（`import_data.py` 单独处理）
- 前提：本地 PostgreSQL 已启动，`DATABASE_URL` 指向本地开发库，项目依赖已安装

## 标准流程（按顺序执行，每步验证再进下一步）

### 第 0 步：判定基金类型

查这只基金的性质，决定后续分支：
- **普通主动/指数基金**：直接用自身代码（如 014419）
- **联接基金**：季报不披露个股，需要在 `data/fund_mapping.csv` 中把它映射到对应 ETF（如 008282 → 512760），持仓和估值都走 mapped 代码
- **债基/货基/FOF**：当前估值引擎仅支持 A 股重仓股路径，接入后估值返回 None 是预期，提前告知用户局限性

### 第 1 步：登记代码

把 6 位代码追加到 [fund_codes.txt](file:///Users/loveis/VSCodeProjects/duo-fundings/fund_codes.txt)，每行一个，不带名称。

### 第 2 步：导入基金档案

```bash
python scripts/import_fund_info.py
```

预期日志出现 `[i/N] {code} ...`，完成后查库验证：

```sql
SELECT fund_code, fund_name, fund_type FROM fund_info WHERE fund_code = '代码';
```

失败多为 akshare 限流，等 30 秒重跑即可（脚本幂等，主键覆盖）。

### 第 3 步：导入最新净值

```bash
python scripts/import_fund_nav.py
```

验证：`SELECT nav, nav_date FROM fund_nav_cache WHERE fund_code = '代码';`，nav_date 应为最近交易日。

### 第 4 步：拉取并导入重仓股

```bash
# 4.1 远程拉取，生成/覆盖 data/fund_holdings_init.csv（不落库）
python scripts/init_fund_holdings.py
```

输出里关注新基金的状态：
- `✓ N 只重仓股`：进入 4.2
- `❌ 无数据/错误`：打开脚本生成的失败清单 CSV，手动补充或等季报披露后重试

人工核对 `data/fund_holdings_init.csv` 中该基金的 weight 为小数、report_date 格式为 `YYYY-MM-DD`、status=ok 后：

```bash
# 4.2 CSV 入表（注意：此脚本先全删再导入，影响所有基金，选一个没人调用接口的时间跑）
python scripts/import_fund_holdings.py
```

### 第 5 步：联接基金专属——配置映射

仅第 0 步判定为联接基金时执行：
1. 在 `data/fund_mapping.csv` 加一行 `原代码,ETF代码,备注`
2. `python scripts/import_mapping.py`（同样先全删再导，确认其他行没丢）
3. 验证：`SELECT * FROM fund_mapping WHERE fund_code = '原代码';`

### 第 6 步：端到端验证（必须全部通过才算接入完成）

启动服务 `uvicorn main:app --reload`，在 `/docs` 或 curl 验证：

1. `GET /api/v1/fund/{code}/info` — 档案正常返回
2. `GET /api/v1/fund/{code}/nav?range=1m` — 净值走势有数据
3. `GET /api/v1/fund/{code}/estimated-return` — 交易日盘中返回估算涨幅及个股明细；非交易时段做结构验证（字段齐全即可）
4. `GET /api/v1/fund/holdings?code={code}` — 季度持仓与 CSV 一致

## 完成判据

- 4 个接口全部返回 200 且数据非空（债基/货基第 3 项允许 estimated_return=null）
- `fund_stock_holdings` 中该基金记录的 quarter 与报告期一致
- 个人数据文件没有被误改动或提交 Git

## 常见失败排查

| 现象 | 排查点 |
|---|---|
| estimated-return 返回 null | 先查 `fund_stock_holdings` 该 code 落在哪个 quarter，再对照 `get_current_quarter()` 预期季度；错配就是季度桶问题 |
| 行情全部 None | 新浪接口需 Referer 且机器能通 hq.sinajs.cn；手工 `curl -H 'Referer: https://finance.sina.com.cn' 'https://hq.sinajs.cn/list=sh600000'` 验证 |
| init 脚本显示无数据 | 新基金季报未披露/仅披露债券持仓；联接基金先确认 mapping 配置 |
| 导入后估值仍用旧权重 | 在线缓存与 CSV 两条路径季度口径不同，确认表里只有预期季度一个桶，必要时清理旧 quarter 记录 |
