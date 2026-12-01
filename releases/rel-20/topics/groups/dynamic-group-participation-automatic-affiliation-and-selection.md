# 动态组参与：自动归属和自动选组分别由谁执行？

动态组参与（Dynamic Group Participation）按条件处理归属和选组。**自动归属可以涉及一个或多个业务组；自动选组决定该用户的已选 MCX 业务组。** 两种动作又分别有用户自动完成、业务为用户自动完成的要求。

下列四项都按**一个条件或多个条件的组合**判断。

| 动作 | 业务须让用户能自动做什么 | 业务自身须能自动做什么 |
| --- | --- | --- |
| 归属（affiliation） | 让 MCX 用户自动归属一个或多个 MCX 业务组（R-6.6.5.2-001）。 | 把一名 MCX 用户自动归属到一个或多个 MCX 业务组（-002）。 |
| 选择已选组 | 让 MCX 用户自动选择自己的已选 MCX 业务组（-003）。 | 为一名 MCX 用户自动选择其已选 MCX 业务组（-004）。 |

§3.1 把**已选 MCX 业务组**定义为某个已归属成员用来发送的组（印刷页 11）。它不是所有归属组的列表，也不是用户已经开始发送的证据。这四项没有规定要先执行哪项操作。用户能自动完成也不等于每次要手动操作界面，更不是[由另一名获授权用户远程强制改组](on-network-mandatory-remote-group-change.md)。

§6.6.5.1 用列车越过控制区域边界举例，说明高移动终端为什么可能需要改变归属或选组。它没把越界设为默认条件，也没指定条件组合算法。若问题是[自动增减临时组成员名单](user-regroup-formation-and-member-list-updates.md)，查按用户重组，不能使用名单代替归属或选组结果。[解除归属及终端的自动操作设置](dynamic-group-participation-deaffiliation-and-device-control.md)另查 -005 至 -008。

规范性表 A.1（MCPTT，印刷页 74）、B.1（MCVideo，页 85）、C.1（MCData，页 95）均在 §6.6.5.2 行列出本页四项。

依据：[3GPP TS 22.280 V20.2.0 原文](https://www.3gpp.org/ftp/Specs/archive/22_series/22.280/22280-k20.zip)，第 6 章在网业务（印刷页 31），§3.1（页 11），§6.6.5.1 与 §6.6.5.2 R-6.6.5.2-001 至 -003（页 38），-004（页 39）。[结构化记录](dynamic-group-participation-automatic-affiliation-and-selection.json) · [来源目录](../../sources.json)
