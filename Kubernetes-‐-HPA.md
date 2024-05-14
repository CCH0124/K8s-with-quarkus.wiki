## Install [Metrics-server](https://github.com/kubernetes-sigs/metrics-server)

```bash
$ helm --kubeconfig ~/.kube/infrlab upgrade --install metrics-server --version 3.12.1 metrics-server/metrics-server --create-namespace -n monitor
```

## HPA
HPA(HorizontalPodAutoscaler)用於自動更新負載資源，會針對 Deployment、StatefulSet 等資源。目的是自動縮長工作負載以滿足需求。對於 `DaemonSet` 資源是無法使用 HPA。

HPA 是屬於水平擴展，與 VPA 垂直擴展不同。VPA 是針對於記憶體或 CPU 並對當前運行的 Pod 進行擴展。

資源決定了 HPA 控制器的行為，會定期調整其目標（Deployment）的所需規模，以符合觀察到的指標，例如：平均 CPU 使用率、平均記憶體使用率或任何其他*指定的自訂指標*。同時 HPA 添加了縮放速率配置參數，以控制縮放速率。


架構圖：

todo

HPA 實現是一個迴圈，由 `kube-controller-manager` 的 `--horizontal-pod-autoscaler-sync-period` 參數設定預設 15s。

每段時間內，控制管理器(control management) 會依據 HPA 定義中指定的指標獲取資源使用率。控制管理器找 `scaleTargetRef` 定義的資源目標，並關聯其 Pod，並從 Metric API 針對每個 Pod 的資源指標或自訂指標取得指標 API。

## HPA 定義

接著要驗證 HPA 的功能，查看已經定義好的 `HorizontalPodAutoscaler` 資源，如下

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  annotations:
    app.quarkus.io/quarkus-version: 3.9.4
    app.quarkus.io/commit-id: 260a13c09b391a4a1edb357fb2d305523cfbf9d5
    app.quarkus.io/vcs-uri: https://github.com/CCH0124/O11y-with-quarkus.git
    app.quarkus.io/build-timestamp: 2024-04-27 - 10:36:18 +0000
  labels:
    app.kubernetes.io/name: quarkus-hpa
    app.kubernetes.io/version: 1.0.0-SNAPSHOT
    app.kubernetes.io/managed-by: quarkus
  name: quarkus-hpa
  namespace: itachi
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: quarkus-hpa
  minReplicas: 1
  maxReplicas: 25
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 80
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 200
      policies:
      - type: Pods
        value: 2
        periodSeconds: 60
      - type: Percent
        value: 10
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Pods
        value: 2
        periodSeconds: 60
      - type: Percent
        value: 40
        periodSeconds: 60    
