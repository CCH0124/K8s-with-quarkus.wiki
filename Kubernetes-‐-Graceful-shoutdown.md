在 Kubernetes 中刪除 Pod 會發生什麼事？

對於 Endpoint 物件來說會移除該 Pod 的 IP。此時，Readiness probe 仍處於活動狀態，但端點(Pod IP)會立即從控制平面中刪除。相反，這會觸發 `kube-proxy`、`Ingress controller`、DNS、`service mesh` 等所有事件。這些動作將會停止流量被路由到要被停止的 IP。

元件可能忙於執行其他操作，因此*無法保證*需要多長時間才能將 IP 位址從其內部狀態中刪除。Pod 狀態也會被更新成 `Terminate`。而元件 `kubelet` 將會進行
- 卸載 volume (CSI)
- 釋放 IP (CNI)
- 移除 container (CRI)

當 Pod 被 `Terminate` 時，移除端點和向 kubelet 發出訊號會同時發出。此過程可能同時刪除抑或著在 `kube-proxy` 更新 iptables 規則之前刪除端點，這進一步有機會導致相當多的競爭條件。

## Gracefully shutdown Pod

如果從 `kube-proxy` 或 `Ingress controller` 中刪除端點(Pod IP)之前終止 Pod，將可能會遇到停機。即 Kubernetes 仍將流量路由到該 IP 位址，但 Pod 已不存在。

要避免需透過*等待*，*當 Pod 即將刪除時，它會收到 `SIGTERM` 訊號*。此時應用程式可以捕獲該訊號並開始關閉。

端點不太可能立即從 Kubernetes 中的所有元件(Ingress controller, kube-proxy, CoreDNS etc.)中刪除。可以
- 被移除前請等待一段時間
- 儘管有 `SIGTERM`，仍處理傳入流量
- 最後，關閉現有的長期連線(long-lived connections)
  - 資料庫連線
  - WebSockets
- 終止該進程

預設情況下，Kubernetes 將發送 `SIGTERM` 訊號並等待 30 秒(Pod.spec.terminationGracePeriodSeconds)，然後再強制終止進程。這 30 秒過程，前幾秒會傳播端點移除的訊息給 `kube-proxy` 或 `Ingress controller` 等資源。這過程還會持續接收流量只不過是越來越少，直到沒有，當沒有流量時，可以安全關閉與資料庫的連線（或任何持久連線）並終止進程。

如果 30 秒內其中 15 秒無法把元件關聯的端點移除則時間就會被往後延長。當到 30 秒後，Pod 將會被強制移除，30 秒為 `Pod.spec.terminationGracePeriodSeconds` 預設是可以異動。

如果無法更改程式碼來接收 `SIGTERM` 並等待更長時間怎麼辦？可以呼叫腳本等待固定的時間，然後讓應用程式退出。


## preStop hook

`preStop hook` 是 Pod LifeCycle Hook 之一。在執行 `SIGTERM` 之前，Kubernetes 在 Pod 中有 `preStop hook`。可以設定 15 秒等待

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: lifecycle-demo
spec:
  containers:
  - name: lifecycle-demo-container
    image: nginx
    lifecycle:
      preStop:
        exec:
          command: ["sleep","15"]
```

在應用程式中使用 preStop hook 和等待 15 秒是不同的。在將 `SIGTERM` 分派到應用程式之前呼叫 preStop hook，因此 preStop 運行時，應用程式並不知道它即將關閉。另一方面 preStop hook 中的延遲是 `terminationGracePeriodSeconds` 中 30 秒的一部分。

如果 `preStop hook` 等待 25 秒，一旦完成，容器收到 `SIGTERM`。它剩下 5 秒的時間終止，否則 kubelet 將發出 `SIGKILL`。另一個問題是 `preStop hook` 大於 `terminationGracePeriodSeconds` 時 `kubelet` 將發送 `SIGKILL` 訊號並強制終止容器，過程中不會調度 `SIGTERM` 訊號。如果需要更長延遲調整 `terminationGracePeriodSeconds` 是對的。

`preHook` 的設定會取決於，如果應用程式中正常處理關閉，時間可能會要 60 秒甚至更短，相反如果應用程式必須在關閉前刷新日誌或指標，則可能需要更長的時間間隔。

![](https://learnk8s.io/a/6bef723861132f2b7b463ba65404b508.svg) 
From https://learnk8s.io/graceful-shutdown#how-to-gracefully-shut-down-pods

## Graceful shutdown for long-lived connections and long-running tasks
如果應用程式提供長期連線（WebSocket），不希望在 30 秒內終止它。理想上是用戶端終止，讓連線正常中斷。同樣，如果要對大型影片進行轉碼，不希望滾動更新時刪除當前的 Pod（以及工作時間）。

如何避免延遲關閉 Pod？

加大 `terminationGracePeriodSeconds` 時間，希望屆時連線被消費完或作業完成。但存在一些缺點
- 如果依賴 Prometheus 來抓取指標，將無法收集指標。(端點被移除)
- 由於正在運行和終止的 Pod 可能位於不同的版本，因此除錯更具挑戰性
- `kubelet` 不會檢查 liveness probe。例如，如果進程卡住了，它不會重新啟動它。

應該考慮為每個版本建立新的部署，而不是增加時間。當建立全新的 `Deployment` 時，現有的 `Deployment` 保持不變，同時長時間運行的作業可以像往常一樣繼續處理，並且長期連接也保持不變。

## Demo

todo

## 參考

- https://learnk8s.io/graceful-shutdown#how-to-gracefully-shut-down-pods