## Install [Metrics-server](https://github.com/kubernetes-sigs/metrics-server)

```bash
$ helm --kubeconfig ~/.kube/infrlab upgrade --install metrics-server --version 3.12.1 metrics-server/metrics-server --create-namespace -n monitor
```

## HPA
HPA(HorizontalPodAutoscaler)用於自動更新負載資源，會針對 Deployment、StatefulSet 等資源。目的是自動縮長工作負載以滿足需求。對於 `DaemonSet` 資源是無法使用 HPA。

HPA 是屬於水平擴展，與 VPA 垂直擴展不同。VPA 是針對於記憶體或 CPU 並對當前運行的 Pod 進行擴展。

資源決定了 HPA 控制器的行為，會定期調整其目標（Deployment）的所需規模，以符合觀察到的指標，例如：平均 CPU 使用率、平均記憶體使用率或任何其他*指定的自訂指標*。


架構圖：

todo

HPA 實現是一個迴圈，由 `kube-controller-manager` 的 `--horizo​​ntal-pod-autoscaler-sync-period` 參數設定預設 15s。

每段時間內，控制管理器(control management) 會依據 HPA 定義中指定的指標獲取資源使用率。控制管理器找 `scaleTargetRef` 定義的資源目標，並關聯其 Pod，並從 Metric API 針對每個 Pod 的資源指標或自訂指標取得指標 API。




優點：
- 提高資源利用率: HPA 可以確保應用程式始終有足夠的資源來滿足其需求，從而提高資源利用率
- 降低成本: HPA 可以自動縮減不必要的 Pod，降低基礎設施成本
- 提高應用程序可用性: HPA 可以自動擴展應用程式以滿足增加的流量，提高應用程式可用性

## 演練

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
horizontalpodautoscaler.autoscaling/quarkus-hpa   Deployment/quarkus-hpa   10%/80%, 39%/80%   1         10        1          118m
```

在 `horizontalpodautoscaler.autoscaling` 中 TARGETS 欄位，左側為 CPU、右側為 Memory，CPU 負載當前是 10%，Memory 是 39%。這些值是 REPLICAS 欄位 POD 的平均值。