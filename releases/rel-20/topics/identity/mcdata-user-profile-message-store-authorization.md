# MCData 用户档：消息存储的总项、私有通信项与按组项

先看哪项在授权、授权给谁。**总项管用户通信的存储；私有通信项管用户存储或请求参与功能代存；按组项给用户向 MCData 服务器请求存储该组通信的权限。** 权限不是入库记录，三项也不能换用。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3，MCData 用户配置档 §10.3.2。

## 分开读三项

| 字段与位置 | §10.3.2.7 给的权限 |
| --- | --- |
| `allow-store-comms-in-msgstore`，`ruleset/rule/actions` 直接子项 | 表 10.3.2.7-22 称它为顶层控制项。`true` 表示用户获准存储，或参与 MCData 功能获准存储该用户的通信；`false` 表示该用户不获准存储这些通信，参与 MCData 功能也不获准代存。表没说参与功能必须先接到用户请求。 |
| `allow-store-private-comms-in-msgstore`，同层的另一动作 | 表 10.3.2.7-23 称它为第二层控制项。`true` 表示用户获准存储自己的私有通信，或获准请求参与 MCData 功能代存；`false` 表示用户既无权存储自己的私有通信，也无权请求参与 MCData 功能代存。该行授权的是用户的操作，不是另给参与功能一项直接存储授权。 |
| `allow-store-group-comm-in-msgstore`，该用户的在网组条目 | 语义段把它放在 `OnNetwork/MCDataGroupInfo/anyExt`。`true` 允许用户请求 MCData 服务器存储自己的该组通信。没有写 `false` 的处置或缺项默认。G1 的配置不能替 G2 证明权限。 |

前两项说到由功能执行存储时，原文写**参与 MCData 功能**；按组项写用户向 **MCData 服务器**提出请求。不要借别的用户档动作，把这几处的角色都改成始发参与功能。

例如，总项为 `false`、G1 的按组项为 `true`，分别读出总项没有给存储授权、按组项给用户向服务器提出请求的权限。**本节没有说如何合并这两个值。** “顶层”“第二层”是本版对前两项的称呼，不给出三项的判断顺序、逻辑与或覆盖规则。不能据这些值断定服务器会接收、拒绝或存下该次通信。

## 按组项在不在 `anyExt` 里？

- **提纲（§10.3.2.1）**：11(b)(xviii)/(xix) 将总项、私有通信项写成 `actions` 下各零或一个的直接子项；11(b)(xx) 的 `anyExt` 是旁项。9(b)(vi) 将按组项写成 `OnNetwork/MCDataGroupInfo` 下的直接子项，零或一个；9(b)(vii) 另列可选的组条目扩展。
- **Schema（§10.3.2.3）**：三项在 MCData 用户档命名空间全局声明为 `xs:boolean`，无 `default` 或 `fixed`。按组全局声明旁标注为组条目扩展；`MCDataGroupInfoType` 有可选 `anyExt`，没有将此布尔值声明为同名的直接子项。该类型在在网、离网块中都可见，但不能把在网语义搬给离网组。
- **语义（§10.3.2.7）**：按组项明写在同一在网组条目的 `anyExt` 内。保留这一层与提纲原写的差异。不能用其中一处改写另一处，或据此断定 XDMS 实际接受哪种整档。

总项、私有通信项各有明确的 `false` 行，按组项没有。三个字段都没写缺项默认；字段缺失、明确设为 `false`、没读全用户档应分开。§10.3.2.6 要求用户档符合 Schema，未给这三个字段单列 409 条件或短语。

## 有消息存储主机名，就能存吗？

`OnNetwork/anyExt/MessageStoreHostname` 是标识消息存储功能的主机名，不是权限，也不证明功能可达或通信已存。§10.3.2.1 第 9 项允许没有 `OnNetwork`，9(i)(iii) 写该块的扩展须有一个主机名；§10.3.2.3 全局声明是 `xs:string`，§10.3.2.7 定义其用途。[在网业务档的通知服务器名单](mcdata-on-network-notification-server-config.md)另查，不用来补这个字段或存储许可。

本版将三项存储流程指向 TS 24.282 [25]。本版所引 TS 24.483 [4] 的 MO 对应项是：总项 `AllowStoreCommsInMsgstore` §10.2.97I、私有通信 `AllowStorePrivateCommsInMsgstore` §10.2.97J、按组 `AllowStoreGroupCommInMsgstore` §10.2.55C，主机名 `MessageStoreHostname` §10.2.97E。这里只定位外引，不展开实际请求、保存、取回或删除流程。[按组会话与通知配置](mcdata-user-profile-conversation-management.md)另管会话挂起和通知名单。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcdata-user-profile-message-store-authorization.json)