```

`HorizontalPodAutoscaler.spec.metrics`  欄位是用於觸發副本數量的規範，而副本數透過將目標值(HorizontalPodAutoscaler.spec.metrics.type.resource.target)與當前值之間的比率乘以當前 Pod 數量來計算，官方的演算定義如下

```
desiredReplicas = ceil[currentReplicas * ( currentMetricValue / desiredMetricValue )]
```

而 `HorizontalPodAutoscaler.spec.metrics.type` 能夠定義不同的[指標類型](https://kubernetes.io/zh-cn/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/#autoscaling-on-multiple-metrics-and-custom-metrics)像是 `ContainerResource`、`External`、`Object`、`Pods` 或 `Resource`，來滿足不同需求可能是流量等。如果沒有設置，則預設指標將設定為 80% 的平均 CPU 使用率。本文章實驗範例是使用 `Resource`。

`Resource` 指標是指 Kubernetes Pod 的 CPU 和記憶體使用率與 Pod 規範的限制和請求中提供的值相比。Kubernetes 透過 Metric Server 獲取這些指標。在將這些值與目標值進行比較之前，會先將這些值平均。也就是說，如果應用程式正在運行三個副本，則將計算利用率值的平均值，並將其與部署規範中定義的 CPU 和記憶體請求進行比較。

`HorizontalPodAutoscaler.spec.metrics.resource` (ResourceMetricSource) 是指 Kubernetes 已知的資源指標像是請求和限制中指定的資源指標，並描述當前擴縮目標(`HorizontalPodAutoscaler.spec.metrics.type.resource.target`) 例如 CPU 或記憶體然後針對每個 Pod。 

`ResourceMetricSource` 指示如何根據請求和限制中指定的 Kubernetes 已知資源指標進行擴縮容，同時描述目前擴展目標中每個 Pod 的 CPU/Memory。在與目標值比較之前，這些指標值將會被平均。

本實驗 `Resource` 配置如下。其基於此指標設定，HPA 控制器會維持擴縮目標中的 Pods 的平均資源利用率在 80%。使用率是 Pod 目前的資源用量與其請求值之間的比值。
```yaml
...
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 80
```

對於上面定義的 CPU/Memory 使用率，只要 `metrics.k8s.io` API 存在，這些資源度量指標就是可用，且他們不會在不同的 Kubernetes 叢集中改變名稱。可以如下查詢，透過 metric API 進行查詢，也可以透過 `PodMetrics`。

```bash
$ kubectl --kubeconfig ~/.kube/infrlab -n itachi get --raw "/apis/metrics.k8s.io/v1beta1/namespaces/itachi/pods" | jq
{
  "kind": "PodMetricsList",
  "apiVersion": "metrics.k8s.io/v1beta1",
  "metadata": {},
  "items": [
    {
      "metadata": {
        "name": "quarkus-hpa-6bcc89bf6c-nkj6x",
        "namespace": "itachi",
        "creationTimestamp": "2024-05-07T11:20:10Z",
        "labels": {
          "app.kubernetes.io/managed-by": "quarkus",
          "app.kubernetes.io/name": "quarkus-hpa",
          "app.kubernetes.io/version": "1.0.0-SNAPSHOT",
          "pod-template-hash": "6bcc89bf6c"
        }
      },
      "timestamp": "2024-05-07T11:19:51Z",
      "window": "16.299s",
      "containers": [
        {
          "name": "quarkus-hpa",
          "usage": {
            "cpu": "173751n",
            "memory": "54744Ki"
          }
        }
      ]
    }
  ]
}
```
```bash
$ kubectl --kubeconfig ~/.kube/infrlab -n itachi describe PodMetrics quarkus-hpa-6bcc89bf6c-dqdx5
Name:         quarkus-hpa-6bcc89bf6c-dqdx5
Namespace:    itachi
Labels:       app.kubernetes.io/managed-by=quarkus
              app.kubernetes.io/name=quarkus-hpa
              app.kubernetes.io/version=1.0.0-SNAPSHOT
              pod-template-hash=6bcc89bf6c
Annotations:  <none>
API Version:  metrics.k8s.io/v1beta1
Containers:
  Name:  quarkus-hpa
  Usage:
    Cpu:     122095n
    Memory:  53972Ki
Kind:        PodMetrics
Metadata:
  Creation Timestamp:  2024-05-12T08:45:48Z
Timestamp:             2024-05-12T08:45:25Z
Window:                12.719s
Events:                <none>
```

如果將 `target.type` 從 `Utilization` 變成 `AverageValue`，同時設定 `target.averageValue` 而非 `target.averageUtilization` 的值，就可以將百分比的單位轉換成絕對值。

## 縮放行為

在實驗所提供的 HPA 範例檔案，有定義了 `behavior` 字段。其讓縮放行為可被調整或用來穩定縮放過程。這將單一擴展行為策略或多個擴展行為策略附加到 HPA，並且會自動選擇導致給定實例的最大更改量的策略。

```yaml
...
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 200
      policies:
      - type: Pods
        value: 2
        periodSeconds: 60
      - type: Percent
        value: 10
        periodSeconds: 60
