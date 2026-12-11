# 预建立会话上发起聊天组呼，紧急权限和 REFER 的 Resource-Priority 分别看什么？

客户端构造 REFER 时，先分清两个问题：这次发起请求要按哪条权限规则处理？当前组状态是否要求在请求里携带 `Resource-Priority`？

| 请求类型 | 何时判断权限 | 有权限 | 无权限 |
|---|---|---|---|
| 紧急组呼（步骤 4） | 用户请求发起紧急组呼，或用户正在发起组呼且紧急状态已设置 | 须执行 §6.2.8.1.1 | 宜告诉用户无权发起紧急组呼 |
| 紧迫险情组呼（步骤 6） | 用户请求发起紧迫险情组呼 | 须执行 §6.2.8.1.9 | 宜告诉用户无权发起紧迫险情组呼 |

步骤 4)a) 与 6)a) 的授权依据在本版均写作 **§6.2.8.8.1.8**。这两处的未授权分支规定了提示（should），没有在此规定跳过其余步骤。

**是否必须带优先级头，要查本组的状态。** 紧急组状态为 `MEG 2: in-progress` 或 `MEG 4: confirm-pending` 时，须带 `Resource-Priority` 并按 §6.2.8.1.2 处理。紧迫险情组状态为 `MIG 2: in-progress` 或 `MIG 4: confirm-pending` 时，须带该头并按 §6.2.8.1.12 处理。步骤 5、7 没有给出固定头值，也未规定其他状态禁止带此头。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.2.2.1 步骤 4–7。前置条件见[哪些组可以用预建立会话，以及 REFER 如何寻址](chat-preest-refer-eligibility-and-addressing.md)；其余发送要求见[服务标识、目标对话与 REFER 发送](chat-preest-refer-headers-and-send.md)。
