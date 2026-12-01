# SpringBoot-Kapcb

一个 Spring Boot 学习仓库，由 58 个相互独立的 Maven 演示模块组成，每个模块演示一个 Spring Boot 主题或中间件整合。其中「秒杀（Seckill）」模块承载了唯一完整的业务领域，术语如下。

## Language

**秒杀 (Seckill)**:
限时限量、低价抢购的促销活动，是该仓库 `Seckill` 模块的核心领域概念。
_Avoid_: 抢购、闪购、flash sale

**库存 (Stock)**:
秒杀活动中某商品的可售数量，是并发扣减的焦点。
_Avoid_: 数量、余量、number

**超卖 (Oversell)**:
实际售出数量超过库存上限的现象，是该仓库秒杀演示刻意展示、并对比各种锁方案加以解决的主题。
_Avoid_: 超售

**秒杀成功记录 (SuccessKilled)**:
用户成功秒杀后生成的记录，相当于该领域中的「订单」，记录 `seckill_id`、`user_id` 与状态。
_Avoid_: 订单、order、成交记录

**模块 (Module)**:
本仓库中一个独立可构建、可单独运行的 Maven 工程（共 58 个）。
_Avoid_: 子项目、submodule、工程
