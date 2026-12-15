---
alwaysApply: true
---

# 编码规范与已知坑（duo-fundings）

## 数据库与 Session

1. **禁止跨线程共享同一个 SQLAlchemy Session**。Session 非线程安全：`holding_service.list_holdings` 曾把请求注入的 `db` 传进 ThreadPoolExecutor。线程内需要访问库时，每个线程自建 `SessionLocal()`，用完在 finally 中 `close()`。参考 `fund_service.calc_fund_estimated_return` 的正确写法。
2. API 路由统一通过 `get_db()` 依赖注入拿 Session；service 中脱离请求上下文（线程池、脚本）才允许自建 Session。
3. 导入脚本的"先全删再导入"模式会清空整表，改脚本时保留确认输出，禁止去掉清空后的统计打印。

## 已知 Bug 与禁忌（改这些文件前必读）

| 位置 | 问题 | 要求 |
|---|---|---|
| `fund_service.py` 顶部 import | 只导了 `date, datetime`，但 `get_fund_return`、`get_fund_nav` 使用了 `timedelta`，调用必抛 NameError | 编辑该文件时先确认导入补齐，或修复时一并处理 |
| `holding_service.update_holding` | 加/减仓流水用旧 `buy_nav` 当成交净值、`trade_date` 写死今天、卖出后 cost 被覆盖 | 重构为交易流水重算（移动加权平均）前，禁止在旧逻辑上叠加新字段 |
| `fund_service.get_fund_holdings` | 默认参数 `year="2026"` 硬编码 | 新代码禁止再出现硬编码年份，统一用 `date.today().year` 或 utils 季度函数 |
| `app/config.py` | 数据库密码明文写在默认值里且已进 Git | 新增配置项必须走环境变量；密钥不进代码，本地用 `.env`（已被 gitignore 时再确认） |
| `holdings` 表 | `fund_code` 无 unique 约束 | 加约束前先查存量重复数据，迁移需配数据清理 |
| `import_data.py` | 只处理 buy/sell，dividend 类型流水会被忽略 | 分红处理补齐前，收益计算不得声称包含分红收益 |

## 分层与依赖

- 路由层不许出现 SQL/ORM 查询，一律调 service；service 不 import fastapi 的 Request/Response 对象。
- 估值逻辑当前有**三份重复实现**：`fund_service.calc_fund_estimated_return`、`fund_service.get_fund_estimated_return`、`holding_service._get_fund_estimate_data`。合并完成前，修改估值公式必须三处同步，并在 PR/提交说明中列出。
- 新增第三方依赖必须写进 `requirements.txt`（`fund_cluster.py` 用到的 scipy / scikit-learn / matplotlib 目前缺失，跑聚类前先补）。
- 代码中调用 akshare 的函数注意限流，脚本里保留 `time.sleep` 节奏，不要删掉。

## 数据文件纪律

- `data/import_*.csv` 含个人持仓/交易数据，已被 `.gitignore` 忽略：**禁止 `git add -f` 强制提交，禁止把真实金额贴进对话外的文档**。
- 可提交的只有模板/映射类：`fund_mapping.csv`、`fund_holdings_init.csv`、`fund_codes.txt`。
- CSV 中 `weight` 一律存小数（0.3 表示 30%），禁止写百分数 30。

## 验证要求

改完代码必须实际验证再声称完成：
- 服务能启动：`uvicorn main:app --reload` 无报错
- 受影响接口用 `http://127.0.0.1:8000/docs` 实测，估值相关至少验证一只 A 股基金
- 导入脚本改动后用小样本 CSV 试跑，确认清表/导入条数打印正常
