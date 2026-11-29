# MCPTT 组呼邀请未确认：谁能接收这些用户的信息？

先确定**谁是接收信息的一方**，再查这名 MCPTT 用户的配置档。表 8.3.2.7-49 指示的是**为这名用户执行控制 MCPTT 功能的服务器**。它说明接收者有没有许可，不是给未确认邀请的人设置权限。

只有同时满足下列三项的受邀用户，才在这张表的信息范围内：

1. 没有确认组呼邀请。
2. 已归属。
3. 在该组文档中标有 `on-network-required`。

例如，甲没确认邀请，已经归属，组文档也给甲做了标记，甲在范围内。乙同样没确认，也有组文档标记，但尚未归属，乙不在这个范围内。**组文档的标记不能代替已归属这个条件。**

| 拟接收者适用规则里的值 | 值表告诉控制功能什么 |
| --- | --- |
| `true` | 档案所属用户获准接收**所有**符合这三项的受邀用户的信息。 |
| `false` | 档案所属用户不获准接收符合这三项的受邀用户的信息。 |

这里的“获准”不等于服务器必须发或实际已经发。表中没有规定接收者一定是发起者，也没规定用哪个报文来确认、何时判定没有确认，或给接收者发哪些字段。要查[组呼在何种条件下等确认、能否继续以及何时提供名单](../calls/group-call-setup-acknowledgement.md)，读 Stage 1 的对应条款。那一页的建呼、音频和超时要求不是本字段的取值规则。

**字段在哪一层？** §8.3.2.1 第 11(b)(xxxviii)(L) 把 `allow-to-receive-non-acknowledged-users-information` 列在 `ruleset/rule/actions/anyExt`，不是直接放在 `actions` 下。`actions` 可含 `anyExt`，扩展内也可不写该字段。§8.3.2.3 的全局 `xs:boolean` 声明没有 `default` 或 `fixed`，表 49 只解释显式值。不能从这些条文把未配置当作 `false`，也不能当作 `true`。

表前说明把该字段对应到 TS 24.483 [4] §5.2.48Z 的 `AuthorisedReceiveNonAcknowledged`。这里只核到引用，不是该管理对象正文。

依据：[3GPP TS 24.484 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)，§8.3.2.1、§8.3.2.3、§8.3.2.7 表 8.3.2.7-49 · [来源记录](../../sources.json) · [结构化记录](mcptt-user-profile-non-acknowledged-users-information.json)
