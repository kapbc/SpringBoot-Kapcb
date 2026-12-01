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

#### 分布式 / 微服务（旧技术栈，待专项升级）

> 以下模块保留在 Spring Boot 2.3.x + Spring Cloud Hoxton 旧栈（`kapcb-dependencies` BOM 管理），因 Hystrix 已从 Spring Cloud 2021 起移除等原因未随主体升级，详见 `docs/adr/0001-unify-spring-boot-to-2.7.md`。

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
# 在仓库根目录一次性构建全部可编译模块（依赖 Maven 3.x + JDK 8）
mvn -DskipTests install
```

### # 5、已知遗留问题（暂从默认构建中排除）

以下 7 个模块存在历史遗留问题（多为 2021 年冻结时未完成的「包名重构」或缺失依赖），暂无法编译，已从根聚合 `pom.xml` 的默认构建中排除。修复后把对应 `<module>` 加回即可：

| 模块 | 原因 |
| ---- | ---- |
| `springboot-kapcb-code-generator` | renren-generator 半成品重构：残留 `io.renren` 包名、缺失 mybatis/pagehelper/fastjson/velocity 等依赖、`ColumnEntity` 类重复 |
| `springboot-kapcb-data-canal` | 缺失 Canal 客户端依赖、错误 import `com.oracle.jrockit.jfr` |
| `springboot-kapcb-data-mybatis` | Lombok 与显式构造器冲突（`UserVO` 重复构造器） |
| `springboot-kapcb-message-email` | `asString(Object)` API 变更 |
| `springboot-kapcb-restful` | import 已移除的 JDK 内部类 `com.sun.org.apache.regexp.internal` |
| `springboot-kapcb-springmvc` | 资源文件损坏（maven-resources-plugin 解析失败） |
| `springboot-kapcb-transaction-seata-order` | Lombok 与显式构造器冲突（`OrderMainPO` 重复构造器） |

### # 6、后期计划
雨打梨花深闭门,孤负青春,虚负青春!
