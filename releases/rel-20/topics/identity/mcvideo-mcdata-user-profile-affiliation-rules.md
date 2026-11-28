# MCVideo 与 MCData 用户配置档：组归属规则与手动限制

MCVideo 的 `RulesForDeaffiliation` 写的是触发组取消归属。MCData 同名规则的正文却写 `group affiliation`，也就是组归属。读 MCData 时，不能按字段名或另一业务的句子把动作改成取消归属。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。MCVideo 看 §9.3.2.1/.3/.6/.7，MCData 看 §10.3.2.1/.3/.6/.7。这里只查在网用户配置档；TS 24.483 [4] 和 TS 23.032 [31] 是本版所列的引用，不用其正文解释本页差异。

## 什么变化使客户端评估规则？

两业务的 §.7 各把自动规则放在 `OnNetwork/MCVideoGroupInfo/anyExt` 或 `OnNetwork/MCDataGroupInfo/anyExt`。地理区域变化**或**功能别名激活状态变化，可让该业务客户端评估相应规则。别名列表把列出的别名激活和停用都写作评估入口。只有坐标、别名 ID 或某次状态快照，不能确认发生了相应变化。

评估与触发是两件事。触发句写的是**同一条规则**中至少一个位置条件和至少一个功能别名条件满足。位置在甲规则满足、别名在乙规则满足，不能拼在一起。条文写的是当条件满足时触发，不是说其他触发途径必不存在。缺列表、空列表或证据不足，不能被当作自动成立或不成立；两套规则同时满足时也未给先后次序。

| 查哪条自动规则 | MCVideo §9.3.2.7 | MCData §10.3.2.7 |
| --- | --- | --- |
| `RulesForAffiliation` | 触发组归属；指 TS 24.483 §13.2.43A | 触发组归属；指 §10.2.55A |
| `RulesForDeaffiliation` | 触发组取消归属；指 §13.2.43B | 标题和引用为取消归属（§10.2.55B），触发句仍写 `group affiliation`；进入、退出区域子段也写组归属 |

MCVideo 的取消归属段仅说明自己的位置列表可选，未重复归属段的进入、退出区域细项。MCData 的取消归属名下确有进入和退出两个子段。它们都没有把上面的字面差异解决成勘误、动作优先级或运行行为。规则评估或触发不等于已归属、已取消、已获授权或正在参与组通信。

## 提纲、Schema 和用途的名字及层级相同吗？

两份 §.1 的在网组条目下可有 `anyExt`，其中列两类规则和手动限制；路径没有另一个 `entry` 层。各自详细提纲列位置列表零或一个，出现时进入项和退出项分别至少一个，列多边形或椭圆弧及可选速度、航向扩展。别名列表也列零或一个，出现时至少有一个 `entry`。两份提纲的详细小节都印 `RulesForDeffiliation`、`FunctionaAlias`；在网枚举和 §.3 的取消归属声明写 `RulesForDeaffiliation`。这些原写不是已确认的别名。

两份 §.3 分别在组类型上声明可选 `anyExt`。在各自命名空间内，两规则的全局声明指向同一个当地的 `RulesForAffiliationManagementType`，它是含位置、别名和扩展的 `0..unbounded` choice。进入和退出在 `GeographicalAreaChangeType` 中各为 `0..unbounded`；`ListEntryType` 也是 `0..unbounded` choice。出现的 `entry` 用 `EntryType`，必需的 `uri-entry` 是 `xs:anyURI`，另有可选 `anyExt`。这些局部声明不证明空的完整档可用。两业务 §.6 均要求符合各自 Schema，未给这两类规则或手动标志另列具名 409。

两份 §.7 的别名列表用途没有与提纲拼成一条路径：MCVideo 说各 `entry` 含设为功能别名的 `anyExt`；MCData 说各 `entry` 含 `FunctionalAlias` 子元素。各自的 §.3 `EntryType` 并未为这处具名声明 `FunctionalAlias`。不把其中一种原写或通配声明当作另一种路径能用或一定被拒的证据。

## MCData 原写的 Heading 是方向还是速度？

MCData §10.3.2.7 在归属的进入与退出段把 `Heading` 描述为设备的 `bearing`，在取消归属名下两段却都写 `horizontal speed`。同段仍有 `MinimumHeading`、`MaximumHeading` 两个 `unsignedShort` 字段，不因这句话替换成速度字段。MCVideo 的归属段将 `Speed` 和 `Heading` 分开描述，退出项引用相同子项；不将该写法补入 MCData。多边形和椭圆弧只指 TS 23.032 §5.2 和 §5.7；不据本页判物理量、单位、算法或实际跨界。

## 什么时候不允许手动取消组归属？

该业务**同一个组**的 `manual-deaffiliation-not-allowed-if-affiliation-rules-are-met` 为 `true`，且该组**归属**规则满足时，本版 §.7 才在这条里说用户不允许手动取消。只见 true、只满足自动取消规则、标志为 false／缺项或掌握的信息不完整，都不能凭这条判许可、默认或实际拒绝。标志不改变自动规则，也不是相邻的手动停用功能别名限制。两份 §.3 都把它单列为全局 `xs:boolean`，无 default 或 fixed。

手动句的父链：MCVideo §9.3.2.7 原印 `OnNetwork/anyExt/MCVideoGroupInfo/anyExt`，并重复 `element`；MCData §10.3.2.7 写 `OnNetwork/MCDataGroupInfo/anyExt`。两份提纲都从各自组条目的可选扩展列标志，不把 Video 多出的外层改成可用路径。手动句分别指 TS 24.483 §13.2.43C 和 §10.2.55B48。

[MCPTT 在网组规则](mcptt-user-profile-affiliation-rules.md)有自己的父链与出现次数。[MCVideo](mcvideo-on-network-functional-alias-config.md)和[MCData](mcdata-on-network-functional-alias-config.md)的业务配置别名容量、接管和优先级也不决定此处的用户档规则。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcvideo-mcdata-user-profile-affiliation-rules.json)