```

`periodSeconds` 以上面範例來看，表示 HPA 每 60 秒會計算一次期望副本(desiredReplicas)數。

略過 `stabilizationWindowSeconds` 配置，上述的範例提供兩個策略。如果有 100 個副本正在運行，HPA 將查看兩個可用的策略。第一個策略是自動縮放在 60 秒內一次刪除 2 個 Pod；第二個策略是自動縮放器在 60 秒內刪除目前副本數量的 $10\%$。而第二個策略影響最大，因為它將在前 60 秒的移動窗口刪除 10 個 Pod。因此剩下 $100-10$ 個 Pod。在接下來的 60 秒移動窗口中，將從剩餘 90 個 Pod 中刪除 $90*0.1 = 9$ 個 Pod，剩下 81 個 Pod。接著 60 秒移動窗口，$81 - ceil(81*0.1) = 72$。當副本達到 20 個時，第一個策略將接管，因為第二個策略的影響會比 2 個 Pod 的影響要小。因此，從 20 個 Pod 開始，自動縮放器將在每次迭代中不斷刪除 2 個 Pod。對於 `Policy` 是指當下可以最多縮容或擴展 Pod 數量，並非是要設定的值。

`stabilizationWindowSeconds` 用於透過觀察指定時間段的歷史資料來限制縮放決策。這有助於防止 HPA 在短時間內做出多個縮減決策，從而導致副本數反覆上下波動。假設指標顯示目標應該縮小時，演算法會查看先前計算的所需狀態，並使用指定間隔中的最高值。在演示範例中，將考慮過去 200 秒的所有所需狀態。*這近似於滾動最大值，並避免縮放演算法頻繁刪除 Pod，只是為了稍後觸發重新建立等效的 Pod*。以上面的範例，表示 HPA 在決定縮減 Pod 數量之前，會考慮過去 200 秒内計算出的最高期望副本數。

當 `stabilizationWindowSeconds` 為 0，則表示不應延遲，應立即改變副本的數量。

在縮容時，應該在最後一個 `stableWindowSeconds` 期間選擇最安全且最大的期望副本數量；在擴容時，應該在最後一個 `stableWindowSeconds` 期間選擇最安全且最小的期望副本數量。這可以參考[原始碼](https://github.com/kubernetes/kubernetes/blob/99a8a6fe258a456d51dddd3dec16d168d94e4eb1/pkg/controller/podautoscaler/horizontal.go#L1093)。

根據上述的範例，兩者如何協同工作防止 Pod 數量抖動？

1. 透過 `periodSeconds`，來根據當前資源計算出期望值
2. 在決定實際縮減 Pod 數量之前，HPA 會回顧過去 `stabilizationWindowSeconds` (範例中為 200 秒) 內計算出的所有期望副本數，並選擇其中最高的那個值作為縮減依據

另一方面 `behavior` 配置目標縮放行為，分別為 `scaleUp` 和 `scaleDown` 欄位。如果未設置，則使用預設的 `HPAScalingRules` 進行縮放。預設行為如下配置

```yaml
behavior:
  scaleDown:
    stabilizationWindowSeconds: 300
    policies:
    - type: Percent
      value: 100
      periodSeconds: 15
  scaleUp:
    stabilizationWindowSeconds: 0
    policies:
    - type: Percent
      value: 100
      periodSeconds: 15
    - type: Pods
      value: 4
      periodSeconds: 15
    selectPolicy: Max
```

對於 `scaleDown`，穩定視窗(stabilizationWindowSeconds) 為 300 秒或 `--horizontal-pod-autoscaler-downscale-stabilization` 標誌的值。`scaleDown` 的策略只有一個，該策略允許刪除 $100\%$ 目前正在運行的副本，這表示著可以縮小到允許的最小副本。對於 `scaleUp` 來說，沒有穩定視窗，值為 0。當指標顯示目標應該擴大時，目標會立即擴大。`scaleUp` 有 2 個策略，分別是*每 15 秒增加 4 個 Pod* 或 *100% 擴大目前正在運行的副本*，直到 HPA 達到穩定狀態。

`selectPolicy` 字段則是選擇策略中影響最大或最小數量 Pod 的策略。其也可以是 `disable`。如果未設置，則使用預設值 `Max`。


## 使用場景
1. 快速擴張回應高流量的請求

```yaml
behavior:
  scaleUp:
    policies:
    - type: Percent
      value: 200
      periodSeconds: 30
