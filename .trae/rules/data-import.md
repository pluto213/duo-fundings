---
alwaysApply: false
description: 执行 scripts/ 下的导入脚本、修改 data/ 中的 CSV 数据文件、或排查基金档案/净值/重仓股数据缺失问题时使用
---

# 数据导入规则（data import）

## 脚本清单（scripts/，均从项目根目录运行 `python scripts/xxx.py`）

| 脚本 | 输入 | 目标表 | 注意 |
|---|---|---|---|
| `import_fund_info.py` | `fund_codes.txt`（每行一个 6 位代码） | fund_info | 逐只调 akshare，保留 sleep 限流 |
| `import_fund_nav.py` | `fund_codes.txt` | fund_nav_cache | 最新一条净值 |
| `init_fund_holdings.py` | `fund_codes.txt` + `data/fund_mapping.csv` | **不落库**，生成 CSV | akshare 拉重仓股，联连基金按 mapping 换 ETF 代码查询，每只间隔 0.5s |
| `import_fund_holdings.py` | `data/fund_holdings_init.csv` | fund_stock_holdings | **先全删再导入**；只收 status=ok 的行；quarter 按报告期自然季度算 |
| `import_mapping.py` | `data/fund_mapping.csv` | fund_mapping | 先全删再导入 |
| `import_data.py` | `data/import_transactions.csv`、`data/import_holdings_summary.csv` | transactions / holdings | 先全删；个人数据，文件在 gitignore 中 |

## 推荐执行顺序（新增或季度更新时）

```
1. import_fund_info      基础档案
2. import_fund_nav       最新净值
3. init_fund_holdings    远程拉取生成 init CSV（不落库）
4. 人工核对 fund_holdings_init.csv，失败项看同目录失败清单手动补
5. import_fund_holdings  核对后入表
6. import_mapping        联接基金映射（有变动才跑）
7. import_data           个人持仓与交易流水（有变动才跑）
```

## CSV 格式约定

### fund_holdings_init.csv

字段：`fund_code,fund_name,report_date,stock_code,stock_name,weight,status`

- `report_date`：`YYYY-MM-DD`；解析失败会静默回退为当天，**所以日期格式必须正确**
- `weight`：小数形式，如 `0.3` 表示 30%（与数据库 Numeric(8,4) 对应）
- `status`：只有精确等于 `ok` 才入库，其他跳过
- 导入时 quarter 由报告期推导：`f"{year}-Q{(month-1)//3+1}"`，因此同一报告期的多条记录 quarter 必须一致

### fund_mapping.csv

字段：`fund_code,mapped_fund_code,note`；fund_code 在表中有 unique 约束，重复会报错，先查再写。

### fund_codes.txt

每行一个基金代码，不带引号、不带基金名称。

## 季度标签两条路径（容易踩的坑）

- **在线缓存路径**（`fund_service.get_fund_hold` → akshare）：用 `get_current_quarter()` 的"预期最新披露季度"做 key，但接口实际可能只返回上一季度，存在落桶错配
- **CSV 导入路径**（`import_fund_holdings.py`）：按 `report_date` 真实自然季度算 quarter
- 同一只基金经两条路径写入时可能出现两个 quarter 桶；排查"估值返回 None"先查这张表该 fund_code 实际落了哪个 quarter

## 数据纪律

- 跑全删类脚本前先确认数据库连接的是本地库（`DATABASE_URL`），别连错环境
- 个人数据文件 `import_*.csv` 禁止提交 Git；可提交的只有 fund_mapping.csv、fund_holdings_init.csv、fund_codes.txt
- 脚本输出的"导入 N 条/跳过 N 条"是排障第一手信息，改脚本时不许删掉这些打印
