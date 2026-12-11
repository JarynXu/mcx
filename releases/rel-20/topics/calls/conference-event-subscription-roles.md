# 组呼里谁可以订阅参与者状态？什么情况下控制与非控制功能会互相订阅？

Rel‑20 的 MCPTT 用 **RFC 4575 会议事件包**取得组会话参与者的状态。使用这个事件包是规范要求；这不等于每个客户端入会时都必须订阅。

| 角色 | 在会议事件订阅中做什么 |
|---|---|
| MCPTT 客户端 | 可以在自己参与的组会话中随时订阅。具体的[客户端流程](conference-client-subscribe-and-notify.md)限于正在进行、且不是以广播组呼方式发起的组呼。 |
| 参与 MCPTT 功能（PF） | 按 §10.1.3.3 转发[状态订阅](conference-pf-subscribe-session-mapping.md)和[通知](conference-pf-notify-to-served-user.md)。 |
| 控制 MCPTT 功能（CF） | 按 §10.1.3.4 [接收订阅](conference-control-subscription-admission.md)、[发出通知](conference-control-notification-triggers.md)。 |
| 非控制 MCPTT 功能（NCF） | 按 §10.1.3.5 [接收订阅](conference-ncf-subscribe-constituent-group.md)、[发出通知](conference-ncf-notify-membership-change.md)。 |

**互订有前提。** 采用非控制功能连接模型时，有两个订阅方向：[CF 向 NCF 订阅](conference-control-subscribe-to-partner-groups.md)（§10.1.3.4.3）；NCF 也向 CF 订阅（§10.1.3.5.3）。后者是反方向的订阅，不是前一订阅的一条 NOTIFY。不要把这种模型下的互订当作客户端参与任何组呼时都要发起的动作。

在[客户端加入正在进行的临时聊天组呼](chat-ncf-joining-client-invite-and-reinvite.md)时，组呼流程也会引用 NCF 发通知的条款；该引用本身不表示每个成员都已订阅。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Stage 3，§10.1.3.1；客户端适用范围见 §10.1.3.2 首段。
