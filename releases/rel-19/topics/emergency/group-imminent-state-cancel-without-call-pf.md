# 无组呼时取消迫近危险状态：发起 PF 和终接 PF 怎样分工？

**发起参与功能（O-PF）从主叫的公共用户身份查 MCPTT ID；终接参与功能（T-PF）从正文中的目标 MCPTT ID 查公共用户身份。** 前者新发 `MESSAGE` 给控制功能（CF），后者新发通知 `MESSAGE` 给终端。本文只看在网、目标组没有进行中通话的迫近危险状态取消。[TS 24.379 V19.4.0 §10.1.6.1，印刷页 377](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=378)。

## 先确认入站 MESSAGE 属于哪一侧

两类命名请求都要求 SIP `MESSAGE` 的 `Request-URI` 为本侧 PF 的公共服务身份（PSI），`Content-Type` 为 `application/vnd.3gpp.mcptt-info+xml`，正文 `mcpttinfo/mcptt-Params` 下有 `imminentperil-ind`。命名条件检查元素**出现**，这里没有规定其值须为 `false`。不要把[终接客户端显示取消的条件](group-imminent-state-cancel-without-call-client.md)倒套到参与功能的命名入口。[§6.3.1.3 两个 PF 命名条件，印刷页 102](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=103)。

在各自命名入口，PF 若因资源不足不能处理，或有拥塞风险，**可**回 SIP `500`。本条写到可带 `Retry-After` 和跳过其余步骤，不把这个可选头域当作是否停步的条件。[§10.1.6.3.1.1 第 1 项，印刷页 378](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=379)；[§10.1.6.3.2.1 第 1 项开头，印刷页 379](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=380)；[该项续页，印刷页 380](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=381)。

## 两侧查的是不同身份

| 角色 | 从哪取键，查什么？ | 失败时本条写什么？ |
| --- | --- | --- |
| **O-PF** | 从来话 `P-Asserted-Identity` 取公共用户身份（PUI），查服务授权时建立的主叫 MCPTT ID 绑定。另按 §9.2.2.2.11 查该用户是否归属目标组。 | 无绑定或绑定已过期：**404 + Warning 141**，条文明确停止余项。未归属：**必须 403 拒绝**；该项未写同样的停步短语，不能据此推断拒绝后仍会转送。 |
| **T-PF** | 从入站 `mcptt-info+xml` 的 `mcptt-request-uri` 取**目标用户 MCPTT ID**，查与 PUI 的绑定。 | 无绑定：**404**；否则继续。这个分支未另写 O-PF 的 Warning 141 或已过期条件。 |

O-PF 此时看正文中的 `mcptt-request-uri` 是**组身份**，用于后续找 CF，不拿它代替入站主叫 PUI。T-PF 同名字段是**目标用户**的 MCPTT ID，不是原发起客户端的 `mcptt-client-id`。[§10.1.6.3.1.1 第 2–5 项及注 1，印刷页 378](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=379)；[§10.1.6.3.2.1 第 2–3 项，印刷页 380](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=381)。

## 各自怎样构造下一跳 MESSAGE？

- **O-PF → CF：**根据正文里的组身份找对应 CF 的 PSI，作新请求的 `Request-URI`。注列出主系统和伙伴系统两种情况；跨信任域时，PSI 可指向伙伴入口网关。PSI 查找和网关路由算法未规定。复制收到的 `application/vnd.3gpp.mcptt-info+xml` 正文，再把其中的 `mcptt-calling-user-id` 设为头域绑定查得的主叫 MCPTT ID。新请求的 `P-Asserted-Identity` 取 O-PF 自己的 PSI。另有两项 `Accept-Contact` 要求：`g.3gpp.mcptt`、以及取 MCPTT ICSI 的 `g.3gpp.icsi-ref`，各带 `require` 和 `explicit`。[§10.1.6.3.1.1 第 5 项及注 2，印刷页 378](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=379)；[注 3–6、第 6–14 项，印刷页 379](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=380)。
- **T-PF → 客户端：**有绑定时，按 §6.3.2.2.11 构造新 `MESSAGE`；请求行用目标 PUI，`P-Asserted-Identity` 用 T-PF 自己的 PSI。该 helper 要求保留来话中的 `Accept-Contact`、`Reject-Contact` 及其标记、值和参数（有才带），MIME 正文引用 §6.3.2.2.9；不能套用 O-PF 的复制及写主叫 ID 步骤。[§6.3.2.2.11 开头，印刷页 125](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=126)；[该 helper 第 1–4 项，印刷页 126](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=127)；[§10.1.6.3.2.1 第 4–6 项，印刷页 380](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=381)。

两侧业务条款都在新请求里设置 `P-Asserted-Service` 为 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`。这里只核了来话身份和出站构造入口，不展开 MIME helper 的完整处理，也不判断 CF 的授权或如何通知成员。 后两项另见[控制功能的许可及通知](group-imminent-state-cancel-without-call-cf.md)。

## 2xx 转成 200，要看是对哪一腿的应答

| 实际收到本侧刚发出的 MESSAGE 的响应 | 收到 2xx | 收到 4xx、5xx 或 6xx |
| --- | --- | --- |
| **O-PF** 收到对 CF 那笔请求的响应 | 新建 SIP `200 OK` 给发起客户端；这份 200 须带 O-PF PSI 作为 `P-Asserted-Identity`。 | 将错误响应转给发起客户端。 |
| **T-PF** 收到对终端通知的响应 | 新建 SIP `200 OK` 给 CF；本段未另规定这份 200 的 `P-Asserted-Identity`，不能照搬 O-PF 的要求。 | 将响应转给 CF。 |

两侧各看实际收到且对应本侧出站请求的响应；例如收到符合条件的非 200 的 2xx 时，这条流程仍生成 `200 OK`，不沿用原状态码。不能把另一腿的 200 代入，也不能据此推出所有终端已收到、已改状态或已结束呼叫。本条没有列出 3xx、超时或重试的结果。[§10.1.6.3.1.1 出站请求后的响应两段，印刷页 379](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=380)；[§10.1.6.3.2.1 对应的响应两段，印刷页 380](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=381)。
