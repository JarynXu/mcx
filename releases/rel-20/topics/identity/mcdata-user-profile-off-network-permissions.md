# MCData 用户档：手动转离网与离网运行的权限

TS 24.484 V20.1.0，Rel-20 Stage 3，限 MCData 用户配置档。

- **表 10.3.2.7-16，`allow-off-network-manual-switch`：**表 16 指示为该用户执行始发参与 MCData 功能的服务器：true / false 分别表示用户获准 / 未获准在网时按所引 TS 24.282 手动切到离网运行。
- **表 10.3.2.7-17，`allow-off-network`：**表 17 的 true / false 分别表示 MCData 用户获准 / 未获准按所引 TS 24.282 离网运行；该表未指定接收指示的服务器角色，不沿用表 16 的始发参与功能。

两字段均为 ruleset/rule/actions 可直接包含的可选子元素（第 11(b)(xvi)/(xvii) 项），不在 actions/anyExt 内。两全局元素均声明 xs:boolean，无 default 或 fixed；两表均未规定缺项值。分别对应 TS 24.483 §10.2.97 AllowedManualSwitch 和 §10.2.99 Authorised。

两表均无缺项默认；不推自动切换、实际切换、运行结果或两项权限的组合判定。TS 24.282 和 TS 24.483 仅作引用。

依据：[TS 24.484 V20.1.0 官方原文 ZIP](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)，§10.3.2.1 第 11(b)(xvi)/(xvii) 项、§10.3.2.3、§10.3.2.7 表 10.3.2.7-16 与 10.3.2.7-17。
