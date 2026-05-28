# Demo: macrozheng/mall

本目录说明如何把 [macrozheng/mall](https://github.com/macrozheng/mall) 作为 demo workload 接入本栈。

mall 不是本仓库的一部分（不 fork、不内嵌），仅作为"被观测对象"的样本。任何 Spring Boot 3.x 应用都可以替换它。

## 接入步骤（v0.1 — 仅 Metrics）

1. 克隆或下载上游 mall：`https://github.com/macrozheng/mall`
2. 按 `patches/01-portal-micrometer.md` 修改 `mall-portal/pom.xml` 和 `mall-portal/src/main/resources/application.yml`
3. 启动 mall-portal（默认监听 8085）
4. 启动本栈（见根 README）
5. 访问 http://localhost:8085/actuator/prometheus 应能看到指标
6. Prometheus targets 页面 http://localhost:9090/targets 应能看到 `mall-portal` UP

## 为什么选 mall-portal 作为起点

- 读密集型 C 端接口，最贴近"生产服务"画像
- 依赖最杂：MySQL / Redis / RabbitMQ / MongoDB / Elasticsearch
- 适合练习"外部依赖延迟可视化"
