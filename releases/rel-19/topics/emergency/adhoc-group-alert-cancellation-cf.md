# 临时组紧急告警撤销：CF 查谁的权限、清谁的告警、回几条消息？

**控制 MCPTT 功能（CF）查申请撤销的用户有没有权限；撤销获准后，再看这次要清谁的告警记录。** 甲替乙撤销时，权限查甲，`originated-by` 指向乙，清的是乙的未决告警记录。临时组的缓存是另一回事：组上还有通话时，不因这里受理了撤销就清掉。

适用入口是发往 CF 的公共服务身份（PSI）的临时组紧急告警 SIP MESSAGE，Content-Type 为 `application/vnd.3gpp.mcptt-info+xml`，正文 `mcpttinfo/mcptt-Params/anyExt/adhoc-alert-ind=false`。依据[消息分类 §6.3.1.3](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=103)与 [§12.1A.3.2 开头](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=566)。若从[CF 发起入口](adhoc-group-alert-initial-authorization-cf.md)进入，在该入口第 2a 项转来，不再走发起分支。

## 先分两种 403

1. **资源不足导致不能处理，或存在拥塞风险：**CF 可拒绝并回 500，可按 RFC 3261 在该响应附 `Retry-After`；否则继续。注允许 CF 对告警位为 `false` 的请求按本地策略接收，没要求一定接收或跳过后面的检查。
2. **某个入站 `Accept-Contact` 头字段不含条文要求的 `g.3gpp.icsi-ref=urn:urn-7:3gpp-service.ims.icsi.mcptt`：**CF 须回 403 并停止。第 2 项未单列整个头字段都缺失的情形，也未要求这笔 403 带下面的正文。
3. **撤销未获授权：**[§6.3.3.1.13.9](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=141)查的是发起撤销请求的用户档，由该用户的 MCPTT ID 识别。本条把 `allow-cancel-adhoc-group-emergency-alert` 称为 `ruleset` 的元素；这是 TS 24.379 的措辞，不是已核对的 TS 24.484 XML 路径。该元素为 `true` 才获授权，为 `false` 或缺少时不获授权。未获授权则须按 TS 24.229 回 403 并停止；响应的附录 F.1 MCPTT 信息正文须置 `mcpttinfo/mcptt-Params/anyExt/adhoc-alert-ind=true`。**这里入站是 false，授权失败的响应里是 true。** 不把这项业务正文加给前一种 403。

## 获准后：停确定、清个人告警，再发三类消息

CF 须按 §12.1A.3.5 [停止确定参与者](adhoc-group-alert-participant-determination.md)，不用等组呼结束才停。入站 MCPTT 信息正文有 `originated-by` 时，按它指明的用户 MCPTT ID 清除其未决临时组告警记录；没有该元素时，清**原 SIP MESSAGE 发送者**的对应记录。第 4(c) 项写的是发送者的 MCPTT ID，既不是组身份，也没有把入站的 PF PSI 当作该用户 ID。

| 哪条消息 | 送给谁，带什么 |
| --- | --- |
| **逐成员撤销通知** | 第 4(d) 项要求为临时组**每个成员**构造独立 SIP MESSAGE，按 TS 24.229 发向终接客户端。正文 `mcptt-calling-user-id` 按收到的同名字段填；有 `originated-by` 才复制该元素，有 `anyExt/adhoc-additional-information` 才复制到同一层级；须写 `anyExt/adhoc-alert-ind=false`。 |
| **原请求 SIP 200 (OK)** | 第 4(e)–(f) 项按 TS 24.229 生成并发向发起撤销请求的客户端；应答的是 CF 收到的那个 SIP MESSAGE。原文写发送方向，没有要求 CF 绕过 PF 直连终端，也没规定这笔 200 带下一行的业务正文。 |
| **撤销请求成功收件通知** | 第 4(g) 项另建 SIP MESSAGE，按 TS 24.229 发往**发起 PF**。正文 `anyExt/adhoc-alert-ind=false` 且 `anyExt/adhoc-alert-ind-rcvd=true`，`mcptt-client-id` 取入站请求值，`mcptt-calling-group-id` 写**入站收到的**临时组身份。这里的成功收件不是全组收到了撤销通知。 |

两个出站 **MESSAGE** 的请求行都依各自构造条款写目标用户关联的终接 PF 的 PSI，`P-Asserted-Identity` 都写 CF PSI，正文 `mcptt-request-uri` 都写各自目标用户的 MCPTT ID。构造用的 `Accept-Contact` 需有 `g.3gpp.mcptt` 和含上述 ICSI 的 `g.3gpp.icsi-ref`，各带 `require` 和 `explicit`。这是出站要求，不增加入站第 2 项的拒绝条件。

[逐成员通知的 §6.3.3.1.11](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=136)还规定 `P-Asserted-Service` 带 MCPTT ICSI，正文 `mcptt-calling-group-id` 填状态变化的组身份。该构造条款的概述写的是通知“已归属但未参加”的组成员；本条第 4(d) 项的收件集合写的是临时组每个成员，不能用概述给这段再加筛选。[独立收件通知的 §6.3.3.1.20](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=145)按报告方向称目标用户关联的 PF 为终接 PF；本条第 4(g)(ii) 项称发往发起 PF，不把这条通知误发给每个告警成员。

另有两个独立入口：[§12.1A.2.3 的 PF 转发](adhoc-group-alert-delivery-report-pf.md)要求 PF 收到以自己 PSI 为目的地、MCPTT 信息正文含 `adhoc-alert-ind-rcvd` 的 MESSAGE；[该条第 5 项](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=562)的发送方向写的是**原告警发起客户端**。代人撤销时，不能据此断定它就是发起撤销的客户端，也不能拿 `originated-by` 推导报告的最终收件人。[客户端怎样匹配撤销结果](adhoc-group-alert-cancellation.md)则从客户端实际收到的消息开始判断。

## 什么时候清组缓存？

第 4(h) 项要求在临时组**没有正在进行的呼叫**时，或正在进行的临时组呼**终止后**，才清该组的缓存信息。它不要求主动结束组呼。假设甲替乙撤警，临时组仍通话：停止确定参与者、清乙的未决告警、发撤销通知和原请求响应，与等到通话终止后清组缓存，是不同动作。不要拿 200、独立收件通知或某成员的 SIP 响应证明整组已收件或已解散。

依据：[TS 24.379 V19.4.0 §12.1A.3.2](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=566)，印刷页 565–566；受引条款见正文。[结构化条件](adhoc-group-alert-cancellation-cf.json)。
