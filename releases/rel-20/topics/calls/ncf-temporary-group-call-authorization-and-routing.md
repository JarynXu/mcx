# 发起临时组会话时，NCF 怎么区分 403 的 Warning 119 和 120，又把 INVITE 发给谁？

Rel‑20，TS 24.379 V20.1.0（Stage 3）§10.1.1.5.5。预安排组会话尚未进行；组的非控制 MCPTT 功能（NCF）处理来自参与 MCPTT 功能的 SIP INVITE。发起权限和组归属查的是不同的事。

**119：主叫无权发起预安排组会话。** NCF 按 §6.3.5.4 核查主叫用户的授权。用户取自来件 `application/vnd.3gpp.mcptt-info+xml` 正文的 `<mcptt-calling-user-id>`。若该用户无权发起预安排组会话，NCF 须发 SIP 403（Forbidden），按 §4.4 在 Warning 头写入 `119 user is not authorised to initiate the group call`。（步骤 7）

**120：按步骤 8 检查主叫与指定组的归属。** 这一步列出的条件依次是：

- a) 按 §6.3.6，来件 `<mcptt-calling-user-id>` 指定的用户未归属来件 `<associated-group-id>` 指定的组；
- b) 来件不含紧急或紧迫险情指示；**或**
- c) 来件是获准的紧急组呼请求（§6.3.3.1.13.2）或获准的紧迫险情组呼请求（§6.3.3.1.13.5），且按 §9.2.2.3.6，来件 `<mcptt-calling-user-id>` 指定的用户不具备隐式归属资格。

a) 后是分号，没有写它同后项之间的逻辑连接词；b) 末尾明确写了“或”。命中步骤 8 的拒绝分支时，NCF 须返回 SIP 403（Forbidden），按 §4.4 在 Warning 头写入 `120 user is not affiliated to this group`，并跳过后续步骤。不能只看“未归属”就把另两项丢掉。（步骤 8a–c 及其后的 then）

**走到步骤 9、10：向控制功能发出邀请。** NCF 按 §6.3.4.1.4 生成一条面向控制 MCPTT 功能（CF）的 SIP INVITE，再按 TS 24.229 把它发给 CF。这两步规定了谁生成请求、发给谁，没有说 CF 已接受。（步骤 9、10）

## 适用边界

这几个条目不足以给 a)、b)、c) 补出唯一的布尔表达式；本段也没有规定出站 INVITE 的实际网络下一跳。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.1.5.5。

相关：[先查前序的组文档、缓存与优先级检查](ncf-temporary-session-group-document-and-priority.md)；[对照控制功能收到新预安排组呼邀请时的 119/120](cf-new-call-admission-affiliation-and-authorization.md)。
