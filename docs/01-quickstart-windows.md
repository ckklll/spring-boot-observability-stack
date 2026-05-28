# Windows 二进制快速启动（无需 Docker）

适用场景：本机没装 Docker Desktop，但想立刻把 Prometheus + Grafana 跑起来抓 mall-portal。

最终目标：浏览器打开 Grafana，看到 mall-portal 的 JVM 与 HTTP 请求指标。

---

## 0. 前置条件

- mall-portal 已经能正常启动（即 MySQL/Redis/RabbitMQ/MongoDB 中间件都 OK）
- mall-portal 已经按 `demo/mall/patches/01-portal-micrometer.md` 改过 pom 和 application.yml，重新 mvn 编译过
- 启动 mall-portal 后，浏览器访问 `http://localhost:8085/actuator/prometheus`，能看到大段以 `# HELP` 开头的文本

如果第三步 404 或返回空，先解决这个再继续。

---

## 1. 下载 Prometheus

1. 打开 https://prometheus.io/download/
2. 选 **prometheus-x.xx.x.windows-amd64.zip**（不是 linux-amd64）
3. 解压到 `D:\tools\prometheus\`（路径可自选，下面命令以此为例）

## 2. 用本仓库的配置启动 Prometheus

```powershell
# 在仓库根目录执行
cd D:\JavaProject\spring-boot-observability-stack
D:\tools\prometheus\prometheus.exe `
  --config.file=stack\prometheus\prometheus.yml `
  --storage.tsdb.path=D:\tools\prometheus\data
```

启动日志出现 `Server is ready to receive web requests` 即 OK。

**验证抓取成功**：
- 浏览器打开 http://localhost:9090/targets
- 应看到两个 target：`prometheus` 和 `mall-portal`，State 列都是 `UP`
- 若 `mall-portal` 是 `DOWN`：99% 是 mall-portal 没启动、或者 application.yml 改动未生效（要重启）

**快速尝试一条查询**：
- 浏览器打开 http://localhost:9090/graph
- 查询框输入 `jvm_memory_used_bytes{application="mall-portal"}`，点 Execute → Graph，应有曲线

---

## 3. 下载 Grafana

1. 打开 https://grafana.com/grafana/download?platform=windows
2. 下载 **Standalone Windows Binaries** 的 zip
3. 解压到 `D:\tools\grafana\`

## 4. 启动 Grafana

```powershell
D:\tools\grafana\bin\grafana-server.exe `
  --homepath D:\tools\grafana
```

启动后访问 http://localhost:3000，默认账号密码均为 `admin`，首次登录会让你改密码。

## 5. 添加 Prometheus 数据源

1. 左侧菜单 → Connections → Data sources → Add data source
2. 选 Prometheus
3. URL 填 `http://localhost:9090`
4. 最底下点 **Save & test**，应提示 "Successfully queried the Prometheus API"

> docker-compose 部署时，仓库里 `stack/grafana/provisioning/` 会自动注入这个数据源；二进制方式要手动加一次。

## 6. 导入 JVM 看板

1. 左侧菜单 → Dashboards → New → Import
2. **Import via grafana.com** 输入框填 `4701`（这是社区维护的 "JVM (Micrometer)" 看板，匹配 Spring Boot Actuator 输出的指标名）
3. 点 Load，下一步选刚加的 Prometheus 数据源，Import
4. 看板顶部 `application` 下拉里应有 `mall-portal`，选中后图表开始出数

如果看板有些图为空：那是因为 mall-portal 还没收到请求（HTTP 指标要有流量才有数）。访问几个 mall-portal 的接口，比如 `http://localhost:8085/home/content`，再回看就有了。

---

## 你已经完成了什么

- 一个真正在跑的指标管道：mall-portal → Actuator → Prometheus → Grafana
- 一个 SRE 在生产环境每天看的看板雏形（JVM 内存/GC、HTTP QPS/延迟、线程池）
- 一个可以横向扩展的仓库结构 —— 后续 mall-search、mall-admin 接入只是复制几行 prometheus.yml scrape config

## 下一步

- v0.1 完整收尾：自定义一个"mall-portal HTTP SLI"看板（P99 延迟 + 错误率 + QPS 三联），保存为 JSON 放到 `stack/grafana/dashboards/`
- v0.2：接入结构化日志 + Loki，把 traceId 串到日志里
- 装 Docker Desktop，然后切换到 `docker compose up -d` 部署方式，体会"一键拉起整套栈"的好处
