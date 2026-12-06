# 别名所属服务器收到 PUBLISH：何时回 423 或 403，为什么 200 不等于激活成功？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.2.3.3。执行者是拥有该功能别名的 MCPTT 服务器。本页从收到 PUBLISH 讲到核对 PIDF 正文里的别名和用户，只覆盖处理步骤 1)–9)。

## 先认出这个请求针对哪个别名、哪个用户

收到 SIP PUBLISH，须同时符合五项入口条件：Request-URI 含受服务别名对应的控制 MCPTT 功能的公共服务标识；`application/vnd.3gpp.mcptt-info+xml` 正文同时含 `<mcptt-request-uri>`、`<mcptt-calling-user-id>`；P-Asserted-Service 携带 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`；Event 含 presence；另有 `application/pidf+xml` 正文，按 §9A.3.1.2 构造，给出按功能别名组织的信息。

服务器须从 MCPTT 信息正文的 `<mcptt-request-uri>` 识别受服务别名（served functional alias），从 `<mcptt-calling-user-id>` 识别本次处理的 MCPTT ID（handled MCPTT ID）。Request-URI 给出控制功能的服务标识，两个正文元素分别标识别名与用户。（§9A.2.2.3.3；入口条件 1)–5)；处理步骤 1)、2)）

## 先查 Expires，再查别名是否存在

进入请求处理后，先看 SIP PUBLISH 的 Expires 头字段。

若缺少 Expires，或其值非零且小于 4294967295，须回 423 (Interval Too Brief)，带 `Min-Expires: 4294967295`，并停止。零不触发这一条。若通过这一步，但该功能别名在本服务器不存在，须回 403 (Forbidden) 并停止。（§9A.2.2.3.3；处理步骤 3)、4)）

## 激活请求：既不在名单、也没有授权它的本地策略，才按这条拒绝

仅当 PUBLISH 请求激活功能别名时，检查 `<mcptt-user-list>` 列出的可激活用户，以及是否有本地策略授权该用户的这次请求。

若 handled MCPTT ID 不匹配名单里的任何条目，且没有本地策略授权其请求，须回 403 并停止。单凭不在名单不能按步骤 4a) 拒绝；通过这项检查也不等于激活成功。（§9A.2.2.3.3；处理步骤 4a)a)、b) 及其拒绝分支）

## 激活请求：该别名的激活数等于上限，回 403

请求是激活，且已通过之前的检查。步骤 5) 把计数对象写成 handled functional alias；步骤 1) 识别别名时用词是 served functional alias。

当这个别名的激活数等于 `<max-simultaneous-activations>` 时，须回 403 并停止。这里比较的是该别名的激活数，不是该用户激活了几个别名；原文写的是“等于”，没有另列“大于”的处理。（§9A.2.2.3.3；处理步骤 5)；对照步骤 1) 的别名用词）

## 接管请求：同时查服务配置和用户配置档

PUBLISH 请求的是接管功能别名。

服务器须用 MCPTT 服务配置文档的 `<allow-takeover>` 和 MCPTT 用户配置档的 `<allow-takeover-functional-alias-other-user>` 判断能否接管（本步骤指向 TS 24.484）。不能接管时，须回 403 并停止。这里点名两项输入，不是只查其中一个开关。（§9A.2.2.3.3；处理步骤 6)）

## 先回 200，再核对 PIDF 的别名和用户

若前面没有走拒绝分支，服务器须对 PUBLISH 回 200 (OK)，并将响应的 Expires 设为选定的有效期。

随后查请求的 PIDF 正文。第一，`<presence>` 的 entity 属性若不等于 served functional alias ID，须停止后续步骤。第二，若根元素 `<presence>` 下 `<tuple>` 的 id 属性中的 MCPTT ID 不等于 handled MCPTT ID，也须停止。二者核对的是不同标识；即使请求方已经收到 200，本次状态变更仍可能没有执行。（§9A.2.2.3.3；处理步骤 7)、7)a)、8)、9)）

## 适用边界

如果入口条件不全，本段没给出统一的拒绝码。步骤 7) 的 200 OK 不能代替步骤 8)、9) 的标识核对，也不能证明后续记录已改或通知已发。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [看发送端：服务用户的服务器怎样把 PUBLISH 发给别名所属服务器。](route-functional-alias-publish-from-serving-mcptt-server.md)
- [区分另一跳：受理客户端 PUBLISH 的用户服务侧检查哪些标识？](check-functional-alias-publish-at-serving-mcptt-server.md)
- [查 MCPTT 服务配置：激活名单和接管权限分别是什么。](mcptt-functional-alias-service-config.md)
- [查别名所属端维护什么记录](mcptt-functional-alias-owner-procedures-and-user-records.md)
- [查通过请求判定后的状态处理](apply-functional-alias-publish-to-owner-user-records.md)
