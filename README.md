## # 1、SpringBoot-Kapcb

### # 2、前言

- 记录自己关于`Spring Boot`的学习笔记还有`Demo`，笔记均在`Demo`注释部分，后续会整理成`MarkDown`格式的文件发布在博客上。
- 如果觉得对您有帮助，您的`Start`就是对我最大的认同。
- 欢迎互相学习交流，如果项目中有问题的部分可以用邮箱联系我`eircccallroot@163.com`。

### # 3、其他项目

> 目前在维护的其它学习项目
<table>
    <tr>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/Java-Kapcb" target="_blank"><strong>Java-Kapcb</strong></a></td>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/Java-Kapcb" target="_blank"><b>Java基础的学习</b></a></td>
    </tr>
    <tr>
    	<td><a style="text-decoration: none;" href="https://github.com/kapbc/Spring-Kapcb" target="_blank"><strong>Spring-Kapcb</strong></a></td>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/Spring-Kapcb" target="_blank"><b>Spring、Spring MVC以及MyBatis的经典学习项目以及SSM整合学习项目</b></a></td>
    </tr>
    <tr>
    	<td><a style="text-decoration: none;" href="https://github.com/kapbc/SpringBoot-Kapcb" target="_blank"><strong>SpringBoot-Kapcb</strong></a></td>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/SpringBoot-Kapcb" target="_blank"><b>SpringBoot的基本原理以及与各种中间件的整合</b></a></td>
    </tr>
    <tr>
    	<td><a style="text-decoration: none;" href="https://github.com/kapbc/SpringCloud-Kapcb" target="_blank"><strong>SpringCloud-Kapcb</strong></a></td>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/SpringCloud-Kapcb" target="_blank"><b>Spring Cloud Netflix与Spring Cloud Alibaba的生态组件学习</b></a></td>
    </tr>
    <tr>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/H5-CSS3-Kapcb" target="_blank"><strong>H5-CSS3-Kapcb</strong></a></td>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/H5-CSS3-Kapcb" target="_blank"><b>Web前端H5与CSS3的基础入门学习</b></a></td>
    </tr>
    <tr>
    	<td><a style="text-decoration: none;" href="https://github.com/kapbc/JavaScript-Kapcb" target="_blank"><strong>JavaScript-Kapcb</strong></a></td>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/JavaScript-Kapcb" target="_blank"><b>Web前端JavaScript学习</b></a></td>
    </tr>
     <tr>
    	<td><a style="text-decoration: none;" href="https://github.com/kapbc/ES6-Kapcb" target="_blank"><strong>ES6-Kapcb</strong></a></td>
        <td><a style="text-decoration: none;" href="https://github.com/kapbc/ES6-Kapcb" target="_nlank"><strong>Web前端ES6学习</strong></a></td>
    </tr>
</table>



### # 4、项目简介

本仓库共 **58 个独立 Maven 模块**（另有 1 个依赖管理 BOM `kapcb-dependencies`），由根聚合 `pom.xml` 统一管理。主体模块已统一到 **Spring Boot 2.7.18 / Java 8**。

#### 基础与配置

| 内容 | demo 名称 |
| ---- | --------- |
| 配置文件 | `springboot-kapcb-config-yml`、`springboot-kapcb-config-path` |
| 自动配置 | `springboot-kapcb-config-autoconfig`、`springboot-kapcb-config-autoconfigurationimportselector` |
| 自定义场景启动器 | `springboot-kapcb-customize-starter` |
| 日志 | `springboot-kapcb-log` |

#### 数据访问

| 内容 | demo 名称 |
| ---- | --------- |
| JDBC | `springboot-kapcb-jdbc` |
| Druid | `springboot-kapcb-druid` |
| MyBatis 配置版 | `springboot-kapcb-mybatis`、`springboot-kapcb-data-mybatis` |
| MyBatis 注解版 | `springboot-kapcb-mybatis-annotation`、`springboot-kapcb-data-mybatis-annotation` |
| MyBatis 动态 SQL | `springboot-kapcb-data-mybatis-dynamic` |
| MyBatis-Plus | `springboot-kapcb-data-mybatisplus` |
| 多数据源 | `springboot-kapcb-data-multipledatasources` |
| Canal | `springboot-kapcb-data-canal` |

#### 缓存与消息中间件

| 内容 | demo 名称 |
| ---- | --------- |
| 缓存 | `springboot-kapcb-cache` |
| Redis | `springboot-kapcb-redis`、`springboot-kapcb-cache-redis`、`springboot-kapcb-middleware-redis` |
| RabbitMQ | `springboot-kapcb-amqp-rabbit-producer`、`springboot-kapcb-amqp-rabbit-comsumer` |
| Elasticsearch | `springboot-kapcb-elasticsearch`、`springboot-kapcb-search-elasticsearch` |

#### Web 与通信

