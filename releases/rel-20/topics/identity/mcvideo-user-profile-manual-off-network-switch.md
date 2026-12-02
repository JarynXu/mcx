# MCVideo 用户档：在网时手动切到离网的权限

TS 24.484 V20.1.0，Rel-20 Stage 3，限 MCVideo 用户配置档。 表 28 指示为该用户执行参与 MCVideo 功能的服务器：`allow-manual-off-network-switch` 为 `true`，该用户获准在网时按所引 TS 24.281 手动切到离网；`false` 表示未获准。这里原文是“参与 MCVideo 功能”，没有限定为始发或终接。

元素可以列在规则 `actions` 内，Schema 声明为 `xs:boolean`；Schema 与取值表均未规定缺项默认。表前对应 TS 24.483 §13.2.71 的 `AllowedManualSwitch`，本页不据引用补程序。

获准手动切换不等于已切换。[是否获准离网运行](mcptt-mcvideo-user-profile-off-network-imminent-peril-change-permissions.md)用另一字段判断，也不由这两项权限推出自动切换或离网组呼变更。

依据：[TS 24.484 V20.1.0 官方原文 ZIP](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)；§9.3.2.1 第 11(b)(xxix) 项、§9.3.2.3、§9.3.2.7 表 9.3.2.7-28。
