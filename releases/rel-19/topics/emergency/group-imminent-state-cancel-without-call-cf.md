# 无组呼时取消迫近危险状态：控制功能何时拒绝、给谁发通知？

**控制 MCPTT 功能（CF）在这里取消的是组迫近危险状态，不是释放通话。** 适用范围是在网且该组没有进行中的 MCPTT 会话。入口是发往 CF 公共服务身份（PSI）的命名 SIP `MESSAGE`，`Content-Type` 为 `application/vnd.3gpp.mcptt-info+xml`，其 `mcpttinfo/mcptt-Params` 下有 `imminentperil-ind`。命名只查该元素出现，不代替取消许可检查。[TS 24.379 V19.4.0 §10.1.6.1，印刷页 377](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=378)；[§6.3.1.3 的 CF 命名规则，印刷页 102](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=103)。

## 两种 403，不是同一个检查

| 继续前核对什么？ | §10.1.6.4.1.1 怎么处理？ |
| --- | --- |
| 资源不足不能处理，或有拥塞风险 | **可**拒绝并返回 `500`，可带 `Retry-After`。第 1 项另写其余情况继续。 |
| `Accept-Contact` 不含取 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt` 的 `g.3gpp.icsi-ref` | **须**返回 `403`，第 2 项明确不处理余项。这是服务标记检查。 |
| 按第 3 项引用的两条规则，判为未经许可的组迫近危险状态取消 | **须**以 `403` 拒绝。第 3 项没有重复第 2 项的停步用语，不能据此推未授权请求仍会执行下文。 |

第 3 项并列写 `6.3.3.1.13.B` 和 `6.3.3.1.13.6`。本版目录和正文未定位到第一个同号条款，不给它换节号。能核到的第二条规定：**来话正文明确写 `imminentperil-ind=false` 时**，查主叫用户 MCPTT ID 对应的配置 `ruleset/allow-cancel-imminent-peril`。配置值为 `true`，这条判获准；配置值为 `false` 或配置项没出现，这条判未经许可。这里“没出现”指配置项，不指来话的迫近危险字段。单看这一个 helper 不能补齐原文的两个引用。[§10.1.6.4.1.1 第 1–3 项，印刷页 380](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=381)；[§6.3.3.1.13.6，印刷页 139](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=140)。

§6.3.3.1.13.6 的两条结果句把所判请求写成 `MCPTT emergency call cancellation request`；标题、`imminentperil-ind` 守卫和判定目标仍指迫近危险取消。保留原字，不据此建立另一套紧急取消规则。[§6.3.3.1.13.6 原文，印刷页 139](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=140)。

## 继续处理时，哪些状态和标识要写？

1. 第 4、5 项把**该组**的 in-progress imminent peril 状态置为 `false`，缓存此次用户取消的事实，并清除缓存中所有触发**该组状态置 `true`** 的用户 MCPTT ID。清的是这组触发者的标识，不是全体成员身份。
2. 第 6 项对组中**每个已归属成员**调用 §6.3.3.1.11 生成通知，再向该成员对应的终接参与功能（T-PF）发 SIP `MESSAGE`。helper 的一般说明指向已归属但未参与者；本调用处已限定没有进行中会话，按它列的已归属成员读，不另套正在通话的参与名单。[§10.1.6.4.1.1 第 4–6(c) 项，印刷页 380](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=381)；[第 6(d) 项，印刷页 381](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=382)；[§6.3.3.1.11 概述、寻址，印刷页 135](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=136)。

| 发出的每份通知 | 字段来源 |
| --- | --- |
| SIP 请求行 `Request-URI` | 与被通知成员 MCPTT ID 对应的 T-PF PSI。 |
| `P-Asserted-Identity` | CF 自己的 PSI。 |
| 正文 `mcptt-request-uri` | **被通知成员**的 MCPTT ID；不是请求行的 PSI。 |
| 正文 `mcptt-calling-group-id` | 迫近危险状态发生变化的组 ID。 |
| 正文 `mcptt-calling-user-id` | 复制 **CF 收到的取消 MESSAGE** 中同名元素的值；不填本轮收件人。 |
| 正文 `imminentperil-ind` | 由第 6(c) 项明确设置为 `false`。 |

前四项是构造 helper 所列身份字段，最后两项是本调用明确设置的内容。[§6.3.3.1.11 第 4、5 项，印刷页 135](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=136)；[同条第 7、8 项，印刷页 136](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=137)；[§10.1.6.4.1.1 第 6(b–c) 项，印刷页 380](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=381)。

## CF 回 200，回答的是哪一笔？

第 7、8 项对 **CF 收到的原取消请求**生成并向发起参与功能（O-PF）发送 `200 OK`。它在逐成员发送通知步骤之后；这两项没有写等待所有通知的响应。对向终接侧发出的通知，CF **实际收到**对应 `2xx`、`4xx`、`5xx` 或 `6xx` 时，条文另指 TS 24.229。不能由原请求的 200 推出各端已收到或已更新，也不从后续响应补一个全员回执、失败汇总或回滚规则。[第 7、8 项及出站响应段，印刷页 381](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=382)。

两边参与功能怎样构造下一跳及返回各自响应，见[发起和终接 PF 的处理](group-imminent-state-cancel-without-call-pf.md)；客户端本地状态及通知回执见[客户端取消](group-imminent-state-cancel-without-call-client.md)。
