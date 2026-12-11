# 按需聊天组呼的控制功能怎样用组文档和重组记录判断 INVITE：何时回 403、何时回 404？

控制功能查两种资料：步骤 4 查组管理服务器（GMS）维护的组文档；步骤 5 查基于预配置组的用户重组或组重组的已存信息。两步各有适用条件，查不到重组信息的 404 不能套到所有文档查找失败上。

**有 GMS 文档时（步骤 4）。** 组标识关联到 GMS 维护的组文档时，控制功能须按 INVITE 中的组标识从 GMS 取所需文档，并按 §6.3.5.2 作初步处理。怎样判断是否有关联，由实现决定。随后区分：

| 原文条件 | 控制功能的动作 |
|---|---|
| 组文档里，步骤 4)b) 所称 `<list -service>` 下的 `<preconfigured-group-use-only>` 为 `true` | 须回 403，按 §4.4 带 `167 call is not allowed on the preconfigured group`，停止。原文父元素的拼写含空格，不据此推导 XML 编码规则。 |
| 组标识指向的组已经被重组 | 须回 403，按 §4.4 带 `148 group is regrouped`。如果**此次重组基于预配置组**，还须把按 §16.2.4.1 已生成并发送的通知 SIP MESSAGE 的**副本**发给服务始发用户 MCPTT ID 的参与功能。此后停止。 |
| §6.3.5.2 初步处理已经对这次 INVITE 发出 4xx、5xx 或 6xx | 停止本条其余步骤；这里说的是响应**已发出**，并非要求再发送一次。 |

**有重组标识时（步骤 5、5a）。** 若组标识关联到基于预配置组的用户重组或组重组，须按该标识取已存资料。没有对应资料时须回 404，按 §4.4 带 `163 the group identity indicated in the request does not exist`，并停止。注 3 给出一种可能：重组刚被移除，客户端尚未收到移除通知就发出了请求。这不是每次 404 的已知原因。

另查来件正文：若组标识关联到临时组标识（TGI）或基于预配置组的组重组标识，而入站 INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文没有 `<mcptt-calling-group-id>`，步骤 5a 要求回 **403**，没有指定 Warning 文本。这跟“没有已存的重组资料”是两个判断。

[请求中的组标识与始发用户 ID 怎么读](chat-control-invite-identities-and-admission.md)；[客户端面对重组时怎样填写组成组](chat-ondemand-invite-regroup-constituent.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.4.1.1 步骤 4)–5a)、注 2–3。
