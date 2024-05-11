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

HPA 實現是一個迴圈，由 `kube-controller-manager` 的 `--horizo​​ntal-pod-autoscaler-sync-period` 參數設定預設 15s。

每段時間內，控制管理器(control management) 會依據 HPA 定義中指定的指標獲取資源使用率。控制管理器找 `scaleTargetRef` 定義的資源目標，並關聯其 Pod，並從 Metric API 針對每個 Pod 的資源指標或自訂指標取得指標 API。

## HPA 定義
接著要驗證 HPA 的功能，查看已經定義好的 `HorizontalPodAutoscaler` 資源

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
        periodSeconds: 30
      - type: Percent
        value: 40
        periodSeconds: 60    
```

`HorizontalPodAutoscaler.spec.metrics`  欄位是用於觸發副本數量的規範，而副本數透過將目標值(HorizontalPodAutoscaler.spec.metrics.type.resource.target)與當前值之間的比率乘以當前 Pod 數量來計算，官方的演算定義如下

```
desiredReplicas = ceil[currentReplicas * ( currentMetricValue / desiredMetricValue )]
```

而 `HorizontalPodAutoscaler.spec.metrics.type` 能夠定義不同的[指標類型](https://kubernetes.io/zh-cn/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/#autoscaling-on-multiple-metrics-and-custom-metrics)像是 `ContainerResource`、`External`、`Object`、`Pods` 或 `Resource`，來滿足不同需求可能是流量等。如果沒有設置，則預設指標將設定為 80% 的平均 CPU 使用率。本範例是使用 `Resource`。

`Resource` 指標是指 Kubernetes Pod 的 CPU 和記憶體利用率與 Pod 規範的限制和請求中提供的值相比。Kubernetes 透過 Metric Server 獲取這些指標。在將這些值與目標值進行比較之前，會先將這些值平均。也就是說，如果應用程式正在運行三個副本，則將計算利用率值的平均值，並將其與部署規範中定義的 CPU 和記憶體請求進行比較。

`HorizontalPodAutoscaler.spec.metrics.type.resource` 是指 Kubernetes 已知的資源指標像是請求和限制中指定的資源指標，並描述當前規模目標(`HorizontalPodAutoscaler.spec.metrics.type.resource.target`) 例如 CPU 或記憶體然後針對每個 Pod。 

`ResourceMetricSource` 指示如何根據請求和限制中指定的 Kubernetes 已知資源指標進行擴縮容，同時描述目前擴展目標中的每個 Pod。在與目標值比較之前，這些指標值將會被平均。

本實驗 `Resource` 配置如下。其基於此指標設定，HPA 控制器會維持擴縮目標中的 Pods 的平均資源利用率在 80%。使用率是 Pod 目前的資源用量與其請求值之間的比值。
```
...
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 80
```

對於上面定義的 CPU/Memory 使用率，只要 `metrics.k8s.io` API 存在，這些資源度量指標就是可用，且他們不會在不同的 Kubernetes 叢集中改變名稱。可以如下查詢

透過 metric API 進行查詢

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
$ kubectl --kubeconfig ~/.kube/infrlab -n itachi top pods
NAME                           CPU(cores)   MEMORY(bytes)
quarkus-hpa-6bcc89bf6c-nkj6x   1m           53Mi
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

上述的範例提供兩個策略。如果有 100 個副本正在運行，HPA 將查看兩個可用的策略。第一個策略是自動縮放在 60 秒內一次刪除 2 個 Pod；第二個策略是自動縮放器在 60 秒內刪除目前副本數量的 10%。而第二個策略影響最大，因為它將在前 60 秒的移動窗口刪除 10 個 Pod。因此剩下 $100-10$ 個 Pod。

在接下來的 60 秒移動窗口中，將從剩餘 90 個 Pod 中刪除 $90*0.1 = 9$ 個 Pod，剩下 81 個 Pod。接著 60 秒移動窗口，$81 - ceil(81*0.1) = 72$。當副本達到 20 個時，第一個策略將接管，因為第二個策略的影響會比 2 個 Pod 的影響要小。因此，從 20 個 Pod 開始，自動縮放器將在每次迭代中不斷刪除 2 個 Pod。

`stabilizationWindowSeconds` 用於透過觀察指定時間段的歷史資料來限制縮放決策。這有助於防止 HPA 在短時間內做出多個縮減決策，從而導致副本數反覆上下波動。假設指標顯示目標應該縮小時，演算法會查看先前計算的所需狀態，並使用指定間隔中的最高值。在演示範例中，將考慮過去 200 秒的所有所需狀態。*這近似於滾動最大值，並避免縮放演算法頻繁刪除 Pod，只是為了稍後觸發重新建立等效的 Pod*。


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

對於 `scaleDown`，穩定視窗(stabilizationWindowSeconds) 為 300 秒或 `--horizo​​ntal-pod-autoscaler-downscale-stabilization` 標誌的值。`scaleDown` 的策略只有一個，該策略允許刪除 100% 目前正在運行的副本，這表示著可以縮小到允許的最小副本。對於 `scaleUp` 來說，沒有穩定視窗，值為 0。當指標顯示目標應該擴大時，目標會立即擴大。`scaleUp` 有 2 個策略，分別是*每 15 秒增加 4 個 Pod* 或 *100% 擴大目前正在運行的副本*，直到 HPA 達到穩定狀態。

`selectPolicy` 字段則是選擇策略中影響最大或最小數量 Pod 的策略。其也可以是 `disable` 來禁用。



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

從 Metrics Server 獲取的使用量如下：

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

1. 在 8m1s 時獲取的 CPU 平均是 300%，大於設定的 80%
2. 經過 15 秒後(8m16s)，HPA 資源選擇 `scaleUp` 第一個政策，每 30 秒增加兩個 Pod，此時 Pod 為 3 個。
3. 再經過 30 秒後(8m46s)，HPA 資源選擇 `scaleUp` 第一個政策，每 30 秒增加兩個 Pod，此時 Pod 為 5 個。此時到 12 分，都是走 `scaleUp` 第一個政策，因此 12 分時是 13 個 Pod。
```bash
quarkus-hpa   Deployment/quarkus-hpa   108%/80%, 11%/80%              1         25        13         12m
```
4. 再過約 65 秒後，HPA 資源選擇 `scaleUp` 第二個政策，每 60 秒增加 40% 的 Pod，此時 Pod 為 18 個。同時 CPU 平均使用率，也降到 80% 以下。接著開始，使用 `scaleDown` 策略
5. 再觸發 `scaleDown`，會觸發 200 秒的穩定窗口。接著選擇 `scaleDown` 政策一每 60 秒移除 2 個 Pod，此時變成 16 個 Pod
6. 再經過 60 秒後，觸發 `scaleDown` 政策二每 60 秒移除 10% 個 Pod，也就是 1，此時後續的 Pod 持續減 1，直到 CPU 使用率回覆穩定且符合最小副本的配置

```bash
...
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 12%/80%               1         25        1          4m45s
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 12%/80%               1         25        1          5m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 13%/80%               1         25        1          5m30s
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 13%/80%               1         25        1          5m45s
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 13%/80%               1         25        1          6m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 13%/80%               1         25        1          6m15s
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 13%/80%               1         25        1          6m30s
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 13%/80%               1         25        1          6m45s
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 14%/80%               1         25        1          7m16s
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 14%/80%               1         25        1          7m31s
quarkus-hpa   Deployment/quarkus-hpa   20%/80%, 14%/80%               1         25        1          7m46s
quarkus-hpa   Deployment/quarkus-hpa   300%/80%, 15%/80%              1         25        1          8m1s
quarkus-hpa   Deployment/quarkus-hpa   710%/80%, 15%/80%              1         25        3          8m16s 
quarkus-hpa   Deployment/quarkus-hpa   870%/80%, 12%/80%              1         25        3          8m31s
quarkus-hpa   Deployment/quarkus-hpa   60%/80%, 12%/80%               1         25        5          8m46s 
quarkus-hpa   Deployment/quarkus-hpa   340%/80%, 12%/80%              1         25        5          9m1s
quarkus-hpa   Deployment/quarkus-hpa   290%/80%, 13%/80%              1         25        7          9m16s
quarkus-hpa   Deployment/quarkus-hpa   208%/80%, 11%/80%              1         25        7          9m31s
quarkus-hpa   Deployment/quarkus-hpa   175%/80%, 11%/80%              1         25        9          9m46s
quarkus-hpa   Deployment/quarkus-hpa   192%/80%, 11%/80%              1         25        9          10m
quarkus-hpa   Deployment/quarkus-hpa   120%/80%, 11%/80%              1         25        11         10m
quarkus-hpa   Deployment/quarkus-hpa   120%/80%, 11%/80%              1         25        11         10m
quarkus-hpa   Deployment/quarkus-hpa   31%/80%, 11%/80%               1         25        13         10m 
quarkus-hpa   Deployment/quarkus-hpa   100%/80%, 11%/80%              1         25        13         11m 
quarkus-hpa   Deployment/quarkus-hpa   100%/80%, 11%/80%              1         25        13         11m
quarkus-hpa   Deployment/quarkus-hpa   86%/80%, 11%/80%               1         25        13         11m
quarkus-hpa   Deployment/quarkus-hpa   86%/80%, 11%/80%               1         25        13         11m 
quarkus-hpa   Deployment/quarkus-hpa   108%/80%, 11%/80%              1         25        13         12m
quarkus-hpa   Deployment/quarkus-hpa   92%/80%, 11%/80%               1         25        18         12m
quarkus-hpa   Deployment/quarkus-hpa   86%/80%, 12%/80%               1         25        18         12m
quarkus-hpa   Deployment/quarkus-hpa   86%/80%, 11%/80%               1         25        18         12m
quarkus-hpa   Deployment/quarkus-hpa   65%/80%, 11%/80%               1         25        18         13m
quarkus-hpa   Deployment/quarkus-hpa   65%/80%, 11%/80%               1         25        18         13m
quarkus-hpa   Deployment/quarkus-hpa   65%/80%, 11%/80%               1         25        18         13m
quarkus-hpa   Deployment/quarkus-hpa   65%/80%, 11%/80%               1         25        18         13m
quarkus-hpa   Deployment/quarkus-hpa   65%/80%, 11%/80%               1         25        18         14m
quarkus-hpa   Deployment/quarkus-hpa   65%/80%, 12%/80%               1         25        18         14m
quarkus-hpa   Deployment/quarkus-hpa   65%/80%, 12%/80%               1         25        18         14m
quarkus-hpa   Deployment/quarkus-hpa   65%/80%, 12%/80%               1         25        18         14m
quarkus-hpa   Deployment/quarkus-hpa   65%/80%, 12%/80%               1         25        18         15m
quarkus-hpa   Deployment/quarkus-hpa   59%/80%, 12%/80%               1         25        18         15m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 12%/80%               1         25        18         15m
quarkus-hpa   Deployment/quarkus-hpa   65%/80%, 12%/80%               1         25        18         15m
quarkus-hpa   Deployment/quarkus-hpa   65%/80%, 12%/80%               1         25        18         16m
quarkus-hpa   Deployment/quarkus-hpa   65%/80%, 12%/80%               1         25        18         16m
quarkus-hpa   Deployment/quarkus-hpa   71%/80%, 12%/80%               1         25        16         16m
quarkus-hpa   Deployment/quarkus-hpa   72%/80%, 12%/80%               1         25        16         16m
quarkus-hpa   Deployment/quarkus-hpa   71%/80%, 12%/80%               1         25        16         17m
quarkus-hpa   Deployment/quarkus-hpa   72%/80%, 12%/80%               1         25        16         17m
quarkus-hpa   Deployment/quarkus-hpa   72%/80%, 12%/80%               1         25        16         17m
quarkus-hpa   Deployment/quarkus-hpa   71%/80%, 13%/80%               1         25        16         17m
quarkus-hpa   Deployment/quarkus-hpa   71%/80%, 13%/80%               1         25        16         18m
quarkus-hpa   Deployment/quarkus-hpa   72%/80%, 13%/80%               1         25        16         18m
quarkus-hpa   Deployment/quarkus-hpa   71%/80%, 13%/80%               1         25        16         18m
quarkus-hpa   Deployment/quarkus-hpa   72%/80%, 13%/80%               1         25        16         18m
quarkus-hpa   Deployment/quarkus-hpa   72%/80%, 13%/80%               1         25        16         19m
quarkus-hpa   Deployment/quarkus-hpa   71%/80%, 13%/80%               1         25        16         19m
quarkus-hpa   Deployment/quarkus-hpa   71%/80%, 13%/80%               1         25        16         19m
quarkus-hpa   Deployment/quarkus-hpa   72%/80%, 13%/80%               1         25        16         19m
quarkus-hpa   Deployment/quarkus-hpa   72%/80%, 13%/80%               1         25        16         20m
quarkus-hpa   Deployment/quarkus-hpa   71%/80%, 13%/80%               1         25        16         20m
quarkus-hpa   Deployment/quarkus-hpa   72%/80%, 13%/80%               1         25        16         20m
quarkus-hpa   Deployment/quarkus-hpa   71%/80%, 13%/80%               1         25        16         20m
quarkus-hpa   Deployment/quarkus-hpa   71%/80%, 13%/80%               1         25        16         21m
quarkus-hpa   Deployment/quarkus-hpa   13%/80%, 13%/80%               1         25        16         21m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 13%/80%               1         25        16         21m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 13%/80%               1         25        16         21m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 14%/80%               1         25        16         22m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 14%/80%               1         25        16         22m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 14%/80%               1         25        16         22m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 14%/80%               1         25        16         22m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 14%/80%               1         25        16         23m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 14%/80%               1         25        16         23m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 14%/80%               1         25        16         23m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 14%/80%               1         25        16         23m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 14%/80%               1         25        16         24m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 15%/80%               1         25        15         24m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 15%/80%               1         25        15         24m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 15%/80%               1         25        14         24m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 15%/80%               1         25        14         25m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 15%/80%               1         25        13         25m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 15%/80%               1         25        13         25m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 16%/80%               1         25        12         25m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 16%/80%               1         25        12         26m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 16%/80%               1         25        11         26m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 17%/80%               1         25        11         26m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 17%/80%               1         25        10         26m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 17%/80%               1         25        10         27m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 18%/80%               1         25        9          27m
quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 16%/80%               1         25        9          27m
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