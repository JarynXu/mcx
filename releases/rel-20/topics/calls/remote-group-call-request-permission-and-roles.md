# A 想让 B 发起一次 MCPTT 组呼，A 的客户端先查什么？

A 是**请求用户**：他让 B 呼叫组 G。B 是**远端用户**：接到请求的是 B 的客户端，[要发起组呼的也是 B 的客户端](remote-group-call-target-session-and-notification.md)。G 是**被叫的目标组**。这不是让 B 把已选组改成 G。[远程更改已选组](remote-group-selection-client-authorization.md)是另一项操作。

TS 24.379 §10.1.5 规定的是**在网**远程发起组呼，分别写了客户端、参与 MCPTT 功能和控制 MCPTT 功能的规程。A 把请求交给自己的客户端后，客户端按以下顺序检查：

| 查哪份配置 | 什么情况须停止 | 宜怎样提示 |
|---|---|---|
| A 的 MCPTT 用户配置档 | `<ruleset>` 中没有 `<allow-request-remote-init-group-call>`，或者它的值为 `false`。两种情况下都须跳过余下步骤。 | 告知 A：无权请求 B 远程发起组呼。 |
| G 的组文档 | 前一项未终止流程时，须检查 `<list-service>` 下的 `<preconfigured-group-use-only>`。该元素存在且为 `true`，就须跳过余下步骤。 | 告知 A：G 不允许呼叫。 |

停止是 **shall**，提示是 **should**。第一项的“没写”和“写了 false”得到相同的**流程结果**，不代表配置文档给缺项填了默认值。[用户配置档](../identity/remote-mcptt-request-permissions.md)说明字段本身；本条说明客户端遇到缺项怎样处理。两项检查都没有要求停止，也只意味着 A 可以继续[构造和发送请求](remote-group-call-request-addressing-and-result.md)，不证明 B 已经发起呼叫。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.5.1 与 §10.1.5.2.1 引句、步骤 1 和 1A。