```
200，表示以 2 被方式增長。如果應用程式以 1 個 Pod 啟動，它透過以下數量 Pod 進行擴展，並快速擴展至符合當下場景的數量
 
```
1 -> 3 -> 9 -> 27
```

2. 逐漸縮小規模且快速擴張
當不想冒險快速縮小規模。下面配置是擴張行為很快；而縮小目標每 10 分鐘只會減少 1 個 Pod。

```yaml
behavior:
  scaleUp:
    policies:
    - type: Percent
      value: 200
      periodSeconds: 60
  scaleDown:
    policies:
    - type: Pods
      value: 1
      periodSeconds: 600
```

3. 擴大規模，但不縮小規模
```yaml
behavior:
  scaleDown:
    selectPolicy: Disabled
```

4. 穩定縮小規模

```yaml
behavior:
  scaleDown:
    stabilizationWindowSeconds: 300
    policies:
    - type: Pods
      value: 5
      periodSeconds: 60
```

- 收集 300 秒數據，決定是否要進行縮容
- 選擇最大的一個 
- 每分鐘縮小不超過 5 個 Pod


假設當前副本為 10 且 HPA 控制器每分鐘循環一次:
1. 前 4 分鐘，演算法除了收集副本數據之外什麼都不做。假設有以下建議數據 `[10, 9, 8, 9]`
2. 第 5 分鐘，再增加一項建議數據 `[10, 9, 8, 9, 8]`。當中最大的值是 `10`。因此它不會改變副本的數量。
3. 第 6 分鐘，再增加一個建議 `[9, 8, 9, 8, 7]` 並刪除第一個推薦數據以保持相同視窗數量的推薦數據。此演算法選擇最大值 9 並將副本數量變更從 10 變成 9

## 演練

執行以下，部署實驗資源。
```bash
kubectl --kubeconfig  ~/.kube/infrlab -n itachi apply -f https://raw.githubusercontent.com/CCH0124/O11y-with-quarkus/main/quarkus-hpa/kubernetes/namespace.yaml
kubectl --kubeconfig  ~/.kube/infrlab -n itachi apply -f https://raw.githubusercontent.com/CCH0124/O11y-with-quarkus/main/quarkus-hpa/kubernetes/kubernetes.yml
kubectl --kubeconfig  ~/.kube/infrlab -n itachi apply -f https://raw.githubusercontent.com/CCH0124/O11y-with-quarkus/main/quarkus-hpa/kubernetes/hpa.yaml
```
執行完後驗證資源有無被建立。

```bash
$ kubectl --kubeconfig  ~/.kube/infrlab get all -n itachi
NAME                               READY   STATUS    RESTARTS   AGE
pod/quarkus-hpa-6bcc89bf6c-pmm7v   1/1     Running   0          119m

NAME                  TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
service/quarkus-hpa   ClusterIP   10.106.88.26   <none>        80/TCP    119m

NAME                          READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/quarkus-hpa   1/1     1            1           119m

NAME                                     DESIRED   CURRENT   READY   AGE
replicaset.apps/quarkus-hpa-6bcc89bf6c   1         1         1       119m

NAME                                              REFERENCE                TARGETS            MINPODS   MAXPODS   REPLICAS   AGE
horizontalpodautoscaler.autoscaling/quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 14%/80%   1         10        1          118m
```

在 `horizontalpodautoscaler.autoscaling` 中 TARGETS 欄位，左側為 CPU、右側為 Memory，CPU 負載當前是 10%，Memory 是 14%。這些值是 REPLICAS 欄位 POD 的平均值，如下驗證。

我們 Pod 資源所定義的資源如下：

```yaml
...
          resources:
            limits:
              cpu: 100m
              memory: 256Mi
            requests:
              cpu: 10m
              memory: 128Mi
