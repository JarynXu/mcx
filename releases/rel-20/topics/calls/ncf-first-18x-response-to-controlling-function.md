# 预安排组呼中，为什么客户端先回 18x，非控制功能却可能向主控回 183 或 200？

Rel‑20 TS 24.379 V20.1.0 §10.1.1.5.2.2。非控制 MCPTT 功能（NCF）处理新建预安排组呼，已按 §10.1.1.5.1 邀请客户端。这里有两个方向：客户端回复 NCF，NCF 则答复控制 MCPTT 功能（CF）此前发来的 INVITE。下面两种情况都要求 NCF **还没有给这条来向 INVITE 回过 183**。

- **客户端的首个 18x 没有 `P-Answer-State`。** NCF 须按 §6.3.4.2.2.1 生成 183 (Session Progress)，按 TS 24.229 把这条 183 转给 CF。触发条件写的是 18x，来件不必恰好是 183。（无该头字段的首个 18x 段，步骤 1–2）
- **客户端的首个 18x 带 `P-Answer-State: Unconfirmed`（RFC 4964），且 NCF 支持媒体缓冲。** NCF 须先按 §6.3.4.2.2.2 生成 200 (OK)，按 §6.3.4.2.1 在其中回答 CF 来件的 SDP offer；再按 TS 24.380 §6.3.5 与媒体面交互。注 2 指明，这次媒体处理完成后，NCF 才按 TS 24.229 把 200 发给 CF。这里不是客户端回了 200。（含 Unconfirmed 的首个 18x 段，步骤 1–4、注 2）

## 适用边界

这两段没有规定其他 P-Answer-State 值的回包，也没有指示 NCF 在缺少媒体缓冲支持时把 Unconfirmed 当作无头字段处理。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.1.5.2.2。

相关：[客户端已经回复 200，是否还要等组内其他人](ncf-required-members-before-group-200.md)；[另查客户端侧响应的缓存与应答](ncf-handle-client-invite-responses.md)。
