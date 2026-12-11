# 临时组会话中，控制功能回 2xx 后，NCF 发的 ACK 和带 Warning 148 的 200 各是什么？

Rel‑20，TS 24.379 V20.1.0（Stage 3）§10.1.1.5.5。本过程开始时没有正在进行的预安排组会话，参与 MCPTT 功能向组的非控制 MCPTT 功能（NCF）发来 INVITE。在本节前置检查通过后，NCF 已向控制 MCPTT 功能（CF）发出另一条 INVITE。

先分清两条消息。**CF 的 2xx 是 NCF 发出 INVITE 后收到的应答。** NCF 按 TS 24.229 给 CF 发 ACK 请求（2xx 段步骤 1）。随后，NCF 还要按 TS 24.229 生成 200 (OK)。步骤 2 把该 200 所答的请求称为发给组的**控制** MCPTT 功能的 INVITE；本节开头对参与功能来件的称呼则是发给组的**非控制**功能的 INVITE，不宜将两个名称悄悄改成相同。

这个 200 要带三项内容（步骤 2a–c）：

- **SDP answer：**按 §6.3.4.2.1，依据收到的 SIP 200 (OK) 中的 SDP answer 构造。进入分支的条件写的是 2xx，描述 SDP 来源时写的是 200。
- **P-Asserted-Identity：**填 NCF 自身的公共服务标识，不是 CF 的标识。
- **Warning：**按 §4.4 写入 `148 group is regrouped`。

步骤 2d 要求按 TS 24.229 发送该 200。本版在这里用了 `SIP 200 (OK) request` 的字样；读作本步骤的原文措辞，不据此另造一种 SIP 请求。

## 适用边界

本段没有给出该 200 的具体下一跳，也没有要求逐字复制收到的 SDP answer。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.1.5.5。

## 相关主题

- [控制功能的结果如何影响随后的角色与受邀范围？](ncf-temporary-session-role-and-members.md)