...
```

從 Metrics Server 獲取的當下使用量如下：

```bash
$ kubectl --kubeconfig  ~/.kube/infrlab -n itachi top pods
NAME                           CPU(cores)   MEMORY(bytes)
quarkus-hpa-6bcc89bf6c-ldxfp   1m           18Mi
```

因此 `TARGET` 左側 CPU 欄位是 $1\div 10 = 10\%$，Memory 是 $18\div 128 = 14\%$。

我們透過 `kubectl --kubeconfig ~/.kube/infrlab -n itachi get hpa -w` 觀察 HPA 資源狀況，可以看到他會每 15 秒進行一次的驗證。

```bash
$ kubectl --kubeconfig ~/.kube/infrlab -n itachi get hpa -w
NAME          REFERENCE                TARGETS                        MINPODS   MAXPODS   REPLICAS   AGE
quarkus-hpa   Deployment/quarkus-hpa   <unknown>/80%, <unknown>/80%   1         25        0          0s
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 11%/80%               1         25        1          15s
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 11%/80%               1         25        1          30s
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 11%/80%               1         25        1          45s
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 11%/80%               1         25        1          60s
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 12%/80%               1         25        1          75s
...
```

環境準備好後透過另一個檔案進行 API 端口的大量請求。並觀察 HPA 資源。

```bash
$ kubectl --kubeconfig ~/.kube/infrlab -n itachi apply -f kubernetes/curl-test.yaml
```
當執行該大量請求的 Pod 之後，可以觀察 HPA 資源動向，如下紀錄。

1. 在 5m31s 前都是使用 `scaleUp` 第一個策略，每 60 秒增加 2 個 Pod，此時 Pod 為 7
2. 在 5m31s 後使用 `scaleUp` 第二個策略，每 60 秒增加 $40\%$ 的 Pod，因為 $7*0.4$ 往上取整數是 3，同時大於第一個策略增加 2 個 Pod，加上 `selectPolicy` 為 Max 因此，選擇增加 3 個 Pod，此時是 10 個 Pod。
3. 在 6m31s 時使用 `scaleUp` 第二個策略，此時 $10*0.4$ 往上取整數是 4，因此變成 14 個 Pod
4. 在 `scaleDown` 時等待 200 秒的穩定視窗決定是否要縮容，這期間演算法還在計算，確認後就開始進行縮容策略

```bash
NAME          REFERENCE                TARGETS                        MINPODS   MAXPODS   REPLICAS   AGE
quarkus-hpa   Deployment/quarkus-hpa   <unknown>/80%, <unknown>/80%   1         25        0          7s
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 43%/80%               1         25        1          15s
quarkus-hpa   Deployment/quarkus-hpa   40%/80%, 43%/80%               1         25        1          2m1s
quarkus-hpa   Deployment/quarkus-hpa   300%/80%, 43%/80%              1         25        1          2m16s
quarkus-hpa   Deployment/quarkus-hpa   710%/80%, 43%/80%              1         25        3          2m31s
quarkus-hpa   Deployment/quarkus-hpa   830%/80%, 26%/80%              1         25        3          2m46s
quarkus-hpa   Deployment/quarkus-hpa   505%/80%, 20%/80%              1         25        3          3m1s
quarkus-hpa   Deployment/quarkus-hpa   340%/80%, 20%/80%              1         25        3          3m16s
quarkus-hpa   Deployment/quarkus-hpa   300%/80%, 21%/80%              1         25        5          3m31s
quarkus-hpa   Deployment/quarkus-hpa   343%/80%, 18%/80%              1         25        5          3m46s
quarkus-hpa   Deployment/quarkus-hpa   326%/80%, 16%/80%              1         25        5          4m1s
quarkus-hpa   Deployment/quarkus-hpa   208%/80%, 16%/80%              1         25        5          4m16s
quarkus-hpa   Deployment/quarkus-hpa   210%/80%, 16%/80%              1         25        7          4m31s
quarkus-hpa   Deployment/quarkus-hpa   210%/80%, 14%/80%              1         25        7          4m46s
quarkus-hpa   Deployment/quarkus-hpa   151%/80%, 14%/80%              1         25        7          5m1s
quarkus-hpa   Deployment/quarkus-hpa   135%/80%, 14%/80%              1         25        7          5m16s
quarkus-hpa   Deployment/quarkus-hpa   151%/80%, 14%/80%              1         25        10         5m31s
quarkus-hpa   Deployment/quarkus-hpa   152%/80%, 14%/80%              1         25        10         5m46s
quarkus-hpa   Deployment/quarkus-hpa   120%/80%, 13%/80%              1         25        10         6m1s
quarkus-hpa   Deployment/quarkus-hpa   110%/80%, 13%/80%              1         25        10         6m16s
quarkus-hpa   Deployment/quarkus-hpa   110%/80%, 13%/80%              1         25        14         6m31s
quarkus-hpa   Deployment/quarkus-hpa   110%/80%, 12%/80%              1         25        14         6m46s
quarkus-hpa   Deployment/quarkus-hpa   92%/80%, 12%/80%               1         25        14         7m2s
quarkus-hpa   Deployment/quarkus-hpa   77%/80%, 12%/80%               1         25        14         7m17s
... 省略(都一樣是 14 個副本)
quarkus-hpa   Deployment/quarkus-hpa   14%/80%, 16%/80%               1         25        14         23m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 16%/80%               1         25        14         23m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 16%/80%               1         25        14         23m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 16%/80%               1         25        14         23m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 16%/80%               1         25        14         24m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 16%/80%               1         25        14         24m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 16%/80%               1         25        14         24m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 16%/80%               1         25        14         25m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 16%/80%               1         25        14         25m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 16%/80%               1         25        14         25m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 16%/80%               1         25        14         25m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 16%/80%               1         25        14         26m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 16%/80%               1         25        14         26m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 16%/80%               1         25        14         26m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 17%/80%               1         25        12         26m 
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 17%/80%               1         25        12         26m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 17%/80%               1         25        12         27m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 17%/80%               1         25        12         27m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 17%/80%               1         25        10         27m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 18%/80%               1         25        10         27m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 18%/80%               1         25        10         28m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 18%/80%               1         25        10         28m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 18%/80%               1         25        8          28m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 18%/80%               1         25        8          28m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 19%/80%               1         25        8          29m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 19%/80%               1         25        8          29m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 20%/80%               1         25        6          29m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 20%/80%               1         25        6          29m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 20%/80%               1         25        6          30m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 20%/80%               1         25        6          30m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 22%/80%               1         25        4          30m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 22%/80%               1         25        4          30m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 22%/80%               1         25        4          31m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 22%/80%               1         25        4          31m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 25%/80%               1         25        3          31m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 25%/80%               1         25        3          31m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 30%/80%               1         25        2          32m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 30%/80%               1         25        2          32m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 30%/80%               1         25        2          32m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 30%/80%               1         25        2          32m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 30%/80%               1         25        2          33m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 30%/80%               1         25        2          33m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 30%/80%               1         25        2          33m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 30%/80%               1         25        2          33m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 30%/80%               1         25        2          34m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 30%/80%               1         25        2          34m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 30%/80%               1         25        2          34m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 43%/80%               1         25        1          35m
```


## 結論

優點：
- 提高資源利用率: HPA 可以確保應用程式始終有足夠的資源來滿足其需求，從而提高資源利用率
- 降低成本: HPA 可以自動縮減不必要的 Pod，降低基礎設施成本
- 提高應用程序可用性: HPA 可以自動擴展應用程式以滿足增加的流量，提高應用程式可用性

缺點：
- 集群可能會耗盡資源: 在叢集新增節點之前，HPA 將無法增加 Pod 數量，此時 Pod 的狀態可能是處於 `Pending`。需要使用 Cluster Autoscaler (CA) 自動縮放節點。
- HPA 無法對應意外激增的需求: 新節點可能需要幾分鐘才能加載，因此很難跟上需求的突然變化。在 HPA 擴展過程中，應用程式 `Image` 過大，拉取時需要更長時間。
- 應用程式架構須支援分散式: 無法在不同的伺服器之間分配工作負載，Kafka、MongoDB 等。

## 參考資源

[kubernetes | docs | horizontal-pod-autoscaler-v2 ](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/horizontal-pod-autoscaler-v2/)
[kubernetes | docs | horizontal-pod-autoscale ](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)