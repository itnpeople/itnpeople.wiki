# Metrics

## 단위
* Ki 1024
* Mi 1024x1024
* Gi 1024x1024x1024
* Ti 1024x1024x1024x1024
* Pi 1024x1024x1024x1024x1024
* M 1000x1000
* 예
  * 32M = 32,000,000
  * 32Mi = 33,554,432

### CPU
* 0.1 = 100m
* 1 = 1,000m

### client-go

* node.Status.Allocatable.Cpu().Value() - core 단위
* node.Status.Allocatable.Cpu().MilliValue() - m 단위
* node.Status.Allocatable.Memory().Value() - byte 단위

## Metrics-Server

* kubectl

```
$ kubectl get --raw /apis/metrics.k8s.io/v1beta1/nodes/vm-live-01 | jq
$ kubectl get --raw /apis/metrics.k8s.io/v1beta1/namespaces/default/pods/busybox | jq

$ kubectl top po details-v1-79f774bdb9-l4l79  -n bookinfo --containers
```

## Node Exporter

* run docker-compose
```
$ docker-compose -f node-exporter.yaml up -d
$ docker-compose -f node-exporter.yaml down
```
```
version: "3.8"

services:
  node_exporter:
    image: quay.io/prometheus/node-exporter:latest
    ports:
      - 9100:9100
    container_name: node_exporter
    command: --path.procfs /host/proc --path.sysfs /host/sys
    pid: host
    restart: unless-stopped
    volumes:
      - /proc:/host/proc
      - /sys:/host/sys
      - /:/rootfs
```

* run docker
```
docker run --rm -d --name node-exporter \
  -p 9100:9100 \
  --pid="host" \
  -v "/proc:/host/proc" \
  -v "/sys:/host/sys" \
  -v "/:/rootfs" \
  quay.io/prometheus/node-exporter:latest \
  --path.procfs /host/proc --path.sysfs /host/sys
```
