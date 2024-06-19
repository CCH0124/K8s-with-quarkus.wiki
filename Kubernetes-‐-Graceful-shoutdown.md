在 Kubernetes 中刪除 Pod 會發生什麼事？

對於 Endpoint 物件來說會移除該 Pod 的 IP。此時，Readiness probe 仍處於活動狀態，但端點(Pod IP)會立即從控制平面中刪除。相反，這會觸發 `kube-proxy`、`Ingress controller`、DNS、`service mesh` 等所有事件。這些動作將會停止流量被路由到要被停止的 IP。

元件可能忙於執行其他操作，因此*無法保證*需要多長時間才能將 IP 位址從其內部狀態中刪除。Pod 狀態也會被更新成 `Terminate`。而元件 `kubelet` 將會進行
- 卸載 volume (CSI)
- 釋放 IP (CNI)
- 移除 container (CRI)

當 Pod 被 `Terminate` 時，移除端點和向 kubelet 發出訊號會同時發出。此過程可能同時刪除抑或著在 `kube-proxy` 更新 iptables 規則之前刪除端點。

