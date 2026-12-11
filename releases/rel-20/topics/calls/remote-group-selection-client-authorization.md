# 远程更改他人的 MCPTT 已选组，发起客户端在什么情况下不能发请求？

用户 A 要把用户 B 的已选组改成组 G。A 的客户端先查的是两件不同的事：**B 是否在 A 可以操作的用户名单内，G 的组文档是否限制用途**。只要其中一项要求停止，客户端就不会发出这次改选请求。

| 客户端查什么 | 什么情况要停止 | 告诉谁、怎么说 |
|---|---|---|
| A 的 MCPTT 用户配置档：`<RemoteGroupSelectionURIList>`（配置档见 TS 24.484） | 没有含一个或多个 `<entry>` 的名单，或者名单存在但 B 的 MCPTT ID 不匹配其中任何条目。比对的是**目标用户 B**，不是组 G。 | 宜提示请求方 A：无权更改 B 的已选组；须跳过本条余下步骤。 |
| G 的组文档：`<list-service>` 下的 `<preconfigured-group-use-only>` | 客户端须检查这个元素。它存在且值为 `true` 时停止。A 有权操作 B，也不能越过对 G 的这项检查。 | 宜提示 A：这个组不允许呼叫；须跳过余下流程。 |

“宜提示”对应 **should**，“须停止”对应 **shall**。两项都是发起客户端本地作出的判断，不是服务端已拒绝了一条 SIP MESSAGE。通过本地检查后，才进入[构造请求、读取改选结果](remote-group-selection-client-request-and-outcome.md)。

这里是**在网**远程改选。§10.1.4.1 将 MCPTT 客户端、参与 MCPTT 功能和控制 MCPTT 功能列入这个流程；上表只写发起客户端。若要区分配置中列的**组**与这里列的**用户**，见[MCPTT 用户档的组归属名单](../identity/mcptt-user-profile-group-affiliation-lists.md)。若要区分“改已选组”和“改归属组”，见[在网改组的业务要求](../groups/on-network-mandatory-remote-group-change.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.4.1 和 §10.1.4.2.1 引句及步骤 1、1A。
