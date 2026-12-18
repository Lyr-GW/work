# MindIE Motor Coordinator 共享负载账本 F128（128 位 CAS）设计文档

> **状态**：详细设计 · 待评审（尚未合入代码或执行 F128 实测压测）
> **基线参照**：
> - `master`：`ff0ffe6a`（Schema 5 / ABI 3，[layout.rs](https://gitcode.com/Ascend/MindIE-Motor/blob/ff0ffe6a570ee6743826b2c99956dbefab6ef7e7/motor/coordinator/workload_shm_rs/src/layout.rs#L64)、[lib.rs](https://gitcode.com/Ascend/MindIE-Motor/blob/ff0ffe6a570ee6743826b2c99956dbefab6ef7e7/motor/coordinator/workload_shm_rs/src/lib.rs#L374)）
> - `PR !1815`：`f3d80b96`（Decode KV 策略请求数校验分支，Schema 5 / ABI 4，[lib.rs](https://gitcode.com/Ascend/MindIE-Motor/blob/f3d80b96ef8cf91c98057abd560cf131a8ee0406/motor/coordinator/workload_shm_rs/src/lib.rs#L376)）
> - 关联缺陷与历史探索：[Issue #1148](https://gitcode.com/Ascend/MindIE-Motor/issues/1148)、[PR !2036](https://gitcode.com/Ascend/MindIE-Motor/merge_requests/2036)（槽位进程共享互斥锁实验分支 `d23aef51`）
> - 原设计参照：[coordinator_scheduler_rust.md](https://gitcode.com/Ascend/MindIE-Motor/blob/ff0ffe6a570ee6743826b2c99956dbefab6ef7e7/docs/zh/design/coordinator_scheduler_rust.md)

> [!IMPORTANT]
> **一句话核心设计**：给每个物理槽位的每一代账本分配单调递增的物理代次 `slot_tag`，并与 `VALID`、`BLOCKED`、`request_count`（`u32`）、`active_tokens`（`f64`）共同打包进一个 16 字节对齐的 `AtomicU128` 主账本。Worker 仅允许持原始凭据 `(shm_epoch, slot, slot_tag)` 通过**单次 128 位硬件 CAS** 联合提交负载与在途请求数——既从根源杜绝槽位复用串写与跨代误扣，又消除 `!1815` 的双 CAS 回滚窗口，同时保持多 Worker 高并发无锁吞吐。

---

## 1. 问题背景与历史缺陷剖析

### 1.1 系统角色与现状概述

MindIE Motor Coordinator 采用多进程 POSIX 共享内存（SHM）维护所有推理端点的实时负载账本：

- **Mgmt 进程（单写者）**：负责实例/端点生命周期管理（注册、下线、扩缩容、槽位复用）、熔断标记（`BLOCKED`）与成员快照发布（Header seqlock）。
- **Infer Worker 进程（多读者/多写者）**：批量读取共享内存快照为候选端点评分，选点后通过原子 CAS 累加负载（分配），请求完成后通过原子 CAS 扣减负载（释放）。

为控制共享内存体积，Mgmt 的 `writer.py` 采用**最低空闲槽位优先**（`_lowest_free_slot`）策略复用下线端点释放出的物理槽位，因此**同一个物理槽位地址在不同时间可能对应不同端点，或同一逻辑 ID 的不同实例生命周期**。

### 1.2 核心根因：身份校验（Key）与负载更新（Value）分离

在当前 `master`（[lib.rs#L374-L478](https://gitcode.com/Ascend/MindIE-Motor/blob/ff0ffe6a570ee6743826b2c99956dbefab6ef7e7/motor/coordinator/workload_shm_rs/src/lib.rs#L374)）中，`cas_add` 的执行流程为：

```text
1. 校验槽位身份 (instance_id, endpoint_id) 与 VALID
2. 校验逻辑 generation（u16，按 ID 对记录）
3. 校验 BLOCKED 标志位
4. 读取当前 active_tokens 并比对 expected
   ────────── 并发交错窗口：此处可能发生槽位删除与复用 ──────────
5. 仅对 active_tokens (AtomicU64) 执行 compare_exchange(cur, new_bits)
   ────────── 并发交错窗口：此处同样可能发生槽位复用 ──────────
6. 独立执行 request_count.fetch_add(1) 与 total_requests.fetch_add(1)
```

**关键矛盾在于：CAS 指令本身是原子的，但“身份/状态校验 + 负载写入 + 请求数更新”整条路径并非原子操作。** 硬件 CAS 只比较了 `active_tokens`（Value），并未把槽位身份与状态（Key）纳入原子比较范围。

典型分配串写时序如下（即便只有 1 个 Worker 与 1 个 Mgmt 并发交错也会触发）：

| 时序 | Worker（试图给 A 分配 +40） | Mgmt（成员变更） | Slot 物理账本状态 |
|---|---|---|---|
| T1 | 校验 A 的 `(iid, eid)`、`generation`、`BLOCKED` 全部通过 | — | 归属 A：`tokens = 0, rc = 0` |
| T2 | 读到 `cur = 0`，计算 `new = 0 + 40 = 40` | — | 归属 A：`tokens = 0, rc = 0` |
| T3 | Worker 被操作系统抢占 | 删除 A，并将同一物理槽位复用给 B | 归属 B：`tokens = 0, rc = 0` |
| T4 | 执行 `CAS(active_tokens, 0 -> 40)`，数值恰好匹配，**成功** | — | **归属 B：`tokens = 40`** |
| T5 | 继续执行 `request_count.fetch_add(1)`、`total_requests.fetch_add(1)` | — | **归属 B：`tokens = 40, rc = 1, total = 1`** |

由于 B 从未收到这笔发往 A 的请求，后续不会出现与之配对的释放操作，**这笔错误记账会长期残留在 B 的账本中**，持续扭曲调度选点与监控指标。原设计文档 §15 的 `R-2` 风险缓解（`generation` + `AcqRel` + 仅覆盖成员快照读取的 seqlock）无法关闭该窗口。

### 1.3 已确认并复现的 6 类并发一致性缺陷

| 缺陷类型 | 严重度 | 触发路径与根因 | 实际后果 |
|---|---|---|---|
| **分配负载串写** | 高 | 身份校验后、token CAS 前槽位复用给 B，且 A/B 当前负载位模式相同（如均为 0） | A 的 +40 写入 B，B 凭空多出永久漂移负载 |
| **释放负载串写** | 高 | `cas_sub_floor0` 内是无条件 `loop` 扣减，校验后槽位复用给 B | A 的延迟释放把 B 的正常负载（如 100）扣成 60 |
| **跨代同 ID 误扣** | 高 | 相同 `(iid, eid)` 删除后重加，释放端按当前身份查询新代次，旧请求延迟结束 | 新一代实例的负载被旧请求错误扣减 |
| **请求计数串写** | 中高 | token CAS 成功后、`request_count` / `total_requests` 更新前槽位被复用 | B 的 `tokens = 0`，但 `rc = 1, total = 1`，账本分裂 |
| **熔断窗口穿透** | 中 | `FLAG_BLOCKED` 检查通过后、token CAS 前 Mgmt 打开熔断 | 已熔断的故障端点仍被成功分配新请求 |
| **`!1815` 双 CAS 回滚风险** | 中高 | Decode KV 策略同时按 `active_tokens` 与 `request_count` 评分；`!1815` 先 CAS `tokens` 再 CAS `rc`，第二步失败时执行 `rollback_token_add` | 两次提交之间读者可见 `(新 tokens, 旧 rc)` 中间态；且回滚窗口若遇同 ID 重注册，按 ID 回滚可能误扣新代账本 |

### 1.4 复现实验证据（Issue #1148）

[Issue #1148](https://gitcode.com/Ascend/MindIE-Motor/issues/1148) 记录了 ARM64 环境下的真实复现基线实验：

- **实验构造**：4 个 Worker 持续仅向端点 A 发起分配，Mgmt 在同一物理槽位高频轮换 A 与 B，共执行 100,000 轮采样。
- **复现结果**：
  - 观察到 B 出现负载异常（串写）：**24,734 次**
  - 观察到 B 出现请求计数异常：**24,954 次**（两项存在重叠）
- **说明**：该实验刻意放大了槽位复用频率以稳定复现缺陷，不能直接等同于生产环境触发概率，但证明该竞态在真实多进程 ARM64 环境中客观存在且后果严重。

### 1.5 方案演进：为何放弃槽位互斥锁与 64 位量化，最终收敛至 F128

在确认问题后，团队先后评估并部分验证了多种修复路线：

1. **槽位级进程共享互斥锁（PR `!2036` / 方案三）**：
   使用 `pthread_mutex_t`（`PTHREAD_PROCESS_SHARED`）保护整个“校验 + 更新”临界区，确实能解决串写问题。但在 Linux ARM64（8 vCPU）真实 Rust Release 共享内存微基准测试中（所有 Worker 竞争同一槽位，每次操作包含读取 + 分配 40 + 释放 40，每组 5 轮取中位数，对比 `master 98b45ebe` 与 `PR !2036 d23aef51`），热点竞争出现显著性能劣化：

   | 场景（Worker : Slot） | 指标 | `master` 原始 CAS | `PR !2036` 槽位互斥锁 | 变化幅度 |
   |---|---|---:|---:|---:|
   | **极端热点 1:1** | 吞吐（ops/s） | 12,275,247 | 9,587,764 | **-21.9%** |
   | **极端热点 4:1** | 吞吐（ops/s） | 3,191,521 | 956,450 | **-70.0%** |
   | **极端热点 4:1** | P99 / P99.9 延迟 | 5.12 μs / 9.22 μs | 36.86 μs / 114.69 μs | **7.2× / 12.4×** |
   | **极端热点 32:1** | 吞吐（ops/s） | 1,824,644 | 440,563 | **-75.9%** |
   | **极端热点 32:1** | P99 / P99.9 延迟 | 18.94 μs / 6.03 ms | 151.55 μs / 14.94 ms | **8.0× / 2.5×** |
   | **1 ms 间隔 4:1** | P99 / P99.9 延迟 | 2.94 μs / 23.55 μs | 5.76 μs / 88.06 μs | **2.0× / 3.7×** |
   | **1 ms 间隔 32:1** | P99 / P99.9 延迟 | 1.86 μs / 17.41 μs | 6.14 μs / 155.65 μs | **3.3× / 8.9×** |

   > [!NOTE]
   > 上述数据为 Rust 共享内存账本微基准（不含 Python 调度、网络与推理），不能直接推导整个 Coordinator 吞吐下降 75.9%，但它清楚地表明：**把临界区扩大到互斥锁会同时付出“锁排队/抢占阻塞”与“锁内发现过期仍需重选”的双重成本**，且存在持锁进程异常退出后的锁恢复复杂度。

2. **64 位压缩打包无锁方案（方案 F64）**：
   尝试将 `tag (16 bit) + BLOCKED (1 bit) + request_count (15 bit) + active_tokens (32 bit 量化整数)` 压入单个 `AtomicU64`。但存在硬伤：
   - **负载范围与精度受限**：[workload_calculator.py](https://gitcode.com/Ascend/MindIE-Motor/blob/ff0ffe6a570ee6743826b2c99956dbefab6ef7e7/motor/coordinator/domain/workload_calculator.py#L45) 同时包含真实 token 数、前缀命中差值、Prefill 小数估值、Decode 请求体长度与 Encode 多媒体分值。即便单请求为 $2^{20}$（1M 上下文），4,096 个在途请求之和即达 $2^{32}$，直接溢出 `u32`；量化也会引入取整误差。
   - **在途请求数与代次过窄**：15 位 `request_count` 上限仅 32,767；16 位 `tag`（仅 65,535 代）存在高频复用的回绕风险；累计指标字也只剩 48 位。

3. **综合选型对比与最终收敛（F128）**：

| 对比维度 | `master` (64-bit CAS) | `PR !1815` (双 CAS + 回滚) | `PR !2036` (槽位互斥锁) | F64 (64-bit 打包量化) | **F128 (128-bit 联合 CAS)** |
|---|---|---|---|---|---|
| 防止槽位复用串写 | ❌ 否 | ❌ 否 | ✅ 是 | ✅ 是（受限 16 位 tag） | **✅ 是（30 位 `slot_tag` + `VALID`）** |
| 防止跨代误扣 | ❌ 否 | ❌ 否 | 🟡 需配合凭据 | ✅ 是（凭据绑定） | **✅ 是（不可变 `TicketCore`）** |
| 负载与请求数联合原子提交 | ❌ 分离 | ❌ 双 CAS 需回滚 | ✅ 锁内一致 | ✅ 单次 64-bit CAS | **✅ 单次 128-bit CAS** |
| 熔断与分配原子互斥 | ❌ 分离 | ❌ 分离 | ✅ 锁内一致 | ✅ 纳入 CAS | **✅ `BLOCKED` 纳入主账本 CAS** |
| 保留 `f64` 精度与 `u32` 请求数 | ✅ 是 | ✅ 是 | ✅ 是 | ❌ 需量化且仅 15 位计数 | **✅ 完整保留 `f64` + `u32` + `u64`** |
| 多 Worker 热点无锁并发 | ✅ 无锁 | ✅ 无锁（但含回滚） | ❌ 热点 P99 劣化 7–8× | ✅ 无锁 | **✅ 无锁（无需回滚分支）** |
| 平台前提 | 64-bit 原子 | 64-bit 原子 | POSIX 跨进程 mutex | 64-bit 原子 | **无锁 128-bit 原子（ARM64 / x86_64 CX16）** |

---

## 2. F128 核心设计思想

### 2.1 账本全局唯一身份模型：`(shm_epoch, slot, slot_tag)` 三元组与 Endpoint 映射

在共享内存中，**“一份账本生命周期”**指某个端点从**注册进物理槽位**到**下线/槽位失效**为止的一整段独立记账周期。即使同一个 `(instance_id, endpoint_id)` 下线后再重新上线，它在账本层面也是全新的生命周期，旧请求绝不能写入或扣减新账本。

F128 严格区分**逻辑端点身份**与**物理账本身份**：

- **Endpoint `(instance_id, endpoint_id)`（逻辑身份）**：表达“推理请求最终发给谁”，在实例重启或重注册时**可以重复**，不进入 128 位硬件 CAS 比较。
- **`(shm_epoch, slot, slot_tag)`（物理账本全局唯一身份三元组）**：全局单调、永不复用，三者缺一不可：

| 组成字段 | 位宽与来源 | 回答的问题 | 变化时机 | 若缺失会出现的漏洞 |
|---|---|---|---|---|
| **`shm_epoch`** | 128 位非零随机数（Header） | **哪一块共享内存？** | 仅在创建新共享段时生成；同段存续期间只读不变 | 同名共享段销毁重建后，新段 Slot 1 的 `slot_tag` 重新从 1 开始，残留旧凭据 `(Slot 1, tag=1)` 可能撞写进新段 |
| **`slot`** | 32 位槽号（数组下标） | **这段内存里的哪个物理槽位？** | 固定定位到 64 B 槽位地址（`128 + slot × 64`） | 无法确定 CAS 目标地址；且各槽位的 `slot_tag` 独立递增，不同槽可能同时处于相同 `tag` |
| **`slot_tag`** | 30 位无符号整数（嵌入 `ledger` / `stats`，0 保留，有效 $1 \sim 2^{30}-1$，约 10.7 亿代） | **该物理槽位当前是第几代账本？** | 仅当该槽位新分配、被其他端点复用或同 ID 换新实例时 `+1`；普通负载加减、快照刷新、熔断恢复均不变 | 退化为 `master` 老问题：同一槽位从 A 复用给 B 或 A 下线重连时，旧写入/延迟释放会串写或误扣新账本 |

> **直观类比**：可把 `(shm_epoch, slot, slot_tag)` 类比为酒店记账凭证中的 **`(大楼编号, 房间号, 第几任住客)`**——拆旧楼原址建新楼会换大楼编号（`shm_epoch`），房间号固定（`slot`），每换一任住客或老住客退房后再次入住都会递增任次（`slot_tag`）。Worker 选点与分配得到的 `AllocationGuard` / `TicketCore` 绑定了这三个维度：操作入口核对 `shm_epoch`、按 `slot` 寻址、再由硬件 128 位 CAS 原子校验 `slot_tag`，确保只能写入当初选中的那一代账本。

![Endpoint 与 Slot 映射及 slot_tag 代次演变](./images/endpoint_slot_map.png)

> **图 1 说明**：横向看某一时刻集群中各端点到物理槽位的映射，纵向看单个物理槽位（Slot 1）的代次演化。Slot 0（端点 C，tag=7）与 Slot 2（端点 D，tag=23）保持稳定不变；只有发生删除与复用的 Slot 1 推进 `slot_tag`。

| 阶段 | Slot 1 当前映射 | 持有旧凭据 `(Slot 1, tag = 100)` 的写入结果 |
|---|---|---|
| 01 初始分配 | Endpoint A，`VALID=1, tag=100` | 身份匹配，进一步校验 `BLOCKED` 与评分期望值 |
| 02 删除 A | 空闲墓碑，`VALID=0, tag=100` | `VALID=0` 直接拒绝所有旧分配与旧释放 |
| 03 B 注册复用 | Endpoint B，`VALID=1, tag=101` | `tag 100 ≠ 101` 拒绝写入，阻止 A 给 B 错加 40 |
| 04 B 下线，A 回归 | 同 ID 的 A，`VALID=1, tag=102` | `tag 100 ≠ 102`，即使 `(iid, eid)` 完全相同也拒绝，阻止旧释放误扣新 A |

### 2.2 `slot_tag` 与原 `generation` 的区别

`slot_tag` 与 `master` 现有的 `generation` **不是等价概念，核心差别在于绑定维度不同**：

- 原 **`generation`**（见 [writer.py#L188](https://gitcode.com/Ascend/MindIE-Motor/blob/ff0ffe6a570ee6743826b2c99956dbefab6ef7e7/motor/coordinator/scheduler/runtime/workload_shm/writer.py#L188) 的 `self._generation.get((iid, eid), -1) + 1`）是**逻辑端点维度**的代次，按 `(instance_id, endpoint_id)` 分别计数。
- 新增 **`slot_tag`** 是**物理槽位维度**的代次，按物理 `slot` 下标严格单调递增。

正因如此，**即便把原 `generation` 塞进 128 位 CAS，也防不住不同端点间的槽位复用串写**。以物理槽位 Slot 1 经历“A 上线 → A 下线 → B 复用 → B 下线 → A 回归”为例：

| 阶段 | Slot 1 当前归属 | 原 `generation`（按逻辑端点 ID 记） | 新 `slot_tag`（按物理槽位记） |
|---|---|---|---|
| 01 A 首次上线 | Endpoint A | `0`（A 的第 1 次） | `100` |
| 02 A 下线 | 空闲（`VALID=0`） | — | `100`（保留历史） |
| **03 B 首次上线复用 Slot 1** | **Endpoint B** | **`0`（B 的第 1 次，数值没变！）** | **`101`（严格 `+1`）** |
| 04 B 下线，A 重新上线 | Endpoint A | `1`（A 的第 2 次） | `102`（严格 `+1`） |

可见在第 01 步到第 03 步中，A 与 B 均为首次注册，`generation` 都是 `0` 且物理槽号都是 `1`，换主时不会变号；而 `slot_tag` 无论新进来的是新端点 B 还是重连回来的老端点 A，都会严格 `+1`，从而**同时拦截“A→B 换主”和“A→A 同 ID 重建”两类串写与误扣**。

| 对比维度 | 原 `generation`（`master`） | 新 `slot_tag`（F128） |
|---|---|---|
| **绑定与计数对象** | 逻辑端点 `(instance_id, endpoint_id)` | 物理槽位 `slot` |
| **防 A→B 槽位复用串写** | ❌ A、B 首次上线均为 `0`，无法区分 | ✅ 物理槽位换主必 `+1`，直接拦截 |
| **防 A→A 同 ID 跨代误扣** | 🟡 理论上 `+1`，但依赖进程内字典，Mgmt 重启会丢失 | ✅ 必 `+1`，且持久保存在 SHM 槽位本身 |
| **是否纳入硬件 CAS** | ❌ 独立 `u16` 非原子字段，CAS 前单独读取 | ✅ 嵌入 128 位 `ledger`（位 96–125）与 `stats`（位 64–93），随主账本整字 CAS |
| **位宽与历史保留** | `u16`（最大 65,535），依赖 `writer.py` 内存字典 `_generation` | **30 位**（约 10.7 亿代，禁止回绕，耗尽停用该槽），删除置 `VALID=0` 时留存最后 `tag`，Mgmt 重启可直接从共享段恢复 |

> [!TIP]
> **F128 为何仍保留 `generation` 字段？**
> F128 在 `role_gen` 高 32 位保留并扩宽了 `generation: u32`，但将其角色彻底降级为**接口兼容与运维诊断统计**（记录某逻辑端点上下线次数），**不再参与并发安全裁决**；所有跨代隔离与 CAS 校验统一由 `slot_tag` 承担。

### 2.3 `slot_tag` 如何根治槽位复用串写

![槽位复用时 master 与 F128 的写入结果对比](./images/slot_tag.png)

> **图 2 说明**：Worker 选点时保存 A 的原始凭据 `(Slot 1, tag=100)` 与期望值。当 Mgmt 删除 A 并把 Slot 1 复用给 B（`tag=101`）后：
> - **`master`**：CAS 只比对 `active_tokens == 0`，匹配成功，把 +40 错误写入 B。
> - **`F128`**：CAS 对完整 128 位主账本（含 `VALID`、`BLOCKED`、`slot_tag`、`request_count`、`active_tokens`）做整字比较；期望字的 `tag=100` 与当前字的 `tag=101` 不一致，硬件 CAS 原子失败，B 的账本丝毫不受影响，Worker 返回 `STALE_SLOT` 后刷新成员并重新选点。
> - 若 Worker 的 CAS 恰好在 Mgmt 失效旧槽位之前成功，则提交发生在旧代次内，随后 Mgmt 将旧槽位失效并以新 `tag=101` 初始化 B，旧值不会泄漏到 B。

### 2.4 从独立写入到 128 位联合提交

![!1815 两次独立 CAS 与 F128 一次联合 CAS 的可见性对比](./images/cas_commit.png)

> **图 3 说明**：两种方案的算术结果相同（`tokens: 100 → 140`，`rc: 3 → 4`），但**对外可见的线性化提交点**截然不同：
> - **`master` / `!1815`**：两次独立原子操作之间存在不可消除的分裂窗口，其他 Worker 可能读到 `(140, 3)` 的半更新态；`!1815` 在第二次 `request_count` CAS 失败后还必须执行 `rollback_token_add` 撤回第一次写入，引入额外竞争与回滚误扣风险。
> - **`F128`**：把所有强一致字段装进一个 128 位字（`1 + 1 + 30 + 32 + 64 = 128 bit`）：
>   $$\underbrace{1\text{ bit}}_{\text{VALID}} + \underbrace{1\text{ bit}}_{\text{BLOCKED}} + \underbrace{30\text{ bit}}_{\text{slot\_tag}} + \underbrace{32\text{ bit}}_{\text{request\_count (u32)}} + \underbrace{64\text{ bit}}_{\text{active\_tokens (f64)}} = 128\text{ bit}$$
>   整字读取只能看到 `(100, 3)` 或 `(140, 4)`；CAS 失败时主账本**零修改**，彻底消除回滚分支。累计指标 `total_requests` 独立存放，允许短暂滞后且携带同一 `slot_tag` 防止跨代误加。

---

## 3. 与 `master` 现状的全方位对比

### 3.1 架构与并发机制对比总表

| 维度 | `master` 现状（Schema 5 / ABI 3） | `PR !1815`（Schema 5 / ABI 4） | **F128 设计方案（新 Schema / 新 ABI）** |
|---|---|---|---|
| **主账本原子位宽** | 64-bit (`active_tokens`) + 32-bit (`rc`) + 8-bit (`flags`) 分离 | 同 `master`，`rc` 由 `fetch_add` 改为 32-bit CAS | **128-bit (`AtomicU128`) 联合主账本** |
| **身份防串写机制** | 逻辑 `generation` (u16)，且仅在 CAS 前单独检查 | 同 `master` | **物理 `slot_tag` (30-bit) + `VALID` 嵌入主账本 CAS** |
| **共享段实例隔离** | 无（同名 SHM 重建无法区分） | 无 | **128-bit `shm_epoch`，跨段重建即失效** |
| **熔断一致性** | 独立 `AtomicU8` flags，检查与 CAS 之间有穿透窗口 | 同 `master` | **`BLOCKED` 位嵌入主账本，分配 CAS 原子校验；Mgmt 位操作保活计数** |
| **负载与请求数一致性** | 异步分离，中间态可见，可跨槽位串写 | 双 CAS，失败需 `rollback_token_add` 回滚 | **单次整字 CAS 联合提交，无中间态、无回滚分支** |
| **累计指标 (`total_requests`)** | 独立 `AtomicU64::fetch_add(1)`，无代次校验 | 同 `master` | **独立 `AtomicU128`（`slot_tag` + `u64`），按原 tag CAS，切代即停** |
| **释放路径凭证** | 按当前 `(iid, eid, generation)` 查找并无条件扣减 | 同 `master` | **不可变 `TicketCore(SlotRef, delta_bits)`，仅扣原代次，禁止重绑新代** |
| **Decode KV `count` 校验** | 不支持 | 独立 32-bit CAS，失败回滚负载 | **通过 `AllocationGuard.check_count` 开关按策略统一纳入同一次 128-bit CAS** |
| **无竞争原子更新次数** | 分配 3 次 / 释放 2 次 | 分配 3 次（冲突时 +1 回滚）/ 释放 2 次 | **分配 2 次（ledger + stats）/ 释放 1 次（仅 ledger）** |
| **元数据并发读写安全** | 非原子读写 `iid`/`eid`/`role`/`gen` | 同 `master` | **2 × 对齐 `AtomicU64` + 成员快照 seqlock，消除数据竞争** |
| **Python 侧共享段写入** | 允许 Python 直接 `struct.pack` | 同 `master` | **仅允许 Rust 读写原子字，Python 仅接收解包副本，禁止直接写活跃段** |
| **内存对齐与缓存行** | 32 B / 槽（2 个槽位共享 1 条 64 B cache line，易伪共享） | 同 `master` | **64 B / 槽且按 64 B 对齐（1 槽 = 1 条 cache line，降低相邻热点干扰）** |

### 3.2 热路径操作逐项对比

| 操作路径 | `master` 现状 | **F128 设计** |
|---|---|---|
| **批量评分读取** | `load_entries` 遍历 32 B 槽，逐字段分别 atomic load，连带读取评分不需要的 `total_requests` | `read_scores` 校验偶数 `sequence`，读取 `ids`、`role_gen` 与整字 `ledger`（跳过 `stats`），返回 32 B `ScoreEntry`（下标保留物理槽号） |
| **请求分配** | `cas_add` 依次验身份 → 验 gen → 验 BLOCKED → CAS tokens → `fetch_add(rc)` → `fetch_add(total)` | `try_allocate` 接收不可变 `AllocationGuard`，验证 `shm_epoch`/`slot`/`VALID`/`tag`/`BLOCKED`/`expected_tokens`（及可选 `expected_count`），一次 128-bit CAS 联合写入 `tokens+delta` 与 `rc+1`；成功后按原 `tag` 更新 `stats` 并返回 `TicketCore` |
| **请求释放** | `cas_sub_floor0` 验身份/gen 后无限循环 CAS 扣 tokens，再循环 CAS 扣 `rc` | `release` 持原 `TicketCore` 核对 `shm_epoch` 与 `slot_tag`（允许 `BLOCKED=1`，拒绝 `VALID=0` 或异代），一次 128-bit CAS 联合扣减 `max(0, tokens - delta)` 与 `rc - 1` |
| **实例熔断 / 恢复** | Mgmt 对 `AtomicU8` flags 执行位修改，无法阻断已越过校验的分配 CAS | Mgmt 对完整 `ledger` 执行 128-bit 原子位操作（OR/AND `BLOCKED` 位），保留所有并发 `tokens`/`rc`；打开熔断立即阻断后续或正在重试的分配 CAS，不阻断已有请求释放 |
| **槽位删除与复用** | Mgmt 更新 seqlock 并覆盖写槽位字段，删除不保留物理槽位历史代次 | Mgmt 预检 → 置 `sequence` 奇数 → 原子写 `VALID=0` 墓碑（保留最后 `tag`）→ `tag += 1` → 初始化新 `stats(tag, 0)` → 更新元数据字 → 原子发布有效 `ledger` → 恢复 `sequence` 偶数 |

---

## 4. 数据结构对比与 F128 内存布局设计

![master 32B 与 F128 64B 槽位结构及主账本 128 位段对比](./images/layout_change.png)

> **图 4 说明**：上两行按字节偏移展示单个槽位在 `master`（32 B）与 `F128`（64 B）中的布局演进；末行按位号（高位在左、低位在右）展示 F128 主账本 `AtomicU128` 的 5 个位段划分。绿色区域由所有 Worker 与 Mgmt 共同以 128 位原子指令维护，黄色区域仅服务累计指标。

### 4.1 SHM Header 对比：`master` (64 B) vs `F128` (128 B)

目标平台选定 **Linux 小端 ARM64 与 x86_64**。所有偏移从 0 开始，首槽按 64 字节对齐。

| 段内偏移（字节） | `master` Header (64 B) | **F128 Header (128 B)** | 变化与读写语义 |
|---|---|---|---|
| `0..7` | `magic: u32`, `schema: u16`, `pad: u16` | `magic: u32`, `schema: u16`, `pad: u16` | 分配独立新 `SCHEMA_VERSION`；创建时先置无效 `magic`，初始化完成后原子发布 |
| `8..15` | `sequence: i64` | `sequence: i64` | 保留成员快照 seqlock：奇数 = Mgmt 写窗口，偶数 = 稳定可读 |
| `16..23` | `entry_count: u32`, `max_entries: u32` | `entry_count: u32`, `max_entries: u32` | `entry_count` 为扫描上界（允许中间空洞）；`max_entries` 为物理容量 |
| `24..39` | `instance_version: u64`, `heartbeat: u64` | `instance_version: u64`, `heartbeat: u64` | 成员版本与存活检测，不充当账本身份 |
| `40..63` | `prefill_seq`, `decode_seq`, `hybrid_seq` (各 `u64`) | `prefill_seq`, `decode_seq`, `hybrid_seq` (各 `u64`) | 保持原角色刷新语义 |
| `64..79` | *(无，此处已是 Slot 0)* | **新增 `epoch_lo: u64`, `epoch_hi: u64`** | 合成 128 位非零 `shm_epoch`（建议 OS CSPRNG 生成，失败则中止创建；重连有效段沿用原 epoch，严禁用 PID/段名代替） |
| `80..87` | *(无)* | **新增 `header_bytes: u32`, `slot_bytes: u32`** | 固定 `128`、`64`，Worker attach 时强校验 |
| `88..95` | *(无)* | **新增 `ledger_mode: u32`, `feature_bits: u32`** | 声明 `ATOMIC128` 模式与协议能力位，遇未知必要能力拒绝连接 |
| `96..127` | *(无)* | **新增 `reserved: [u8; 32]`** | 创建时清零，保证 Slot 0 起始于 128 B（64 B 整数倍对齐） |

**共享内存容量与对齐对比（默认 `max_entries = 10,240`）**：

| 计算项 | `master` (Schema 5) | **F128** | 备注 |
|---|---:|---:|---|
| 段总大小（容量 $N$） | $64 + 32 \times N$ | $128 + 64 \times N$ | 映射前检查乘加溢出与文件实际尺寸 |
| 默认容量 $N = 10,240$ 总字节 | **327,744 B** (~320 KiB) | **655,488 B** (~640 KiB) | 增加 320 KiB 映射空间，换取 64 B cache line 隔离与 16 B 原子对齐 |
| Slot 0 / Slot 1 相对段首偏移 | 64 B / 96 B | 128 B / 192 B | 每一槽首地址恒为 64 的倍数 |
| Slot 1 主账本原子字地址 | 112 B（8 B 对齐） | **208 B（16 B 对齐，$208 \bmod 16 = 0$）** | 所有槽位 `ledger` 均满足 16 B 自然对齐 |
| Slot 1 累计指标原子字地址 | 120 B（8 B 对齐） | **224 B（16 B 对齐，$224 \bmod 16 = 0$）** | 所有槽位 `stats` 均满足 16 B 自然对齐 |

> [!NOTE]
> `entry_count` 缩容仅缩小扫描上界，**绝不截断共享段物理大小**，以保留段尾所有曾用槽位的 `slot_tag` 历史，防止后续扩容重新复用尾槽时出现 `slot_tag` 重置。

### 4.2 Per-Slot 槽位字段迁移对比：`master` (32 B) vs `F128` (64 B)

| 字段 | `master` 槽内偏移与类型 | **F128 槽内位置与类型** | 变更说明与写入者 |
|---|---|---|---|
| `instance_id` | `0..3` · `i32`（非原子） | `0..3` · 合并入 `ids: AtomicU64` 低 32 位 | Mgmt 在 seqlock 窗口内原子写 |
| `endpoint_id` | `4..7` · `i32`（非原子） | `4..7` · 合并入 `ids: AtomicU64` 高 32 位 | 与 `instance_id` 同一 64 位字原子发布 |
| `role` | `8` · `u8`（非原子） | `8` · `role_gen: AtomicU64` 低 8 位 | 角色编码（P=0/D=1/U=2/E=3）不变 |
| `flags` (`VALID`/`BLOCKED`) | `9` · `AtomicU8` | **`ledger` 位 127 (`VALID`)、位 126 (`BLOCKED`)** | 移除独立 flags；Mgmt 置位，Worker CAS 严格校验并保留 |
| `generation` | `10..11` · `u16`（非原子） | `12..15` · `role_gen: AtomicU64` 高 32 位 (`u32`) | 扩为 `u32`（上限饱和并告警），保留按 ID 对的逻辑代次仅供兼容/诊断，不参与并发身份裁决 |
| 预留字节 | *(无)* | `9..11` · `role_gen` 中间 24 位 | 固定写零 |
| `request_count` | `12..15` · `AtomicU32` | **`ledger` 位 64..95 (`u32`)** | 迁入主账本，与 `active_tokens` 一次 CAS 联合提交 |
| `active_tokens` | `16..23` · `AtomicU64` (`f64` bits) | **`ledger` 位 0..63 (`f64` bits)** | 完整保留 `f64` 位模式语义；必须整字 128 位读写，严禁 64 位局部窄访问 |
| **`slot_tag`** | *(无)* | **`ledger` 位 96..125 及 `stats` 位 64..93 (30-bit)** | **新增物理槽位代次**，Mgmt 递增，两处发布同一值，耗尽时停止复用该槽 |
| `total_requests` | `24..31` · `AtomicU64` | **`stats` 位 0..63 (`u64`)** | 移至独立 `AtomicU128`，带 `slot_tag` CAS 递增，上限饱和不向 `tag` 进位 |
| 缓存行填充 | *(无)* | `48..63` · `[u8; 16]` | 补足 64 B，对齐单条缓存行，不参与评分与 CAS |

### 4.3 Rust 内存定义与 128 位打包规则

目标路径：`motor/coordinator/workload_shm_rs/src/layout.rs`。**严禁其他代码以 32/64 位窄原子或普通指针访问 `ledger` 和 `stats` 内部局部字段。**

```rust
use core::sync::atomic::AtomicU64;
use portable_atomic::AtomicU128;

#[repr(C, align(64))]
pub struct SlotF128 {
    pub ids: AtomicU64,      // offset  0: instance_id (low 32) | endpoint_id (high 32)
    pub role_gen: AtomicU64, // offset  8: role (u8) | reserved (24b) | generation (u32)
    pub ledger: AtomicU128,  // offset 16: 主账本唯一提交点（16-byte aligned）
    pub stats: AtomicU128,   // offset 32: 累计指标（16-byte aligned）
    pub padding: [u8; 16],   // offset 48: cache-line 填充
}

const _: () = assert!(core::mem::size_of::<SlotF128>() == 64);
const _: () = assert!(core::mem::align_of::<SlotF128>() == 64);
```

**位段打包与解包规则**：

| 原子字 | 高位 → 低位布局 | 打包表达式与算术约束 |
|---|---|---|
| `ledger` | `VALID[127]` \| `BLOCKED[126]` \| `slot_tag[125:96]` \| `request_count[95:64]` \| `tokens_bits[63:0]` | `((valid as u128) << 127) \| ((blocked as u128) << 126) \| ((tag as u128) << 96) \| ((rc as u128) << 64) \| (tokens_bits as u128)`<br>**禁止对整字直接做整数加减**；必须先解出低 64 位为 `f64` 运算（拒绝 NaN/Inf/负数，`-0.0` 归一为 `+0.0`），校验 `rc.checked_add(1)` 不溢出后再重新打包 |
| `stats` | `reserved[127:94]` (恒为 0) \| `slot_tag[93:64]` \| `total_requests[63:0]` | `((tag as u128) << 64) \| (total as u128)`<br>仅分配成功后 `checked_add(1)`，到达 `u64::MAX` 时饱和并告警，严禁向 `slot_tag` 进位；释放不减，新代清零 |

**具体 128 位十六进制打包样例**（Slot 1 中端点 A：`VALID=1, BLOCKED=0, tag=100 (0x64)`，每 32 位一组，高位在左）：

```text
A 分配前 (rc=3, tokens=100.0):  80000064  00000003  40590000  00000000
A 增加40 (rc=4, tokens=140.0):  80000064  00000004  40618000  00000000
A 下线墓碑 (VALID=0, tag=100):  00000064  00000000  00000000  00000000
B 复用新代 (VALID=1, tag=101):  80000065  00000000  00000000  00000000
```

### 4.4 Rust ↔ Python FFI 交换结构与入口对比

在 `master` 中，Rust `LoadedEntry`（[lib.rs#L40](https://gitcode.com/Ascend/MindIE-Motor/blob/ff0ffe6a570ee6743826b2c99956dbefab6ef7e7/motor/coordinator/workload_shm_rs/src/lib.rs#L40)）与 Python `_LoadedEntry`（[native.py#L68](https://gitcode.com/Ascend/MindIE-Motor/blob/ff0ffe6a570ee6743826b2c99956dbefab6ef7e7/motor/coordinator/scheduler/runtime/workload_shm/native.py#L68)）强耦合于 SHM 32 B 槽位步长（存在编译期断言 `size_of::<LoadedEntry>() == ENTRY_SIZE`）。

F128 **彻底解耦“共享内存物理布局（64 B）”与“跨语言交换视图”**，所有 FFI 结构采用 `#[repr(C)]`、自然 8 B 对齐、显式填充、不传递 Rust `Option` 或原生 `u128`：

| 建议 FFI 结构 | 大小 | 字段顺序与偏移 | 用途与约束 |
|---|---:|---|---|
| **`ScoreEntry`** | 32 B | `0 iid:i32`, `4 eid:i32`, `8 role:u8`, `9 flags:u8`, `10 reserved:u16`, `12 generation:u32`, `16 slot_tag:u32`, `20 rc:u32`, `24 tokens_bits:u64` | 评分路径批量返回副本（跳过 `stats`）。`flags` 从 `ledger` 还原（`BLOCKED=1, VALID=2`）。**数组下标即物理槽号**，禁止在返回前压缩空洞 |
| **`MetricEntry`** | 40 B | `0 score:ScoreEntry`, `32 total_requests:u64` | 仅监控与诊断路径使用。若 `ledger.tag != stats.tag` 则重读，重试耗尽丢弃该样本 |
| **`SlotRef`** | 24 B | `0 epoch_lo:u64`, `8 epoch_hi:u64`, `16 slot:u32`, `20 slot_tag:u32` | 唯一标识一代物理账本；`slot_tag` 高 2 位必须为 0 |
| **`AllocationGuard`** | 40 B | `0 slot_ref:SlotRef`, `24 expected_tokens_bits:u64`, `32 expected_count:u32`, `36 check_count:u32` | 评分排序时固定生成。`check_count=0` 表示忽略 `expected_count`（避免把 `0` 个请求误判为不校验） |
| **`TicketCore`** | 32 B | `0 slot_ref:SlotRef`, `24 delta_bits:u64` | 分配成功后返回的不可变释放凭据；释放只认原始 `TicketCore`，禁止重查新代次 |

**新增版本化 C ABI 入口**：

| 入口族 | 输入 / 输出 | 契约要点 |
|---|---|---|
| `capabilities` / `attach` | ABI、段名 → 句柄、`shm_epoch`、布局与原子能力 | 强制校验 `magic`、`schema`、`header_bytes`/`slot_bytes`、`ledger_mode`、`AtomicU128::is_lock_free()`、文件大小与 16 B 对齐 |
| `read_scores` / `read_metrics` | 句柄、输出缓冲、容量 → 批次头（epoch/version/entry_count）、条目数 | 容量不足返 `NO_SPACE`；成员快照 seqlock 冲突则重读，绝不返回半份快照 |
| `try_allocate` | 句柄、`AllocationGuard`、`delta_bits` → 状态、当前 `ScoreEntry`、成功时 `TicketCore` | CAS 前完成所有参数与输出区校验；**主账本提交成功后，不得因 `stats` 或本地缓存异常返回可重分配错误** |
| `release` | 句柄、`TicketCore` → 状态、当前 `ScoreEntry` | 仅在原映射与原 `slot_tag` 上整字扣减；失效凭据不得重新绑定 |
| `publish_membership` / `set_blocked` | Mgmt 句柄、槽位变更计划或 `(instance_id, blocked)` → 状态 | 仅 Mgmt 可调用；写窗口前预检容量、重复身份与 `slot_tag` 余量 |

### 4.5 调度层与请求管理层对象变更

| 新增/调整对象 | 所在模块 | 核心内容与生命周期 |
|---|---|---|
| **`ScoredCandidate`** | `scheduler_client.py` / `decode_kv_request.py` | 携带 `(instance, endpoint, score, member_version, AllocationGuard)`；策略回退（如 Decode KV 回退普通策略）时必须重新生成，禁止提交前用最新缓存覆盖旧期望值 |
| **`AllocationResult`** | `scheduler_client.py` → `router` | 替代原内部三元组，承载 `(instance, endpoint, committed_workload, AllocationTicket)`；原生提交成功后立即构建 |
| **`AllocationTicket`** | `domain/scheduling.py` | 不可变对象：包含 `TicketCore` + 本地诊断关联字段 `(req_id, attempt_seq, role, iid, eid, alloc_op_id)`；防止 `Workload` 复制/取负时丢失账本身份 |
| **`AllocationRecord`** | `domain/request_manager.py` | 将原并行的 workload 与 owner 记录收束为单份 `AllocationRecord(workload, ticket, state)`，由进程内锁管理；按 `(req_id, attempt_seq, role)` 隔离不同重试，旧完成事件不得误删新重试记录 |
| **`UpdateWorkloadParams`** | `domain/scheduling.py` | F128 释放新增必填 `ticket`，实际扣减量取自 `TicketCore.delta_bits`；拒绝无票释放，杜绝退回“按当前 ID 查代次” |

**本地凭据状态机（保证单 Worker 内不重复扣减、不静默丢票）**：

```mermaid
stateDiagram-v2
    [*] --> Candidate: 评分生成 ScoredCandidate + Guard
    Candidate --> Unregistered: try_allocate 主账本 CAS 成功，获 Ticket
    Unregistered --> ACTIVE: RequestManager 登记成功
    Unregistered --> Compensating: 登记前取消或失败
    Compensating --> DONE: 持票者执行一次补偿释放
    ACTIVE --> RELEASING: 正常完成 / 异常清理 / 残留回收（先认领后删）
    RELEASING --> DONE: release 返回 OK 或确认 STALE_SLOT / STALE_EPOCH
    RELEASING --> ACTIVE: 确认未提交且可重试
    RELEASING --> UNKNOWN: 结果未知（保留凭据并告警，不盲目重放）
```

---

## 5. 并发协议：Worker 热路径与 Mgmt 管理面

### 5.1 Worker 读取与分配协议

1. **固定映射与稳定快照**：固定句柄与共享映射生命周期（整个调用期间禁止 unmap 或切换到同名新段）。在偶数 `sequence` 下批量原子加载 `ids`、`role_gen` 与整字 `ledger`，复核 `sequence`、`instance_version` 与 `entry_count` 一致后再构建 `ScoredCandidate`（含 `AllocationGuard`）。
2. **参数与身份前置检查**：`try_allocate` 核对 `shm_epoch`、槽位范围、输入 `delta`（有限且非负，`-0.0` 归一 `+0.0`）以及当前槽位 `ledger` 的 `VALID=1`、`slot_tag == guard.slot_tag`、`BLOCKED=0`。
3. **期望值比对与联合 CAS**：
   - 比较 `tokens_bits == guard.expected_tokens_bits`；若 `guard.check_count != 0`，同时比较 `rc == guard.expected_count`。
   - 检查 `new_tokens = cur_tokens + delta` 有限且 `new_rc = cur_rc.checked_add(1)` 不溢出。
   - 以刚刚完整校验过的整字 `cur_ledger` 为期望值，执行一次 128 位 `compare_exchange(cur_ledger, new_ledger, AcqRel, Acquire)`。
4. **策略感知的冲突处理**：

| CAS 失败时发现的变化 | 普通负载策略 / KV 前缀亲和 | `!1815` Decode KV（依赖 `count` 评分） |
|---|---|---|
| `VALID=0`、`slot_tag` 或 `shm_epoch` 变化 | 返回 `STALE_SLOT` / `STALE_EPOCH`，刷新成员并重选 | 同左 |
| `BLOCKED` 变为 `1` | 返回 `BLOCKED`，排除本轮候选 | 同左 |
| `active_tokens` 改变 | 返回 `CHANGED`，重读并重新评分 | 同左 |
| 仅 `request_count` 改变 | **在 Rust 内基于最新 `rc` 有界重试**，耗尽后交还调度层（不无限自旋） | 返回 `CHANGED`，必须按最新 `rc` 重新评分 |
| 同代次数值 ABA 恢复原值 | 按当前期望值正常判断（`slot_tag` 标识槽位生命周期，而非单次操作序号） | 同左 |

5. **零负载与累计指标**：
   - 完全命中 KV Cache 的 Prefill 请求即使 `delta == 0.0`，也必须执行 `try_allocate` 获取 `TicketCore` 并提交 `rc + 1`、`total_requests + 1`，请求结束时释放 `rc - 1`。
   - 主账本提交成功后，构造不可变 `TicketCore`，再用原 `slot_tag` 对 `stats` 执行 128 位 CAS 累加 `total_requests`。若 `stats` 更新遇到切代（`tag` 不匹配）或失败，**停止指标更新但保持分配成功返回**，绝不重放主账本分配。

### 5.2 Worker 释放与累计指标协议

- **释放路径**：使用 `TicketCore` 中的 `(shm_epoch, slot, slot_tag, delta_bits)` 直接定位原槽位。
  - 若 `shm_epoch` 不匹配或 `VALID == 0` 或 `ledger.slot_tag != ticket.slot_tag`：确认原代已结束，返回 `STALE_EPOCH` / `STALE_SLOT`，**绝不扣减当前槽位，也绝不按 `(iid, eid)` 重查新槽位**。
  - 若同代且有效（**允许 `BLOCKED == 1`**，熔断不阻止已在途请求释放）：每轮重读整字 `ledger`，若 `rc == 0` 则拒绝并报异常告警（防止下溢）；否则计算 `new_tokens = max(0.0, cur_tokens - delta)`（若发生下溢记录观测指标）与 `new_rc = cur_rc - 1`，**保留当前 `BLOCKED` 位**，整字 CAS 提交。竞争失败时重读重算，不得因有限重试预算耗尽而静默丢弃有效票据。
- **指标读取一致性**：监控路径 `read_metrics` 读取 `ledger` 与 `stats` 时校验二者 `slot_tag` 相等；若不等（切代瞬态窗口）则重读，重试耗尽丢弃该条采样。主账本与累计指标不构成跨字事务，监控允许极短时间内“主账本已提交、累计数暂未 +1”。

### 5.3 状态码与调用方处理矩阵

| 状态语义 | 分配路径 (`try_allocate`) 处理 | 释放路径 (`release`) 处理 |
|---|---|---|
| `OK` | 主账本已提交，接管 `TicketCore` 登记；禁止因缓存/指标异常重复分配 | 已扣减，按 `alloc_op_id` 执行 `finalize_release` |
| `CHANGED` / `RETRY` | 确认未写入，按策略重选或退让 | 仅在确认未提交时保留原票据继续重试 |
| `BLOCKED` | 排除当前候选，尝试次优端点 | 同代有效票据仍正常允许释放 |
| `STALE_SLOT` / `STALE_EPOCH` | 丢弃旧候选，刷新成员映射后重选 | 确认原代已终结则完成本地记录（若承诺排空旧段，须用旧句柄释放） |
| `OVERFLOW` / `BAD_ARG` | 不写入；区分端点 `u32` 容量上限与非法入参 | `rc == 0` 或票据损坏时告警，禁止改查其他槽位 |
| `NOT_ATTACHED` / `SCHEMA_MISMATCH` | 停用错误映射，拒绝接入流量 | 保留凭据待恢复，禁止把断连等同于旧代终结 |

### 5.4 Mgmt 快照发布、槽位复用与熔断协议

保留 [writer.py#L153](https://gitcode.com/Ascend/MindIE-Motor/blob/ff0ffe6a570ee6743826b2c99956dbefab6ef7e7/motor/coordinator/scheduler/runtime/workload_shm/writer.py#L153) 的存活槽位保留、最低空闲槽位优先与 IM 初始负载种子策略。Mgmt 所有成员发布与熔断写入必须在管理面串行化执行，Worker 永远不持有管理锁。

**成员发布四阶段协议（严格顺序）**：

1. **预检（写窗口外）**：构造完整槽位变更计划，检查容量、槽号、重复 `(iid, eid)`、目标槽位 `slot_tag` 余量（未达 $2^{30}-1$ 上限）、初始负载合法性与实例替换信号，确保进入写窗口后不会因可预期参数错误中途退出。
2. **开启写窗口**：以 `AcqRel` 将 Header `sequence` 由偶数置为奇数。
3. **槽位状态迁移**：
   - **同身份刷新**：身份与熔断均未变化时，**不触碰 `ledger`、`stats` 和 `slot_tag`**，保留 Worker 最新并发写入。
   - **删除 / 打洞 / 末尾缩容**：在缩短 `entry_count` 之前，对所有退出槽位（含即将被裁掉的尾槽）执行 128 位原子 `store`（如需记录旧负载则 `swap`）写入 `VALID=0` 墓碑，**严格保留最后一次 `slot_tag`**，禁止清零代次历史。
   - **新增 / 槽位复用 / 同 ID 换实例**：先确保旧槽位已写入 `VALID=0` 墓碑 → 递增 `slot_tag`（`new_tag = last_tag + 1`）→ 原子写入新一代 `stats(new_tag, 0)` → 原子更新 `ids` 与 `role_gen`（`Release`）→ 原子发布有效 `ledger(VALID=1, BLOCKED, new_tag, rc=0, im_tokens)`（`Release`）。
4. **提交写窗口**：更新 `entry_count` 与 `instance_version`，最后以 `Release` 将 `sequence` 恢复为偶数。

**其他管理面约束**：

- **熔断与恢复 (`set_blocked`)**：仅在状态确实改变时，对完整 `ledger` 执行 128 位原子位操作（CAS 循环按位 OR/AND `BLOCKED` 位），完整保留并发变化的 `tokens` 与 `rc`。禁止“读旧字后直接 store”。
- **内存序（首版保守策略）**：写者 `sequence` 置奇用 `AcqRel`、字段发布用 `Release`/`AcqRel`、置偶用 `Release`；读者首读 `sequence` 及并发字用 `Acquire`，读完后插 `fence(Acquire)` 再复核 `sequence`；主账本与指标字 CAS 成功用 `AcqRel`、失败用 `Acquire`。实现前应对 ARM64 弱内存序与跨进程原子可见性做专项评审。
- **同 ID 替换识别**：删除后再出现、可靠注册代次改变、或地址/端口确认代表新实例时，必须切新 `slot_tag`。若无下线事件且地址/端口/注册代次均无变化的静默重启，无法仅靠账本推断，需上游控制面提供稳定生命周期标识。Mgmt 异常重启接管现存有效段时，必须先从共享段恢复各槽位的 `slot_tag` 历史，禁止从 0 重新编号。
- **`slot_tag` 耗尽防护**：预检发现某槽位 `slot_tag` 接近上限时发出告警，耗尽后跳过该槽位禁止继续复用（严禁静默回绕），并预留共享段轮换窗口。
- **在线槽位迁移禁令**：存活端点留在原物理槽位，禁止在无排空前提下把活跃账本在线裸复制到另一物理槽位。

### 5.5 为什么两大危险窗口都被彻底关闭

1. **槽位复用串写窗口**：针对同一固定物理槽位，Mgmt 写入 `VALID=0` 墓碑与 Worker 的 128 位 `ledger` CAS 作用在**同一个 128 位原子对象**上，具有全局一致的修改序：
   - Worker 先成功 → 提交落入旧代次，随后 Mgmt 失效旧代并以 `tag+1` 初始化新端点，旧值不污染新代。
   - Mgmt 先失效 → Worker 的期望字（`VALID=1, old_tag`）与当前字（`VALID=0` 或 `new_tag`）必然失配，CAS 原子失败。
   - 延迟释放持不可变 `TicketCore(shm_epoch, slot, old_tag)`，且 `slot_tag` 永不回绕，跨代误扣被彻底封堵。
2. **负载与请求数分裂 / `!1815` 回滚窗口**：`active_tokens` 与 `request_count` 位于同一 `AtomicU128` 中，任何提交失败均不留下单侧半写入状态，原本因第二步 CAS 失败触发的 `rollback_token_add` 分支完全消失。
   > 注意：请求在**主账本分配已成功后**因客户端取消或本地登记失败而触发的补偿释放仍需保留，它与“单次原生分配半途失败的撤销”语义不同。

---

## 6. 硬件平台兼容性、能力检测与性能取舍

### 6.1 平台无锁 128 位原子支持矩阵

Coordinator 运行在宿主机 **CPU** 上，与昇腾 NPU 型号无直接绑定关系（例如同为 Atlas 800I A2，鲲鹏 ARM64 与 x86_64 宿主机需分别核对 CPU 能力）。基于 Rust `portable-atomic`（[平台文档](https://docs.rs/portable-atomic/latest/portable_atomic/)、[ARM64 源码](https://github.com/taiki-e/portable-atomic/blob/main/src/imp/atomic128/aarch64.rs#L3-L37)）：

| CPU 架构与指令集 | 128-bit 原子实现指令 | 无锁跨进程可行性 | 关键性能关注点 |
|---|---|---|---|
| **ARM64 (ARMv8.0 基础指令集)** | `LDXP` / `STXP`（`LDAXP` / `STLXP` 独占循环） | ✅ **支持无锁** | 无需 LSE 即可运行；高竞争下独占重试次数与宽原子读开销需实测 |
| **ARM64 + LSE (ARMv8.1+)** | `CASP` 硬件双字 CAS | ✅ **支持无锁（推荐）** | 单指令完成 128 位 CAS；仍需关注大量候选批量读取开销 |
| **ARM64 + LSE + LSE2 (ARMv8.4+)** | `CASP` + 原子 `LDP`/`STP` | ✅ **支持无锁（最佳）** | 优化 128 位整字读写的硬件原子性，降低扫描阶段开销 |
| **x86_64 + CX16**（现代 Intel/AMD） | `CMPXCHG16B` | ✅ **支持无锁（推荐）** | 需确保构建产物启用或运行时分派 `cmpxchg16b` |
| **x86_64 无 CX16 / ARM32** | 回退进程内软件锁 | ❌ **严禁启用 F128** | 进程私有锁无法跨共享内存互斥，会导致数据损坏 |
| **虚拟机 / 容器环境** | 取决于 vCPU 暴露的 CPU flags | 🟡 **启动期实测判定** | 依赖 `AtomicU128::is_lock_free()` 运行时强门禁 |

> [!CAUTION]
> **跨进程共享内存铁律**：绝不允许 `AtomicU128` 静默回退到进程私有的全局软件锁！因为不同 Coordinator Worker 是独立进程，各自进程内的互斥锁无法保护同一块 `MAP_SHARED` 共享内存。

### 6.2 启动期能力检测流程与不兼容处理

在 Rust `.so` 的 Mgmt 创建段与 Worker `attach` 阶段一次性执行以下硬门禁（热路径零检测开销）：

```mermaid
flowchart TD
    A["Coordinator 启动并加载 libmindie_workload_shm.so"] --> B["校验稳定版本入口：ABI / Schema / header_bytes / slot_bytes"]
    B --> C{"AtomicU128::is_lock_free() == true ?"}
    C -- 否 --> X["拒绝启用 F128，报错退出（严禁软件锁回退）"]
    C -- 是 --> D{"映射基址与各槽 ledger/stats 均 16B 对齐 ?"}
    D -- 否 --> X
    D -- 是 --> E{"校验文件尺寸、MAP_SHARED、ledger_mode == ATOMIC128"}
    E -- 否 --> X
    E -- 是 --> F["打印能力诊断日志，启用 F128 账本并接管流量"]
```

建议启动日志示例：

```text
Workload SHM capabilities:
    architecture       = aarch64
    atomic128_lockfree = true
    lse                = true
    lse2               = true
    alignment          = 16
    ledger_mode        = atomic128
    header_bytes       = 128
    slot_bytes         = 64
```

若部署目标机器确不支持无锁 128 位原子，禁止自动退回有已知串写缺陷的 `master` 协议，也禁止单个 Worker 自行切换模式；必须由部署策略显式决定拒绝启动或由 Mgmt 统一在 Header 声明整套替代协议（如进程共享锁模式），所有 Worker 严格校验一致后方可接入。

### 6.3 性能取舍（客观预期，待实测验证）

| 性能维度 | 对比 `master` / `!1815` 的变化 | 影响分析 |
|---|---|---|
| **逻辑原子更新次数** | 无竞争分配 `3 → 2`，释放 `2 → 1`，且消除 `!1815` 回滚 | 减少单次操作跨缓存行或多次原子写入 |
| **相邻热点伪共享** | 槽位步长 `32 B → 64 B` 且 64 B 对齐 | 1 个槽位独占 1 条缓存行，消除相邻槽位伪共享 |
| **共享段体积与扫描带宽** | 默认总大小 `320 KiB → 640 KiB` | 全表扫描流量增大，且宽原子读在无 LSE2 的 ARM64 上可能更重 |
| **热点槽串行提交** | 仍为无锁 CAS 竞争 | 同一极热点槽仍会串行成功并引发重试/重评，需以实测为准 |

> 本文不虚构任何 F128 性能提升结论；最终吞吐与尾延迟须在真实 ARM64（含鲲鹏）与 x86_64 目标机上实测验收。

---

## 7. 实施范围、升级回退与验收计划

### 7.1 代码改动模块清单

| 模块与文件 | 需同步落地的内容 |
|---|---|
| `motor/coordinator/workload_shm_rs/src/{layout,lib,error}.rs`, `Cargo.toml` | 引入 `portable-atomic`；实现 128 B Header、`SlotF128`、128 位编解码、能力检测、版本化 C ABI 入口、状态码与编译期大小/偏移/对齐断言 |
| `motor/coordinator/scheduler/runtime/workload_shm/{layout,native}.py` | 解耦 SHM 步长与 FFI 副本结构（`ScoreEntry`/`MetricEntry`/`SlotRef`/`AllocationGuard`/`TicketCore`）；对齐 ABI 版本门禁；禁止 Python 直接写活跃段 |
| `motor/coordinator/scheduler/runtime/workload_shm/{writer,reader}.py` | 保留最低空闲槽位策略；实现预检 + 墓碑失效 + 递推 `slot_tag` 发布顺序；读者保留原始物理槽号与评分期望 |
| `scheduler_client.py`, `decode_kv_request.py`, `domain/scheduling.py` | 全路径（含插件、指定端点、策略回退）透传 `AllocationGuard` 与 `AllocationTicket` |
| `domain/request_manager.py`, `router/workload.py`, `router/strategies/` | 合一 `AllocationRecord(workload, ticket, state)`；实现先认领后删状态机、登记前取消补偿、P/D 分阶段失败清理 |
| 观测指标、构建脚本与文档 | 按 `slot_tag` 匹配读取指标；新增重试/过期/溢出/`tag` 余量聚合观测（禁止 `req_id` 作 label）；重编 `.so` 与 wheel；同步更新 `coordinator_scheduler_rust.md` 与单测/并发测试 |

### 7.2 升级与回退步骤

1. **版本门禁隔离**：`master` 为 Schema 5 / ABI 3，`!1815` 为 Schema 5 / ABI 4。F128 分配独立的新 Schema 与新 ABI 及版本化导出符号；绑定前先查稳定版本入口，禁止仅以 `abi >= 3` 判断兼容。
2. **禁止原地混用**：每个共享段独立切换。升级前停止旧段接收新流量、排空旧 Worker 在途请求并核对计数归零；禁止把旧 32 B 数组原地按 64 B 解析。
3. **新段发布与校验**：新 Mgmt 创建独立共享段并生成新 `shm_epoch`，完成初始化后发布；所有 Worker 连接时核对能力、模式、结构尺寸与版本后恢复流量。
4. **安全回退**：先停止并排空 F128 共享段，再用旧版 Mgmt/Worker 配套创建旧 Schema 新段；禁止跨 Schema 转抄活跃 `ticket` 或同段混跑两套协议（注意回退至 `master` 会重新暴露槽位复用串写风险）。

### 7.3 保证边界（承诺与非承诺）

- **F128 严格保证**：在 Mgmt 可识别真实实例生命周期切换、原始凭据贯穿全链路且 `slot_tag` 未耗尽的前提下，**单槽位当前一代主账本的联合原子提交**（跨代分配串写 = 0、跨代释放误扣 = 0、负载与请求数半更新态 = 0、熔断穿透分配 = 0）。
- **明确不在单主账本原子承诺范围内的事项**（仍需上层独立机制兜底）：
  - 外部 KV Cache 快照及其他候选端点同时变化（不保证全局最优）；
  - Worker 进程崩溃后未释放的在途负载泄漏（需独立进程崩溃回收机制）；
  - 同一代次内同一凭据被业务层重复释放（靠 `RequestManager` 本地状态机与 `alloc_op_id` 去重）；
  - 主账本提交成功与 `stats` 更新之间进程崩溃导致的累计指标少计 1 次；
  - Mgmt 发布中途崩溃导致 `sequence` 停留在奇数（需管理面恢复协议）；
  - 旧代分配恰好先于下线成功后的在途请求失败（由路由层故障重试处理）。

### 7.4 并发反例验收与压测计划

**核心并发正确性验收矩阵（目标：跨代串写与误扣严格为 0）**：

| # | 并发交错场景 | 预期结果 |
|---|---|---|
| 1 | A 校验后 B 复用同一槽位，两者 `tokens=0, rc=0` | `slot_tag` 不匹配，旧 CAS 失败，B 的 `tokens`/`rc`/`total` 全为 0 |
| 2 | 同一代次负载从 `1 × 12` 变为 `3 × 4`（总 tokens 相同、`rc` 变） | Decode KV (`check_count=1`) 返 `CHANGED` 重评；普通策略 (`check_count=0`) 在 Rust 内基于 `rc=3` 提交 |
| 3 | 释放与 Mgmt 熔断并发交错 | 释放重试保留最新 `BLOCKED=1` 位；熔断后新分配立即返回 `BLOCKED` |
| 4 | 主账本分配成功，`stats` 更新前发生切代复用 | 旧 `stats` CAS 因 `tag` 不匹配停止，新代 `total_requests` 不被污染 |
| 5 | 同 `(iid, eid)` 删除后重建，旧请求释放迟到 | 旧 `slot_tag`（或旧 `shm_epoch`）失效，返回 `STALE_*`，不扣减新代 |
| 6 | 中间打洞删除、末尾缩容后再扩容复用 | 退出槽先置 `VALID=0` 保留历史 `tag`，再次复用 `tag` 严格递增 |
| 7 | 零负载（KV 全命中）、`rc` 逼近 `u32::MAX`、`slot_tag` 耗尽 | 零负载正常增减 `rc`；溢出前拒绝分配；`slot_tag` 耗尽跳过该槽不回绕 |
| 8 | 同名共享段重建 | 新 `shm_epoch` 拒绝旧凭据，不向新映射提交 |
| 9 | 登记前取消、正常完成与残留回收三方并发 | 同一 `alloc_op_id` 仅认领并提交一次有效释放；未知结果保留票据告警 |
| 10 | 跨语言结构布局与不兼容环境门禁 | 编译期/单测校验所有偏移/大小/对齐；旧进程误连、截断映射或非无锁平台在启动期被硬拒绝 |

**性能对比压测计划**：
在目标 ARM64（区分 LSE/LSE2 与基础 ARMv8）及 x86_64 机器上，对 `master`、`PR !1815` 与 `F128` 开展同口径对比测试：
- **拓扑场景**：4:1 与 32:1 单槽热点竞争、低竞争均匀分散选点、大槽表（如 10,240 槽）全表扫描；覆盖零负载、等总量异计数、持续成员轮换与熔断。
- **采集指标**：有效分配吞吐、分配/释放 P50/P99/P99.9 延迟、扫描耗时、CAS 重试率、策略重评分率、重试耗尽数、Mgmt 发布 P99 耗时以及跨代串写计数。
