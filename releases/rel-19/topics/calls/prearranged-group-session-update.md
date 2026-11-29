# 预安排组呼更新：发起侧收到 re-INVITE 后，以哪份 SDP 为准？

**按需会话：以这次收到的 offer 为依据。预建立会话：以这条预建立会话此前协商的 SDP 为依据。** 两种情况都要先检查这次收到的 offer。“检查哪份”和“用哪份生成出站 offer”是两个问题。

场景是普通预安排组呼中的会话更新：发起侧参与 MCPTT 功能（O-PF）从它服务的客户端收到会话内 re-INVITE。条款的入口是该请求标识按需预安排组会话或预建立会话，不是发起新呼叫，也不是离开后重新加入。

## 先检查入站，再构造出站

1. **本地能处理吗？** 若因资源不足无法处理，或存在拥塞风险，O-PF **可**回 500；若拒绝，处理到此结束，Retry-After 可带可不带。NOTE 1 说带 `emergency-ind=true` 的请求可以接受，不是免做下一项检查。
2. **收到的 offer 合格吗？** 媒体参数须可接受，且该 offer 须提供 MCPTT 语音编解码器。任一不满足，O-PF **必须**回 488；两项满足才继续。仅当请求在**已经关联组会话**的预建立会话内到达时，NOTE 2 预期所提议的语音媒体段、媒体话权控制实体的媒体段分别与此前协商的对应段相同。它没说整份 SDP 必须相同，也没有另设一个 488 条件。
3. **生成出站 re-INVITE。** 按 §6.3.2.1.9：入站 `application/resource-lists` 中有**受邀用户**的 MCPTT ID 才按 RFC 5366 复制该列表；若有 `application/vnd.3gpp.mcptt-info+xml` 或 `application/vnd.3gpp.mcptt-location-info+xml`，分别复制对应消息体。然后按主条款把**发起用户**的 MCPTT ID 写入出站 MCPTT info 的 `<mcptt-calling-user-id>`。这不是整包透传。

| 收到 re-INVITE 的会话 | 生成出站 SDP offer 的依据 | 交叉引用 |
|---|---|---|
| 按需预安排组会话 | 本次收到的 re-INVITE 中的 SDP offer | 步骤 5；§6.3.2.1.1 |
| 预建立会话 | **该预建立会话**先前协商的 SDP | 步骤 6；§6.3.2.1.1.2 |

“依据”不等于逐字复制。入站若有 Resource-Priority，步骤 7 要求出站携带相同内容；NOTE 3 把有效性判定交给控制功能。步骤 8 按 TS 24.229 转发。

## 收到下游响应，怎么回原客户端？

- **下游 2xx → 上游 200。** O-PF 按 §6.3.2.1.5.2 生成 200，附 §6.3.2.1.2.1 的 SDP answer；P-Asserted-Identity 填 **O-PF 的公共服务身份（PSI）**，不是发起用户的 ID。分支入口写 2xx；Warning 那一步专指带上收到的 **200** 中已有的 Warning。O-PF 按 TS 24.229 把 200 发给客户端。
- **下游 403 → 上游 403。** O-PF 生成 403，带上收到的 403 中已有的 Warning；仅当该 403 含 MCPTT info 消息体时复制这个体。按 TS 24.229 将 403 转给客户端。不是任何下游失败都回 403。

两段响应都要求按 TS 24.380 与媒体面交互；这不等于语音已通或已获话权。两段原文都回指“步骤 7”，403 段还写作“上述 SIP INVITE”；本条列出的转发动作在步骤 8。不要据此多造一笔初始 INVITE，或把 Resource-Priority 当成处理响应的前提。

**条款：**3GPP TS 24.379 V19.4.0，Stage 3，[§10.1.1.3.1.3，印刷页 286–287](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=287)；[§6.3.2.1.9，印刷页 115](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=116)。不据此推导 ACK/BYE、媒体面细节、紧急状态或实际收包。

**换入口：**[初次发起预安排组呼](../groups/prearranged-origination.md) · [预建立会话与组呼的关联](preestablished-group-association.md) · [离开后重新加入](../groups/rejoin-session.md) · [Chat 既有会话更新](chat-existing-session-update.md) · [组呼紧急升级](../emergency/group-inprogress-upgrade.md)。
