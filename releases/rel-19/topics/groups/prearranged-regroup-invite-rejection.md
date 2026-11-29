# 控制侧处理重组相关组呼 INVITE：何时回 403/148、404/163 或缺字段的 403？

**先核这笔 INVITE 指向哪个组。** 同在控制功能侧，`403 / Warning 148` 对应 GMS 管理的原组已被重组，`404 / Warning 163` 是查不到重组保存的信息。还有一种 403：请求用的是 TGI 或特定重组标识，但没有带组成组标识。

这里处理的是**发给组控制 MCPTT 功能的 SIP INVITE**。按 §10.1.1.4.2，从 `application/vnd.3gpp.mcptt-info+xml` 正文的 `<mcptt-request-uri>` 取**请求的组标识**，从 `<mcptt-calling-user-id>` 取**发起用户的 MCPTT ID**。SIP 请求行的 Request-URI 不能代替正文里的组标识。第 6a 步核对的是另一个元素 `<mcptt-calling-group-id>`，用于带上**组成组标识**。

| 控制功能走到哪一步、查到什么 | 须做什么 |
| --- | --- |
| **5(b)：**请求的组标识对应 GMS 维护的组文档，该组**已经被重组** | 停止处理这笔 INVITE，回 **403 / Warning 148**（`group is regrouped`），跳过其余步骤。 |
| **6：**请求的组标识关联一项**基于预配置组的用户重组或组重组** | 须按该组标识取已保存的信息。**没有保存的信息**，才按 6(b) 回 **404 / Warning 163**（`the group identity indicated in the request does not exist`），不再继续。 |
| **6a：**请求的组标识对应 **TGI（临时 MCPTT 组标识）或基于预配置组的组重组标识**，且 INVITE 的上述正文不含 `<mcptt-calling-group-id>` | 对这笔 INVITE 回 **403**。第 6a 步没有指定 Warning 码。 |

**何时还要发一份 MESSAGE？** 这三项中，只有进入第 5(b) 步，且该组是**基于预配置组**被重组时，控制功能才须把此前按 §16.2.4.1 生成并发送过的重组通知 SIP MESSAGE **发一份副本**给服务本次发起用户 MCPTT ID 的**参与功能**。这笔 MESSAGE 不替代对 INVITE 的 403，也不是重新发起重组。看到发出副本，不能据此认定客户端已收到。

**读 404 和缺字段 403 时别猜原因。** NOTE 3 给出 404 的一种场景：重组刚被移除，客户端在收到移除通知前就发起了组呼。404 本身不能证明发生了这段时序。NOTE 4 说明 6a 对应发起客户端未带组成组标识，使参与功能把 INVITE 直接转给控制功能。这段说明不要求控制功能另查逐跳转发。6a 检查的是**缺少元素**；不能据此给元素存在但内容错误的请求指定响应，也不能把带有该元素当成获准建呼。

这三项按各自的入口和条件查。第 5(b) 与 6(b) 明写停止；本段不补条件重叠时的额外优先级、不补第 6a 步的附加动作或消息路由。

**依据：**3GPP TS 24.379 V19.4.0（Stage 3），[§10.1.1.4.2 开头的标识定义，印刷页 293](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=294)；[第 5(b)、6、6a 步及 NOTE 3、4，印刷页 294](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=295)。§4.4 和 §16.2.4.1 分别是该段指向的 Warning 和通知条款；不在这里重建完整报文。

不同问题：[普通未重组组的准入](prearranged-admission.md)；[原重组通知怎样产生](preconfigured-regroup-creation.md)；[预配置重组怎样移除](preconfigured-regroup-removal.md)。
