# 数据模型与接口细节

## 表结构概念

transactions(id, kind, amount_cents, person, method, category, date, note, created_at, updated_at)
settings(id=1, person1_name, person2_name, last_person, last_method)

## 枚举

- kind: expense | income
- person: p1 | p2（显示名来自 settings）
- method: wechat | alipay | cash | card | other

## 聚合规则

- 月度支出/收入/结余按 date 的年月过滤求和，结余 = 收入 - 支出。
- 两人占比只统计支出；支付方式汇总与分类占比同理。
- 金额展示时由分转元，保留两位小数。
