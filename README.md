# Blackbox Exporter for TOS

Blackbox Exporter measures endpoint availability and returns probe metrics to monitoring clients such as Prometheus. Install the package for your NAS architecture on TOS 7 with Docker Engine.

From the NAS, check that the exporter is running, then ask its HTTP module to probe the exporter's own health endpoint inside the container. The second command returns `probe_success 1` and `probe_http_status_code 200`.

```sh
curl -fsS http://127.0.0.1:19233/-/healthy
curl -fsS --get http://127.0.0.1:19233/probe \
  --data-urlencode 'module=http_2xx' \
  --data-urlencode 'target=http://127.0.0.1:9115/-/healthy'
```

The service binds to NAS loopback. For access from another machine, use an authenticated proxy with access limited to trusted monitoring clients. A probe request names the destination that the exporter will contact. Configure targets that you operate or are authorized to monitor.

The package starts with the upstream configuration and no Docker data volume. It uses an unprivileged account with all container capabilities dropped. Some modules, such as ICMP, can require additional kernel permissions.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。从 NAS 本机运行上方命令，可验证健康接口和一次本地 HTTP 探测。第二条命令会让容器探测自己的健康接口，并返回成功状态和 HTTP 200 对应的指标。

服务绑定 NAS 本机回环端口 19233。其他设备应通过带身份验证的代理接入，仅授权受信任的监控客户端。探针请求中的目标由容器访问，请填写你管理或获准监测的服务。安装包使用上游配置，无需 Docker 数据卷。

[Upstream setup / 上游部署文档](https://github.com/prometheus/blackbox_exporter/tree/v0.29.1) · [Module configuration / 模块配置](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/CONFIGURATION.md) · [Upstream license / 上游许可证](https://github.com/prometheus/blackbox_exporter/blob/v0.29.1/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
