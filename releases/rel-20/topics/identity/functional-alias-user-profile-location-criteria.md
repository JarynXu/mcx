# 在网用户配置档：功能别名的地理触发与手动停用

进入某个区域可以触发功能别名**停用**；退出某个区域也可以触发**激活**。看该区域写在激活容器还是停用容器下，不能从“进入”或“退出”两个字判断动作。手动停用先看同一别名的标志和它的**激活**地点条件，不看停用地点条件。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。MCPTT §8.3.2、MCVideo §9.3.2、MCData §10.3.2 各自的在网用户配置档；提纲、Schema、校验和用途分别查 §.1、§.3、§.6、§.7。其他规范仅作引用定位。

## 查该别名哪一条？

三项在各自 §.7 都位于 `OnNetwork/anyExt/FunctionalAliasList/entry/anyExt`。先对上业务和别名条目，再看条目里的容器。不是 `GroupInfo` 的组归属规则，也不是业务配置的容量或接管。

| 该条目内的容器 | 进入其 `EnterSpecificArea` | 退出其 `ExitSpecificArea` |
| --- | --- | --- |
| `LocationCriteriaForActivation` | 触发本别名激活 | 触发本别名激活 |
| `LocationCriteriaForDeactivation` | 触发本别名停用 | 触发本别名停用 |

表内是各 §.7 的用途。比如甲别名的退出区域写在激活容器，该退出项指激活甲；乙别名在停用容器指定同一地理区域，该退出项仍指停用乙。只见一个坐标、当前区域、条目或状态快照，不能确认相关区域已经进入或退出；条文触发也不等于实际发起、批准、状态变更或通知。该处不规定两容器同遇时的次序或空名单结果。

| 本版所列 TS 24.483 [4] 引用 | 激活 | 停用 | 手动限制 |
| --- | --- | --- | --- |
| MCPTT | §5.2.48W6A | §5.2.48W6B | §5.2.48W6C |
| MCVideo | §13.2.87A6A | §13.2.87A6B | §13.2.87A6C |
| MCData | §10.2.97B3B | §10.2.97B3C | §10.2.97B3D |

## 提纲跟 Schema 的进入、退出次数一样吗？

不同。三份 §.1 的 `entry` 提纲均列局部可选 `anyExt`，其中可含两种地点容器和手动标志。不要把这个可选扩展当作模式层的外层扩展：MCPTT §8.3.2.1 写一个外层 anyExt，功能别名列表为其可含项；MCVideo §9.3.2.1 明写外层可含；MCData §10.3.2.1 明写须有外层，列表是其中可含项。每种地点容器的提纲各列一个或多个进入项、一个或多个退出项，每项列多边形或椭圆弧及可选扩展。各自 §.7 对两容器的进入项、退出项都写“可选”。

三份 §.3 各在自己的命名空间全局声明两容器；本业务内两者同为 `GeographicalAreaChangeType`。该类型中的 `EnterSpecificArea` 与 `ExitSpecificArea` 分别都是 `0..unbounded`。这和 `EntryType` 的必需 `uri-entry`（`xs:anyURI`）、可选 `anyExt` 是不同层的声明。不能从局部零次推出空完整档可用，也不能用提纲的“一或多个”替代 Schema 次数。各 §.6 保留通用 Schema 约束，未就这两个容器和手动标志另列具名 409。

MCData §10.3.2.1 的停用小项原印 `<LocationCriteriaForDeactivation >`（右尖括号前有一个空格）；§10.3.2.3 的全局名和 §10.3.2.7 的用途名都无该空格。这是提纲字面，不是另一个声明名或已确认的输入别名；不由此判输入的接纳或拒绝。

## 各版面怎么写激活区域的速度和航向？

三份 §.7 的激活进入项都列多边形和椭圆弧，指向 TS 23.032 [31] §5.2 和 §5.7；激活退出项指同一组子项。

- **MCPTT**：`Speed`、`Heading` 分别写在 `anyExt` 可含的子项里。
- **MCVideo**：原文分别写 `anyExt` 含 `Speed`、`Heading`，未用 MCPTT 的“可含”表述。不要因此办成两项额外必填。
- **MCData**：该激活进入段写两个可选项，`Speed` 是设备水平速度，`Heading` 是设备方位（`bearing`），均引 TS 23.032 §8。不能拿同业务组取消归属段的 `Heading` 文字改写这处。

三业务 §.7 的别名停用段只描述进入、退出指定区域触发停用，不像各自激活退出项那样指回激活进入的子项；§.1 和 §.3 各自的提纲、类型仍另读。字段名和指针不能推单位、去抖策略、跨界算法、实际取样或采用某设定。

## 何时不允许用户手动停用？

本业务该功能别名的 `manual-deactivation-not-allowed-if-location-criteria-met` 设为 `true`，且**同一别名的激活地点条件仍满足**时，各 §.7 说该业务用户不允许手动停用该别名。只见别名当前已激活，不证明其激活地点条件仍满足。只见 true、只见停用地点条件满足或另一别名的激活条件满足，不能凭本条得出禁止。false、缺项或证据不足也不能证明可手动停用或确有一次拒绝。三份 §.3 的本地全局 `xs:boolean` 都未声明 default 或 fixed；手动标志没有重写自动停用规则。

[MCPTT 组规则](mcptt-user-profile-affiliation-rules.md)与[MCVideo、MCData 组规则](mcvideo-mcdata-user-profile-affiliation-rules.md)另管组归属。[MCPTT](mcptt-functional-alias-service-config.md)、[MCVideo](mcvideo-on-network-functional-alias-config.md)和[MCData](mcdata-on-network-functional-alias-config.md)的在网业务配置别名字段不能替代此处用户档。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](functional-alias-user-profile-location-criteria.json)
