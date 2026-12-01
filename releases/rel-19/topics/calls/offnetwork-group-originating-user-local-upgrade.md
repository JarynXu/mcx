# 离网 MCPTT 组呼升级：本端在什么条件下切换类型？

TS 24.379 V19.4.0，Rel-19 Stage 3。离网 MCPTT 客户端在 T2 收到用户请求升为迫近危险或紧急组呼，或者在 T3 收到用户请求升为紧急组呼。这里只查 §10.2.3.4.7.1 的本地动作。

| 用户请求 | 用户档条件 | 本端依次执行 |
| --- | --- | --- |
| 升为紧急组呼 | `/<x>/<x>/OffNetwork/EmergencyCallChange` 对应叶节点存在、值为 `true` | 本端须将保存类型设为紧急组呼，再保存 TS 24.483 对应该类离网组呼的 ProSe 每包优先级。再把当前 UTC 记为最近类型变更时间，把本端 MCPTT 用户 ID 记为最后变更者。按 §10.2.3.4.1.1 的值启动 TFG13，依次停止仍在运行的 TFG11、TFG14，进入 T1。 |
| 升为迫近危险组呼 | `/<x>/<x>/OffNetwork/ ImminentPerilCallChange` 对应叶节点存在、值为 `true` | 本端须将保存类型设为迫近危险组呼，再保存 TS 24.483 对应该类离网组呼的 ProSe 每包优先级。再把当前 UTC 记为最近类型变更时间，把本端 MCPTT 用户 ID 记为最后变更者。按 §10.2.3.4.1.2 的值启动 TFG14；若 TFG12 在运行则停止，进入 T3。 |

迫近危险叶名之前的空格按本条印刷文本保留，不据此认定实际路径含空格。若刚进入进行中状态，先查[从 T0 进入 T1、T2 或 T3](./offnetwork-group-call-started-type-control.md)。两个降级计时器的取值见[计时器计算](./offnetwork-group-implicit-downgrade-timer-calculation.md)。

本页不判断未命中两条分支时的处理、公告构造或发送、对端是否接收或切换。公告另列为后续步骤，不能把两条本地分支的配置条件套给它。

依据：[TS 24.379 V19.4.0 §10.2.3.4.7.1 第 1、2 步，印刷页 400](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=401)。

若查另一端对同一变更者的新公告怎样更新本地状态，读[接收端的同变更者分支](offnetwork-group-same-changer-newer-announcement.md)。
