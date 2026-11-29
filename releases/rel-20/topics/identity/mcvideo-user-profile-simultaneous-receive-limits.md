# MCVideo 用户档：同时接收的组呼数与视频流数

**数呼叫，看 `MaxSimultaneousCallsN6`；数视频流，看在网档的 `MaxSimultaneousVideoStreams`。** 前者数同时接收的 MCVideo **组呼**，后者数该用户在网时可同时接收的**视频流**。例如，档案写“组呼 2、视频流 6”，读作两个上限，不是每个组呼分到 3 路流。档案也没说用户此刻收了几路。

依据：3GPP TS 24.484 V20.1.0，Release 20，§9.3.2，Stage 3。下表中的 TS 24.483 条号是本版列出的对应项，不是另行核过的依据。

| 数什么 | MCVideo 用户档的路径 | §9.3.2.7 所指的 MO 项 |
| --- | --- | --- |
| 同时接收的 MCVideo 组呼数 | `Common/MCVideo-group-call/MaxSimultaneousCallsN6` | TS 24.483 §13.2.38G7，`MaxSimultaneousCallsN6` |
| 用户可同时接收的视频流数 | `OnNetwork/MaxSimultaneousVideoStreams` | TS 24.483 §13.2.74，`MaxStreams` |

## 字段是必需的，还是可省的？

按 §9.3.2.1 的结构提纲，8 → 8(e) → 8(e)(i) 各要求一个元素：`Common`、其中的 `MCVideo-group-call`、其中的 N6。第 9 项允许没有 `OnNetwork`（零或一个）；即便有这个块，9(e) 仍允许省略视频流上限。N6 不在 `OnNetwork` 下面，视频流上限也不在某个组的配置条目里。

§9.3.2.3 的 Schema 用的是可重复的 `xs:choice`：根和 `CommonType` 的整组选择都是 1..多次；`MCVideoGroupCallType` 和 `OnNetworkType` 的整组选择都是 0..多次。N6 是前一组的一个选项，视频流上限是后一组的一个选项，后者自身还写了 `minOccurs="0"`。整组可以重复或跳过，不等于某个字段单独必须出现这么多次。提纲的次数与 Schema 的写法分开读。

## 为什么视频流上限写 0 和写 65536 会读出相反结果？

N6 在 Schema 和数据语义里都写作 `positiveInteger`，从 1 起。**视频流上限则有两种原写**：§9.3.2.3 声明 `xs:positiveInteger`（正整数），§9.3.2.7 写 `unsignedShort`（0 至 65535）。只比较这个字段的整数值：

| 视频流上限 | §9.3.2.3 的局部类型 | §9.3.2.7 所写类型 |
| --- | --- | --- |
| 0 | 不在值域 | 在值域 |
| 1 至 65535（含端点） | 在值域 | 在值域 |
| 65536 | 在值域 | 不在值域 |

负整数两处都不容纳。两处都容纳 1 至 65535，不表示标准另外规定了这个交集，也不能把 `unsignedShort` 的上界借给 N6。两个局部声明都没有指定默认值或固定值。没写视频流上限，不等于 0、不限，也不等于沿用 N6；只看到配置片段时，还不能断定字段缺失。

## 能否据此预测拒接或 409？

不能。§9.3.2.6 要求**配置文档**符合 Schema；它没有为这两个上限单列 409 条件或错误短语。局部数值符合某一处类型，不等于整份配置会获准写入。同时，配置校验不是**接收视频**的运行过程：若要判断某次额外呼叫或流是否被接收，还要分清实际对象、当前同时接收的数量和该次处理结果。本页条款没有给出两种数量的换算或超限处置流程。

若问“用户最多获准归属多少个组”，另查[在网用户档的 N2 与隐式组名单](mcvideo-mcdata-user-profile-affiliation-counts-and-implicit-lists.md)；若问 MCPTT，另查[MCPTT 用户档的 N2、N6、N7](mcptt-user-profile-count-limits.md)。[用户档的 XCAP 校验](mcvideo-mcdata-user-profile-xcap-validation.md)说明哪些其他条件有自己的 409 分支。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcvideo-user-profile-simultaneous-receive-limits.json)
