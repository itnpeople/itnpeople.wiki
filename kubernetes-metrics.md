# Kubernetes Metrics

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

