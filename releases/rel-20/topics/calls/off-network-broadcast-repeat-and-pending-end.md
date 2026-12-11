# 离网广播组呼收到同一呼叫的 BROADCAST 或 END，要重启计时还是结束等待？

先比对消息里的**呼叫标识**（Call identifier）和本端保存的呼叫标识。下面三个分支都要求两者相同；只知道消息属于同一 MCPTT 组还不够。

| 客户端当前状态 | 收到的消息 | 客户端必须怎样处理 |
|---|---|---|
| B2，广播组呼进行中 | `GROUP CALL BROADCAST` | 重新启动最长持续时间定时器 TFB1，留在 B2。 |
| B4，忽略相同呼叫标识 | `GROUP CALL BROADCAST` | 也要重新启动 TFB1，但留在 B4，不因此重新加入呼叫。 |
| B3，等待用户操作 | `GROUP CALL BROADCAST END` | 清除保存的呼叫标识，停止等待用户的定时器 TFB3，回到 B1（起止状态）。 |

B4 的名称容易让人以为要把消息整个丢掉；同一呼叫的广播到达时，**状态不变，计时要重启**。B3 收到同一呼叫的 END 则不必等用户表态，也不用等 TFB3 到期。

以上只列出表中三种组合。TFB1 到期要区分[发起端和终止端的释放步骤](off-network-broadcast-max-duration-expiry.md)；某组合不在表内，不代表[当前状态没有规定处理](off-network-broadcast-unexpected-events.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.3.2.4.12 步骤 1–2（B2）、§10.3.2.4.10 步骤 1–2（B4）、§10.3.2.4.13 步骤 1–3（B3）。
