# SIP 请求修改 MCPTT 位置上报配置：谁验权，何时转发？

A 用 MCPTT 客户端[请求替换或修改 B 的位置上报配置](mcptt-client-send-location-configuration-change.md)。参与功能先检查 A 有没有权提出请求，**发出 200 OK 后才逐个处理目标**。如果 B 的配置由当前参与功能管理，它查 B 是否准许给 A 提供位置；如果请求经另一服务器转来，接收方查 B 是否准许 A 改配置。这两项授权的文字不同，200 OK 不证明 B 已同意或配置已修改。

## 从客户端收到修改请求（§13.2.2A）

参与功能因资源不足无法处理，或有拥塞风险时，**可**回 500 Server Internal Error 拒绝，也可在 500 上带 `Retry-After`。选择拒绝后须停止。否则继续：

| 顺序 | 检查什么 | 不通过时 |
| --- | --- | --- |
| 2–3 | 从入站 `P-Asserted-Identity` 的公共用户标识确定 A 的 MCPTT ID。两种标识在业务授权时绑定（注 1，§7.3）。 | 无绑定或绑定已过期：404 Not Found，Warning 为 `141 user unknown to the participating function`。 |
| 4 | 入站请求是否含 `application/resource-lists+xml` MIME 正文。 | 缺该类型正文：403 Forbidden，Warning 为 `192 invalid location request target client list`。 |
| 5 | A 是否获准发出位置上报配置请求。 | 未获准：403 Forbidden，Warning 为 `194 user not authorized to request location configuration changes`。 |

上表任一拒绝都会停止余下步骤。步骤 4 查的是 MIME 正文缺失，不把它等同于有正文但名单为空。规范不规定怎样判定步骤 5 的权限（注 2）。只查位置的 [§13.2.3.2](mcptt-client-location-request.md) 用另一个权限和 Warning 193。通过检查后，参与功能按 TS 24.229 发出 200 OK，再按名单正文中 `resource-lists/list/entry` 的各个 `uri` 属性确定目标。

**缺少 `TriggerId` 时按条件分配。** 对配置中缺少 `TriggerId` 的触发条件，同一个条件在所有这些目标 MCPTT 客户端上用同一个值，不同触发条件用不同值。比如给 B、C 发两项都缺 ID 的条件，第一项在 B、C 的 ID 相同，第二项在 B、C 的 ID 也相同；两项条件的 ID 不同。本项不规定生成算法、跨请求的唯一性，也不要求重编已有值。

随后按目标的**上报配置由哪个参与功能管理**分支：

- **由另一个参与功能管理。** 复制入站 SIP MESSAGE。把 `Request-URI` 改成管理 B 上报配置的参与功能的公共业务标识（PSI），把 `application/resource-lists+xml` 正文改成只列 B。在 `application/vnd.3gpp.mcptt-info+xml` 正文的 `mcpttinfo/mcptt-Params/mcptt-calling-user-id` 写步骤 2 识别出的 **A 的 MCPTT ID**。按 TS 24.229 发副本。注 3 不规定怎样找到这个 PSI。
- **由当前参与功能管理。** 检查 B 是否准许把自己的位置给 A。授权未通过就静默忽略，对 B 不再执行该条余下步骤；通过才按 [§13.2.2 的出站配置流程](mcptt-location-reporting-configuration-to-client.md)为 B 继续处理。B 如何授权共享不在该条范围内（注 4）。

依据：[TS 24.379 V19.4.0 §13.2.2A 第 1–6、7(a)、7(b)(i)–(ii) 项与注 1–3，印刷页 573](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=574)；[第 7(b)(iii)–(iv)、7(c) 和注 4，印刷页 574](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=575)。

## 从另一台 MCPTT 服务器收到修改请求（§13.2.2B）

接收方也可按资源不足或拥塞风险分支回 500 拒绝并停止，`Retry-After` 可带。继续时，**从入站 MCPTT 信息正文的 `mcptt-calling-user-id` 读取 A 的 MCPTT ID**，按 TS 24.229 发出 200 OK，再从名单正文的各个 `entry.uri` 处理目标。不要套用客户端入口的 PAI 绑定步骤和 Warning 194。

处理 B 时，本条检查的是 **B 是否授权 A 替换或修改 B 的位置上报配置**。未获准就静默忽略，仅停止该目标在本条的剩余步骤；获准才按 [§13.2.2 的出站配置流程](mcptt-location-reporting-configuration-to-client.md)为 B 继续。如何授予这项权限未在本条定义。[第 1–4 步和注，印刷页 574](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=575)。

这两条只说明 SIP 修改请求的入口、转送和继续处理条件。不能用收到 200 OK 或发出副本判断目标实际使用了新配置。若记录里是向 LMS 的 HTTP 请求，查 [LMS 修改目标配置](lms-target-configuration-change.md)。
