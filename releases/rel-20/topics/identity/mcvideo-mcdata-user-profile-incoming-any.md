# MCVideo 私呼与 MCData 一对一：任意用户来话的权限

**关掉“允许任意用户来话”，两业务的处置不同。** MCVideo 的表写明：终接参与功能拒绝私呼请求。MCData 的表把接收范围限制到名单中识别的发起者。两个动作各自在确认缺项时按自己的 `false` 行读，不能把 MCData 的名单分支搬给 MCVideo。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。分别读被叫或接收方本业务的用户配置档。

| 字段、取值表 | `true` | `false` 或确认该字段缺项 |
| --- | --- | --- |
| MCVideo `allow-to-receive-private-call-from-any-user`，表 9.3.2.7-37 | 用户获准接收私呼请求，来话方可以是任一 MCVideo 用户，不限于 `IncomingPrivateCallList` 已列者。 | 指示为该用户执行终接参与 MCVideo 功能的服务器按所指过程拒绝私呼请求。表未写“只拒绝名单外”，也没写名单命中例外。 |
| MCData `allow-one-to-one-communication-from-any-user`，表 10.3.2.7-20 | 指示为该用户执行终接参与 MCData 功能的服务器：用户可接收来自任一 MCData 用户的一对一通信，已配置的 `IncomingOne-to-OneCommunicationList` 须忽略。 | 用户未获准从任意 MCData 用户接收；范围限于名单条目识别的 MCData 用户所发起的一对一通信。不是“拒绝所有一对一通信”。 |

MCVideo 的 `true` 行说**不限于名单**，没有 MCData 的“名单存在时须忽略”那句指令。MCData 的 `false` 行有名单限制，但这行没有写名单也缺失、为空或条目识别不了时的具体响应。上表只说明该字段的许可或指令，不证明对端可达、请求已到、某次实际放行或拒绝。

## 策略动作和来话名单分开找

- **动作字段**：两个都在各自用户档 `ruleset/rule/actions/anyExt`。MCVideo 的结构提纲为 §9.3.2.1 11(b)(xxxiv)(E)，MCData 为 §10.3.2.1 11(b)(xx)(C)。
- **MCVideo 来话名单**：§9.3.2.1 9(h)(ii) 列 `OnNetwork/anyExt/IncomingPrivateCallList`，外层扩展可有。§9.3.2.7 的 `PrivateCallURI` 项标识配置用户获准接收其私呼的 MCVideo 用户 ID。保留这个条目语义，也保留表 9.3.2.7-37 的拒绝原写；不合成名单命中就改判的规则。
- **MCData 来话名单**：若有 `OnNetwork`，§10.3.2.1 9(i) 要求该块含外层扩展，9(i)(iv) 将可选的 `IncomingOne-to-OneCommunicationList` 列入其中。§10.3.2.7 的 `MCData-ID` 项标识配置用户获准接收其一对一通信的 MCData 用户 ID。表 10.3.2.7-20 的限制是这些用户**发起**的通信，不是出向收件人清单。名单条目的拼法、结构及 KMS 地址另查[两业务的对端 KMS URI](mcvideo-mcdata-user-profile-peer-kms-uri.md)。

两份 §.3 各自在本业务 Schema 全局声明布尔动作是 `xs:boolean`，未声明 `default` 或 `fixed`；两名单另有具名全局声明，不是动作子项。两份 §.6 有通用 Schema 校验，没有为这两个动作或名单单列 409 条件或短语。**缺项 `false` 是上表的语义，不是 Schema 补写 XML。** 只看到配置片段、或字段存在但值异常，不能当作已确认缺项。

MCVideo 表的两行都指向 TS 24.281 [28]；MCData 表的 `false` 行指向 TS 24.282 [25]。本版所引 TS 24.483 [4] 的对应项都叫 `AuthorisedIncomingAny`，MCVideo §13.2.87B、MCData §10.2.97B；这里只定位外引。没有据此判断规则匹配顺序、服务器响应码或实际通信结果。MCPTT 则查[自己的始发与终接任意私呼对端](mcptt-user-profile-private-call-any-peer.md)。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcvideo-mcdata-user-profile-incoming-any.json)
