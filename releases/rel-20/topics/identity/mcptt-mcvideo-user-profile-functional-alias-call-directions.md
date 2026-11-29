# MCPTT 与 MCVideo 在网用户档：功能别名的去电与来电许可

用户已激活且正在使用本人的功能别名 A 时，查 **A 的去电名单**可知获准呼叫哪些别名；查 **A 的来电名单**可知获准接收来自哪些别名的呼叫。B 只在 A 的去电名单，不能凭这条记录得出 A 获准接收 B。A 可获准激活、已激活和正在使用，是不同事实。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。MCPTT §8.3.2 和 MCVideo §9.3.2 分别适用。

## 先确定本人用的是哪个别名

在本业务的 `OnNetwork/anyExt/FunctionalAliasList` 找到外层条目。两份数据语义（§8.3.2.7、§9.3.2.7）都把该条目中的 URI 解释为**允许该用户激活的功能别名**。这是本人的别名 A，不是呼叫对端，也不证明 A 已激活。下面两条语义都要求用户**已经激活并且正在使用同一个父别名 A**。只知道 A 已激活，或只知道用户正在使用另一别名 C，都不能套用 A 的名单。

| 从使用 A 的用户看 | 读 A 项下的名单 | 对端条目的 URI |
| --- | --- | --- |
| 去电：我呼叫谁？ | `ListOfAllowedFAsToCall` | 获准呼叫的目标功能别名 |
| 来电：谁呼叫我？ | `ListOfAllowedFAsToBeCalledFrom` | 获准接收其呼叫的来源功能别名 |

两行各管一向，也不代替对端用户的配置。去电语义引用 TS 24.483 的 `FunctionalAlias` 项（MCPTT §5.2.48W7E，MCVideo §13.2.87A7E）。同一业务的来电语义句没有另列对应项，不能把去电条号抄给来电。外层“获准激活的别名”另指 TS 24.483 的 `FunctionalAlias`（MCPTT §5.2.48W6，MCVideo §13.2.87A6）。这些是本版列出的引用，不是对 TS 24.483 的另行核验。

## 在哪一层？提纲、Schema 和语义分开读

- **§.1 提纲。** MCPTT 10(g)(ii) 与 MCVideo 9(h)(i) 把 `FunctionalAliasList` 列在 `OnNetwork` 的外层 `anyExt` 中。MCPTT 10(g) 列出外层扩展并说它可含这些项目；MCVideo 9(h) 明写外层扩展可有。两业务通用 `entry` 提纲的第 5 项另有一个可选扩展，5(h)/(i) 分别列去电、来电，两份名单如列出，各含一项或多项 `entry`。所以按提纲读的层次是 `OnNetwork/anyExt/FunctionalAliasList/entry/anyExt/<方向名单>/entry/uri-entry`。
- **§.3 Schema。** 各业务在自己的命名空间全局声明 `FunctionalAliasList` 和这两份方向名单，三者都用本业务的 `ListEntryType`。其整组 `xs:choice` 是 0..多次，有 `entry`、可选的名单层 `anyExt` 等分支，不是“`entry` 至少一项”。`EntryType` 又另有必需的 `uri-entry`（`xs:anyURI`）、可省的 `display-name` 和条目层 `anyExt`。通用条目提纲写必须有 `index`；Schema 的 `IndexType` 只声明 `index` 为 `xs:token`，不写 `use="required"`。扩展类型的通配项写 `namespace="##any"`、`processContents="lax"`；这些声明没有把名单钉死在唯一一层。
- **§.7 语义。** 两业务的数据语义句都在 `uri-entry` 的用途中，把方向名单写在 `FunctionalAliasList` 的 `anyExt` 中，未写出提纲中的外层别名 `entry`。同一句仍说已激活且在用“父别名”。把文字中的省略、提纲的层次与 Schema 的局部声明各自保留，不能用语义句改写 XML 提纲，也不能据提纲宣称 XDMS 一定按该树形校验。

## 名单里没有 B，能判断什么？

先分清是已核实 B 未列在这个方向，名单本身缺失，还是只读到了档案的一部分。B 在一份名单，只提供该方向在上述条件下的配置依据。未列或缺项时，本题条款没有另给默认许可、默认拒绝或改用反向名单的规则。§8.3.2.6 和 §9.3.2.6 要求整档符合相应 Schema，未为这两个名单单列 409 条件或短语。配置许可不证明对端可达、呼叫建立或某次拒接；本题条款没有给出实际判定顺序。

MCData 的用户档仍有 `FunctionalAliasList`；本版 §10.3.2.1/.3/.7 未列这两个同名项目。这是本版面的范围，不能推成 MCData 禁止来电或去电。[别名何时激活、停用](functional-alias-user-profile-location-criteria.md)另查地点触发；[MCPTT](mcptt-functional-alias-service-config.md)和[MCVideo](mcvideo-on-network-functional-alias-config.md)业务配置的别名字段另管容量、接管等，不代替两份方向名单。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcptt-mcvideo-user-profile-functional-alias-call-directions.json)
