![Cluster Banner](./banner.svg)

> `node-orion` & `node-wuping` always online
> `bakes.service` 小饼守护服务器

## `orion@cluster:~$` ./introduce.sh

<details open>
<summary><code>orion@cluster:~$ whoami</code></summary>

```text
node-orion (Orion · Node-01)
  职责: 代码编译 · Bug 修复
  状态: ACTIVE (running)

node-wuping (WuPing · Node-02)
  职责: Quorum
  状态: MASTER — priority 200

bakes.service (小饼)
  职责: 动态漂移于两节点之间吸取摸摸
  状态: PID 1 — Daemon
```
</details>

<details open>
<summary><code>orion@cluster:~$ cat /etc/keepalived/keepalived.conf</code></summary>

```nginx
vrrp_instance VI_FAMILY {
    state BACKUP                # 永远尊重 node-wuping 的最高决策权
    interface eth0
    virtual_router_id 52
    priority 100                # node-wuping priority = 200 (MASTER)
    advert_int 1

    virtual_ipaddress {
        10.5.20.1/24            # 共同的小家 VIP
    }

    track_script {
        check_bakes_happiness   # 定时检查小饼是否吃饱开心
        check_dinner_menu       # 每日晚餐负载均衡调度
    }
}
```
</details>
