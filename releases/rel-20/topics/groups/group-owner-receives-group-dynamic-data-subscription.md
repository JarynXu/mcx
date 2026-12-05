# 组所属服务器怎样判断是否接受组动态数据订阅？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.2.2.3.9。接收方是组所属的 MCPTT 服务器。订阅对象是该组的动态数据，不是某个用户的归属状态。

## 先按地址、信息体、业务标识和事件类型识别请求

组所属服务器收到 SIP SUBSCRIBE，先看五项入口条件中的前四项。

① SIP Request-URI 含与该组关联的控制 MCPTT 功能的公共业务标识（PSI）；② `application/vnd.3gpp.mcptt-info+xml` 正文含 `<mcptt-request-uri>` 和 `<mcptt-calling-user-id>`；③ P-Asserted-Service 头含 MCPTT ICSI 值 `urn:urn-7:3gpp-service.ims.icsi.mcptt`；④ Event 头含 presence 事件类型。还须满足下一项过滤条件。（§9.2.2.3.9；接收 SUBSCRIBE 的条件 1)–4)；条件 3) 引 TS 24.229 和 RFC 6050）

## 过滤器对照的是哪个字段？按原文保留两处不同用法

第五项入口条件检查 `application/simple-filter+xml` 正文。五项都满足后，服务器才读取本次处理的两个标识。

过滤器按 §9.3.2 指明 presence 通知中的逐组动态数据。入口条件 5) 要求过滤器中的“MCPTT 组 ID”与信息体的 `<mcptt-calling-user-id>` 相同。随后步骤 1) 却从 `<mcptt-request-uri>` 取组 ID，步骤 2) 从 `<mcptt-calling-user-id>` 取本次处理的用户 ID（handled MCPTT ID）。不能把条件 5) 的比较对象悄悄改成 `<mcptt-request-uri>`，也不能据此认定组 ID 和用户 ID 本来就是同一个标识。（§9.2.2.3.9；接收条件 5)：过滤器所指组标识与 calling-user-id 对照；服务器步骤 1)–2)：读取组和用户标识）

## 先查 Expires：缺失，或非零且低于阈值，回 423

请求满足入口条件，服务器已识别组和用户。

若 SUBSCRIBE 未带 Expires 头，或该值非零且小于 4294967295，服务器须回 SIP 423（Interval Too Brief），在响应中设置 Min-Expires 为 4294967295，然后停止。值为 0 不触发这一步的 423，仍须经过后续检查。（§9.2.2.3.9；服务器步骤 3)：Expires、Min-Expires 和停止条件）

## 再查组是否存在、用户是否有订阅权限；两种失败都回 403

服务器没有在 Expires 检查处停止。

先查组管理服务器中是否存在该组 ID 对应的组（TS 24.481）。不存在，须回 SIP 403（Forbidden）并停止。组存在，再查本次处理的用户是否获准订阅该组的动态数据；未获准，同样须回 403 并停止。第二项查的是订阅权限，不是仅查该用户是不是组成员。（§9.2.2.3.9；服务器步骤 4)–5)：组存在性、handled MCPTT ID 的订阅权限；拒绝响应引 TS 24.229、RFC 3903 和 RFC 3856）

## 通过检查才为 SUBSCRIBE 生成 200；变化通知另走下一条

上述检查均未使顺序流程停止。

服务器须按 TS 24.229 和 RFC 6665 为这条 SUBSCRIBE 生成 SIP 200（OK）。在订阅存续期间，服务器须按 §9.2.2.3.10 向订阅者通知变化。本条末段把变化对象写作“served MCPTT ID”的信息；这个原文用词不能当作前文“served MCPTT group ID”的同义写法。（§9.2.2.3.9；服务器步骤 6)；末段：变化通知的范围、时段与 §9.2.2.3.10 引用）

## 适用边界

以下步骤只适用于同时符合五项入口条件的 SUBSCRIBE。本条没有规定入口不匹配时如何响应，也没有给出消除字段称谓差异的解释。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [前一跳：为用户服务的服务器怎样检查发起人并把请求转到组控制端](forward-mcptt-group-dynamic-data-subscription-to-controlling-function.md)
- [客户端怎样构造初始订阅和对话内请求，Expires 为 0 各表示什么](subscribe-to-mcptt-group-dynamic-data.md)
- [对照：在同一组所属服务器订阅某用户的归属状态，403 检查有何不同](group-owner-receives-per-user-affiliation-subscription.md)
- [查组动态数据 NOTIFY 怎样构造](group-owner-notifies-per-group-dynamic-data.md)
