# MCPTT 用户档：私呼抢占、离网听两路与离网发话各查什么？

这三项分别管用户**能否抢占私呼中的发话、能否在离网抢占时听两路、能否在离网抢占时发话**。查该用户适用的配置规则。私呼抢占获准，不代表后两项也获准。

| 要查哪项许可 | MCPTT 用户档字段 | TS 24.484 V20.1.0 的范围 |
| --- | --- | --- |
| 抢占私呼中的发话 | `allow-override-of-transmission` | 表 8.3.2.7-30。两行都指示为该用户执行参与 MCPTT 功能（PF）的 MCPTT 服务器。表只写参与功能，未限定始发或终接；也未限定私呼的阶段或在网、离网模式。不能把它扩成组呼抢占的总开关。 |
| 抢占时听两路 | `allow-listen-both-overriding-and-overridden` | 表 8.3.2.7-32。离网运行时，`true` 表示可以听抢占方和被抢占方的发话；`false` 表示没有听两路的许可，不说明应听哪一路，也不等于两路都禁止。 |
| 抢占时发话 | `allow-transmit-during-override` | 表 8.3.2.7-33。两行都限定离网运行的抢占情形，括注写抢占方和／或被抢占方；`true` 表示有相应发话许可，`false` 表示没有。不能用这一项判定抢占以外的离网发话是否获准。 |

表 -30 的 `true` / `false` 分别表示该用户获准／未获准抢占私呼中的发话。表 -32、-33 表述用户的许可，没有点名参与功能或其他服务器。表 -32 两行说明文字原印 `overriden`，字段名仍为 `overridden`；表 -33 两行原印 `).during`，句尾均限定离网。三项许可不证明实际抢占、撤权、两路收听或发话，也没有规定混音、消息或失败码。可另查 Stage 1 的[在网私呼抢占](../calls/private-call-active-ptt-override.md)和[离网话权抢占](../calls/off-network-floor-override.md)；两页的业务要求不替代这里的用户档许可。

## 字段未填，不算写了 false

§8.3.2.1 第 11(b)(xxx)、(xxxii)、(xxxiii) 项将三者列为 `ruleset/rule/actions` 可直接包含的子元素，不经过 `anyExt`。§8.3.2.3 分别全局声明为 `xs:boolean`，无 `default` 或 `fixed`；三张取值表也未规定缺项默认值。附录 A.2.1 表 A.2.1-1 的 HTTP PUT 和 A.2.2 表 A.2.2-14 的 HTTP 200 (OK) 响应都显式填写三个 `false`。这不是默认值，不用某个字段的值推另两个。

## 两个 AllowedTransmission 怎么区分？

按表前所引的 TS 24.483 [4] 条号区分。私呼抢占指向 §5.2.48H `AllowedTransmission`；离网抢占时发话指向 §5.2.55 的同名项；离网听两路指向 §5.2.54 `AllowedListen`。名称相同不表示同一个 XML 字段或一份通用许可。这里只核 TS 24.484 给出的指向。

中间的表 8.3.2.7-31 是 `allow-manual-off-network-switch`，说明用户在网时能否手动切换到离网，指向 TS 24.483 [4] §5.2.48I `AllowedManualSwitch`。进入离网模式的许可不替代抢占中的收听或发话许可。[撤销另一个参与者的发送权限](mcptt-mcvideo-user-profile-revoke-transmit.md)也有自己的字段。

依据：[3GPP TS 24.484 V20.1.0（Release 20，Stage 3）](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcptt-user-profile-override-permissions.json)
