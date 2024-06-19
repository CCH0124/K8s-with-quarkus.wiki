在 Kubernetes 中刪除 Pod 會發生什麼事？

對於 Endpoint 物件來說會移除該 Pod 的 IP。此時，Readiness probe 仍處於活動狀態，但端點(Pod IP)會立即從控制平面中刪除。相反，這會觸發 `kube-proxy`、`Ingress controller`、DNS、`service mesh` 等所有事件。這些動作將會停止流量被路由到要被停止的 IP。

