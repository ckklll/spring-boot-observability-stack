# spring-boot-observability-stack

一个可复用的 Spring Boot 应用可观测性工程模板。提供 Metrics / Logs / Traces / Alerting 的开箱即用配置，使用 [macrozheng/mall](https://github.com/macrozheng/mall) 作为可替换的 demo workload。

## 设计目标

- **Stack 与 demo 解耦**：`stack/` 下的配置独立可用，`demo/mall/` 仅作为样本应用，可以替换为任意 Spring Boot 项目。
- **从简到全**：按 Metrics → Logs → Traces → Alerting 的顺序逐步铺开，每一步都能独立运行、独立产出价值。
- **所有告警都有 runbook**：`docs/03-alert-runbook/` 下每条告警都附处置步骤，区别于"只装监控不管事故"的玩具方案。

## 当前进度

- [x] v0.1 — Metrics：Prometheus 抓取 Spring Boot Actuator + Grafana JVM/HTTP 看板
- [ ] v0.2 — 结构化日志 + Loki/ELK
- [ ] v0.3 — 分布式链路（OTel Java Agent 或 SkyWalking）
- [ ] v0.4 — 告警规则 + Alertmanager + runbook

## 仓库结构

```
.
├── stack/                  # 观测后端配置（核心资产，可独立复用）
│   ├── prometheus/         # 抓取配置、告警规则
│   └── grafana/            # 数据源 + 看板 provisioning
├── demo/mall/              # 把 mall 接入这套栈的 patch 与说明
├── docs/                   # 快速启动、设计取舍、告警 runbook
├── docker-compose.yml      # 标准部署方式（一键拉起整套后端）
└── scripts/                # 压测/造数据脚本
```

## 快速启动

- 有 Docker：见 [docs/02-quickstart-docker.md](docs/02-quickstart-docker.md)
- 仅 Windows，无 Docker：见 [docs/01-quickstart-windows.md](docs/01-quickstart-windows.md)

## License

Apache License 2.0
