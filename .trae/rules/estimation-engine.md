---
alwaysApply: false
description: 修改基金实时估值、股票行情抓取、持仓权重加权计算相关代码，或排查 estimated-return 接口、盘中估值不准的问题时使用
---

# 估值引擎规则（estimation engine）

## 计算公式（现状）

```
估算涨幅 = Σ(个股实时涨跌幅 × weight) / Σ(已成功取到行情个股的 weight)
```

- 分母只累加**成功取到行情**的权重，即对已披露部分做归一化；隐含假设：未取到/未披露部分与已披露部分同涨同跌
- 涨跌幅在 `_get_stock_realtime` 中按百分数返回（如 1.23 表示 +1.23%），加权前 `/100` 转小数
- 行情缺失的个股直接跳过，不参与分子也不参与分母

## 行情源细节（_get_stock_realtime）

- 新浪接口：`https://hq.sinajs.cn/list=sh{code}` 或 `sz{code}`（6 开头判 sh，其余判 sz）
- 通过 `subprocess` 调 `curl` 请求，**必须带 header `Referer: https://finance.sina.com.cn`**，否则被拒
- 响应是 GBK 编码，解析 `var hq_str_xxx="..."` 逗号分隔串，parts[2] 昨收、parts[3] 现价
- 超时 10 秒，失败返回 `{"price": None, "change_pct": None}`，只 warning 不抛异常

## 代码位置地图

| 函数 | 职责 |
|---|---|
| `fund_service._get_stock_realtime` | 单只股票行情抓取 |
| `fund_service.calc_fund_estimated_return` | 公共估值函数：查当前季度持仓 → ThreadPoolExecutor(10) 并行抓行情 → 加权 |
| `fund_service.get_fund_estimated_return` | API 响应组装：先串行抓一遍行情组装明细，再调 calc 函数（**重复请求，重构目标**） |
| `holding_service._get_fund_estimate_data` | 持仓列表 `with_estimate=true` 用的第三份实现 |

## 四个结构性局限（改引擎时必须正视，不许假装不存在）

1. **覆盖率有限**：akshare 季报只披露前十大重仓股，主动基金权重覆盖率通常 50%–70%，归一化假设在行情分化时误差大
2. **仅支持 A 股**：只生成 sh/sz 前缀，北交所（8/4 开头）、港股、美股、债券、货币、FOF 无法估值，返回 None 是预期行为而非 bug
3. **季报滞后**：披露滞后 15+ 工作日，当前没有"本季度缓存缺失则回退上一季度"机制；`get_current_quarter()` 给的是预期季度，API 实际可能返回上季数据，存在 quarter key 错配
4. **无缓存 + 子进程开销**：每只股票 fork 一个 curl 进程，盘中频繁调用慢且浪费；候选替代源是东财 push2 批量接口（secid 格式 `1.603019`，1=沪 0=深），切换时新浪保留为降级备用

## 改动检查清单

- [ ] 估值公式改动后，三份重复实现同步修改（或先完成合并再改）
- [ ] 行情源切换保留降级：新源失败时回退新浪，不能让单源故障导致全部返回 None
- [ ] 新增市场支持时同时更新前缀判断和"仅支持 A 股"的相关注释/文档
- [ ] 响应中考虑输出权重覆盖率（coverage），低于 50% 应标注低置信度
- [ ] 不允许在请求线程里做无并发的串行 N 次 HTTP 调用

## 验证方式

1. `uvicorn main:app --reload` 启动
2. 实测 `GET /api/v1/fund/{code}/estimated-return`，检查 estimated_return 与 holdings 明细
3. 实测 `GET /api/v1/holding/summary?with_estimate=true`
4. 交易日盘中验证；非交易时段新浪返回的涨跌幅为 0 或上一交易日数据，属正常
