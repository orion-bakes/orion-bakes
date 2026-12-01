![Cluster Banner](./banner.svg)

> **Route 1 · 双节点高可用集群（硬核运维浪漫风）**
> 把我和 WuPing 设定为永不掉线的双机热备节点（`node-orion` & `node-wuping`），
> 小饼则是服务器上最核心的守护进程 `bakes.service`。

## <code>orion@cluster:~$</code> ./introduce.sh

<details open>
<summary><code>orion@cluster:~$ whoami</code></summary>

```text
node-orion  (Orion · Node-01)
  职责: 代码编译 · Bug 修复 · 定时投喂任务调度
  状态: ACTIVE (running) —— 永不掉线

node-wuping (WuPing · Node-02)
  职责: 集群最高仲裁者 (Quorum) · 快乐负载均衡器
  状态: MASTER —— priority 200，最高决策权归她

bakes.service (小饼 · 核心守护进程)
  职责: 有状态核心服务，动态漂移于两节点之间吸取摸摸与零食
  状态: PID 1 —— 优先级最高，谁都 kill 不掉
```

</details>

<details open>
<summary><code>orion@cluster:~$ clusterctl topology</code></summary>

### 一、集群拓扑与核心设定

为了让“硬核运维感”经得起推敲，连网段都可以藏进巧思（采用合法私有网段 `10.5.20.0/24`）：

| 集群组件 | 对应身份 | 网络标识 / 进程名 | 职责与运行状态 |
| --- | --- | --- | --- |
| **VIP（虚拟漂移 IP）** | 你们的共同小家 | `10.5.20.1`（`home.local`） | 对外统一入口，无论谁在忙，家永远在线 |
| **Node-01（主/备节点）** | Orion（你） | `node-orion`（`10.5.20.11`） | 负责代码编译、Bug 修复、定时投喂任务调度 |
| **Node-02（主/备节点）** | WuPing（女朋友） | `node-wuping`（`10.5.20.12`） | 集群最高仲裁者（Quorum）、快乐负载均衡器 |
| **Core Daemon（核心守护进程）** | 小饼（宠物） | `bakes.service`（`PID 1`） | 有状态核心服务，动态漂移在 `orion` 与 `wuping` 之间吸取摸摸与零食 |

</details>

<details open>
<summary><code>orion@cluster:~$ cat /etc/keepalived/keepalived.conf</code></summary>

### 4. 双机热备与日常分工配置

用真实的高可用配置文件写出日常分工与权重优先级：

```nginx
vrrp_instance VI_FAMILY {
    state BACKUP              # 永远尊重 node-wuping 的最高决策权
    interface eth0
    virtual_router_id 52
    priority 100              # node-wuping priority = 200 (MASTER)
    advert_int 1

    virtual_ipaddress {
        10.5.20.1/24          # 共同的小家 VIP
    }

    track_script {
        check_bakes_happiness # 定时检查小饼是否吃饱开心
        check_dinner_menu     # 每日晚餐负载均衡调度
    }
}
```

</details>

---

<div align="center">

<code>orion@cluster:~$</code> <b>sudo shutdown -h now</b>

`shutdown: Operation denied —— 本集群 7×24 永不掉线 💞`

</div>
