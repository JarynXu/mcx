# MCData 用户档：单次一对一发送上限和在传释放名单

MCData 用户档的 `Common/TxRxControl` 有两个按**一次一对一通信请求**读取的发送上限：数据量用 `MaxData1To1`，发送时长用 `MaxTime1To1`。`TxReleaseList` 另列在传释放请求相关的用户条目，不是这两个上限的触发或执行结果。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。下列 TS 24.483 条号只定位本版引用的 MO 字段。

## 先认 Common 的结构和拼法

§10.3.2.1 第 8(h) 项写 `Common` 必含一个 `TxRxControl`，其中列 `MaxData1to1`、`MaxTime1to1` 各一个和一个可含零条或多条 `entry` 的 `TxReleaseList`。前两项的 `to` 是小写；§10.3.2.3 的声明和 §10.3.2.7 的语义用大写 `T`。保留两种原写，不由提纲认定另一套可用的元素名。

§10.3.2.3 的 `CommonType` 对整组 choice 声明 1..unbounded，不能将这个次数移给其中一个 `TxRxControl`，也不能用它证明提纲里的一个已出现。单看确实采用 `TxRxControlType` 的局部块，sequence 按顺序要求具名的 `MaxData1To1`、`MaxTime1To1`、`TxReleaseList`，另有可选 `anyExt` 和其他命名空间的通配项。名单里的 `entry` 可以是零条，不能据此略过名单本身。

## 两个上限各管什么

| §10.3.2.7 的名字 | 本次一对一通信请求里限制什么 | §10.3.2.3 局部类型 | TS 24.483 指向 |
| --- | --- | --- | --- |
| `MaxData1To1` | MCData 用户能发送的最大数据量，单位原文是 megabytes（MB） | `xs:positiveInteger` | §10.2.25 |
| `MaxTime1To1` | MCData 用户能发送数据的最长时间 | `xs:duration` | §10.2.26 |

数据上限不按单个文件、单条 SDS、整会话累计或接收量解读；原文没有给出本项的 MB 换算或计数口径。0 不是 `positiveInteger`，但类型自身不能证明服务器对某个值的实际响应。时间上限指该请求内的**发送**时间，不是整次业务持续时间、暂存数据等下发的时间或周期公告。条款未另列局部计时起点、停止动作或超时响应，也未另列在网或离网条件。两项各自独立，其局部声明无 `default` 或 `fixed`；不因字段缺项或记录不全便判默认、无限制或运行中已达上限。

[在网业务配置的 SDS／文件字节上限](mcdata-on-network-tx-rx-byte-limits.md)和[业务配置的暂存等待／周期公告时长](mcdata-common-tx-rx-duration-config.md)是不同字段。不能借它们的单位、缺项行为、格式要求或专用 409 来解释用户档。§10.3.2.6 仍要求用户档符合 Schema，未为这里三个名字单列 409；[用户档 XCAP 校验](mcvideo-mcdata-user-profile-xcap-validation.md)另查具名分支。

## TxReleaseList：两句都说请求释放，主语写法不同

`TxReleaseList` 的 `ListEntryType` 把 0..unbounded 声明在整组 choice 上，具名 `entry` 是其中一项，另有扩展选项。在 `entry` 的 `EntryType` 内，`uri-entry` 为具名必需的 `xs:anyURI`，`display-name` 可省。名称是给人读的，不能替代标识；名单存在、名单没有条目和未读到名单是不同证据。

§10.3.2.7 分开写两处：

- `uri-entry` 段说条目指 MCData ID，原文关系从句有 “that this MCData user is allowed to request release of an ongoing transmission”。对应 TS 24.483 §10.2.30 的 `MCDataID`。
- `display-name` 段说条目指人可读的用户名称，从句写 “that is allowed to request release of an ongoing transmission”，没重写 `this MCData user`。对应 TS 24.483 §10.2.31 的 `DisplayName`。

保留主语差别。两句是在描述配置项与请求释放的关系，不据此决定正在传输的是谁、谁代表谁请求、名单之外是否拒绝，或传输实际已释放。文件分发中取消正在发或待发文件的是另一个 `FD-Cancel-List-Entry`；它在[对端 KMS URI](mcvideo-mcdata-user-profile-peer-kms-uri.md)一页作相邻角色对照，不是这里的动作。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcdata-user-profile-tx-rx-control.json)
