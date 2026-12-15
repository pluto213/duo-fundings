---
alwaysApply: true
---

# 项目概览（duo-fundings）

个人基金管理后台：管理支付宝购入的基金，核心目标是**计算收益损失**与**盘中实时估算基金涨幅**（基金官方净值 EOD 才更新，本服务用重仓股实时行情加权推算）。

## 技术栈

FastAPI + SQLAlchemy 2.0（DeclarativeBase）+ PostgreSQL（开发库）+ akshare/pandas + Pydantic v2，Python 3.11+。

## 启动与访问

- 启动：`uvicorn main:app --reload`（建表在 lifespan 中自动执行 `init_db()`）
- API 文档：`http://127.0.0.1:8000/docs`
- 健康检查：`GET /`
- 路由前缀：`/api/v1/fund/*`、`/api/v1/holding/*`（在 main.py 注册）

## 分层架构（严格遵守，不可跨层）

```
app/api/       路由层：只做参数校验、依赖注入 get_db()、调用 service，禁止写业务逻辑
app/services/  业务层：编排 akshare 调用、缓存读写、估值计算，可自建 SessionLocal()
app/models/    db_models.py 是 ORM 表；fund.py / holding.py 是 Pydantic 契约（请求/响应模型）
scripts/       离线数据导入脚本，独立运行，不被 API 进程调用
```

## 数据库 6 张表（app/models/db_models.py）

| 表 | 主键/重要字段 | 说明 |
|---|---|---|
| `holdings` | id（uuid4 前 8 位）、fund_code、buy_nav、shares、cost | 当前持仓状态，fund_code **只有 index 没有 unique 约束** |
| `transactions` | holding_id FK、type(buy/sell/dividend/init)、nav、shares（卖出为负）、trade_date | 每笔交易流水 |
| `fund_info` | fund_code PK | 基金档案缓存 |
| `fund_nav_cache` | fund_code PK、nav、nav_date | 最新净值缓存，每天更新 |
| `fund_stock_holdings` | fund_code + quarter(如 `2026-Q2`) + stock_code，weight 为小数（0.3 = 30%） | 按季度存储前十大重仓股 |
| `fund_mapping` | fund_code unique → mapped_fund_code | 联接基金 → 实际持仓 ETF 的代码映射 |

## 核心数据流

```
akshare（季报/净值）→ scripts/ 离线导入 → PostgreSQL
                                          ↓
新浪行情（盘中）→ fund_service 估值引擎 ← fund_stock_holdings 权重
                                          ↓
                                   /fund/{code}/estimated-return
```

## 关键工具函数（app/utils.py）

- `get_current_quarter()`：按当前日期推算**预期最新披露季度**（1–3 月返回上年 Q4，以此类推），在线缓存路径用它做 quarter key
- `get_quarter_from_date(d)`：按报告期日期自然季度换算，CSV 导入路径用它——两条路径的季度口径不同，改动时注意区分