| 内容 | demo 名称 |
| ---- | --------- |
| SpringMVC | `springboot-kapcb-springmvc` |
| Restful API | `springboot-kapcb-restful` |
| 参数校验 | `springboot-kapcb-params-validation` |
| WebFlux | `springboot-kapcb-model-webflux` |
| 网关 | `springboot-kapcb-network-gateway` |
| WebSocket | `springboot-kapcb-websocket`、`springboot-kapcb-im-websocket`、`springboot-kapcb-im-websocket-stomp`、`springboot-kapcb-im-netty-websocket` |
| WebJar | `springboot-kapcb-web-webjar` |
| Swagger2 | `springboot-kapcb-api-swagger2` |
| Knife4j | `springboot-kapcb-api-knife4j` |

#### 任务调度与异步

| 内容 | demo 名称 |
| ---- | --------- |
| 异步任务 | `springboot-kapcb-async-task`、`springboot-kapcb-async-asyncselecct`、`springboot-kapcb-async-batchasyncsynchronization` |
| 定时任务 | `springboot-kapcb-scheduled-task` |
| Quartz | `springboot-kapcb-quartz` |
| xxl-job | `springboot-kapcb-job-xxljob` |
| 邮件任务 | `springboot-kapcb-mail-task`、`springboot-kapcb-message-email` |

#### 安全

| 内容 | demo 名称 |
| ---- | --------- |
| Spring Security | `springboot-kapcb-security`、`springboot-kapcb-springsecurity` |

#### 分布式 / 微服务

> 以下模块由 `kapcb-dependencies` BOM 统一管理，已随主体升级到 Spring Boot 2.7.18 + Spring Cloud 2021.0.9 + Spring Cloud Alibaba 2021.0.6.0（Seata 1.6.1、MyBatis-Plus 3.5.3.2），详见 `docs/adr/0001-unify-spring-boot-to-2.7.md`。

| 内容 | demo 名称 |
| ---- | --------- |
| Seata 分布式事务 | `springboot-kapcb-transaction-seata-agg`、`springboot-kapcb-transaction-seata-account`、`springboot-kapcb-transaction-seata-order` |
| Shiro | `springboot-kapcb-security-shiro` |
| Spring Cloud Alibaba（OAuth2 演示） | `springboot-kapcb-security-auth2` |

#### 业务 Demo 与其他

| 内容 | demo 名称 |
| ---- | --------- |
| 秒杀（多方案对比） | `springboot-kapcb-business-seckill` |
| 代码生成器 | `springboot-kapcb-code-generator`、`springboot-kapcb-generator-template` |
| Excel | `springboot-kapcb-excel-easyexcel` |
| Dubbo | `springboot-kapcb-dubbo-interface`、`springboot-kapcb-dubbo-provider`、`springboot-kapcb-dubbo-consumer` |

#### 构建

```bash
# 在仓库根目录一次性构建全部 58 个模块（依赖 Maven 3.x + JDK 8）
mvn -DskipTests install
```

### # 5、历史遗留问题修复记录

以下 7 个模块曾因 2021 年冻结时的历史遗留问题（半成品重构 / 缺失依赖 / 错误 import / Lombok 构造器冲突 / JDK 内部类 / 资源文件编码）无法编译，现已全部修复并重新纳入根聚合默认构建：

| 模块 | 原问题 | 修复方式 |
| ---- | ---- | ---- |
| `springboot-kapcb-code-generator` | renren-generator 半成品重构（`io.renren` 包名残留、`ColumnEntity` 类重复、缺依赖） | 删重复 `entity.java`、包名改为 `com.kapcb.ccc`、补 mybatis/pagehelper/fastjson/velocity 等依赖 |
| `springboot-kapcb-data-canal` | 错误 import `com.oracle.jrockit.jfr`、缺 `@EnableCanalClient` 依赖、`UNITY_SCHEMA/TABLE` 常量未定义 | 改 import、删冗余注解（手动配置已就绪）、补常量 |
| `springboot-kapcb-data-mybatis` | Lombok `@NoArgsConstructor` 与 `@AllArgsConstructor` 冲突（空类） | 删 `@AllArgsConstructor` |
| `springboot-kapcb-message-email` | `asString(Object)` 单参方法缺失 | 补单参重载 |
| `springboot-kapcb-restful` | import 已移除的 JDK 内部类 `com.sun.org.apache.regexp.internal` | 删 import |
| `springboot-kapcb-springmvc` | 资源文件 GBK 编码导致 maven-resources-plugin 解析失败 | 转 UTF-8 |
| `springboot-kapcb-transaction-seata-order` | Lombok 构造器冲突 + 带点目录 `com.kapcb.ccc` | 删 `@NoArgsConstructor`、`git mv` 修正为 `com/kapcb/ccc` |

### # 6、后期计划
雨打梨花深闭门,孤负青春,虚负青春!
