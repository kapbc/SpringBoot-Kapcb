# 统一 Spring Boot 版本到 2.7.x 并建立根聚合 pom

本仓库原为 58 个相互独立的 Maven 模块，Spring Boot 版本碎片化（以 2.3.1.RELEASE 为主，该版本 OSS 支持已终止），且无根聚合 pom、4 个模块引用了缺失的 `kapcb-dependencies` parent。决定：新增根聚合 `pom.xml` 并补建 `kapcb-dependencies` BOM，将 54 个普通 Spring Boot 模块统一升级到 2.7.18，另 4 个 Spring Cloud Alibaba 模块（Seata×3 + Security-Auth2）保留在 Spring Boot 2.3.11 + Spring Cloud Hoxton 旧栈。

## 考虑过的选项

- **统一到 2.3.11.RELEASE**：几乎零风险，但 2.3.x 的 OSS 支持已于 2022-05 终止，不解决 EOL 风险。
- **统一到 3.x + Java 17**：当时唯一受维护的主线，但需 `javax → jakarta` 大迁移并升级 JDK，改动面大，对教学仓库无收益。
- **统一到 2.7.18**：2.x 最后一版、Java 8 兼容、迁移成本最低，故采用。

## 后果

- 4 个 Spring Cloud Alibaba 模块（Seata×3 + Security-Auth2）最初因 `spring-cloud-starter-netflix-hystrix` 自 Spring Cloud 2021.0.x 起被移除而暂留在旧栈；后经排查确认 Hystrix 仅声明于 pom、代码中零使用，故直接删除该依赖并随主体统一升级到 Spring Boot 2.7.18 + Spring Cloud 2021.0.9 + Spring Cloud Alibaba 2021.0.6.0（Seata 1.6.1、MyBatis-Plus 3.5.3.2），摘除「待专项升级」标签。
- 同步清理了伴随升级暴露的旧依赖与僵尸依赖：`code-generator` 的 `velocity 1.7 → velocity-engine-core 2.3`、`commons-lang 2.6 → commons-lang3`、`commons-configuration 1.10 → commons-configuration2 2.11.0`、`fastjson 1.2.83 → fastjson2 2.0.53`、`commons-io → 2.15.0`；Seata 模块中源码零使用且配置有误的 `shardingsphere 4.1.1`（3 个依赖）一并移除。
- 54 个模块升级到 2.7.18 后，使用 springfox/Swagger2 的模块需注意 Spring Boot 2.6+ 的路径匹配策略变更（可设 `spring.mvc.pathmatch.matching-strategy=ant_path_matcher` 兼容）。
- 构建验证曾暴露出 7 个历史遗留模块（半成品重构 / 缺失依赖 / 错误 import / JDK 内部类 / 损坏资源文件）无法编译，已在后续提交中全部修复并重新纳入根聚合默认构建（详见 README「历史遗留问题修复记录」）：`code-generator`、`data-canal`、`data-mybatis`、`message-email`、`restful`、`springmvc`、`transaction-seata-order`。
- 另修复了 2 个可修复的历史遗留模块：`springsecurity`（残留 git 冲突标记）、`business-seckill`（`com.itstyle`→`com.kapcb.ccc` 包名未改全 + 缺失 swagger import + 2.7 API 迁移）。
