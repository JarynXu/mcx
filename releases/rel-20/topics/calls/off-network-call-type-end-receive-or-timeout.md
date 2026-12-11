# 收到 END 和隐式降级定时器到期，终端分别记谁改了呼叫类型？

**收到 END，按消息记；本地超时，记当前 UTC 和这通呼叫的发起用户。** 两种处理都把离网 MCPTT 组呼降为基本组呼，不释放呼叫。

| 当前状态与触发事件 | 保存为最后变更时间、最后变更用户 | 隐式降级定时器 |
|---|---|---|
| T1（紧急组呼）收到 `GROUP CALL EMERGENCY END` | 消息中对应的两个信息元素 | 停 TFG13 |
| T3（紧迫险情组呼）收到 `GROUP CALL IMMINENT PERIL END` | 消息中对应的两个信息元素 | 停 TFG14 |
| T1 的 TFG13 到期 | 当前 UTC、呼叫发起用户的 MCPTT ID | 到期本身即为触发 |
| T3 的 TFG14 到期 | 当前 UTC、呼叫发起用户的 MCPTT ID | 到期本身即为触发 |

接收侧取的是消息里的 `Last call type change time` 和 `Last user to change call type`；不要把后者换成同一消息里的 `Originating MCPTT user ID`。隐式降级则不用等对端 END，也不把本机用户当作默认变更者。

四条路径都把保存的类型设为 `BASIC GROUP CALL`，把 ProSe 逐包优先级设为 TS 24.483 对应的离网基本组呼值，进入 **T2（基本组呼进行中）**。这些分支没有要求发送 END 或启动 END 重传。§10.2.3.4.8.7 在这个版本中标为 `Void`，没有另一个处理分支。

[主动降级时谁发 END、记哪个用户？](off-network-call-type-downgrade-by-user.md) · [T2 的 END 重传何时再启表？](off-network-call-type-end-retransmission.md)

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.2.3.4.8.3、§10.2.3.4.8.6 各条入口及步骤 1–6；§10.2.3.4.8.8、§10.2.3.4.8.9 各条入口及步骤 1–5。
