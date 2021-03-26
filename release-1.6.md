# TKEStack Release v1.6.0

TKEStack 1.6.0 版本，相较于上一版本（v1.5.x），增加了K8S 1.19.7版本支持，后台新增了tke-mesh，thanos组件，提升了安全特性，加强了租户的隔离保护，TAPP工作负载页面也进行了优化，满足批量 tapp pod 工作负载的灰度更新。


## Installation 

参考 [QuickStart](https://github.com/tkestack/tke#quickstart) 指引快速安装部署TKEStack平台。

AMD64版本
```shell script
arch=amd64 version=v1.6.0 && wget https://tke-release-1251707795.cos.ap-guangzhou.myqcloud.com/tke-installer-linux-$arch-$version.run{,.sha256} && sha256sum --check --status tke-installer-linux-$arch-$version.run.sha256 && chmod +x tke-installer-linux-$arch-$version.run && ./tke-installer-linux-$arch-$version.run
```

ARM64版本
```shell script
arch=arm64 version=v1.6.0 && wget https://tke-release-1251707795.cos.ap-guangzhou.myqcloud.com/tke-installer-linux-$arch-$version.run{,.sha256} && sha256sum --check --status tke-installer-linux-$arch-$version.run.sha256 && chmod +x tke-installer-linux-$arch-$version.run && ./tke-installer-linux-$arch-$version.run
```


## Changelog since v1.5.0

完整的修改日志请查阅 [changelog](https://github.com/tkestack/tke/blob/master/CHANGELOG/CHANGELOG-1.6.md)

A complete changelog for the release notes please check at [changelog](https://github.com/tkestack/tke/blob/master/CHANGELOG/CHANGELOG-1.6.md)


## Major Feature and Enhancements

K8S 1.19.7 支持

- 新安装global集群版本默认为K8S v1.19.7，支持创建v1.19.7, v1.18.3, v1.17.13独立集群。
- 支持原有集群升级至v1.19.7 版本，升级操作参考：[K8S 版本升级说明](https://github.com/tkestack/tke/blob/master/docs/guide/zh-CN/best-practices/cluster-upgrade-guide.md)。
- 将不提供K8S v1.16版本独立集群安装，已安装的 v1.16 版本集群不受影响，并支持 v1.16 版本集群升级至更高版本。


组件更新

- 后台增加tke-mesh组件，支持服务网格能力，详情参考：[service mesh support design proposal](https://github.com/tkestack/tke/blob/master/docs/design-proposals/service-mesh-support.md)
- 后台增加thanos监控选择，支持监控对接thanos，详情参考：[thanos design proposal](https://github.com/tkestack/tke/blob/master/docs/design-proposals/installer-thanos-support.md)


安全特性

- 禁止 basic auth。
- 优化租户间安全隔离


其他

- 前端页面 TAPP 类型工作负载支持按比例批量灰度升级
- 优化告警配置和告警信息展示
- 增加release test测试用例，优化release ci流程


## Bugs Fixed 

自 v1.5.0 以来修复的主要问题

- 参见 [Bug Fixes](https://github.com/tkestack/tke/blob/master/CHANGELOG/CHANGELOG-1.6.md#bug-fixes)



## Versions

### 离线安装包地址

```shell script
https://tke-release-1251707795.cos.ap-guangzhou.myqcloud.com/tke-installer-linux-amd64-v1.6.0.run
```

arm64版本
```shell script
https://tke-release-1251707795.cos.ap-guangzhou.myqcloud.com/tke-installer-linux-arm64-v1.6.0.run
```

Kubernetes 版本

```shell script
kube-apiserver-amd64:v1.17.13
kube-apiserver-amd64:v1.18.3
kube-apiserver-amd64:v1.19.7
kube-apiserver-arm64:v1.17.13
kube-apiserver-arm64:v1.18.3
kube-apiserver-arm64:v1.19.7
kube-controller-manager-amd64:v1.17.13
kube-controller-manager-amd64:v1.18.3
kube-controller-manager-amd64:v1.19.7
kube-controller-manager-arm64:v1.17.13
kube-controller-manager-arm64:v1.18.3
kube-controller-manager-arm64:v1.19.7
kube-proxy-amd64:v1.17.13
kube-proxy-amd64:v1.18.3
kube-proxy-amd64:v1.19.7
kube-proxy-arm64:v1.17.13
kube-proxy-arm64:v1.18.3
kube-proxy-arm64:v1.19.7
kube-scheduler-amd64:v1.17.13
kube-scheduler-amd64:v1.18.3
kube-scheduler-amd64:v1.19.7
kube-scheduler-arm64:v1.17.13
kube-scheduler-arm64:v1.18.3
kube-scheduler-arm64:v1.19.7
```


tke镜像版本

```shell script
tke-application-api-amd64:v1.6.0
tke-application-api-arm64:v1.6.0
tke-application-controller-amd64:v1.6.0
tke-application-controller-arm64:v1.6.0
tke-audit-api-amd64:v1.6.0
tke-audit-api-arm64:v1.6.0
tke-audit-collector:v1.10.0
tke-auth-api-amd64:v1.6.0
tke-auth-api-arm64:v1.6.0
tke-auth-controller-amd64:v1.6.0
tke-auth-controller-arm64:v1.6.0
tke-business-api-amd64:v1.6.0
tke-business-api-arm64:v1.6.0
tke-business-controller-amd64:v1.6.0
tke-business-controller-arm64:v1.6.0
tke-event-watcher:v0.1
tke-gateway-amd64:v1.6.0
tke-gateway-arm64:v1.6.0
tke-logagent-api-amd64:v1.6.0
tke-logagent-api-arm64:v1.6.0
tke-logagent-controller-amd64:v1.6.0
tke-logagent-controller-arm64:v1.6.0
tke-mesh-api-amd64:v1.6.0
tke-mesh-api-arm64:v1.6.0
tke-mesh-controller-amd64:v1.6.0
tke-mesh-controller-arm64:v1.6.0
tke-monitor-api-amd64:v1.6.0
tke-monitor-api-arm64:v1.6.0
tke-monitor-controller-amd64:v1.6.0
tke-monitor-controller-arm64:v1.6.0
tke-notify-api-amd64:v1.6.0
tke-notify-api-arm64:v1.6.0
tke-notify-controller-amd64:v1.6.0
tke-notify-controller-arm64:v1.6.0
tke-platform-api-amd64:v1.6.0
tke-platform-api-arm64:v1.6.0
tke-platform-controller-amd64:v1.6.0
tke-platform-controller-arm64:v1.6.0
tke-registry-api-amd64:v1.6.0
tke-registry-api-arm64:v1.6.0
tke-registry-controller-amd64:v1.6.0
tke-registry-controller-arm64:v1.6.0
```

其他addon镜像版本

```shell script
addon-resizer-amd64:1.8.11
addon-resizer-arm64:1.8.11
alertmanager:v0.18.0
busybox-amd64:1.31.1
busybox-arm64:1.31.1
configmap-reload:v0.1
coredns-amd64:1.7.0
coredns-arm64:1.7.0
cron-hpa-controller:v1.0.1
csi-operator:v1.0.2
etcd-amd64:v3.4.7
etcd-arm64:v3.4.7
flannel-amd64:v0.10.0
flannel-arm64:v0.10.0
galaxy-amd64:v1.0.6
galaxy-arm64:v1.0.6
galaxy-ipam-amd64:v1.0.6
galaxy-ipam-arm64:v1.0.6
gpu-manager:v1.0.6
gpu-quota-admission:v1.0.0
helm-api:v1.3
influxdb-amd64:1.7.9
influxdb-arm64:1.7.9
istio-mesh-tracing-collector-amd64:1.6.6
istio-mesh-tracing-collector-arm64:1.6.6
istio-pilot-amd64:1.6.6
istio-pilot-arm64:1.6.6
istio-proxyv2-amd64:1.6.6
istio-proxyv2-arm64:1.6.6
k8s-prometheus-adapter:4c67353
keepalived-amd64:2.0.16-r0
keepalived-arm64:2.0.16-r0
kube-state-metrics:v1.9.5
lbcf-controller:v1.0.0.rc.2
log-agent:v1.1.0
log-collector:v1.1.0
log-file:v1.1.0
mesh-manager-amd64:v1.1.0
mesh-manager-arm64:v1.1.0
metrics-server-amd64:v0.3.6
metrics-server-arm64:v0.3.6
node-exporter:v0.18.1
node-problem-detector:v0.8.2
nvidia-device-plugin:1.0.0-beta4
pause-amd64:3.2
pause-arm64:3.2
prometheus-config-reloader:v0.31.1
prometheus-operator:v0.31.1
prometheus:v2.16.0
prometheusbeat:6.4.1
provider-res-amd64:v1.19.7-1
provider-res-arm64:v1.19.7-1
registry-amd64:2.7.1
registry-arm64:2.7.1
swift:0.9.0
tapp-controller:v1.2.1
thanos-amd64:v0.15.0
thanos-arm64:v0.15.0
tiller:v2.10.0
volume-decorator:v1.0.1
```

## Known Issues


## Upgrades Notes

暂不支持自动升级，需要人工升级操作，升级过程保证configmap，workload 配置以及组件镜像的同时升级。