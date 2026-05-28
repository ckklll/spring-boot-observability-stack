# Patch: mall-portal 接入 Micrometer + Prometheus

## 改动 1: `mall-portal/pom.xml`

在 `<dependencies>` 段末尾、`</dependencies>` 之前加入：

```xml
<!-- Micrometer Prometheus registry：把 Micrometer 指标暴露为 Prometheus 格式 -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

不需要写 `<version>`：Spring Boot BOM 已经管理版本。

## 改动 2: `mall-portal/src/main/resources/application.yml`

在文件末尾追加：

```yaml
# ===== 可观测性配置 =====
management:
  endpoints:
    web:
      exposure:
        # 默认只暴露 health/info；这里追加 prometheus 端点用于 Prom 抓取
        include: health,info,prometheus,metrics
  endpoint:
    health:
      show-details: when_authorized
    prometheus:
      access: read_only
  metrics:
    tags:
      # 给所有指标自动附加 application/env 标签，便于在 Grafana 区分服务和环境
      application: ${spring.application.name}
      env: dev
    distribution:
      # 让 HTTP 请求指标输出百分位（P50/P95/P99）—— Spring Boot 默认只给均值
      percentiles-histogram:
        http.server.requests: true
      percentiles:
        http.server.requests: 0.5, 0.95, 0.99
      # SLO bucket，可选；这里用 100ms/500ms/1s 三档作为示例阈值
      slo:
        http.server.requests: 100ms, 500ms, 1s
```

## 为什么这样配

| 配置 | 作用 |
|------|------|
| `expose include` 加 prometheus | 默认不暴露，必须显式开（生产环境别加 `*`） |
| `metrics.tags.application` | 给所有指标打 service 标签，多服务接入后用它区分 |
| `percentiles-histogram` | 启用直方图，Grafana 端才能算 P99（光有 percentiles 字段只是单实例视角） |
| `slo` buckets | 给定 SLO 阈值后 Prometheus 能算出"低于 N ms 的请求比例" |

## 验证

启动 mall-portal 后访问：

- `http://localhost:8085/actuator` —— 应列出 prometheus 端点
- `http://localhost:8085/actuator/prometheus` —— 应返回大段文本指标（jvm_*、http_server_requests_*、process_*）
