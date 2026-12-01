# MCData 在网用户档：状态获取对象和远程改选组对象

读 A 的在网 MCData 用户档，A 是条款所说的配置用户，名单里的 B 是目标。`PresenceStatus` 列 A 获准获取在席状态（presence status）的目标用户；`RemoteGroupChange` 列 A 获准远程变更其已选组的目标用户。B 出现在一份名单，不说明 B 能对 A 做同样的事，也不提供另一项许可。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。下列 TS 24.483 条号只定位本版所引用的 MO 字段。

## 名单在哪，有几层次数

§10.3.2.1 第 9 项列 `OnNetwork` 为零或一个；第 9(e) 和 9(f) 项分别列可有的 `PresenceStatus` 与 `RemoteGroupChange`，两项各自写一个或多个 `entry`。这是两份名单，不是合成一个权限开关。

§10.3.2.3 的根元素 choice 为 1..unbounded，`OnNetworkType` 的 choice 为 0..unbounded；两处次数管整组 choice，不是给 `OnNetwork` 或任一名单单独设定次数。两份名单都是 `OnNetworkType` 的具名子项，不在 `anyExt` 下，也不从离网类型取得。它们各用 `ListEntryType`：整组 choice 0..unbounded，包含 `entry` 与扩展选项。提纲写 1+ 条目，局部 Schema 写整组 0+，后者不判空名单或整份档有效，也不补成「缺项就不许」的规则。

每条 `entry` 用 `EntryType`。其中 `uri-entry` 为具名必需的 `xs:anyURI`，`display-name` 可省。两处字段不在此声明默认值或固定值；名称只供人读，不能代替用户 ID。确认在场的名单没有条目、确认名单未提供和没读到足够配置是三种不同证据。

## 两份名单都按目标用户读，许可方向由各自语义决定

| §10.3.2.7 的位置 | `uri-entry` 段 | `display-name` 段 |
| --- | --- | --- |
| `OnNetwork/PresenceStatus/entry` | 目标用户的 MCData ID；TS 24.483 §10.2.64（`MCDataID`） | 同类目标用户的可读名称；§10.2.65（`DisplayName`） |
| `OnNetwork/RemoteGroupChange/entry` | 目标用户的 MCData ID；§10.2.69（`MCDataID`） | 同类目标用户的可读名称；§10.2.70（`DisplayName`） |

`PresenceStatus` 的 ID 句原印 “obtain presence status,”，逗号前没有 `of`；名称句原印 “obtain presence status of,”。两句都以配置用户为获取状态的一方，条目中的用户是目标。保留原写，不倒读成目标用户获准获取配置者的状态。这里没说状态值是什么、是否订阅或是否已经获取。

`RemoteGroupChange` 的 ID 和名称句都把条目说成其已选组可由配置用户远程变更的目标用户。名单给的是人，不是组 ID、当前选中的组或要切换到的组。邻项 `ImplicitAffiliations` 的条目则是隐式归属的组，不能拿来代答。

## 配置字段不能代替一次操作的证据

只查条文不必先有消息记录。读某份档，应分清它属于谁、是不是在网部分、是哪个名单及是否读到了目标 ID。只见对端档、名称、空名单或片段，不能推出本侧许可、默认拒绝、默认允许或双向许可。讨论实际获取、订阅、选组请求和结果，需要独立的运行证据；配置本身不证明这些动作发生。要查[在网信息能否披露、谁能查](../calls/private-communication-presence-and-capability-queries.md)，另见 TS 22.280 V20.2.0 的 Stage 1 要求。

§10.3.2.6 要求用户档符合 Schema，未为这两个名字单列专用 409；[XCAP 具名校验](mcvideo-mcdata-user-profile-xcap-validation.md)另查。 [会话管理的处置通知名单](mcdata-user-profile-conversation-management.md)和[Common 的请求释放名单](mcdata-user-profile-tx-rx-control.md)是别的对象。[MCPTT 的远程请求许可](remote-mcptt-request-permissions.md)也不是这两份 MCData 名单的授权规则。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcdata-user-profile-presence-and-remote-group-change.json)
