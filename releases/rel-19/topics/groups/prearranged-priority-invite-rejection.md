# 预安排组呼 INVITE 的紧急与迫近危险检查：何时回 403？

收到 SIP 403，不能只凭状态码断定用户没有权限。对于发给预安排组控制 MCPTT 功能的 INVITE，§10.1.1.4.2 分别检查**请求是否获准**、**Resource-Priority 与来话指示及该组状态是否相符**。这几项均针对控制功能收到的这笔 INVITE，不是通话中的 re-INVITE。

## 请求未获准：看请求类型，决定怎样回 403

| 控制功能在来话中发现什么 | 必须怎样处理 |
| --- | --- |
| 第 10 步：根据 §6.3.3.1.13.2 判定，INVITE 含有未经授权的紧急组呼请求 | 按 §6.3.3.1.14 以 SIP 403 (Forbidden) 拒绝该 INVITE，按 TS 24.229 发送该响应，跳过余下步骤。 |
| 第 11 步：根据 §6.3.3.1.13.5 判定，INVITE 含有未经授权的迫近危险组呼请求 | 以 SIP 403 拒绝；响应须带 §F.1 的 `application/vnd.3gpp.mcptt-info+xml` 正文，在 `<mcpttinfo>` → `<mcptt-Params>` 下将 `<imminentperil-ind>` 设为 `false`。按 TS 24.229 发送该响应，跳过余下步骤。 |

这里明确要求写 `false` 的是**第 11 步的响应正文**。要知道紧急请求的 403 怎样构造，应查第 10 步引用的 §6.3.3.1.14，而不是把第 11 步的字段搬过去。

## Resource-Priority 不符：三个条件须在同一行同时成立

| INVITE 的 Resource-Priority 值 | 同一 INVITE 的正文 | 该组在控制功能侧的进行中状态 | 结果 |
| --- | --- | --- | --- |
| 为紧急呼叫指定的值 | 无 `<emergency-ind>` | 紧急状态为 `false` | 第 12(a) 步：须以 SIP 403 拒绝，跳过余下步骤。 |
| 为迫近危险呼叫指定的值 | 无 `<imminentperil-ind>` | 迫近危险状态为 `false` | 第 12(b) 步：须以 SIP 403 拒绝，跳过余下步骤。 |

两种来话指示均在 `application/vnd.3gpp.mcptt-info+xml` 正文中。**元素缺失与元素存在、值为 `false` 是两种输入。** 例如，假设头部是为紧急呼叫指定的值：若请求没有 `<emergency-ind>`，且该组当前紧急状态为 `false`，命中 12(a)；若该组已处于紧急状态，即使请求同样缺这个元素，也不能按 12(a) 判拒绝。看不到组状态时，同样不能仅凭头部和正文就认定命中。未命中这一条不代表请求已获准。

**依据：**3GPP TS 24.379 V19.4.0（Rel-19，Stage 3），[§10.1.1.4.2 开头第 5、6 项：来话指示的定义，印刷页 293](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=294)；[第 10–12 步：控制侧的授权拒绝、响应正文和资源优先级检查，印刷页 295](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=296)。

其他入口：[普通组呼的成员、归属及发起权限](prearranged-admission.md)；[因重组或缺组成组标识而拒绝](prearranged-regroup-invite-rejection.md)；[已有通话中用 re-INVITE 请求迫近危险升级或取消](../emergency/group-imminent-request-feedback.md)。
