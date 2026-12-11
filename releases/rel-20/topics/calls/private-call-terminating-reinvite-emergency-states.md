# 已建立的私呼收到 re-INVITE：何时改紧急优先级，何时清本机告警？

接收方看的是这通私呼的 `mcptt-info` 消息体（`application/vnd.3gpp.mcptt-info+xml`）中 `mcpttinfo/mcptt-Params/emergency-ind` 的值。**通话的优先级、紧急私呼状态和本机告警是三件事。** Rel‑20 的这套规则适用于在网带话权私呼，按需会话和预建立会话都适用。

| 收到的值 | 这通私呼的状态（必须） | 接收方给用户的提示（宜显示） |
| --- | --- | --- |
| `emergency-ind=true` | 把紧急私呼优先级置为 `MEPP 2: in-progress`。 | 提示要把这通电话升为紧急私呼，显示 `mcptt-calling-user-id` 中的紧急私呼发起人 ID。若 `alert-ind=true`，还宜显示紧急告警及相关信息。 |
| `emergency-ind=false` | 把优先级置为 `MEPP 1: no-emergency`。只有这通私呼原处于 `MEPC 3: emergency-call-granted` 时，本步骤才要求将其改为 `MEPC 1: emergency-pc-capable`。 | 提示要把紧急私呼降为普通优先级，显示 `mcptt-calling-user-id` 中的此次请求发送人 ID。若 `alert-ind=false`，还宜提示告警已取消。 |

**看到“告警已取消”，不等于本机必须清除告警状态。** 在降级分支，若消息体含 `originated-by`，接收方宜显示其中的告警发起人 ID；这个 ID 与本机接收用户的 MCPTT ID 相同时，才须按这一步把紧急告警状态置为 `MPEA 1: no-alert`。这是按告警发起人身份判断的，与检查 `alert-ind=false` 是否提示用户是并列步骤。别把此次请求的发送人当成原告警的发起人。

如果前两步未显示邀请方 ID，接收方仍可显示；若还提供了邀请方的功能别名，也可显示。以上两个显式布尔值是不同分支，不能把缺少 `emergency-ind` 当成 `false` 来触发降级。

收到请求后怎样[返回 200、填 SDP 和标识转接对话](private-call-terminating-reinvite-answer-and-dialog.md)是另一组步骤。业务层对紧急私呼的要求见[带话权紧急私呼：优先级与用户状态](emergency-private-call-state.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§11.1.1.2.1.3 步骤 1、2、4、4A。
